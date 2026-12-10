<script setup lang="ts">
import { computed, nextTick, reactive, ref, watch } from "vue";

import { sendMsg, state } from "../store";
import ConnectionCascader from "./ConnectionCascader.vue";
import { loadConnectionForm, saveConnectionForm } from "../shared/preferences";
import {
  isValidTcpProfile, isValidTcpServerProfile, loadTcpProfiles, loadTcpServerProfiles,
  saveTcpProfiles, saveTcpServerProfiles, type TcpProfile,
} from "../shared/tcp-profiles";
import { isValidUdpProfile, loadUdpProfiles, saveUdpProfiles, type UdpProfile } from "../shared/udp-profiles";
import { isValidSerialProfile, loadSerialProfiles, saveSerialProfiles, type SerialProfile } from "../shared/serial-profiles";
import type {
  SerialParams,
  TcpClientParams,
  TcpServerParams,
  TransportKind,
  TransportParams,
  UdpParams,
} from "../shared/protocol";

const KIND_LABELS: Record<TransportKind, string> = {
  "tcp-client": "TCP 客户端",
  "tcp-server": "TCP 服务端",
  udp: "UDP",
  serial: "串口",
};

const kindOptions = Object.entries(KIND_LABELS).map(([value, label]) => ({
  value: value as TransportKind,
  label,
}));

/** 主按钮动词随类型走：客户端主动「连接」、服务端「监听」等入、UDP 绑定口「启动」、串口「打开」 */
const ACTION_LABELS: Record<TransportKind, string> = {
  "tcp-client": "连接",
  "tcp-server": "监听",
  udp: "启动",
  serial: "打开",
};

const BAUD_RATES = [9600, 19200, 38400, 57600, 115200, 230400, 460800, 921600];

const form = reactive(loadConnectionForm());
watch(form, (value) => saveConnectionForm(value), { deep: true, flush: "sync" });

// Import the previously saved TCP destination once, so upgrading preserves existing settings.
const loadedProfiles = loadTcpProfiles();
const clientProfiles = ref<TcpProfile[]>(loadedProfiles ?? []);
if (loadedProfiles === null && isValidTcpProfile({ name: "当前配置", host: form.host, port: form.port })) {
  clientProfiles.value = [{ id: crypto.randomUUID(), name: "当前配置", host: form.host, port: form.port }];
  saveTcpProfiles(clientProfiles.value);
}
const clientSelectedId = ref(clientProfiles.value.find((profile) => profile.host === form.host && profile.port === form.port)?.id ?? "");
const loadedServerProfiles = loadTcpServerProfiles();
const serverProfiles = ref<TcpProfile[]>(loadedServerProfiles ?? []);
if (loadedServerProfiles === null && isValidTcpServerProfile({ name: "当前配置", port: form.listenPort })) {
  serverProfiles.value = [{ id: crypto.randomUUID(), name: "当前配置", host: "", port: form.listenPort }];
  saveTcpServerProfiles(serverProfiles.value);
}
const serverSelectedId = ref(serverProfiles.value.find((profile) => profile.port === form.listenPort)?.id ?? "");
type ConnectionProfile = TcpProfile & { remotePort?: number };
const loadedUdpProfiles = loadUdpProfiles();
const udpProfiles = ref<UdpProfile[]>(loadedUdpProfiles ?? []);
if (loadedUdpProfiles === null && isValidUdpProfile({ name: "当前配置", port: form.localPort, remotePort: form.remotePort || 0 })) {
  udpProfiles.value = [{ id: crypto.randomUUID(), name: "当前配置", host: form.remoteHost, port: form.localPort, remotePort: form.remotePort || 0 }];
  saveUdpProfiles(udpProfiles.value);
}
const udpSelectedId = ref(udpProfiles.value.find((profile) => profile.port === form.localPort && profile.host === form.remoteHost && profile.remotePort === (form.remotePort || 0))?.id ?? "");
const configKind = ref<TransportKind>(form.kind);
const isServerProfile = computed(() => configKind.value === "tcp-server");
const isUdpProfile = computed(() => configKind.value === "udp");
const profiles = computed<ConnectionProfile[]>({
  get: () => isUdpProfile.value ? udpProfiles.value : isServerProfile.value ? serverProfiles.value : clientProfiles.value,
  set: (value) => {
    if (isUdpProfile.value) udpProfiles.value = value.map((profile) => ({ ...profile, remotePort: profile.remotePort ?? 0 }));
    else if (isServerProfile.value) serverProfiles.value = value;
    else clientProfiles.value = value;
  },
});
const selectedProfileId = computed({
  get: () => isUdpProfile.value ? udpSelectedId.value : isServerProfile.value ? serverSelectedId.value : clientSelectedId.value,
  set: (value: string) => {
    if (isUdpProfile.value) udpSelectedId.value = value;
    else if (isServerProfile.value) serverSelectedId.value = value;
    else clientSelectedId.value = value;
  },
});
const persistProfiles = (value: ConnectionProfile[]) => isUdpProfile.value
  ? saveUdpProfiles(value.map((profile) => ({ ...profile, remotePort: profile.remotePort ?? 0 })))
  : isServerProfile.value ? saveTcpServerProfiles(value) : saveTcpProfiles(value);
const configDialog = ref<HTMLDialogElement>();
const configOpener = ref<HTMLElement>();
const configName = ref<HTMLInputElement>();
const editingId = ref("");
const configDraft = reactive({ name: "", host: "", port: 9100, remotePort: 0 });
const configError = ref("");

function selectProfile(id: string): void {
  selectedProfileId.value = id;
  const profile = profiles.value.find((entry) => entry.id === id);
  if (profile) {
    if (isUdpProfile.value) {
      form.localPort = profile.port;
      form.remoteHost = profile.host;
      form.remotePort = profile.remotePort ?? 0;
    } else if (isServerProfile.value) form.listenPort = profile.port;
    else {
      form.host = profile.host;
      form.port = profile.port;
    }
  }
}

function editProfile(profile?: ConnectionProfile): void {
  editingId.value = profile?.id ?? "";
  Object.assign(configDraft, profile
    ? { name: profile.name, host: profile.host, port: profile.port, remotePort: profile.remotePort ?? 0 }
    : { name: "", host: "", port: isUdpProfile.value ? 9001 : isServerProfile.value ? 9000 : 9100, remotePort: 0 });
  configError.value = "";
  void nextTick(() => configName.value?.focus());
}

function editCurrentKind(): void {
  if (configKind.value === "serial") {
    editSerialProfile(serialProfiles.value.find((item) => item.id === serialSelectedId.value));
    if (state.wsReady) refreshSerialPorts();
  } else {
    editProfile(profiles.value.find((profile) => profile.id === selectedProfileId.value));
  }
}
function showConfig(opener?: HTMLElement): void {
  configOpener.value = opener;
  configKind.value = form.kind;
  editCurrentKind();
  configDialog.value?.showModal();
}
defineExpose({ showConfig });

function closeConfig(): void {
  configDialog.value?.close();
}

function saveProfile(): void {
  const values = { name: configDraft.name.trim(), host: configDraft.host.trim(), port: Number(configDraft.port) };
  const udpValues = { ...values, remotePort: Number(configDraft.remotePort) };
  if (isUdpProfile.value ? !isValidUdpProfile(udpValues) : isServerProfile.value ? !isValidTcpServerProfile(values) : !isValidTcpProfile(values)) {
    configError.value = isUdpProfile.value ? "请填写配置名称和有效端口（0–65535）。" : isServerProfile.value ? "请填写配置名称和 1–65535 之间的端口。" : "请填写配置名称、地址和 1–65535 之间的端口。";
    return;
  }
  const profile: ConnectionProfile = { id: editingId.value || crypto.randomUUID(), ...(isUdpProfile.value ? udpValues : values) };
  const next = editingId.value
    ? profiles.value.map((item) => item.id === editingId.value ? profile : item)
    : [...profiles.value, profile];
  if (!persistProfiles(next)) {
    configError.value = "配置保存失败，请检查应用存储权限。";
    return;
  }
  profiles.value = next;
  editingId.value = profile.id;
  configError.value = "";
  form.kind = configKind.value;
  selectProfile(profile.id);
  closeConfig();
}

function deleteProfile(id: string): void {
  const next = profiles.value.filter((profile) => profile.id !== id);
  if (!persistProfiles(next)) {
    configError.value = "配置删除失败，请检查应用存储权限。";
    return;
  }
  profiles.value = next;
  if (selectedProfileId.value === id) selectProfile(next[0]?.id ?? "");
  editProfile(next.find((profile) => profile.id === selectedProfileId.value));
}

// Serial profiles retain settings even when a device is temporarily disconnected.
const loadedSerialProfiles = loadSerialProfiles();
const serialProfiles = ref<SerialProfile[]>(loadedSerialProfiles ?? []);
const previousSerial = {
  name: "当前配置", path: form.serialPath, baudRate: form.baudRate, dataBits: form.dataBits,
  stopBits: form.stopBits, parity: form.parity, flowControl: form.flowControl,
};
if (loadedSerialProfiles === null && isValidSerialProfile(previousSerial)) {
  serialProfiles.value = [{ id: crypto.randomUUID(), ...previousSerial }];
  saveSerialProfiles(serialProfiles.value);
}
const serialSelectedId = ref(serialProfiles.value.find((item) =>
  item.path === form.serialPath && item.baudRate === form.baudRate && item.dataBits === form.dataBits &&
  item.stopBits === form.stopBits && item.parity === form.parity && item.flowControl === form.flowControl,
)?.id ?? "");
const serialName = ref<HTMLInputElement>();
const serialEditingId = ref("");
const serialError = ref("");
const serialDraft = reactive({ name: "", path: "", baudRate: 115200, dataBits: 8, stopBits: 1, parity: "none", flowControl: false });

function selectSerialProfile(id: string): void {
  serialSelectedId.value = id;
  const profile = serialProfiles.value.find((item) => item.id === id);
  if (!profile) return;
  Object.assign(form, { serialPath: profile.path, baudRate: profile.baudRate, dataBits: profile.dataBits,
    stopBits: profile.stopBits, parity: profile.parity, flowControl: profile.flowControl });
}
function editSerialProfile(profile?: SerialProfile): void {
  serialEditingId.value = profile?.id ?? "";
  Object.assign(serialDraft, profile
    ? { name: profile.name, path: profile.path, baudRate: profile.baudRate, dataBits: profile.dataBits,
        stopBits: profile.stopBits, parity: profile.parity, flowControl: profile.flowControl }
    : { name: "", path: "", baudRate: 115200, dataBits: 8, stopBits: 1, parity: "none", flowControl: false });
  serialError.value = "";
  void nextTick(() => serialName.value?.focus());
}
function saveSerialProfile(): void {
  const values = { ...serialDraft, name: serialDraft.name.trim(), path: serialDraft.path.trim() };
  if (!isValidSerialProfile(values)) {
    serialError.value = "请填写配置名称、选择串口并检查通信参数。";
    return;
  }
  const profile = { id: serialEditingId.value || crypto.randomUUID(), ...values };
  const next = serialEditingId.value
    ? serialProfiles.value.map((item) => item.id === serialEditingId.value ? profile : item)
    : [...serialProfiles.value, profile];
  if (!saveSerialProfiles(next)) {
    serialError.value = "配置保存失败，请检查应用存储权限。";
    return;
  }
  serialProfiles.value = next;
  form.kind = "serial";
  selectSerialProfile(profile.id);
  closeConfig();
}
function deleteSerialProfile(id: string): void {
  const next = serialProfiles.value.filter((profile) => profile.id !== id);
  if (!saveSerialProfiles(next)) {
    serialError.value = "配置删除失败，请检查应用存储权限。";
    return;
  }
  serialProfiles.value = next;
  if (serialSelectedId.value === id) selectSerialProfile(next[0]?.id ?? "");
  editSerialProfile(next.find((profile) => profile.id === serialSelectedId.value));
}

const allProfileGroups = computed(() => [
  { kind: "tcp-client" as const, label: KIND_LABELS["tcp-client"], items: clientProfiles.value.map((p) => ({ id: p.id, label: `${p.name} · ${p.host}:${p.port}` })) },
  { kind: "tcp-server" as const, label: KIND_LABELS["tcp-server"], items: serverProfiles.value.map((p) => ({ id: p.id, label: `${p.name} · 监听 :${p.port}` })) },
  { kind: "udp" as const, label: KIND_LABELS.udp, items: udpProfiles.value.map((p) => ({ id: p.id, label: `${p.name} · 本地 :${p.port}` })) },
  { kind: "serial" as const, label: KIND_LABELS.serial, items: serialProfiles.value.map((p) => ({ id: p.id, label: `${p.name} · ${p.path} @${p.baudRate}` })) },
]);
const activeProfileKey = computed(() => {
  const id = form.kind === "serial" ? serialSelectedId.value
    : form.kind === "udp" ? udpSelectedId.value
      : form.kind === "tcp-server" ? serverSelectedId.value : clientSelectedId.value;
  return id ? `${form.kind}:${id}` : "";
});
function selectConnection(key: string): void {
  const separator = key.indexOf(":");
  const kind = key.slice(0, separator) as TransportKind;
  const id = key.slice(separator + 1);
  const group = allProfileGroups.value.find((item) => item.kind === kind);
  if (!group?.items.some((item) => item.id === id)) return;
  configKind.value = kind;
  form.kind = kind;
  if (kind === "serial") selectSerialProfile(id);
  else selectProfile(id);
}

const connections = computed(() => [...state.connections.values()]);

function describe(): string {
  const kind = form.kind;
  switch (kind) {
    case "tcp-client":
      return `${form.host}:${form.port}`;
    case "tcp-server":
      return `监听 :${form.listenPort}`;
    case "udp":
      return `:${form.localPort}`;
    case "serial":
      return `${form.serialPath} @${form.baudRate}`;
  }
}

function buildParams(): TransportParams {
  const kind = form.kind;
  switch (kind) {
    case "tcp-client":
      return {
        host: form.host,
        port: Number(form.port),
        idleMs: form.idleMs,
      } satisfies TcpClientParams;
    case "tcp-server":
      return { port: Number(form.listenPort), idleMs: form.idleMs } satisfies TcpServerParams;
    case "udp":
      return {
        localPort: Number(form.localPort),
        remoteHost: form.remoteHost.trim() || undefined,
        remotePort: form.remotePort ? Number(form.remotePort) : undefined,
        idleMs: form.idleMs,
      } satisfies UdpParams;
    case "serial":
      return {
        path: form.serialPath,
        baudRate: Number(form.baudRate),
        dataBits: form.dataBits as 5 | 6 | 7 | 8,
        stopBits: form.stopBits as 1 | 2,
        parity: form.parity as "none" | "even" | "odd",
        flowControl: form.flowControl,
        idleMs: form.idleMs,
      } satisfies SerialParams;
  }
}

function open(): void {
  if (form.kind === "serial" && !form.serialPath) {
    state.lastError = "请先选择串口";
    return;
  }
  const id = crypto.randomUUID();
  state.connections.set(id, {
    id,
    kind: form.kind,
    label: `${KIND_LABELS[form.kind]} ${describe()}`,
    state: "connecting",
  });
  sendMsg({ t: "open", id, kind: form.kind, params: buildParams() });
}

function close(id: string): void {
  sendMsg({ t: "close", id });
  state.connections.delete(id);
}

function refreshSerialPorts(): void {
  sendMsg({ t: "serial-list" });
}

/* 切到串口类型时自动枚举一次——省掉「先点刷新才知道有没有设备」 */
watch(
  [() => form.kind, () => state.wsReady],
  ([kind, ready]) => {
    if (kind === "serial" && ready) refreshSerialPorts();
  },
  { immediate: true },
);
</script>

<template>
  <!-- 连接条：操作带的第一阶段——类型 → 参数 → 打开，从左到右就是依赖顺序 -->
  <section class="conn" aria-label="连接配置">
    <span class="section-label">连接</span>
    <ConnectionCascader :model-value="activeProfileKey" :groups="allProfileGroups" @update:model-value="selectConnection" />

    <label class="idle" title="空闲超过该时长即切帧，联调按帧看日志时用">
      <input v-model.number="form.idleMs" class="num" type="number" min="30" step="50" />
      <span class="dim">ms 切帧</span>
    </label>

    <button class="primary" :disabled="!activeProfileKey" @click="open">{{ ACTION_LABELS[form.kind] }}</button>

    <span class="spacer" />
    <span v-for="c in connections" :key="c.id" class="chip" :title="c.state">
      <span class="dot" :class="c.state" /> {{ c.label }}
      <button class="x" :aria-label="`断开 ${c.label}`" title="断开" @click="close(c.id)">✕</button>
    </span>
    <Teleport to="body">
      <dialog ref="configDialog" class="config-dialog" aria-labelledby="config-title" @close="configOpener?.focus()">
        <div class="config-heading">
          <div><h2 id="config-title">连接配置</h2><p>选择连接类型，管理常用配置。</p></div>
          <button type="button" aria-label="关闭连接配置" @click="closeConfig">✕</button>
        </div>
        <label class="config-type">连接类型
          <select v-model="configKind" @change="editCurrentKind">
            <option v-for="option in kindOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
          </select>
        </label>
        <div v-if="configKind !== 'serial'" class="config-body">
          <div class="config-list">
            <div class="list-heading"><strong>已保存</strong><button type="button" @click="editProfile()">＋ 新增</button></div>
            <p v-if="profiles.length === 0" class="empty-list">还没有配置，点击新增。</p>
            <div v-for="profile in profiles" :key="profile.id" class="profile-row" :class="{ selected: editingId === profile.id }">
              <button type="button" class="profile-item" @click="editProfile(profile)">
                <strong>{{ profile.name }}</strong><span>{{ isUdpProfile ? `本地 :${profile.port}${profile.host ? ` → ${profile.host}${profile.remotePort ? `:${profile.remotePort}` : ''}` : ''}` : isServerProfile ? `监听 :${profile.port}` : `${profile.host}:${profile.port}` }}</span>
              </button>
              <button type="button" class="delete-profile" :aria-label="`删除配置 ${profile.name}`" title="删除配置" @click="deleteProfile(profile.id)">✕</button>
            </div>
          </div>
          <form class="config-form" @submit.prevent="saveProfile">
            <h3>{{ editingId ? '编辑配置' : '新增配置' }}</h3>
            <label>配置名称<input ref="configName" v-model="configDraft.name" maxlength="80" placeholder="例如：标签打印机" /></label>
            <label v-if="!isServerProfile">{{ isUdpProfile ? '远端地址（可空）' : '地址' }}<input v-model="configDraft.host" maxlength="255" placeholder="例如：192.168.1.100" /></label>
            <label>{{ isUdpProfile ? '本地端口' : isServerProfile ? '监听端口' : '端口' }}<input v-model.number="configDraft.port" type="number" :min="isUdpProfile ? 0 : 1" max="65535" /></label>
            <label v-if="isUdpProfile">远端端口（可空）<input v-model.number="configDraft.remotePort" type="number" min="0" max="65535" placeholder="未指定" /></label>
            <p v-if="isUdpProfile" class="config-help">未同时填写远端地址和端口时，发送到最近收到数据的对端。</p>
            <p v-if="configError" class="config-error" role="alert">{{ configError }}</p>
            <div class="config-actions"><button type="button" @click="closeConfig">取消</button><button type="submit" class="primary">保存并选择</button></div>
          </form>
        </div>
        <div v-else class="config-body">
          <div class="config-list">
            <div class="list-heading"><strong>已保存</strong><button type="button" @click="editSerialProfile()">＋ 新增</button></div>
            <p v-if="serialProfiles.length === 0" class="empty-list">还没有配置，点击新增。</p>
            <div v-for="profile in serialProfiles" :key="profile.id" class="profile-row" :class="{ selected: serialEditingId === profile.id }">
              <button type="button" class="profile-item" @click="editSerialProfile(profile)"><strong>{{ profile.name }}</strong><span>{{ profile.path }} · {{ profile.baudRate }}</span></button>
              <button type="button" class="delete-profile" :aria-label="`删除配置 ${profile.name}`" title="删除配置" @click="deleteSerialProfile(profile.id)">✕</button>
            </div>
          </div>
          <form class="config-form" @submit.prevent="saveSerialProfile">
            <h3>{{ serialEditingId ? '编辑配置' : '新增配置' }}</h3>
            <label>配置名称<input ref="serialName" v-model="serialDraft.name" maxlength="80" placeholder="例如：串口设备" /></label>
            <label>串口设备
              <div class="serial-device">
                <select v-model="serialDraft.path" aria-label="串口设备">
                  <option value="" disabled>{{ state.serialPorts.length ? '选择串口…' : '未检测到串口设备' }}</option>
                  <option v-if="serialDraft.path && !state.serialPorts.some((port) => port.path === serialDraft.path)" :value="serialDraft.path">{{ serialDraft.path }}（未检测到）</option>
                  <option v-for="port in state.serialPorts" :key="port.path" :value="port.path">{{ port.path }}{{ port.manufacturer ? ` (${port.manufacturer})` : '' }}</option>
                </select>
                <button type="button" @click="refreshSerialPorts">刷新</button>
              </div>
            </label>
            <label>波特率<select v-model.number="serialDraft.baudRate"><option v-if="!BAUD_RATES.includes(serialDraft.baudRate)" :value="serialDraft.baudRate">{{ serialDraft.baudRate }}</option><option v-for="rate in BAUD_RATES" :key="rate" :value="rate">{{ rate }}</option></select></label>
            <div class="serial-params">
              <label>数据位<select v-model.number="serialDraft.dataBits"><option v-for="n in [5, 6, 7, 8]" :key="n" :value="n">{{ n }}</option></select></label>
              <label>校验<select v-model="serialDraft.parity"><option value="none">无</option><option value="even">偶</option><option value="odd">奇</option></select></label>
              <label>停止位<select v-model.number="serialDraft.stopBits"><option :value="1">1</option><option :value="2">2</option></select></label>
            </div>
            <label class="serial-flow"><input v-model="serialDraft.flowControl" type="checkbox" /> 硬件流控</label>
            <p v-if="serialError" class="config-error" role="alert">{{ serialError }}</p>
            <div class="config-actions"><button type="button" @click="closeConfig">取消</button><button type="submit" class="primary">保存并选择</button></div>
          </form>
        </div>
      </dialog>
    </Teleport>
  </section>
</template>

<style scoped>
.conn {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
  padding: 8px 10px;
  border-bottom: 1px solid var(--border);
}
.kind {
  flex-shrink: 0;
}
.host {
  width: 170px;
}
.num {
  width: 80px;
}
.num-sel {
  width: 90px;
}
.port-sel {
  max-width: 230px;
  min-width: 140px;
}
.idle {
  display: flex;
  align-items: center;
  gap: 4px;
}
.spacer {
  flex: 1;
}
.chip {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-size: 12px;
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 2px 8px;
  background: var(--panel-2);
}
.x {
  border: none;
  background: none;
  padding: 0 0 0 2px;
  color: var(--text-dim);
  font-size: 11px;
}
.x:hover {
  color: var(--error);
}
.dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--text-dim);
}
.dot.open {
  background: var(--in);
}
.dot.error {
  background: var(--error);
}
.params-pop {
  position: relative;
}
.params-btn {
  font-size: 12px;
}
/* 弹层皮肤在全局 style.css（.pop/.overlay），这里只补定位与内边距 */
.pop {
  top: calc(100% + 6px);
  left: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
  padding: 10px 12px;
  white-space: nowrap;
}
.pop label {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
}

.conn { gap: 8px; padding: 10px 14px; background: var(--panel); }
.section-label { color: var(--text); font-weight: 700; margin-right: 4px; white-space: nowrap; }
.chip { max-width: 100%; border-radius: 8px; padding: 2px 6px 2px 9px; }
.x { min-height: 24px; min-width: 24px; padding: 2px; }
.pop { min-width: 200px; padding: 14px; }

.conn { background: var(--toolbar); border-color: var(--separator); }
.section-label { font-size: 12px; font-weight: 650; }
.chip { border-radius: 6px; background: var(--panel-2); }
.x { box-shadow: none; }

.config-dialog { width: min(680px, calc(100vw - 32px)); max-height: min(600px, calc(100vh - 32px)); padding: 0; border: 1px solid var(--control-border); border-radius: 12px; color: var(--text); background: var(--panel); box-shadow: var(--shadow-pop); }
.config-dialog::backdrop { background: rgb(0 0 0 / 45%); }
.config-heading { display: flex; justify-content: space-between; gap: 20px; align-items: flex-start; padding: 20px; border-bottom: 1px solid var(--separator); }
.config-heading h2 { margin: 0; font-size: 16px; }
.config-heading p { margin: 5px 0 0; color: var(--text-dim); font-size: 12px; }
.config-type { display: flex; align-items: center; gap: 10px; padding: 12px 20px; border-bottom: 1px solid var(--separator); color: var(--text-dim); }
.config-type select { min-width: 160px; }
.config-body { display: grid; grid-template-columns: minmax(180px, 0.9fr) minmax(240px, 1.1fr); min-height: 300px; }
.config-list { padding: 16px; border-right: 1px solid var(--separator); overflow-y: auto; max-height: 420px; }
.list-heading { display: flex; align-items: center; justify-content: space-between; gap: 8px; margin-bottom: 12px; }
.list-heading strong { font-size: 12px; }
.empty-list { color: var(--text-dim); font-size: 12px; }
.profile-row { display: flex; align-items: center; border-radius: 7px; margin-bottom: 4px; }
.profile-row.selected { background: var(--panel-2); }
.profile-item { display: flex; flex-direction: column; align-items: flex-start; flex: 1; min-width: 0; gap: 2px; padding: 8px; background: transparent; border: 0; box-shadow: none; text-align: left; }
.profile-item strong, .profile-item span { max-width: 100%; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.profile-item span { font-size: 11px; color: var(--text-dim); }
.delete-profile { flex-shrink: 0; border: 0; box-shadow: none; background: transparent; color: var(--text-dim); }
.config-form { display: flex; flex-direction: column; gap: 12px; padding: 18px 20px; }
.config-form h3 { font-size: 13px; margin: 0 0 2px; }
.config-form label { display: flex; flex-direction: column; gap: 5px; font-size: 12px; }
.config-help { margin: 0; color: var(--text-dim); font-size: 12px; }
.config-error { color: var(--error); margin: 0; font-size: 12px; }
.config-actions { display: flex; justify-content: flex-end; gap: 8px; margin-top: auto; padding-top: 6px; }
@media (max-width: 560px) { .config-body { display: block; } .config-list { border-right: 0; border-bottom: 1px solid var(--separator); max-height: 150px; } }

.serial-device { display: flex; gap: 8px; }
.serial-device select { flex: 1; min-width: 0; }
.serial-params { display: grid; grid-template-columns: repeat(3, minmax(0, 1fr)); gap: 8px; }
.config-form label.serial-flow { flex-direction: row; align-items: center; }

.conn { padding: 16px; border: 1px solid var(--border); border-radius: 18px; background: var(--panel); box-shadow: var(--card-shadow); }
.section-label { font-size: 15px; }
@media (max-width: 850px) { .conn { padding: 12px; } }
</style>
