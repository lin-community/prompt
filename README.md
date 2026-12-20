# prompt

Pure-Lin (`[pure]`), zero-dependency interactive CLI prompts and TUI components with VT100/ANSI key decoding, customizable themes, and deterministic headless testing.

## Features

- **100% Pure Lin**: Zero external dependencies, zero `std.ffi` / `@Extern` / `@Link`.
- **Streaming `KeyDecoder`**: Decodes ANSI/VT100 escape sequences (`Up`/`Down`/`Left`/`Right`, `Home`/`End`, `PageUp`/`PageDown`, `Delete`, `BackTab`, SS3/CSI variants), control keys (`Ctrl+A/C/D/E/K/L/U/W`, `Tab`, `Space`, `Enter`, `Esc`, `Backspace`), and multi-byte UTF-8 input.
- **`Theme` & ANSI Renderer**: Customizable Unicode/ASCII glyphs and SGR color styles, `Theme.NoColor()` / `Theme.Plain()` presets, cursor control, line clearing, and incremental `RenderFrame` updates.
- **Six Composable Components** (headless state machines + `std.io` streaming runners + stdio `.Prompt()` helpers):
  - `Input`: default value, placeholder, initial value, UTF-8 cursor editing, validator closure.
  - `Password`: masked (`*` or custom glyph) or hidden echo, validator closure, two-step confirmation.
  - `Confirm`: `(Y/n)` / `(y/N)` defaults, keyboard toggle, optional instant confirm.
  - `Select`: single choice with viewport paging, wrap-around, vim `j`/`k`, and `1`–`9` shortcuts.
  - `MultiSelect`: checkboxes, `Space` toggle, `a` select-all, viewport paging, min/max validation.
  - `FuzzySelect`: live case-insensitive subsequence/substring scoring, ranked filtering, and matched-character highlighting.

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

## Headless Testing

Every prompt is a pure state machine that can be driven directly with scripted `KeyEvent`s, raw ANSI byte slices, or custom `std.io.Reader` / `std.io.Writer` implementations:

```lin
var sel = prompt.Select.New("Env:", ["dev", "staging", "prod"]).WithTheme(prompt.Theme.Plain())
let idx = try sel.RunWithBytes("\x1B[B\r".Bytes()) // Down + Enter => 1
```

## License

Apache-2.0
