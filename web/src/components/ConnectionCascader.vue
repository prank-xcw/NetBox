<script setup lang="ts">
import { computed } from "vue";
import { ElCascader } from "element-plus/es/components/cascader/index";
import type { TransportKind } from "../shared/protocol";

interface ProfileGroup {
  kind: TransportKind;
  label: string;
  items: { id: string; label: string }[];
}
const props = defineProps<{ groups: ProfileGroup[]; modelValue: string }>();
const emit = defineEmits<{ "update:modelValue": [value: string] }>();

const options = computed(() => props.groups.map((group) => ({
  value: group.kind,
  label: group.label,
  disabled: group.items.length === 0,
  children: group.items.map((item) => ({ value: `${group.kind}:${item.id}`, label: item.label })),
})));
const cascaderProps = { emitPath: false, expandTrigger: "click" as const };

function onChange(value: unknown): void {
  if (typeof value === "string") emit("update:modelValue", value);
}
</script>

<template>
  <ElCascader
    class="connection-cascader"
    :model-value="modelValue || undefined"
    :options="options"
    :props="cascaderProps"
    placeholder="选择连接配置"
    aria-label="选择连接配置"
    popper-class="connection-cascader-popper"
    :teleported="true"
    @change="onChange"
  >
    <template #footer><span class="cascader-hint">在顶部“配置”中管理连接</span></template>
  </ElCascader>
</template>

<style scoped>
.connection-cascader { flex: 1; min-width: 150px; max-width: 280px; }
.connection-cascader :deep(.el-input__wrapper) { min-height: 30px; border-radius: var(--radius-s); background: var(--control); box-shadow: 0 0 0 1px var(--control-border) inset, var(--control-shadow); }
.connection-cascader :deep(.el-input__inner) { min-height: 0; padding: 0; border: 0; outline: 0; background: transparent; color: var(--text); box-shadow: none; }
.connection-cascader :deep(.el-input.is-focus .el-input__wrapper) { box-shadow: 0 0 0 2px var(--accent) inset; }
.cascader-hint { color: var(--text-dim); font-size: 12px; }
</style>
