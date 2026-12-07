<script setup lang="ts">
import { computed, ref } from "vue";
import { ElButton } from "element-plus/es/components/button/index";

import {
  CHECKSUM_ALGORITHMS,
  checksumHex,
  type ChecksumAlgorithm,
} from "../shared/checksum";
import AppSelect from "./AppSelect.vue";

const algoOptions = Object.entries(CHECKSUM_ALGORITHMS).map(([value, spec]) => ({
  value: value as ChecksumAlgorithm,
  label: spec.label,
}));
import { encodeUtf8, parseHex } from "../shared/hex";

const algo = ref<ChecksumAlgorithm>("crc16-modbus");
const inputMode = ref<"hex" | "text">("hex");
const input = ref("");

const result = computed(() => {
  if (input.value.trim() === "") return "";
  try {
    const bytes = inputMode.value === "hex" ? parseHex(input.value) : encodeUtf8(input.value);
    return checksumHex(algo.value, bytes);
  } catch (err) {
    return `⚠ ${(err as Error).message}`;
  }
});

/** Modbus 线上序：CRC 低字节在前。数值序 0BC4 对应线上 C4 0B */
const wireOrder = computed(() => {
  if (algo.value !== "crc16-modbus") return "";
  const v = result.value;
  if (v.length !== 4) return "";
  return `${v.slice(2)} ${v.slice(0, 2)}`;
});

async function copy(): Promise<void> {
  if (result.value && !result.value.startsWith("⚠")) {
    await navigator.clipboard.writeText(result.value);
  }
}
</script>

<template>
  <section>
    <h2>校验计算器</h2>
    <div class="row">
      <label class="field-label">校验算法</label>
      <AppSelect v-model="algo" :options="algoOptions" title="校验算法" />
    </div>
    <div class="row">
      <label class="field-label">输入格式</label>
      <AppSelect
        v-model="inputMode"
        title="输入格式"
        :options="[
          { value: 'hex', label: 'HEX' },
          { value: 'text', label: '文本(UTF-8)' },
        ]"
      />
    </div>
    <div class="row">
      <label class="field-label" for="checksum-input">待校验内容</label>
      <textarea id="checksum-input"
        v-model="input"
        aria-label="待校验内容"
        rows="3"
        :placeholder="inputMode === 'hex' ? '01 03 00 00 …' : '待校验文本'"
      ></textarea>
    </div>
    <div class="result-row">
      <div class="result-content"><span class="result-label">计算结果</span><code class="result">{{ result || "—" }}</code></div>
      <ElButton :disabled="!result || result.startsWith('⚠')" @click="copy">复制</ElButton>
    </div>
    <p v-if="wireOrder" class="dim">Modbus 线上序（低字节在前）：{{ wireOrder }}</p>
    <p class="dim">{{ CHECKSUM_ALGORITHMS[algo].detail }}</p>
  </section>
</template>

<style scoped>
h2 {
  margin: 0 0 8px;
  font-size: 13px;
  color: var(--accent);
}
.row {
  margin-bottom: 6px;
}
.row .app-select {
  width: 100%;
}
textarea {
  width: 100%;
  resize: vertical;
}
.result-row {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 6px 0;
}
.result {
  flex: 1;
  font-size: 16px;
  font-weight: 700;
  color: var(--in);
  word-break: break-all;
}
.dim {
  color: var(--text-dim);
  font-size: 12px;
  margin: 4px 0 0;
}

h2 { color: var(--text); font-size: 15px; margin-bottom: 14px; }
.row { margin-bottom: 10px; }
.field-label { display: block; font-size: 12px; margin-bottom: 5px; }
textarea { background: var(--bg); padding: 8px; font-family: "SF Mono", Menlo, Consolas, monospace; }
.result-row { padding: 10px; background: var(--panel-2); border: 1px solid var(--border); border-radius: var(--radius-m); }

h2 { font-size: 14px; font-weight: 650; }
.result-row { border: 0; }

.result-content { flex: 1; min-width: 0; display: flex; flex-direction: column; gap: 3px; }
.result-label { color: var(--text-dim); font-size: 11px; }
.result { font-variant-numeric: tabular-nums; }
</style>
