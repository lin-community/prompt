# prompt

[English](README.md) | 简体中文

纯 Lin（`[pure]`）、零依赖的交互式 CLI 提示与 TUI 组件库，提供 VT100/ANSI 按键解码、可自定义主题与确定性无头测试支持。

## 安装

```toml
[dependencies]
"lin-community/prompt" = ">=0.1.9"
```

要求 Lin `>=0.22.0-rc.1`。

## 功能特性

- **100% 纯 Lin**：零外部依赖，零 `std.ffi` / `@Extern` / `@Link`。
- **流式 `KeyDecoder`**：解码 ANSI/VT100 转义序列（`Up`/`Down`/`Left`/`Right`、`Home`/`End`/`PageUp`/`PageDown`、`Delete`、`BackTab`、SS3/CSI 变体）、控制键（`Ctrl+A/C/D/E/K/L/U/W`、`Tab`、`Space`、`Enter`、`Esc`、`Backspace`）、Alt 组合键（`.Alt("x")`、`.Alt("Backspace")`）、括号粘贴载荷（`.Paste(text)`）以及多字节 UTF-8 输入。
- **`Theme`、宽字符宽度与 ANSI 渲染器**：支持自定义 Unicode/ASCII 字形与 SGR 颜色样式，内置 `Theme.NoColor()` / `Theme.Plain()` 预设、光标控制、行清除、面向 CJK 与 emoji 列宽的 `DisplayWidth` / `TruncateDisplayWidth` / `TruncateDisplayWidthEllipsis` / `PadToDisplayWidth`，以及仅重绘变更行的增量 `RenderFrame` / `RenderFrameDiff` / `ScreenBuffer` 更新。
- **导出 `TextBuffer`**：公开 UTF-8 可编辑缓冲区（`New`、`NewWithCursor`、`Cursor`、`SetCursor`、`Insert`、`Backspace`、`Delete`、`HandleEditKey`）供无头测试或自定义编辑器使用；`Input` 暴露 `WithInitialCursor` / `WithCursor`。
- **六个可组合组件**（无头状态机 + `std.io` 流式运行器 + stdio `.Prompt()` 辅助函数）：
  - `Input`：默认值、占位提示、初始值/光标、UTF-8 光标编辑、校验闭包。
  - `Password`：掩码（`*` 或自定义字形）或隐藏回显、校验闭包、两次确认；所有 `.Prompt()` 运行器都会捕获当前 TTY 状态（`stty -g`），通过 argv（无 shell）进入 Unix TTY raw/cbreak 模式（`stty -echo -icanon -isig min 1 time 0`）以立即接收按键，并在完成、取消或出错时通过 `defer` 精确恢复原终端设置（若捕获失败则回退到 cooked 默认值）。
  - `Confirm`：`(Y/n)` / `(y/N)` 默认值、键盘切换、可选即时确认。
  - `Select`：单项选择，支持视口分页、首尾回绕、vim `j`/`k` 与 `1`–`9` 快捷键。
  - `MultiSelect`：复选框、`Space` 切换、`a` 全选、视口分页与最小/最大数量校验。
  - `FuzzySelect`：预编译 `FuzzyMatcher`（复用查询模式、预分配匹配/码点列表、空查询快路径并缓存条目的码点）、实时大小写不敏感子序列/子串评分、`O(n log n)` 排序以及匹配字符高亮。

## 快速开始

```lin
import prompt

pub fun Main() {
	var name = prompt.Input.New("Project name:").WithDefault("hello-lin").WithPlaceholder("my-app").WithValidator((v: String) => {
		if v.Len() < 2 { return Option[String].Some("Must be at least 2 characters") }
		Option[String].None
	})

	if let .Ok(v) = name.Prompt() {
		Println("Creating " + v)
	}

	var lang = prompt.FuzzySelect.New("Pick a target:", ["native", "wasm32", "js", "bare"])
	if let .Ok(idx) = lang.Prompt() {
		Println("Selected index: " + I64ToString(idx))
	}
}
```

## 无头测试与基准测试

每个提示组件都是纯状态机，可直接使用预设 `KeyEvent`、原始 ANSI 字节切片或自定义 `std.io.Reader` / `std.io.Writer` 实现驱动：

```lin
var sel = prompt.Select.New("Env:", ["dev", "staging", "prod"]).WithTheme(prompt.Theme.Plain())
let idx = try sel.RunWithBytes("\x1B[B\r".Bytes()) // Down + Enter => 1
```

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache .
lin bench .
```

在 `Lin 0.22.0-rc.1`（`aarch64-macos`，`lin bench --opt speed --samples 5 --time 200ms .`）上实测：

| 基准项 | `0.1.8` 基线 | `0.1.9` 优化后 | 加速比 | 内存 / 分配次数（`0.1.8` -> `0.1.9`） |
| --- | --- | --- | --- | --- |
| `BenchKeyDecoderDecode` | `10.0 us`（`5.1 MB/s`） | `2.3 us`（`22.7 MB/s`） | **4.35×** | `4.6 KB / 80a` -> `1.7 KB / 11a` |
| `BenchDisplayWidthTruncate` | `1.5 us`（`37.9 MB/s`） | `463.6 ns`（`119.3 MB/s`） | **3.24×** | `30 B / 1a` -> `32 B / 1a` |
| `BenchScreenBufferDiffRedraw` | `970.7 ns` | `394.1 ns` | **2.46×** | `257 B / 5a` -> `64 B / 1a` |
| `BenchFuzzyMatcherScore200Items` | `200.3 us`（`30.5 MB/s`） | `86.3 us`（`70.8 MB/s`） | **2.32×** | `13.8 KB / 420a` -> `12.8 KB / 409a` |
| `BenchFuzzySelectRecompute` | `713.1 us` | `320.8 us` | **2.22×** | `170.1 KB / 2,444a` -> `72.8 KB / 1,653a` |

## 许可证

Apache-2.0
