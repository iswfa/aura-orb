# aura-orb ✨

**轻量、无硬边框、有机流光光晕的 AI 悬浮球与独立指令台。** 零外部依赖，提供 **双窗口架构（推荐）** 与 **单窗口架构**，专为 **Go + WebView2 / Wails v3 / Electron / Tauri** 与 MCP 桌面助手打造。

> English: Zero-dependency organic iridescent floating halo orb & independent MCP command bar for AI desktop assistants. Ships both Dual-Window (`orb.html` + `panel.html`, recommended) and Single-Window (`aura-orb-embed.html`) builds, with 7 animated states (`idle`, `listen`, `await`, `think`, `speak`, `attention`, `error`), auto edge-snap morphing, dynamic-height left-docked panel, theme & wake-word CSS tokens, draggable panel, dynamic AI quick chips, MCP tool/confirm cards, and `node-edge-tts` voice hook.

---

## ✨ 核心特性（v2.3.0）

- **双窗口彻底解耦（推荐）**：
  - `orb.html`：固定 `160×160` 独立光球窗，永不缩放、零裁切、全桌面自由拖动；内置 **`detectNearestEdge(28)` 前端自动贴边融合**（拖离边缘自动恢复圆球）
  - `panel.html`：宽 `360px`、**按需动态高度（默认约 `126px`，上限 `440px`）**，仅在出现 AI Pill、工具胶囊、确认卡、回复或展开设置时通过 `panel_resize` 自动长高；**默认弹出在光球左侧**（左侧空间不足自动翻到右侧）
- **透明 WebView2 零灰黑模糊边**：已移除 `panel.html` 外边距（`padding: 0`）、外阴影（`--panel-shadow: none`）和 `backdrop-filter`，底色默认实色 `#0c101e`。接入时宿主窗口同样不要开 DWM 阴影 / Mica / Acrylic。
- **可换肤 Token + 唤醒词 Token（球色品牌固定）**：
  - 面板配色 Token：`--panel-bg`、`--panel-surface`、`--panel-surface-hover`、`--panel-border`、`--panel-input-bg`、`--panel-option-bg`、`--panel-radius`、`--panel-shadow`、`--text-main`、`--text-muted`
  - 唤醒词 Token：`--wake-word`（默认 `"你好，小N"`），修改后自动联动设置抽屉标签、底部唤醒状态提示和输入框占位符，并持久化至 `localStorage`、向宿主上报 `wake_word_change`
  - 两种运行时修改方式：`window.Panel.setTheme({ '--panel-bg': '#111827', '--wake-word': '你好，小光' })` 或 `window.Panel.setWakeWord('你好，小光')`
  - 球体 7 态流光品牌色（`--c1/--c2/--c3`）不暴露给换肤接口，保持品牌标识统一
- **消息层级去框化（v2.3.0 优化）**：
  - **用户消息**：右对齐轻量无边框气泡（`--user-bubble-bg` Token，支持 `setTheme()` 换肤）
  - **AI 回复**：直接印在面板底色上的无边框排版，短回执自动隐藏“复制/展开详情”
  - **工具/确认卡**：唯一保留边框与语义色的交互块；点完确认/取消后自动折叠成**一行状态条**（点击可展开参数），不再多吐一条重复的 AI 回复卡片
- **7 种有机状态动效**：`idle`（待机）、`listen`（聆听中 · 声呐波纹 + 3 颗收音光点）、`await`（等待确认）、`think`（思考 · 非正圆流光丝带）、`speak`（说话 · 5 根高跳声波柱）、`attention`（需要处理）、`error`（出错）。
- **MCP + LLM + 语音闭环**：
  - 折叠式全宽 AI 厂商 / 模型下拉框 + 唤醒词开关
  - 麦克风输入与顶部播报静音分离；播报中点击语音输入自动打断（`barge_in`）并切到 `listen`
  - MCP 工具状态胶囊（可展开详情）+ 写操作风险确认卡
  - AI 动态快捷建议（`setQuickChips` + `chips_request`），零硬编码业务文案
- **普通用户防呆与稳定性加固**：
  - 确认卡连点锁（`confirmBusy`）、中文输入法拼音选词回车防误发、`500ms` 发送节流 + 清旧确认卡、`2000` 字上限
  - `think` 45 秒超时自动回落 `error`、`Esc` 分层打断（聆听 → 播报 → 设置抽屉 → 隐藏面板）
  - 拖拽丢捕获/失焦自动恢复、隐藏窗口暂停粒子渲染省电、键盘 `Enter` / 空格切换面板、`clearReply()`
- **双模式桌面拖拽策略**：默认 `setpos`（全程保留 `pointerCapture` 配 `SetWindowPos`，不卡顿不粘手），可选 `native_caption`（配 `WM_NCLBUTTONDOWN`）。
- **零外部依赖**：纯 HTML + CSS + Canvas 2D，直接 `//go:embed`。

---

## 📦 文件说明

| 导出 / 文件 | 说明 |
|---|---|
| `aura-orb/orb` (`orb.html`) | **双窗口版**独立光球窗（`160×160`，内置自动贴边） |
| `aura-orb/panel` (`panel.html`) | **双窗口版**独立指令台窗（`360×auto`，默认左置，主题 & 唤醒词 Token） |
| `aura-orb` (`aura-orb-embed.html`) | 单窗口生产嵌入版（无演示 UI，同步左侧弹出与 Token） |
| `aura-orb/demo` (`iridescent-orb.html`) | 带底部控制栏的预览演示版 |
| `aura-orb/porting-guide` (`orb-webview2-porting-guide.md`) | Wails v3 / Go + WebView2 双窗口移植文档（v4.1） |
| `aura-orb/pure-webview2-guide` (`go-webview2-pure-integration.md`) | 纯 Go + WebView2（非 Wails）原生 Win32 接入指南 |

```bash
npm install aura-orb
```

---

## 🔗 相关地址

| 渠道 | 地址 |
|---|---|
| **官网作品页**（含界面演示与安装说明） | https://www.dabangui.com/app/aura-orb/ |
| **npm 包** | https://www.npmjs.com/package/aura-orb |
| **GitHub 源码** | https://github.com/iswfa/aura-orb |

## 👤 作者

**李星星**

- 抖音：`103991452`
- 官网：[dabangui.com](https://dabangui.com)

## 📄 许可协议

MIT License © 2026 李星星