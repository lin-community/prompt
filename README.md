# prompt

English | [简体中文](README.zh-CN.md)

Pure-Lin (`[pure]`), zero-dependency interactive CLI prompts and TUI components with VT100/ANSI key decoding, customizable themes, and deterministic headless testing.

## Installation

```toml
[dependencies]
"lin-community/prompt" = "0.1.7"
```

Requires Lin `>=0.22.0`.

## Features

- **100% Pure Lin**: Zero external dependencies, zero `std.ffi` / `@Extern` / `@Link`.
- **Streaming `KeyDecoder`**: Decodes ANSI/VT100 escape sequences (`Up`/`Down`/`Left`/`Right`, `Home`/`End`, `PageUp`/`PageDown`, `Delete`, `BackTab`, SS3/CSI variants), control keys (`Ctrl+A/C/D/E/K/L/U/W`, `Tab`, `Space`, `Enter`, `Esc`, `Backspace`), Alt combinations (`.Alt("x")`, `.Alt("Backspace")`), bracketed paste payloads (`.Paste(text)`), and multi-byte UTF-8 input.
- **`Theme`, Wide-Character Width & ANSI Renderer**: Customizable Unicode/ASCII glyphs and SGR color styles, `Theme.NoColor()` / `Theme.Plain()` presets, cursor control, line clearing, `DisplayWidth` / `TruncateDisplayWidth` / `TruncateDisplayWidthEllipsis` / `PadToDisplayWidth` for CJK and emoji columns, and incremental `RenderFrame` / `RenderFrameDiff` / `ScreenBuffer` updates that only redraw changed lines.
- **Exported `TextBuffer`**: Public UTF-8 editable buffer (`New`, `NewWithCursor`, `Cursor`, `SetCursor`, `Insert`, `Backspace`, `Delete`, `HandleEditKey`) for headless testing or custom editors; `Input` exposes `WithInitialCursor` / `WithCursor`.
- **Six Composable Components** (headless state machines + `std.io` streaming runners + stdio `.Prompt()` helpers):
  - `Input`: default value, placeholder, initial value/cursor, UTF-8 cursor editing, validator closure.
  - `Password`: masked (`*` or custom glyph) or hidden echo, validator closure, two-step confirmation; all `.Prompt()` runners capture the current TTY state (`stty -g`), enter Unix TTY raw/cbreak mode (`stty -echo -icanon -isig min 1 time 0` via argv, no shell) so keys arrive immediately, and restore the exact original terminal settings via `defer` on completion, cancellation, or error (falling back to cooked defaults if capture fails).
  - `Confirm`: `(Y/n)` / `(y/N)` defaults, keyboard toggle, optional instant confirm.
  - `Select`: single choice with viewport paging, wrap-around, vim `j`/`k`, and `1`–`9` shortcuts.
  - `MultiSelect`: checkboxes, `Space` toggle, `a` select-all, viewport paging, min/max validation.
  - `FuzzySelect`: precompiled `FuzzyMatcher` (reused query pattern, pre-sized matcher/codepoint lists, empty-query fast path, and cached item codepoints), live case-insensitive subsequence/substring scoring, `O(n log n)` ranked sorting, and matched-character highlighting.

## Quick Start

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

## Headless Testing & Benchmarks

Every prompt is a pure state machine that can be driven directly with scripted `KeyEvent`s, raw ANSI byte slices, or custom `std.io.Reader` / `std.io.Writer` implementations:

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

## License

Apache-2.0
