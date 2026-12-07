<script setup lang="ts" generic="T extends string | number">
import { ElOption, ElSelect } from "element-plus/es/components/select/index";

const props = defineProps<{
  modelValue: T | "";
  options: { value: T; label: string }[];
  placeholder?: string;
  title?: string;
  disabled?: boolean;
}>();
const emit = defineEmits<{ "update:modelValue": [T] }>();

function select(value: unknown): void {
  if (typeof value === "string" || typeof value === "number") emit("update:modelValue", value as T);
}
</script>

<template>
  <ElSelect
    class="app-select"
    :model-value="props.modelValue"
    :placeholder="placeholder ?? '请选择'"
    :aria-label="title ?? placeholder ?? '选择选项'"
    :title="title"
    :disabled="disabled"
    :teleported="true"
    popper-class="app-select-popper"
    @update:model-value="select"
  >
    <ElOption v-for="option in options" :key="String(option.value)" :value="option.value" :label="option.label" />
  </ElSelect>
</template>

<style scoped>
.app-select { display: inline-block; width: 112px; min-width: 0; vertical-align: middle; }
.app-select :deep(.el-select__wrapper) { min-height: 30px; border-radius: var(--radius-s); background: var(--control); box-shadow: 0 0 0 1px var(--control-border) inset, var(--control-shadow); }
.app-select :deep(.el-select__wrapper.is-focused) { box-shadow: 0 0 0 2px var(--accent) inset; }
.app-select :deep(.el-select__selected-item) { color: var(--text); }
.app-select :deep(.el-select__placeholder.is-transparent) { color: var(--text-dim); }
</style>
