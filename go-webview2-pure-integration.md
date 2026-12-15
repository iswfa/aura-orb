# 炫彩流光光晕悬浮球 · 纯 Go + WebView2 原生接入指南（非 Wails）

> 本文档面向 **纯 Go + WebView2（Win32 HWND + WebView2 COM）** 宿主程序，与现有的 Wails v3 指南（`orb-webview2-porting-guide.md`）并列，用于扩大桌面端兼容性。
>
> 适用前端文件：`orb.html`、`panel.html`（双窗口推荐）或 `aura-orb-embed.html`（单窗口备选）。

## 0. 压测与验证边界说明

* **已完成（前端侧）**：`orb.html`、`panel.html`、`aura-orb-embed.html` 均已通过静态校验与防呆加固（确认卡防连点、中文 IME 回车防误发、45s 超时兜底、`Esc` 分层打断、丢捕获防粘鼠标、后台暂停渲染、自动贴边、动态高度、`--wake-word` 与面板 Token）。

* **需在 Windows 宿主实测（本环境为 Linux，无法跑 Win32/WebView2 二进制）**：下列 Go Win32 代码与 WebView2 COM 胶水需由对接 Agent 在 Windows 上实测编译与联调。

## 1. 纯 Go + WebView2 必踩的 5 个坑（先看再写）

1. **不要取消注释 `/wails/runtime.js`**

   `orb.html` / `panel.html` `<head>` 里的 `<!-- <script type="module">import "/wails/runtime.js";</script> -->` 在纯 Go + WebView2 下**保持注释**，否则会报 404。

2. **读消息必须用 `GetWebMessageAsJson()`，不能用 `TryGetWebMessageAsString()`**

   前端调用的是 `window.chrome.webview.postMessage({ type: ... })`（传的是 JS 对象，不是字符串）。WebView2 遇到非字符串时 `TryGetWebMessageAsString()` 会返回 `E_INVALIDARG`，必须用 **`GetWebMessageAsJson()`**。

3. **`WM_SIZE` 必须同步 `controller.PutBounds(...)`**

   收到 `panel_resize` 调 `SetWindowPos` 改窗口大小后，宿主必须在 `WM_SIZE` 里更新 WebView2 控制器的 `Bounds`，否则 HWND 变大了但网页视口还停在 `126px`。

4. **必须做 DPI 换算（`GetDpiForWindow`）**

   前端 `160×160`、`360×126` 以及 `panel_resize` 上报的都是 **CSS 逻辑像素**；`SetWindowPos` 要 **物理像素**（`px * dpi / 96`）。拖拽则直接用 Win32 `GetCursorPos()` 算物理坐标差，彻底免除 DPI 漂移。

5. **多屏工作区用 `MonitorFromWindow` + `GetMonitorInfoW`**

   不要只用 `SPI_GETWORKAREA`（它只返回主屏工作区）；球拖到副屏时，用 `MonitorFromWindow` 才能拿到当前所在屏幕的工作区边界。

## 2. 窗口创建与透明去灰边

两扇窗都使用 **`WS_POPUP`** + **`WS_EX_TOPMOST | WS_EX_TOOLWINDOW`**（不要加 `WS_CAPTION`、`WS_THICKFRAME` 或系统 DWM 阴影/Mica/Acrylic）：

* **光球窗 (`orb.html`)**：初始显示，逻辑尺寸 `160 × 160`（按 `dpi/96` 放大为物理像素）。

* **面板窗 (`panel.html`)**：初始隐藏（`SW_HIDE`），逻辑尺寸 `360 × 126`（随 `panel_resize` 动态调整）。

* **透明开启两步缺一不可**：

  1. Win32：`DwmExtendFrameIntoClientArea(hwnd, &MARGINS{-1, -1, -1, -1})`

  2. WebView2：`ICoreWebView2Controller2.PutDefaultBackgroundColor(COREWEBVIEW2_COLOR{0, 0, 0, 0})`

## 3. Go + Win32 核心实现（可直接对接）

```
package orbhost

import (
	"encoding/json"
	"syscall"
	"unsafe"
)

var (
	user32                  = syscall.NewLazyDLL("user32.dll")
	dwmapi                  = syscall.NewLazyDLL("dwmapi.dll")
	procSetWindowPos        = user32.NewProc("SetWindowPos")
	procGetWindowRect       = user32.NewProc("GetWindowRect")
	procGetCursorPos        = user32.NewProc("GetCursorPos")
	procShowWindow          = user32.NewProc("ShowWindow")
	procGetDpiForWindow     = user32.NewProc("GetDpiForWindow")
	procMonitorFromWindow   = user32.NewProc("MonitorFromWindow")
	procGetMonitorInfoW     = user32.NewProc("GetMonitorInfoW")
	procDwmExtendFrame      = dwmapi.NewProc("DwmExtendFrameIntoClientArea")
)

const (
	WS_POPUP         = 0x80000000
	WS_EX_TOPMOST    = 0x00000008
	WS_EX_TOOLWINDOW = 0x00000080

	SWP_NOSIZE     = 0x0001
	SWP_NOMOVE     = 0x0002
	SWP_NOZORDER   = 0x0004
	SWP_NOACTIVATE = 0x0010
	SW_HIDE        = 0
	SW_SHOW        = 5

	MONITOR_DEFAULTTONEAREST = 2
)

type RECT struct{ Left, Top, Right, Bottom int32 }
type POINT struct{ X, Y int32 }
type MARGINS struct{ L, R, T, B int32 }

type MONITORINFO struct {
	CbSize    uint32
	RcMonitor RECT
	RcWork    RECT
	DwFlags   uint32
}

func EnableTransparentWindow(hwnd uintptr) {
	m := MARGINS{-1, -1, -1, -1}
	procDwmExtendFrame.Call(hwnd, uintptr(unsafe.Pointer(&m)))
}

func ScaleByDPI(hwnd uintptr, cssPx int32) int32 {
	dpi, _, _ := procGetDpiForWindow.Call(hwnd)
	if dpi == 0 {
		dpi = 96
	}
	return int32(float64(cssPx) * float64(dpi) / 96.0)
}

func MoveWindow(hwnd uintptr, x, y int32) {
	procSetWindowPos.Call(hwnd, 0, uintptr(x), uintptr(y), 0, 0, SWP_NOSIZE|SWP_NOZORDER|SWP_NOACTIVATE)
}

func ResizeWindow(hwnd uintptr, w, h int32) {
	procSetWindowPos.Call(hwnd, 0, 0, 0, uintptr(w), uintptr(h), SWP_NOMOVE|SWP_NOZORDER|SWP_NOACTIVATE)
}

func GetWindowRect(hwnd uintptr) RECT {
	var r RECT
	procGetWindowRect.Call(hwnd, uintptr(unsafe.Pointer(&r)))
	return r
}

func GetCursorPos() POINT {
	var p POINT
	procGetCursorPos.Call(uintptr(unsafe.Pointer(&p)))
	return p
}

func GetMonitorWorkArea(hwnd uintptr) RECT {
	hMon, _, _ := procMonitorFromWindow.Call(hwnd, MONITOR_DEFAULTTONEAREST)
	var mi MONITORINFO
	mi.CbSize = uint32(unsafe.Sizeof(mi))
	procGetMonitorInfoW.Call(hMon, uintptr(unsafe.Pointer(&mi)))
	return mi.RcWork
}

```

### 消息分发（`GetWebMessageAsJson()` 回调里调用，确保在 UI 线程执行）

```
type WebMsg struct {
	Type          string `json:"type"`
	Window        string `json:"window"`        // "orb" | "panel"
	SuggestedEdge string `json:"suggestedEdge"` // "left" | "right" | "top" | "bottom" | ""
	Width         int32  `json:"width"`
	Height        int32  `json:"height"`
	Text          string `json:"text"`
	Provider      string `json:"provider"`
	Model         string `json:"model"`
	ID            string `json:"id"`
	Action        string `json:"action"`
	Muted         bool   `json:"muted"`
	Enabled       bool   `json:"enabled"`
	WakeWord      string `json:"wakeWord"`
	Reason        string `json:"reason"`
}

type dragSession struct {
	startWin    RECT
	startCursor POINT
}

type HostBridge struct {
	OrbHwnd   uintptr
	PanelHwnd uintptr
	PanelShow bool
	EvalOrb   func(js string)
	EvalPanel func(js string)
	dragMap   map[string]dragSession
}

func (b *HostBridge) HandleWebMessage(rawJSON string) {
	if b.dragMap == nil {
		b.dragMap = make(map[string]dragSession)
	}
	var msg WebMsg
	if err := json.Unmarshal([]byte(rawJSON), &msg); err != nil {
		return
	}

	switch msg.Type {
	case "window_drag_start":
		hwnd := b.OrbHwnd
		if msg.Window == "panel" {
			hwnd = b.PanelHwnd
		}
		b.dragMap[msg.Window] = dragSession{
			startWin:    GetWindowRect(hwnd),
			startCursor: GetCursorPos(),
		}

	case "window_drag_move":
		s, ok := b.dragMap[msg.Window]
		if !ok {
			return
		}
		hwnd := b.OrbHwnd
		if msg.Window == "panel" {
			hwnd = b.PanelHwnd
		}
		cur := GetCursorPos()
		MoveWindow(hwnd, s.startWin.Left+(cur.X-s.startCursor.X), s.startWin.Top+(cur.Y-s.startCursor.Y))

	case "window_drag_end":
		delete(b.dragMap, msg.Window)
		if msg.Window == "orb" && msg.SuggestedEdge != "" {
			r := GetWindowRect(b.OrbHwnd)
			work := GetMonitorWorkArea(b.OrbHwnd)
			pad := ScaleByDPI(b.OrbHwnd, 8)
			x, y := snapOrbToEdge(msg.SuggestedEdge, r.Right-r.Left, r.Bottom-r.Top, r.Left, r.Top, work, pad)
			MoveWindow(b.OrbHwnd, x, y)
		}

	case "toggle_panel":
		if b.PanelShow {
			procShowWindow.Call(b.PanelHwnd, SW_HIDE)
			b.PanelShow = false
			return
		}
		orbR := GetWindowRect(b.OrbHwnd)
		panelR := GetWindowRect(b.PanelHwnd)
		work := GetMonitorWorkArea(b.OrbHwnd)
		gap := ScaleByDPI(b.OrbHwnd, 8)
		x, y := placePanelNearOrb(orbR, panelR.Right-panelR.Left, panelR.Bottom-panelR.Top, work, gap)
		MoveWindow(b.PanelHwnd, x, y)
		procShowWindow.Call(b.PanelHwnd, SW_SHOW)
		b.PanelShow = true
		b.EvalPanel("window.Panel.focusInput()")

	case "hide_panel":
		procShowWindow.Call(b.PanelHwnd, SW_HIDE)
		b.PanelShow = false

	case "panel_resize":
		if msg.Width > 0 && msg.Height > 0 {
			pw := ScaleByDPI(b.PanelHwnd, msg.Width)
			ph := ScaleByDPI(b.PanelHwnd, msg.Height)
			ResizeWindow(b.PanelHwnd, pw, ph)
			// 注意：HWND 的 WM_SIZE 里需同步调用 panelController.PutBounds(RECT{0, 0, pw, ph})
		}

	case "tts_mute":
		if msg.Muted {
			b.EvalOrb("window.Orb.setMuted(true)")
		} else {
			b.EvalOrb("window.Orb.setMuted(false)")
		}

	case "voice_input_start":
		b.EvalOrb("window.Orb.setListening(true)")
	case "voice_input_stop":
		b.EvalOrb("window.Orb.setListening(false)")
	case "tts_stop":
		// 停止宿主侧正在播放的音频
		b.EvalOrb("window.Orb.stopSpeak()")
	case "chat":
		b.EvalOrb("window.Orb.setState('think')")
		// TODO: 异步请求 LLM + MCP，完成后调用 EvalOrb/EvalPanel 更新状态与回复
	}
}

func placePanelNearOrb(orbR RECT, panelW, panelH int32, work RECT, gap int32) (int32, int32) {
	cy := (orbR.Top + orbR.Bottom) / 2
	x := orbR.Left - panelW - gap
	y := cy - panelH/2
	if x < work.Left+gap {
		x = orbR.Right + gap
	}
	if x+panelW > work.Right-gap {
		x = work.Right - panelW - gap
	}
	if y < work.Top+gap {
		y = work.Top + gap
	}
	if y+panelH > work.Bottom-gap {
		y = work.Bottom - panelH - gap
	}
	return x, y
}

func snapOrbToEdge(edge string, orbW, orbH, curX, curY int32, work RECT, pad int32) (int32, int32) {
	switch edge {
	case "left":
		return work.Left - orbW/2 + pad, curY
	case "right":
		return work.Right - orbW/2 - pad, curY
	case "top":
		return curX, work.Top - orbH/2 + pad
	case "bottom":
		return curX, work.Bottom - orbH/2 - pad
	default:
		return curX, curY
	}
}

```

## 4. 给对接 Agent 的 Windows 实测清单

* \[ \] `orb.html` 与 `panel.html` 均保持 `/wails/runtime.js` 为注释状态

* \[ \] `orb` 窗可以在**全桌面任意位置拖动**并盖在其他软件窗口之上，125%/150% DPI 下不漂移、不粘鼠标

* \[ \] 拖到屏幕四边 `28px` 内松手自动贴边融变，再拖离自动恢复圆球

* \[ \] 点击光球后，面板默认在光球**左侧**弹出，四周无灰黑模糊边，空态紧凑约 `126px` 高

* \[ \] 展开设置抽屉或出现回复/Pill 时，面板高度正常撑开（`WM_SIZE` 已联动 `PutBounds`）

* \[ \] 确认卡连点、中文拼音选词回车、`Esc` 分层打断、播报中点语音打断均工作正常