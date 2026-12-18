# 炫彩流光光晕悬浮球 · Go + WebView2 / Wails v3 移植文档（v4.1 双窗口推荐版）

> **推荐架构：双窗口分离**（`orb.html` `160×160` 独立光球窗 + `panel.html` `360×auto` 独立指令台窗）。
> - 光球窗永远不缩放、零裁切、零遮挡，**前端已内置边缘吸附判定**（`suggestedEdge`）
> - 面板窗**默认紧凑高度（约 `126px`）**，仅在出现 AI Pill、工具胶囊、确认卡、回复或展开设置时按 `panel_resize` 自动长高
> - 面板窗**默认出现在光球左侧**（球通常靠屏幕右侧）；左侧放不下自动翻到右侧
> - 面板颜色已抽离为 **CSS Design Token**（支持 `window.Panel.setTheme()` 换肤）；**球体流光色保持品牌固定**
> - 透明 WebView2 **零灰黑模糊边**：已移除 `panel.html` 的外阴影、外边距和 `backdrop-filter`，避免 Windows 合成器切出灰黑脏边
> - 保留单窗口备选：`aura-orb-embed.html`（已同步默认面板左侧弹出与主题 Token）
> - 全部 **7 个状态** 闭环：`idle`、`listen`、`await`、`think`、`speak`、`attention`、`error`

---

## 1. 给后续 Agent 的硬约束

- **Wails v3 必开**：在 `orb.html` 和 `panel.html` 的 `<head>` 各自取消注释：
  ```html
  <script type="module">import "/wails/runtime.js";</script>
  ```
- **不要在宿主窗口再加 DWM 阴影/Mica/Acrylic**：`panel.html` 自身已用 `padding: 0` + `--panel-shadow: none` + 纯不透明 `#0c101e` 消除灰黑模糊边；若宿主开启系统边框阴影，透明圆角四周仍会出现灰圈。
- **拖拽策略默认 `'setpos'`**：两扇窗在 `window_drag_move` 时均保持 `pointerCapture`，配合 Go `SetWindowPos` 零卡顿不粘手；若改用 `WM_NCLBUTTONDOWN`，请对两窗调 `setDragStrategy('native_caption')`。

---

## 2. 双窗口职责与尺寸

| 窗口 | 文件 | 尺寸 | 初始显示 | 全局 JS 对象 |
|---|---|---|---|---|
| **光球窗** | `orb.html` | 固定 `160 × 160` px | 显示 | `window.Orb` |
| **面板窗** | `panel.html` | 宽 `360` px，高 **按需 `126`–`440` px** | 隐藏（`Hide()`） | `window.Panel` |

---

## 3. 消息协议与 Go 总线转发

### 3.1 `orb.html` → Go
| `type` | Payload | Go 处理 |
|---|---|---|
| `toggle_panel` | `{ type, screenX, screenY }` | 若面板已隐藏：调用 `placePanelNearOrb`（默认放球左侧）→ `SetWindowPos` → `panel.Show()` → `window.Panel.focusInput()`；若已显示则 `panel.Hide()` |
| `window_drag_start` | `{ type, window: "orb", strategy, screenX, screenY }` | 记录 `orb` 拖拽起点（拖离边缘时前端已自动解除贴边） |
| `window_drag_move` | `{ type, window: "orb", screenX, screenY, dx, dy }` | 用 `SetWindowPos` 移动 `orb` 窗 |
| `window_drag_end` | `{ type, window: "orb", screenX, screenY, suggestedEdge }` | `suggestedEdge` 为 `"left"\|"right"\|"top"\|"bottom"\|null`（前端按 `screen.avail*` 自动判定 `<=28px`）；Go 将 `orb` 窗对齐到对应屏幕边即可 |

### 3.2 `panel.html` → Go
| `type` | Payload | Go 处理 |
|---|---|---|
| `hide_panel` | `{ type }` | `panel.Hide()` |
| `panel_resize` | `{ type, width, height }` | 用 `SetWindowPos` 动态更新面板高度（上限 `440px`），保持右边缘或锚点稳定 |
| `window_drag_start/move/end` | `{ type, window: "panel", ... }` | 独立移动 **`panel` 窗**（与 `orb` 窗互不干扰） |
| `chat` | `{ type, text, provider, model }` | 同步 `window.Orb.setState('think')`，调用 LLM + MCP |
| `chips_request` | `{ type, context, provider, model }` | 快模型结合 MCP 上下文返回建议，调 `window.Panel.setQuickChips(...)` |
| `model_change` | `{ type, provider, model }` | 持久化厂商与模型 |
| `decision` | `{ type, id, action }` | 执行/取消风险操作确认卡 |
| `tts_mute` | `{ type, muted }` | 同步调 `window.Orb.setMuted(muted)` |
| `tts_stop` | `{ type, reason }` | 立即停止宿主 TTS 音频（`esc` 或语音打断 `barge_in`） |
| `voice_input_start/stop` | `{ type, wakeWord }` | 启动/停止听写，同时调 **`window.Orb.setListening(true/false)`** 与 `window.Panel.setListening(...)` |
| `wake_toggle` | `{ type, enabled, wakeWord }` | 开关常驻唤醒（默认值取自 `--wake-word` Token） |
| `wake_word_change` | `{ type, wakeWord }` | 用户或宿主修改唤醒词 Token 时同步持久化到宿主 |
| `open_detail` | `{ type, action: "main" \| "reply", text? }` | 打开宿主主窗或长文本详情窗 |

### 3.3 Go → 前端定位与吸附参考代码
```go
// 状态变更时同步推给两扇窗口
func syncState(state string) {
    orbEval("window.Orb.setState('" + state + "')")
    panelEval("window.Panel.setState('" + state + "')")
}

// 面板展开定位：默认放在光球左侧（球通常靠屏幕右侧）；左侧空间不够时自动翻到右侧
func placePanelNearOrb(orbRect RECT, panelW, panelH int32, work RECT) (int32, int32) {
    const gap int32 = 8
    cy := (orbRect.Top + orbRect.Bottom) / 2
    x := orbRect.Left - panelW - gap
    y := cy - panelH/2

    if x < work.Left+8 {
        x = orbRect.Right + gap
    }
    if x+panelW > work.Right-8 {
        x = work.Right - panelW - 8
    }
    if y < work.Top+8 {
        y = work.Top + 8
    }
    if y+panelH > work.Bottom-8 {
        y = work.Bottom - panelH - 8
    }
    return x, y
}

// 光球贴边坐标对齐（配合 orb.html 上报的 suggestedEdge）
func snapOrbWindowToEdge(edge string, orbW, orbH int32, currentY, currentX int32, work RECT) (int32, int32) {
    switch edge {
    case "left":
        return work.Left - orbW/2 + 8, currentY
    case "right":
        return work.Right - orbW/2 - 8, currentY
    case "top":
        return currentX, work.Top - orbH/2 + 8
    case "bottom":
        return currentX, work.Bottom - orbH/2 - 8
    default:
        return currentX, currentY
    }
}
```

### 3.4 面板换肤 Token（品牌球色固定不暴露）
用户/宿主可通过 CSS 覆写 `:root` 或运行时调用 `window.Panel.setTheme({...})` 修改面板配色：
- `--panel-bg`（默认 `#0c101e`）
- `--panel-surface` / `--panel-surface-hover`
- `--panel-border` / `--user-bubble-bg`（用户无边框气泡底色）
- `--panel-input-bg` / `--panel-option-bg`
- `--panel-radius`（默认 `16px`）
- `--panel-shadow`（透明 WebView2 默认 `none`）
- `--text-main` / `--text-muted`
- `--wake-word`（默认 `"你好，小N"`，修改后自动同步设置抽屉标签、底部状态提示与输入框占位符；也可直接调 `setWakeWord(word)`）

---

## 4. `window.Orb` / `window.Panel` 完整 API

**`orb.html` (`window.Orb`)**：
- `setState('idle' | 'listen' | 'await' | 'think' | 'speak' | 'attention' | 'error')`
- `setListening(true | false)`
- `snapToEdge('left' | 'right' | 'top' | 'bottom' | null)`
- `playAudioBase64(b64)` / `stopSpeak()` / `setMuted(bool)`
- `setDragMode('native' | 'dom')` / `setDragStrategy('setpos' | 'native_caption')`

**`panel.html` (`window.Panel`)**：
- `setState(state, message?)`
- `setTheme(tokens)` / `getPreferredSize()`
- `setProviders(map)` / `setModel(provider, model)` / `getModel()`
- `setQuickChips([{ label, cmd }])`
- `setToolStatus({ name, status, detail })`（`running | done | error | null`）
- `setUserMessage(text)` / `setReply(summary, fullDetail)` / `clearReply()` / `resolveConfirm(status, labelOverride)`
- `showConfirm({ id, title, summary, confirmText, cancelText, urgent })`
- `stopSpeak()` / `setMuted(bool)` / `setWakeEnabled(bool, wakeWord)` / `setWakeWord(word)` / `setListening(bool)`
- `focusInput()` / `setDragStrategy('setpos' | 'native_caption')`

---

## 5. 联调自检清单

- [ ] `orb.html` 与 `panel.html` 均已取消注释 `import "/wails/runtime.js";`
- [ ] 宿主窗口关闭 DWM 阴影/Mica/Acrylic，面板四周无灰黑模糊边
- [ ] 点击光球后，面板默认出现在光球**左侧**，初始高度约 `126px`
- [ ] 出现 AI Pill / 回复 / 确认卡 / 展开设置时，宿主正确响应 `panel_resize` 动态增高
- [ ] 拖光球到屏幕四边 `28px` 内松手，触发 `snapToEdge` 贴边融合，拖离时自动恢复圆球
---

## 6. 内置防呆加固（Agent 勿移除）

- **确认卡防连点**：`confirmBusy` 锁 + 点击后立即禁用“确认/取消”按钮，避免重复执行写操作。
- **中文输入法回车防误发**：监听 `compositionstart/end` 并拦截 `isComposing || keyCode === 229`。
- **发送节流与上限**：`500ms` 防抖（`lastSendAt`），发新指令自动清掉过期确认卡；输入限制 `maxlength="2000"` + `.slice(0, 2000)`。
- **45 秒超时兜底**：`think` 状态超过 45 秒未回包时自动切到 `error`，并提示检查网络或重试。
- **`Esc` 分层打断**：聆听中停聆听 → 播报中停播报（上报 `tts_stop`）→ 设置抽屉打开关抽屉 → 否则 `hide_panel`。
- **拖拽丢捕获恢复**：`lostpointercapture` 与 `window.blur` 自动清理拖拽态，防止粘鼠标。
- **后台省电 & 键盘可访问**：隐藏窗口时 `visibilitychange` 暂停粒子渲染；光球支持 `Enter` / 空格切换面板。
- **播报打断（Barge-in）**：`speak` 时点击语音输入或 `setListening(true)` 自动调用 `stopSpeak()` 并直接切入 `listen`，不会回退到 `speak`。
