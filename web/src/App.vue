<script setup lang="ts">
import { onMounted, onUnmounted, ref, watch } from "vue";
import { ElButton } from "element-plus/es/components/button/index";

import AppSelect from "./components/AppSelect.vue";
import ChecksumPanel from "./components/ChecksumPanel.vue";
import LogPanel from "./components/LogPanel.vue";
import SendPanel from "./components/SendPanel.vue";
import { state } from "./store";

// 错误横幅 5s 自动消退
watch(
  () => state.lastError,
  (msg) => {
    if (!msg) return;
    setTimeout(() => {
      if (state.lastError === msg) state.lastError = "";
    }, 5000);
  },
);

/* ---- 主题：跟随系统（默认）/ 亮 / 暗——解析结果落到 <html data-theme>，CSS 只认结果 ---- */

type ThemeChoice = "auto" | "light" | "dark";
const THEME_KEY = "commprobe.theme";
const theme = ref<ThemeChoice>((localStorage.getItem(THEME_KEY) as ThemeChoice) || "auto");
const darkMedia = window.matchMedia("(prefers-color-scheme: dark)");

function applyTheme(): void {
  const resolved = theme.value === "auto" ? (darkMedia.matches ? "dark" : "light") : theme.value;
  document.documentElement.dataset.theme = resolved;
  document.documentElement.classList.toggle("dark", resolved === "dark");
  // 浏览器标签页 favicon 同步跟随主题
  document.querySelector<HTMLLinkElement>("link[rel='icon']")?.setAttribute(
    "href",
    resolved === "light" ? "/icon-light.svg" : "/icon.svg",
  );
}
watch(theme, () => {
  localStorage.setItem(THEME_KEY, theme.value);
  applyTheme();
});
darkMedia.addEventListener("change", () => {
  if (theme.value === "auto") applyTheme();
});
applyTheme();

const checksumOpen = ref(false);
const sendPanel = ref<InstanceType<typeof SendPanel>>();
const configButton = ref<InstanceType<typeof ElButton>>();

// Keep the right-hand workbench resizable and remember its width.
const SIDE_KEY = "commprobe.layout.sendWidth";
const SIDE_DEFAULT = 480;
const storedWidth = Number(localStorage.getItem(SIDE_KEY));
const sendWidth = ref(Number.isFinite(storedWidth) && storedWidth > 0 ? storedWidth : SIDE_DEFAULT);
const clampWidth = (width: number) => Math.min(Math.max(width, 360), Math.round(window.innerWidth * 0.6));

function resetSide(): void {
  sendWidth.value = clampWidth(SIDE_DEFAULT);
  localStorage.setItem(SIDE_KEY, String(sendWidth.value));
}

function dragSideRight(event: MouseEvent): void {
  event.preventDefault();
  const startX = event.clientX;
  const startWidth = sendWidth.value;
  const onMove = (move: MouseEvent) => {
    sendWidth.value = clampWidth(startWidth + startX - move.clientX);
  };
  const onUp = () => {
    document.removeEventListener("mousemove", onMove);
    document.removeEventListener("mouseup", onUp);
    document.body.style.cursor = "";
    document.body.style.userSelect = "";
    localStorage.setItem(SIDE_KEY, String(sendWidth.value));
  };
  document.body.style.cursor = "col-resize";
  document.body.style.userSelect = "none";
  document.addEventListener("mousemove", onMove);
  document.addEventListener("mouseup", onUp);
}

function resizeWithKeyboard(event: KeyboardEvent): void {
  if (event.key === "Home") {
    event.preventDefault();
    resetSide();
    return;
  }
  const direction = event.key === "ArrowLeft" ? 1 : event.key === "ArrowRight" ? -1 : 0;
  if (!direction) return;
  event.preventDefault();
  sendWidth.value = clampWidth(sendWidth.value + direction * 20);
  localStorage.setItem(SIDE_KEY, String(sendWidth.value));
}

function clampOnResize(): void {
  sendWidth.value = clampWidth(sendWidth.value);
}
onMounted(() => {
  clampOnResize();
  window.addEventListener("resize", clampOnResize);
});
onUnmounted(() => window.removeEventListener("resize", clampOnResize));
</script>

<template>
  <div class="app">
    <header class="topbar">
      <!-- 图标内联：三色走 design token，随主题切换（静态 icon.svg 仅作 favicon） -->
      <svg class="logo" viewBox="0 0 64 64" aria-label="ProbeDock">
        <circle cx="32" cy="32" r="30" fill="var(--panel-2)" stroke="var(--border)" />
        <path
          d="M10 38 C 18 38, 18 22, 28 22 S 38 42, 48 42"
          stroke="var(--text-dim)"
          stroke-width="5"
          fill="none"
          stroke-linecap="round"
        />
        <circle cx="48" cy="42" r="4" fill="var(--accent)" />
      </svg>
      <div class="brand-block"><span class="brand">ProbeDock</span><span class="brand-subtitle">通信调试</span></div>
      <span v-if="state.lastError" class="error-banner" role="alert">{{ state.lastError }}</span>
      <span class="spacer" />
      <ElButton ref="configButton" @click="sendPanel?.showConfig(configButton?.$el)">连接配置</ElButton>
      <AppSelect
        v-model="theme"
        class="theme"
        title="界面主题"
        :options="[
          { value: 'auto', label: '跟随系统' },
          { value: 'dark', label: '暗色' },
          { value: 'light', label: '亮色' },
        ]"
      />
      <div class="pop-wrap">
        <ElButton :class="{ on: checksumOpen }" :aria-expanded="checksumOpen" @click="checksumOpen = !checksumOpen" @keydown.esc="checksumOpen = false">
          校验计算器
        </ElButton>
        <div v-if="checksumOpen" class="overlay" @click="checksumOpen = false" />
        <div v-if="checksumOpen" class="pop">
          <ChecksumPanel />
        </div>
      </div>
    </header>
    <div class="body">
      <main class="main">
        <LogPanel class="log-panel" />
        <div
          class="divider-v"
          title="拖动或使用方向键调整宽度，Home 复位"
          role="separator"
          tabindex="0"
          aria-orientation="vertical"
          aria-label="调整操作台大小"
          @keydown="resizeWithKeyboard"
          @mousedown="dragSideRight"
          @dblclick="resetSide"
        />
        <div class="send-wrap" :style="{ width: sendWidth + 'px' }">
          <SendPanel ref="sendPanel" :collapsed="false" dock="right" />
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
.app {
  display: flex;
  flex-direction: column;
  height: 100%;
}
.topbar {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 8px 14px;
  background: var(--panel);
  border-bottom: 1px solid var(--border);
}
.logo {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}
.brand {
  font-weight: 700;
  color: var(--accent);
  letter-spacing: 0.5px;
}
.error-banner {
  color: var(--error);
  background: var(--error-soft);
  border: 1px solid var(--error);
  border-radius: var(--radius-s);
  padding: 2px 8px;
}
.spacer {
  flex: 1;
}
.theme {
  flex-shrink: 0;
}
.pop-wrap {
  position: relative;
}
.pop-wrap .on {
  border-color: var(--accent);
  color: var(--accent);
}
/* 弹层皮肤在全局 style.css（.pop/.overlay），这里只补定位与内边距 */
.pop {
  top: calc(100% + 8px);
  right: 0;
  width: min(360px, calc(100vw - 24px));
  padding: 16px;
}
.body {
  flex: 1;
  display: flex;
  min-height: 0;
}
main {
  display: flex;
  flex: 1;
  min-width: 0;
  min-height: 0;
}
.divider-v { order: 1; }
.dock-left .log-panel { order: 2; min-width: 0; }
.divider-v {
  width: 5px;
  flex-shrink: 0;
  cursor: col-resize;
  background: transparent;
  transition: background 0.15s;
}
.divider-v:hover, .divider-v:focus-visible {
  background: var(--accent);
}
.send-wrap {
  flex-shrink: 0;
  min-height: 0;
}

.topbar { min-height: 58px; gap: 10px; padding: 8px 18px; }
.logo { width: 30px; height: 30px; }
.brand-block { display: flex; flex-direction: column; line-height: 1.2; margin-right: 10px; }
.brand { color: var(--text); font-size: 15px; letter-spacing: .02em; }
.brand-subtitle { color: var(--text-dim); font-size: 10px; margin-top: 3px; letter-spacing: .04em; }
.error-banner { max-width: 30vw; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
@media (max-width: 850px) { .brand-subtitle { display: none; } .topbar { padding-inline: 10px; gap: 7px; } }

/* The native macOS title bar remains in place above this toolbar. */
.topbar { min-height: 54px; background: var(--toolbar); border-color: var(--separator); }
.logo { width: 28px; height: 28px; }
.brand { font-size: 13px; font-weight: 650; letter-spacing: 0; }
.brand-subtitle { font-size: 11px; letter-spacing: 0; }
.divider-v { background: var(--toolbar); border-color: var(--separator); }
.divider-v { border-left: 1px solid var(--separator); }

/* Two resizable cards on the tinted workbench canvas. */
.app { background: var(--canvas); }
.topbar { min-height: 68px; padding: 12px 18px; background: transparent; border: 0; }
.logo { width: 38px; height: 38px; }
.brand-block { flex-direction: row; align-items: center; gap: 10px; }
.brand { font-size: 16px; font-weight: 700; }
.brand-subtitle { margin: 0; padding-left: 10px; border-left: 1px solid var(--border); font-size: 12px; }
.body { padding: 0 14px 14px; }
.main { min-height: 0; }
.log-panel { order: 0; min-width: 0; }
.divider-v { order: 1; width: 12px; background: transparent; border: 0; border-radius: 6px; }
.divider-v:hover, .divider-v:focus-visible { background: var(--accent-soft); }
.send-wrap { order: 2; min-width: 0; }
@media (max-width: 850px) { .body { padding: 0 8px 8px; } .topbar { min-height: 58px; } .divider-v { width: 8px; } }
</style>
