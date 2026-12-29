# prompt

English | [简体中文](README.zh-CN.md)

Pure-Lin (`[pure]`), zero-dependency interactive CLI prompts and TUI components with VT100/ANSI key decoding, customizable themes, and deterministic headless testing.

## Installation

```toml
[dependencies]
"lin-community/prompt" = ">=0.1.9"
```

Requires Lin `>=0.22.0-rc.1`.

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

Verified on `Lin 0.22.0-rc.1` (`aarch64-macos`, `lin bench --opt speed --samples 5 --time 200ms .`):

| Benchmark | `0.1.8` Baseline | `0.1.9` Optimized | Speedup | Memory / Allocs (`0.1.8` -> `0.1.9`) |
| --- | --- | --- | --- | --- |
| `BenchKeyDecoderDecode` | `10.0 us` (`5.1 MB/s`) | `2.3 us` (`22.7 MB/s`) | **4.35×** | `4.6 KB / 80a` -> `1.7 KB / 11a` |
| `BenchDisplayWidthTruncate` | `1.5 us` (`37.9 MB/s`) | `463.6 ns` (`119.3 MB/s`) | **3.24×** | `30 B / 1a` -> `32 B / 1a` |
| `BenchScreenBufferDiffRedraw` | `970.7 ns` | `394.1 ns` | **2.46×** | `257 B / 5a` -> `64 B / 1a` |
| `BenchFuzzyMatcherScore200Items` | `200.3 us` (`30.5 MB/s`) | `86.3 us` (`70.8 MB/s`) | **2.32×** | `13.8 KB / 420a` -> `12.8 KB / 409a` |
| `BenchFuzzySelectRecompute` | `713.1 us` | `320.8 us` | **2.22×** | `170.1 KB / 2,444a` -> `72.8 KB / 1,653a` |

## License

Apache-2.0
