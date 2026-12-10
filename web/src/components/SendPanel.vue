<script setup lang="ts">
import { computed, nextTick, onMounted, onUnmounted, reactive, ref, watch } from "vue";
import { ElButton } from "element-plus/es/components/button/index";

import { sendMsg, state } from "../store";
import type { TextEncoding } from "../shared/protocol";
import AppSelect from "./AppSelect.vue";
import ConnectionPanel from "./ConnectionPanel.vue";
import { loadSendDraft, saveSendDraft } from "../shared/preferences";
import { analyzeHex, fixCrcTail, sanitizeHexInput, type HexAnalysis } from "../hex-status";

/* DevTools 式收起：true 时整个操作带缩成一条，点击展开 */
const props = defineProps<{ collapsed: boolean; dock: "bottom" | "left" | "right" }>();
const emit = defineEmits<{ expand: []; collapse: [] }>();
const isSideDock = computed(() => props.dock !== "bottom");
const connectionPanel = ref<InstanceType<typeof ConnectionPanel>>();
defineExpose({ showConfig: (opener?: HTMLElement) => connectionPanel.value?.showConfig(opener) });

interface SendItem {
  id: string;
  label: string;
  mode: "hex" | "text";
  content: string;
  encoding: TextEncoding;
  loopMs: number;
}

const STORAGE_KEY = "commprobe.send-items";
const MIN_LOOP_MS = 50;

function defaultItems(): SendItem[] {
  return [
    {
      id: crypto.randomUUID(),
      label: "示例：Modbus 读保持寄存器",
      mode: "hex",
      content: "01 03 00 00 00 02 C4 0B",
      encoding: "utf-8",
      loopMs: 0,
    },
  ];
}

function loadItems(): SendItem[] {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (!raw) return defaultItems();
    const parsed = JSON.parse(raw) as SendItem[];
    if (!Array.isArray(parsed)) return defaultItems();
    return parsed;
  } catch {
    return defaultItems();
  }
}

/** 快捷发送条：最高频路径——选目标、敲内容、回车即发 */
const draft = loadSendDraft();
const quickTarget = ref("");
const quickMode = ref<"hex" | "text">(draft.mode);
const quickEncoding = ref<TextEncoding>(draft.encoding);
const quickContent = ref(draft.content);
const quickLabel = ref("");
const quickLoopMs = ref(draft.loopMs);
const quickLooping = ref(false);
const favoritesOpen = ref(false);
const favoritesButton = ref<HTMLButtonElement>();
const favoritesCloseButton = ref<HTMLButtonElement>();
const quickEditor = ref<HTMLTextAreaElement>();
const editorWidth = ref(0);
const editorScrollTop = ref(0);
const editorLines = computed(() => quickContent.value.split("\n"));
let editorObserver: ResizeObserver | undefined;

function syncEditorGutter(): void {
  if (!quickEditor.value) return;
  editorWidth.value = quickEditor.value.clientWidth;
  editorScrollTop.value = quickEditor.value.scrollTop;
}

onMounted(() => {
  syncEditorGutter();
  if (quickEditor.value && typeof ResizeObserver !== "undefined") {
    editorObserver = new ResizeObserver(syncEditorGutter);
    editorObserver.observe(quickEditor.value);
  }
});
watch(quickContent, () => { void nextTick(syncEditorGutter); });

function trapFavoritesFocus(event: KeyboardEvent): void {
  if (!isSideDock.value || !favoritesOpen.value || event.key !== "Tab") return;
  const dialog = event.currentTarget as HTMLElement;
  const focusable = [...dialog.querySelectorAll<HTMLElement>(
    'button:not(:disabled), input:not(:disabled), textarea:not(:disabled), [tabindex]:not([tabindex="-1"])',
  )].filter((element) => element.getClientRects().length > 0);
  if (!focusable.length) return;
  const first = focusable[0];
  const last = focusable[focusable.length - 1];
  if (event.shiftKey && document.activeElement === first) {
    event.preventDefault();
    last?.focus();
  } else if (!event.shiftKey && document.activeElement === last) {
    event.preventDefault();
    first?.focus();
  }
}

function openFavorites(): void {
  favoritesOpen.value = true;
  void nextTick(() => favoritesCloseButton.value?.focus());
}

function closeFavorites(): void {
  favoritesOpen.value = false;
  void nextTick(() => favoritesButton.value?.focus());
}

watch(() => props.dock, () => { favoritesOpen.value = false; });

/* ---- HEX 实时反馈：输入即解析，错误在发送前就看见 ---- */

/** 字节芯片最多展示的个数，超出的折叠成计数——长帧不刷屏 */
const CHIP_LIMIT = 32;

const quickAnalysis = computed<HexAnalysis | null>(() =>
  quickMode.value === "hex" ? analyzeHex(quickContent.value) : null,
);

function fixQuickCrc(): void {
  quickContent.value = fixCrcTail(quickContent.value);
}

/** HEX 框敲入即清洗：非法字符当场剔除，不留到发送时才发现 */
function onQuickInput(e: Event): void {
  if (quickMode.value !== "hex") return;
  const cleaned = sanitizeHexInput((e.target as HTMLInputElement).value);
  if (cleaned !== quickContent.value) quickContent.value = cleaned;
}

function onItemInput(item: SendItem, e: Event): void {
  if (item.mode !== "hex") return;
  const cleaned = sanitizeHexInput((e.target as HTMLInputElement).value);
  if (cleaned !== item.content) item.content = cleaned;
}

/** Enter 发送 / Shift+Enter 换行；输入法组字中的 Enter 只上屏不发送 */
function onQuickEnter(e: KeyboardEvent): void {
  if (e.isComposing) return;
  if (!e.shiftKey) {
    e.preventDefault();
    quickSend();
  }
}

interface ItemStatus {
  text: string;
  kind: "error" | "ok" | "warn";
  fixable: boolean;
}

function itemStatus(item: SendItem): ItemStatus | null {
  if (item.mode !== "hex") return null;
  const a = analyzeHex(item.content);
  if (!a) return null;
  if (a.danglingNibble) return { text: "缺半字节", kind: "error", fixable: false };
  if (a.crcTail) {
    return a.crcTail.match
      ? { text: `${a.bytes.length}B CRC✓`, kind: "ok", fixable: false }
      : { text: `${a.bytes.length}B CRC≠`, kind: "warn", fixable: true };
  }
  return { text: `${a.bytes.length}B`, kind: "ok", fixable: false };
}

function fixItemCrc(item: SendItem): void {
  item.content = fixCrcTail(item.content);
}

/** 服务端目标显示客户端数（发送是广播语义，让用户知道会发给几个对端） */
function clientSuffix(id: string): string {
  const c = state.connections.get(id);
  const m = /客户端 (\d+) 个/.exec(c?.detail ?? "");
  return m ? `（客户端 ${m[1]}，广播）` : "";
}

/** 常用条目（持久化） */
const items = ref<SendItem[]>(loadItems());
watch(items, (v) => localStorage.setItem(STORAGE_KEY, JSON.stringify(v)), { deep: true });

/** 序列发送帧间隔；默认 200ms——下位机按空闲切帧时的常见硬约束 */
const gapMs = ref(draft.gapMs);
watch(
  [quickMode, quickEncoding, quickContent, quickLoopMs, gapMs],
  () => saveSendDraft({ mode: quickMode.value, encoding: quickEncoding.value, content: quickContent.value, loopMs: quickLoopMs.value, gapMs: gapMs.value }),
  { flush: "sync" },
);

const openConnections = computed(() =>
  [...state.connections.values()].filter((c) => c.state === "open"),
);

/* 目标联动：左侧一打开连接就自动选中——用户不必跨半个屏幕去下拉里找一遍 */
watch(openConnections, (list) => {
  if (list.length === 0) {
    quickTarget.value = "";
    return;
  }
  if (!list.some((c) => c.id === quickTarget.value)) quickTarget.value = list[0].id;
});

/**
 * 目标对发送是否真正可用：TCP 服务端是广播语义，必须已有客户端连入
 * （状态详情形如 ":9000 客户端 2 个"）；刚监听还没人连时不给点，点了必报错。
 */
const targetReady = computed(() => {
  if (!quickTarget.value) return false;
  const c = state.connections.get(quickTarget.value);
  if (!c || c.state !== "open") return false;
  if (c.kind === "tcp-server") {
    const m = /客户端 (\d+) 个/.exec(c.detail ?? "");
    return !!m && Number(m[1]) > 0;
  }
  return true;
});

const loops = reactive(new Map<string, ReturnType<typeof setInterval>>());
const activeFavoritesLoops = computed(() => items.value.filter((item) => loops.has(item.id)).length);

interface Payload {
  mode: "hex" | "text";
  content: string;
  encoding: TextEncoding;
}

function doSend(target: string, p: Payload): void {
  if (!target) {
    state.lastError = "请先选择目标连接";
    return;
  }
  if (p.mode === "hex") {
    const a = analyzeHex(p.content);
    if (a?.danglingNibble) {
      state.lastError = "帧不完整：多出半个字节，补一位或删一位";
      return;
    }
  }
  sendMsg({
    t: "send",
    id: target,
    hex: p.mode === "hex" ? p.content : undefined,
    text: p.mode === "text" ? p.content : undefined,
    encoding: p.mode === "text" ? p.encoding : undefined,
  });
}

function stopLoop(key: string): void {
  const timer = loops.get(key);
  if (timer) {
    clearInterval(timer);
    loops.delete(key);
  }
}

function startLoop(key: string, target: string, p: Payload, intervalMs: number): void {
  if (intervalMs < MIN_LOOP_MS) {
    state.lastError = `循环间隔需 ≥${MIN_LOOP_MS}ms`;
    return;
  }
  doSend(target, p);
  loops.set(
    key,
    setInterval(() => doSend(target, p), intervalMs),
  );
}

/** 快捷条：发送（首次点击发送；若在循环中先停） */
function quickSend(): void {
  if (!targetReady.value) return;
  if (quickContent.value.trim() === "") {
    state.lastError = "发送内容为空";
    return;
  }
  if (quickLooping.value) {
    quickLooping.value = false;
    stopLoop("quick");
    return;
  }
  doSend(quickTarget.value, {
    mode: quickMode.value,
    content: quickContent.value,
    encoding: quickEncoding.value,
  });
}

function toggleQuickLoop(): void {
  if (quickLooping.value) {
    quickLooping.value = false;
    stopLoop("quick");
    return;
  }
  if (quickContent.value.trim() === "") {
    state.lastError = "发送内容为空";
    return;
  }
  quickLooping.value = true;
  startLoop(
    "quick",
    quickTarget.value,
    { mode: quickMode.value, content: quickContent.value, encoding: quickEncoding.value },
    quickLoopMs.value,
  );
}

/** 快捷条内容存为常用条目 */
function saveQuickAsItem(): void {
  if (quickContent.value.trim() === "") {
    state.lastError = "内容为空，无法保存";
    return;
  }
  items.value.push({
    id: crypto.randomUUID(),
    label: quickLabel.value.trim(),
    mode: quickMode.value,
    content: quickContent.value,
    encoding: quickEncoding.value,
    loopMs: 0,
  });
  quickLabel.value = "";
}

/** 点击常用报文后恢复内容、格式和编码，供用户继续编辑。 */
function loadItem(item: SendItem): void {
  quickLabel.value = item.label;
  quickMode.value = item.mode;
  quickEncoding.value = item.encoding;
  quickContent.value = item.content;
  favoritesOpen.value = false;
  void nextTick(() => quickEditor.value?.focus());
}

function sendItem(item: SendItem): void {
  doSend(quickTarget.value, {
    mode: item.mode,
    content: item.content,
    encoding: item.encoding,
  });
}

function toggleItemLoop(item: SendItem): void {
  if (loops.has(item.id)) {
    stopLoop(item.id);
    return;
  }
  startLoop(
    item.id,
    quickTarget.value,
    { mode: item.mode, content: item.content, encoding: item.encoding },
    item.loopMs,
  );
}

function isLooping(id: string): boolean {
  return loops.has(id);
}

async function sendSequence(): Promise<void> {
  for (const item of items.value) {
    doSend(quickTarget.value, {
      mode: item.mode,
      content: item.content,
      encoding: item.encoding,
    });
    await new Promise((r) => setTimeout(r, Math.max(gapMs.value, 0)));
  }
}

function addItem(): void {
  items.value.push({
    id: crypto.randomUUID(),
    label: "",
    mode: "hex",
    content: "",
    encoding: "utf-8",
    loopMs: 0,
  });
}

function removeItem(index: number): void {
  const [removed] = items.value.splice(index, 1);
  if (removed) stopLoop(removed.id);
}

onUnmounted(() => {
  editorObserver?.disconnect();
  for (const key of [...loops.keys()]) stopLoop(key);
});
</script>

<template>
  <section class="send" :class="{ 'send-side': isSideDock }">
    <!-- 收起态：一条可点击的横条（DevTools 控制台收起式） -->
    <button v-show="collapsed" type="button" class="collapsed-bar" title="展开操作台" @click="emit('expand')">
      ⌃ 操作台（点击展开）
    </button>
    <div v-show="!collapsed" class="send-content">
    <!-- 操作带：①连接（正上方）→ ②组帧发送 → ③常用，从左到右=依赖顺序 -->
    <ConnectionPanel ref="connectionPanel" />
    <!-- 快捷发送区：控件一行 + 内容一框，敲完即发 -->
    <div class="quick">
      <div class="quick-heading"><strong>发送报文</strong><span>Enter 发送 · Shift + Enter 换行</span></div>
      <div class="quick-controls">
        <AppSelect
          v-if="openConnections.length !== 1"
          v-model="quickTarget"
          class="target"
          :options="openConnections.map((c) => ({ value: c.id, label: c.label }))"
          :placeholder="openConnections.length ? '目标连接…' : '无连接'"
          :disabled="!openConnections.length"
          :title="openConnections.length ? '发送目标' : '上方开启一条连接后自动选中'"
        />
        <span
          v-else
          class="target-chip"
          :title="`发送目标（唯一连接，已自动选中）：${openConnections[0].label}`"
        >
          → {{ openConnections[0].label }}{{ clientSuffix(openConnections[0].id) }}
        </span>
        <AppSelect
          v-model="quickMode"
          title="发送格式"
          class="mode"
          :options="[
            { value: 'hex', label: 'HEX' },
            { value: 'text', label: '文本' },
          ]"
        />
        <AppSelect
          v-if="quickMode === 'text'"
          v-model="quickEncoding"
          title="发送文本编码"
          class="mode"
          :options="[
            { value: 'utf-8', label: 'UTF-8' },
            { value: 'gbk', label: 'GBK' },
            { value: 'gb18030', label: 'GB18030' },
          ]"
        />
        <span class="spacer" />
        <label class="loop-label" title="循环间隔（毫秒）">
          <input v-model.number="quickLoopMs" class="loop-ms" type="number" min="50" step="50" aria-label="循环间隔（毫秒）" />
          <span>ms</span>
        </label>
        <button :class="{ looping: quickLooping }" :disabled="!targetReady && !quickLooping" @click="toggleQuickLoop">
          {{ quickLooping ? "停循环" : "循环" }}
        </button>
      </div>
      <!-- 输入内容可提前编辑；连接就绪后才能发送。 -->
      <div class="quick-row">
        <div class="editor-frame">
          <div class="line-gutter" aria-hidden="true">
            <div class="line-mirror" :style="{ width: editorWidth + 'px', transform: `translateY(-${editorScrollTop}px)` }">
              <div v-for="(line, index) in editorLines" :key="index" class="mirror-line" :data-number="index + 1">{{ line || '\u200b' }}</div>
            </div>
          </div>
        <textarea
          ref="quickEditor"
          v-model="quickContent"
          class="quick-editor"
          aria-label="发送内容"
          :placeholder="quickMode === 'hex' ? '01 03 00 00 00 02 C4 0B' : '要发送的文本'"
          title="Enter 发送 · Shift+Enter 换行"
          @input="onQuickInput"
          @keydown.enter="onQuickEnter"
          @scroll.passive="syncEditorGutter"
        />
        </div>
        <div class="quick-actions">
          <label class="save-label">备注 <input v-model="quickLabel" type="text" placeholder="可选" /></label>
          <button class="save-btn" title="把当前内容存为常用条目" @click="saveQuickAsItem">保存报文</button>
          <button
            v-if="isSideDock"
            ref="favoritesButton"
            class="favorites-btn"
            :class="{ looping: activeFavoritesLoops > 0 }"
            :title="activeFavoritesLoops ? `有 ${activeFavoritesLoops} 条常用报文正在循环发送` : '管理常用报文'"
            type="button"
            aria-haspopup="dialog"
            :aria-expanded="favoritesOpen"
            @click="openFavorites"
          >常用（{{ items.length }}）<span v-if="activeFavoritesLoops"> · 循环中 {{ activeFavoritesLoops }}</span></button>
          <ElButton
            type="primary"
            class="send-btn"
            :disabled="!targetReady"
            title="Enter 也可以发送"
            @click="quickSend"
          >
            发送
          </ElButton>
        </div>
      </div>
      <div v-if="!targetReady" class="feedback enable-hint">
        <span class="dim">{{
          quickTarget
            ? "正在监听，客户端连入后即可广播发送。"
            : "选择连接配置并建立连接后即可发送。"
        }}</span>
      </div>
      <div v-if="quickAnalysis" class="feedback">
        <span
          v-for="(b, i) in quickAnalysis.bytes.slice(0, CHIP_LIMIT)"
          :key="i"
          class="chip"
        >{{ b }}</span>
        <span v-if="quickAnalysis.bytes.length > CHIP_LIMIT" class="dim">
          +{{ quickAnalysis.bytes.length - CHIP_LIMIT }} 字节
        </span>
        <span v-if="quickAnalysis.danglingNibble" class="chip bad">
          {{ quickAnalysis.danglingNibble }}_
        </span>
        <span class="spacer" />
        <span v-if="quickAnalysis.danglingNibble" class="err">缺半个字节</span>
        <template v-else-if="quickAnalysis.crcTail">
          <span v-if="quickAnalysis.crcTail.match" class="ok">CRC ✓</span>
          <button v-else class="link" title="用正确的 CRC 尾缀替换末 2 字节" @click="fixQuickCrc">
            CRC 应为 {{ quickAnalysis.crcTail.expected }}，点此修正
          </button>
        </template>
        <span class="dim">{{ quickAnalysis.bytes.length }} 字节</span>
      </div>
    </div>

    <!-- 左右侧布局使用弹窗，底部布局保留原有列表 -->
    <Teleport to="body" :disabled="!isSideDock">
      <div
        v-show="!isSideDock || favoritesOpen"
        class="favorites-shell"
        :class="{ 'favorites-modal': isSideDock }"
        @click.self="closeFavorites"
        @keydown.esc.stop="closeFavorites"
      >
        <div
          class="favorites-dialog"
          :role="isSideDock ? 'dialog' : undefined"
          :aria-modal="isSideDock ? 'true' : undefined"
          :aria-labelledby="isSideDock ? 'favorites-title' : undefined"
          @keydown="trapFavoritesFocus"
        >
          <div v-if="isSideDock" class="favorites-titlebar">
            <h2 id="favorites-title">常用报文</h2>
            <button ref="favoritesCloseButton" type="button" aria-label="关闭常用报文" @click="closeFavorites">✕</button>
          </div>
    <div class="items-head">
      <span class="dim">常用（{{ items.length }}）</span>
      <label for="sequence-gap">序列间隔</label>
      <input id="sequence-gap" v-model.number="gapMs" class="gap" type="number" min="0" step="50" />
      <span class="dim">ms</span>
      <button class="primary" :disabled="!targetReady || !items.length" @click="sendSequence">按顺序全部发送</button>
      <button @click="addItem">+ 新增</button>
    </div>
    <div class="items">
      <p v-if="!items.length" class="empty-items">暂无保存的报文，在输入框中填写内容后点击“保存报文”。</p>
      <div v-for="(item, i) in items" :key="item.id" class="item">
        <button
          type="button"
          class="item-preview"
          :title="item.content || '空报文'"
          :aria-label="`加载报文 ${item.label || i + 1}`"
          @click="loadItem(item)"
        >{{ item.content || '空报文' }}</button>
        <span class="badge" :class="item.mode">{{ item.mode === "hex" ? "HEX" : "文" }}</span>
        <input v-model="item.label" class="label" placeholder="备注" aria-label="报文备注" />
        <input
          v-model="item.content"
          class="content"
          aria-label="常用报文内容"
          :placeholder="item.mode === 'hex' ? '01 03 …' : '文本内容'"
          @input="onItemInput(item, $event)"
        />
        <button
          v-if="itemStatus(item)?.fixable"
          type="button"
          class="hex-status fix-status"
          title="用正确的 CRC 尾缀替换末 2 字节"
          @click="fixItemCrc(item)"
        >{{ itemStatus(item)?.text }}</button>
        <span v-else-if="itemStatus(item)" class="hex-status" :class="itemStatus(item)?.kind">{{ itemStatus(item)?.text }}</span>
        <input
          v-model.number="item.loopMs"
          class="loop-ms"
          type="number"
          min="0"
          placeholder="循环ms"
          title="循环间隔（毫秒），0 表示不用循环"
        />
        <button class="primary" :disabled="!targetReady" @click="sendItem(item)">发送</button>
        <button
          :class="{ looping: isLooping(item.id) }"
          :disabled="!targetReady && !isLooping(item.id)"
          @click="toggleItemLoop(item)"
        >
          {{ isLooping(item.id) ? "停" : "循环" }}
        </button>
        <button :aria-label="`删除报文 ${item.label || i + 1}`" title="删除报文" @click="removeItem(i)">✕</button>
      </div>
    </div>
        </div>
      </div>
    </Teleport>
    </div>
    <!-- 展开态尾部：收起入口（DevTools 控制台式） -->
    <button
      v-if="!collapsed && dock === 'bottom'"
      class="collapse-btn"
      title="收起操作台"
      aria-label="收起操作台"
      @click="emit('collapse')"
    >⌄</button>
  </section>
</template>

<style scoped>
.send {
  background: var(--panel);
  height: 100%;
  display: flex;
  flex-direction: column;
  position: relative;
}
.send-content {
  display: flex;
  flex: 1;
  flex-direction: column;
  min-height: 0;
}
.collapsed-bar {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  color: var(--text-dim);
  cursor: pointer;
  font-size: 12px;
}
.collapsed-bar:hover {
  color: var(--accent);
  background: var(--panel-2);
}
.collapse-btn {
  position: absolute;
  top: 5px;
  right: 10px;
  z-index: 5;
  padding: 1px 8px;
  font-size: 12px;
  color: var(--text-dim);
  background: transparent;
  border: none;
}
.collapse-btn:hover {
  color: var(--accent);
}
.quick {
  display: flex;
  flex-direction: column;
  gap: 6px;
  padding: 8px 10px;
  border-bottom: 1px solid var(--border);
}
.quick-controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
}
.quick .target {
  max-width: 200px;
  flex-shrink: 0;
}
.quick .mode {
  flex-shrink: 0;
}
/* 左右侧停靠时让输入区填满操作台可用高度。 */
.send-side .quick {
  flex: 1;
  min-height: 0;
  border-bottom: none;
}
.send-side .quick-controls { order: 0; }
.send-side .feedback { order: 1; }
.send-side .quick-row {
  order: 2;
  flex: 1;
  min-height: 0;
  flex-direction: column;
}
.send-side .quick-editor {
  flex: 1;
  width: 100%;
  min-height: 0;
  height: auto;
}
.send-side .quick-actions {
  width: 100%;
  justify-content: flex-end;
}
.send-side .send-btn {
  width: 110px;
  height: 38px;
}
.quick-actions {
  display: flex;
  flex-shrink: 0;
  gap: 8px;
}
.favorites-btn {
  min-width: 100px;
  height: 38px;
}
/* 搜索引擎式输入排：输入框占满剩余宽，发送按钮正方形贴右 */
.quick-row {
  display: flex;
  gap: 6px;
}
.target-chip {
  color: var(--in);
  font-size: 12px;
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 2px 8px;
  max-width: 260px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
.quick-editor {
  flex: 1;
  height: 88px;
  resize: none;
  font-size: 15px;
  line-height: 1.6;
  padding: 6px 8px;
}
.quick-editor:focus {
  box-shadow: 0 0 0 2px var(--accent-soft);
}
/* 搜索引擎式发送按钮：宽矩形（用户拍板 140×88），比正方形更像「搜索」按钮 */
.send-btn {
  width: 140px;
  height: 88px;
  flex-shrink: 0;
  font-size: 16px;
  border-radius: var(--radius-m);
}
.feedback {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 4px;
}
.enable-hint {
  border: 1px dashed var(--border);
  border-radius: var(--radius-s);
  padding: 3px 8px;
  font-size: 12px;
}
.chip {
  font-size: 12px;
  padding: 1px 6px;
  border: 1px solid var(--border);
  border-radius: 3px;
  background: var(--panel-2);
}
.chip.bad {
  color: var(--error);
  border-color: var(--error);
}
.spacer {
  flex: 1;
}
.ok {
  color: var(--in);
}
.err {
  color: var(--error);
}
.link {
  color: var(--accent);
  background: none;
  border: none;
  padding: 0;
  font-size: 12px;
}
.favorites-shell,
.favorites-dialog {
  display: contents;
}
.favorites-shell.favorites-modal {
  position: fixed;
  inset: 0;
  z-index: 100;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgb(0 0 0 / 50%);
}
.favorites-modal .favorites-dialog {
  display: flex;
  flex-direction: column;
  width: min(900px, 100%);
  max-height: min(720px, 85vh);
  overflow: hidden;
  border: 1px solid var(--border);
  border-radius: var(--radius-m);
  background: var(--panel);
  box-shadow: var(--shadow-pop);
}
.favorites-titlebar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 16px;
  border-bottom: 1px solid var(--border);
}
.favorites-titlebar h2 {
  margin: 0;
  color: var(--text);
  font-size: 16px;
}
.favorites-modal .items-head {
  flex-wrap: wrap;
  padding: 10px 16px;
}
.favorites-modal .items {
  min-height: 0;
  overflow-y: auto;
  padding: 0 16px 16px;
}
.favorites-modal .item .content {
  min-width: 160px;
}
.items-head {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 5px 10px;
}
.items-head .dim:first-child {
  flex: 1;
}
.items-head .gap {
  width: 60px;
}
.items {
  overflow-y: auto;
  padding: 0 10px 8px;
}
.item {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 6px;
  margin-bottom: 6px;
}
.badge {
  flex-shrink: 0;
  width: 30px;
  text-align: center;
  font-size: 11px;
  border-radius: 3px;
  padding: 1px 0;
}
.badge.hex {
  color: var(--in);
  border: 1px solid var(--in);
}
.badge.text {
  color: var(--out);
  border: 1px solid var(--out);
}
.item .label {
  width: 110px;
  flex-shrink: 0;
}
.item .content {
  flex: 1;
  min-width: 0;
}
.hex-status {
  flex-shrink: 0;
  font-size: 11px;
}
.hex-status.ok {
  color: var(--in);
}
.hex-status.warn {
  color: var(--out);
  cursor: pointer;
}
.hex-status.error {
  color: var(--error);
}
.loop-ms {
  width: 64px;
}
.loop-label {
  display: flex;
}
.dim {
  color: var(--text-dim);
}

.collapsed-bar { border: 0; border-radius: 0; background: var(--panel); }
.quick { padding: 12px 14px; gap: 9px; background: var(--panel); }
.quick-controls { gap: 8px; }
.quick-editor { background: var(--bg); border-radius: var(--radius-m); font-family: "SF Mono", Menlo, Consolas, monospace; }
.send-btn { width: 112px; }
.enable-hint { padding: 6px 9px; background: var(--panel-2); border-style: solid; }
.items-head { padding: 10px 14px 8px; flex-wrap: wrap; }
.items-head .dim:first-child { color: var(--text); font-weight: 700; }
.items { padding: 0 14px 12px; }
.item { padding: 7px; border: 1px solid var(--border); border-radius: var(--radius-m); background: var(--bg); }
.badge { width: 38px; padding: 3px 2px; }
.favorites-modal .items { padding: 0 16px 16px; }
.collapse-btn { min-height: 28px; }

.send-content { overflow-y: auto; }
.send-content > .conn, .send-content > .quick { flex-shrink: 0; }
.send-side .send-content { overflow-y: auto; }
.send-side .quick { min-height: 200px; }
.fix-status { border: 0; background: transparent; color: var(--out); padding: 2px 4px; }

.quick { border-color: var(--separator); }
.quick-row { align-items: stretch; }
.quick-editor { background: var(--control); font-size: 13px; padding: 9px 10px; }
.quick-actions { align-items: flex-end; }
.send-btn { width: 88px; height: 32px; font-size: 13px; border-radius: 7px; }
.send-side .send-btn { width: 96px; height: 32px; }
.favorites-btn { height: 32px; }
.save-btn { height: 32px; }
.quick-actions { flex-wrap: wrap; }
.save-label { display: flex; align-items: center; gap: 5px; color: var(--text-dim); white-space: nowrap; }
.save-label input { width: 100px; min-width: 0; height: 32px; }
.loop-label { align-items: center; gap: 5px; color: var(--text-dim); font-size: 12px; }
.enable-hint { border: 0; background: transparent; padding: 0; }
.items-head { border-color: var(--separator); }
.item { border: 0; border-top: 1px solid var(--separator); border-radius: 0; background: transparent; margin: 0; padding: 7px 0; }
.badge { border-radius: 5px; }
.collapse-btn, .link { box-shadow: none; }

.quick-heading { display: flex; align-items: baseline; justify-content: space-between; gap: 8px; }
.quick-heading strong { color: var(--text); font-size: 13px; font-weight: 650; }
.quick-heading span { color: var(--text-dim); font-size: 11px; }
.quick .mode { width: 84px; }
.quick .target { width: 112px; }
.send-side .quick-heading { order: 0; }
.send-side .quick-controls { order: 1; }
.send-side .feedback { order: 2; }
.send-side .quick-row { order: 3; }
.quick-editor { border-radius: 8px; line-height: 1.6; }
.quick-actions { padding-top: 2px; }
.favorites-titlebar { background: var(--toolbar); }
.items-head { background: var(--panel); }
.item { gap: 8px; }
.item-preview {
  flex: 1 0 100%;
  overflow: hidden;
  text-align: left;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-family: "SF Mono", Menlo, Consolas, monospace;
}
.empty-items { margin: 12px 0; color: var(--text-dim); }

.send { background: transparent; }
.send-content { gap: 12px; }
.quick { padding: 18px; gap: 12px; border: 1px solid var(--border); border-radius: 18px; background: var(--panel); box-shadow: var(--card-shadow); }
.send-side .quick { border: 1px solid var(--border); min-height: 250px; }
.quick-heading strong { font-size: 17px; font-weight: 700; }
.quick-editor { background: var(--control); border-color: var(--control-border); padding: 12px; }
.quick-actions { align-items: center; }
.favorites-modal .favorites-dialog { box-shadow: var(--shadow-pop); }
@media (max-width: 850px) { .quick { padding: 12px; } }
.editor-frame {
  display: flex;
  flex: 1;
  min-width: 0;
  height: 88px;
  overflow: hidden;
  border: 1px solid var(--control-border);
  border-radius: 8px;
  background: var(--control);
}
.editor-frame:focus-within { border-color: var(--accent); box-shadow: 0 0 0 2px var(--accent-soft); }
.send-side .editor-frame { width: 100%; min-height: 0; height: auto; }
.line-gutter { position: relative; flex: 0 0 42px; overflow: hidden; border-right: 1px solid var(--separator); background: var(--panel-2); }
.line-mirror, .quick-editor { font-family: "SF Mono", Menlo, Consolas, monospace; font-size: 13px; line-height: 1.6; letter-spacing: normal; }
.line-mirror { position: absolute; top: 0; left: 100%; padding: 12px; color: transparent; pointer-events: none; }
.mirror-line { position: relative; min-height: 1.6em; white-space: pre-wrap; overflow-wrap: break-word; }
.mirror-line::before { content: attr(data-number); position: absolute; right: calc(100% + 12px); width: 42px; padding-right: 9px; text-align: right; color: var(--text-dim); }
.editor-frame .quick-editor { display: block; flex: 1; width: 0; min-width: 0; height: 100%; padding: 12px; border: 0; border-radius: 0; outline: 0; box-shadow: none; }
.editor-frame .quick-editor:focus { box-shadow: none; outline: none; }
</style>
