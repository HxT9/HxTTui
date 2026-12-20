# HxTTui API

Every function of the C API (`HxTTui/HxTTui.h`), grouped by topic, with its .NET twin in `Tui`
(`HxTTui.Net/Tui.cs`). The comments in `HxTTui.h` are the source of truth. This page sums them up.
For the ideas behind them (layout, events, threads), read [GUIDE.md](GUIDE.md).

How to read it:

- Every function takes `HxTTuiApp* app` first. It is left out below.
- `long` arguments named `parent`, `panel`, `view`... are panel handles.
- Strings are UTF-8. Flags written as `int` take 0 or 1.
- Colors are `0xRRGGBB`, or `HXTTUI_COLOR_DEFAULT` (-1) for the terminal's own color.
- **.NET** names the `Tui` method. **C only** means there is no .NET binding yet.
- Call everything from the UI thread, except `HxTTui_stop` and `HxTTui_post`.

## App and run loop

| C | .NET | What it does |
|---|---|---|
| `HxTTuiApp* HxTTui_create(void)` | `Tui.Create()` | Takes over the terminal. `NULL` / `null` when there is no usable console. |
| `HxTTui_set_callback(callback, user_data)` | `Event` | The function that gets every event. |
| `int HxTTui_run()` | `Run()` | Blocks: input, events, redraws. Returns 0 on stop or close, -1 on error. .NET throws again what a handler threw. |
| `HxTTui_stop()` | `Stop()` | Makes `run` return. Safe from any thread. |
| `HxTTui_destroy()` | `Dispose()` | Runs the posts still queued, then gives the terminal back. |
| `HxTTui_post(callback, user_data)` | `Post(action)` | Runs `callback` on the UI thread. Safe from any thread. |
| `HxTTui_get_size(int* width, int* height)` | C only | The screen size in cells. |
| `HxTTui_set_clipboard(text)` | C only | Puts text on the clipboard (Win32, or OSC 52 elsewhere). |
| `HxTTui_notify(title, body, flags)` | `Notify(title, body, NotifyFlags)` | `HXTTUI_NOTIFY_BELL` rings the bell. `HXTTUI_NOTIFY_SYSTEM` shows a desktop notification, and flashes the taskbar on Windows. |
| `HxTTui_toast(text, duration_ms, color)` | `Toast(text, durationMs = 3000, color)` | A short note in the top-right corner. `color` is its border. |

## Panels and layout

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_root()` | `Root` | The panel that fills the screen. |
| `long HxTTui_panel_create(parent, direction)` | `Panel(parent, row = false)` | A container. `HXTTUI_LAYOUT_COLUMN` or `HXTTUI_LAYOUT_ROW`. |
| `HxTTui_panel_destroy(panel)` | `Destroy(panel)` | Removes the panel and everything under it. Not the root. |
| `HxTTui_set_direction(panel, direction)` | C only | Changes a container's direction. |
| `HxTTui_set_size(panel, fixed, flex)` | `SetSize(panel, fixedSize, flex = 0)` | `fixed` > 0: that many cells. `HXTTUI_SIZE_FIT` (-1): as tall as the content. Otherwise a `flex` share of what's left. |
| `HxTTui_set_shrink(panel, enabled)` | `SetShrink(panel, bool)` | A fitted panel gives up rows (and scrolls) when the column is too short. |
| `HxTTui_set_max_size(panel, rows)` | `SetMaxSize(panel, rows)` | A fitted height is at most `rows`. 0: no limit. |
| `HxTTui_set_visible(panel, visible)` | `SetVisible(panel, bool)` | Hidden panels take no space. |
| `HxTTui_set_border(panel, enabled)` | `SetBorder(panel, bool)` | A frame around it. |
| `HxTTui_set_title(panel, title)` | `SetTitle(panel, title)` | The frame's title. For an expander, its header. |
| `HxTTui_set_colors(panel, fg, bg)` | `SetColors(panel, fg, bg)` | The panel's text and background. |
| `HxTTui_set_effect(panel, effect)` | `SetEffect(panel, BackgroundEffect)` | Animates the empty cells: `HxTTuiEffect` (none, stars, snow, rain, fireflies, aurora). |
| `HxTTui_set_stars(panel, enabled)` | C only (use `SetEffect`) | Same as `set_effect` with stars or none. |

## Focus

| C | .NET | What it does |
|---|---|---|
| `HxTTui_set_focus(panel)` | `Focus(panel)` | Moves the focus. |
| `long HxTTui_get_focus()` | C only | The focused panel. |
| `HxTTui_set_focusable(panel, focusable)` | `SetFocusable(panel, bool)` | Whether Tab stops on it. Widgets are focusable by default; plain panels and spinners never are. |
| `HxTTui_set_shift_tab_to_app(panel, enabled)` | `SetShiftTabToApp(panel, bool)` | While it has the focus, Shift+Tab comes as a key event. |
| `HxTTui_set_modal(panel)` | `SetModal(panel)` | While it's shown, the focus stays in it. 0 clears it. |

## Theme

| C | .NET | What it does |
|---|---|---|
| `HxTTui_set_theme_color(role, color)` | `SetTheme(colors)` sets them all, in `HxTTuiThemeColor` order | One theme color, for every widget and the whole process. Markdown already rendered keeps its old colors. |
| `HxTTui_reset_theme()` | C only | Back to the built-in colors. |

`HxTTuiThemeColor`: `TEXT`, `BACKGROUND` (set them to paint every cell), `BORDER_FOCUSED`, `BORDER`,
`SELECTION`, `SPINNER`, `MARK`, `PLACEHOLDER`, `TRACK`, `THUMB`, `INACTIVE`, `DIFF_GUTTER`, `WARNING`,
code (`CODE_TEXT`, `KEYWORD`, `STRING`, `COMMENT`, `NUMBER`, `FUNCTION`, `VARIABLE`), diffs
(`DIFF_ADDED`, `DIFF_REMOVED`, `DIFF_HUNK`), markdown (`HEADING`, `CODE`, `QUOTE`, `RULE`, `LINK`,
`DONE`).

## Text

| C | .NET | What it does |
|---|---|---|
| `HxTTui_set_text(panel, text)` | `SetText(panel, text)` | Text views, text boxes, text areas, spinner and progress labels, a status bar's left side, a choice's custom row. |
| `int HxTTui_get_text(panel, buffer, size)` | `GetText(panel)` | Text boxes and text areas. Fills `buffer` (always NUL-ended) and returns the full length, so a short buffer can be retried. |
| `HxTTui_append_text(panel, text)` | `AppendText(panel, text)` | Text views only. |
| `HxTTui_append_styled_text(panel, text, fg, bg, attrs)` | `AppendStyled(panel, text, fg, attrs = 0)` (background: default) | `attrs` combines `HXTTUI_ATTR_BOLD`, `UNDERLINE`, `REVERSE`, `ITALIC`, `DIM`, `STRIKE`. |
| `HxTTui_set_markdown(panel, enabled)` | `SetMarkdown(panel, bool)` | Renders the view as markdown. Clicking a link raises `LINK`. |
| `HxTTui_set_diff(view, diff)` | C only | Shows a unified diff with line numbers and colors. |
| `HxTTui_text_follow_tail(view, follow)` | `FollowTail(view, bool)` | 1 (the default): shows the end, and new text keeps it there. 0: starts at the top. |
| `HxTTui_text_scrollbar(view, enabled)` | `TextScrollbar(view, on = true)` | A scrollbar column, drawn while there's more than fits. |

## Widgets

### Text view

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_text_view_create(parent)` | `TextView(parent)` | Read-only text that scrolls and follows new output. |

### Inputs

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_text_box_create(parent)` | `TextBox(parent)` | One line. Enter raises `SUBMIT` and clears it. |
| `HxTTui_text_box_set_hidden(box, hidden)` | `TextBoxHidden(box, bool)` | Shows a dot per char, and copying gives nothing (secrets). |
| `long HxTTui_text_area_create(parent)` | `TextArea(parent)` | Many lines, wrapped. Enter raises `SUBMIT`; Shift+Enter or Ctrl+Enter adds a newline. Up/Down on the first/last line reach the app (history). Typing raises `CHANGE`. |
| `HxTTui_text_area_fold_pastes(area, lines)` | `FoldPastes(area, lines)` | Pastes longer than `lines` raise `PASTE` on the area instead of being typed. 0: never. |
| `HxTTui_text_area_insert(area, text)` | `Insert(area, text)` | Types text at the caret, over what's marked. No `CHANGE`. |

### List

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_list_create(parent)` | `List(parent)` | One-line items. Raises `SELECT` (moved) and `ACTIVATE` (Enter or a click on the selected item). |
| `int HxTTui_list_add(list, item)` | `ListAdd(list, item)` | Returns the index. Also adds buttons and tabs. |
| `HxTTui_list_set(list, index, item)` | `ListSet(list, index, item)` | Changes an item. |
| `HxTTui_list_remove(list, index)` | C only | Removes an item. |
| `HxTTui_list_clear(list)` | `ListClear(list)` | |
| `int HxTTui_list_count(list)` | C only | |
| `HxTTui_list_set_selected(list, index)` | `ListSelect(list, index)` | No `SELECT` event. |
| `int HxTTui_list_get_selected(list)` | C only | -1 when empty. |
| `HxTTui_list_set_filterable(list, filterable)` | `ListFilterable(list, bool)` | Typing filters by "contains". Events keep the items' own indexes. |

### Buttons and tabs

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_buttons_create(parent)` | `Buttons(parent)` | `[ Yes ]  [ No ]`. Add labels with `list_add`. Enter, a click or a label's first letter raises `ACTIVATE`. |
| `long HxTTui_tabs_create(parent)` | `Tabs(parent)` | Tabs in a row. Add labels with `list_add`. Switching raises `SELECT`. |

### Choice

Radio buttons (`multi` 0) or checkboxes (`multi` 1). Enter, Space or a number checks an option and
raises `SELECT`.

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_choice_create(parent, multi)` | `Choice(parent, multi = false)` | |
| `int HxTTui_choice_add(choice, option)` | `ChoiceAdd(choice, option)` | Returns the index. |
| `HxTTui_choice_clear(choice)` | `ChoiceClear(choice)` | |
| `HxTTui_choice_set_custom(choice, label, placeholder)` | `ChoiceSetCustom(choice, label, placeholder)` | A last row to type an answer in ("Other: ..."). `NULL` or `""` removes it. Read it with `get_text`. |
| `int HxTTui_choice_get_checked(choice, index)` | `ChoiceChecked(choice, index)` | `index` = option count is the custom row. |
| `HxTTui_choice_set_checked(choice, index, checked)` | `ChoiceCheck(choice, index, isChecked = true)` | |
| `HxTTui_choice_set_dropdown(choice, dropdown)` | `ChoiceDropdown(choice, bool)` | Shows only the pick; opens on Enter, Space or a click. |
| `HxTTui_choice_set_filterable(choice, filterable)` | `ChoiceFilterable(choice, bool)` | Typing shows only the options that contain it. |

### Question form

Several questions behind one Submit. A step bar on top, one page per question, a recap page with
Submit and Cancel. Raises `SUBMIT` (`text` is the recap, one `Header: answers` line per question)
or `CANCEL`. Show it in place of the prompt, sized `HXTTUI_SIZE_FIT`.

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_form_create(parent)` | C only | |
| `int HxTTui_form_add_question(form, header, question, multi)` | C only | `header` is the short name in the step bar. Returns the index. |
| `int HxTTui_form_add_option(form, question, option)` | C only | |
| `HxTTui_form_set_custom(form, question, label, placeholder)` | C only | A row to type an answer in. |
| `HxTTui_form_clear(form)` | C only | Removes all questions; back to the first page. |
| `int HxTTui_form_get_checked(form, question, index)` | C only | `index` = option count is the custom row. |
| `int HxTTui_form_get_custom(form, question, buffer, size)` | C only | Same contract as `get_text`. |

### Spinner and progress

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_spinner_create(parent)` | `Spinner(parent)` | An animated indicator with a label (`set_text`). Starts active. |
| `HxTTui_spinner_set_active(spinner, active)` | C only | |
| `long HxTTui_progress_create(parent)` | C only | A bar with a percentage and a label (`set_text`). |
| `HxTTui_progress_set(bar, value)` | C only | 0 to 1. |

### Status bar

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_status_create(parent)` | `Status(parent)` | One row: text on the left (`set_text`), text and a token meter on the right. |
| `HxTTui_status_set_right(bar, text)` | `StatusRight(bar, text)` | |
| `HxTTui_status_set_left_color(bar, color)` | `StatusLeftColor(bar, color)` | Default: the bar's color. |
| `HxTTui_status_set_tokens(bar, used, limit)` | C only | `12.3k / 200k (6%)` with a bar that turns yellow past 50% and red past 80%. `limit` 0: only the count. Both 0: hidden. |

## Chat widgets

### Scroll view

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_scroll_view_create(parent)` | `ScrollView(parent)` | Stacks its children, each as tall as its content, and scrolls them. Sticks to the bottom while it's there. |
| `HxTTui_scroll_view_set_gap(view, rows)` | `SetGap(view, rows)` | Empty rows between the children. |

### Message

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_message_create(parent, label, color)` | `Message(parent, label, color)` | A colored bar, a bold label, markdown text below. It's a text view. Panels created under it stack between the label and the text. Not focusable. |
| `HxTTui_message_set_mark(message, mark)` | `MessageMark(message, mark)` | A glyph on the first row instead of the bar. `""`: the bar again. |

### Expander

A header line that shows or hides its children. Starts closed. Raises `TOGGLE` (`index` 1 when open).

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_expander_create(parent, title)` | `Expander(parent, title)` | Change the header with `set_title`. |
| `HxTTui_expander_set_expanded(expander, expanded)` | `Expand(expander, bool)` | No `TOGGLE` event. |
| `int HxTTui_expander_get_expanded(expander)` | C only | |
| `HxTTui_expander_set_mark_color(expander, color)` | `ExpanderMarkColor(expander, color)` | The fold arrow's color. Only the arrow toggles on a click. |
| `HxTTui_expander_set_boxed(expander, boxed)` | `ExpanderBoxed(expander, boxed = true)` | Open, the content sits in a rounded frame. |
| `HxTTui_expander_set_title_accent(expander, chars, color)` | `ExpanderTitleAccent(expander, chars, color)` | The first `chars` chars of the title in `color`, bold. 0: all bold. |

### Tool card

`<status> Name(detail)  summary`. Spins while running, then a tick or a cross. It's an expander:
panels created under it are the tool's output, and it folds open.

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_tool_create(parent, name, detail)` | C only | |
| `HxTTui_tool_set_status(tool, status)` | C only | `HXTTUI_TOOL_RUNNING`, `DONE` or `FAILED`. |
| `HxTTui_tool_set_summary(tool, summary)` | C only | Short text after the header ("42 lines", "exit 1"). |

### Todo list

A plan as a checklist. The active step is bold, done ones are struck through.

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_todo_create(parent)` | C only | |
| `int HxTTui_todo_add(todo, text, state)` | C only | `HXTTUI_TODO_PENDING`, `ACTIVE` or `DONE`. Returns the index. |
| `HxTTui_todo_set(todo, index, text)` | C only | |
| `HxTTui_todo_set_state(todo, index, state)` | C only | |
| `HxTTui_todo_clear(todo)` | C only | |

### Completer

A pop-up list for a text area. It shows while the word at the caret starts with `trigger` (`'/'`,
`'@'`...). `at_start` 1: only at the very start of the input (commands); 0: at any word (files).
Create it right **before** its text area. Up/Down pick; Tab, Enter or a click puts the pick in; Esc
closes it. Raises `QUERY` when the typed word changes.

| C | .NET | What it does |
|---|---|---|
| `long HxTTui_completer_create(parent, trigger, at_start)` | `Completer(parent, trigger, atStart)` | |
| `HxTTui_completer_attach(completer, text_area)` | `CompleterAttach(completer, textArea)` | 0 detaches it. |
| `HxTTui_completer_add(completer, label, description)` | `CompleterAdd(completer, label, description = null)` | |
| `HxTTui_completer_add_with_arguments(completer, label, arguments, description)` | `CompleterAdd(completer, label, arguments, description)` | `arguments` ("[focus]") show dimmed after the label and don't go in. |
| `HxTTui_completer_clear(completer)` | `CompleterClear(completer)` | |
| `HxTTui_completer_set_choices(completer, label, choices)` | `CompleterChoices(completer, label, IEnumerable<string>)` | The values of `label`'s first argument, one per line in C. |
| `HxTTui_completer_set_submit(completer, enabled)` | `CompleterSubmits(completer, bool)` | Enter puts the pick in and submits at once (commands). |

## Events

`HxTTuiEvent` (C) and `UiEvent` (.NET):

| Field | .NET | Meaning |
|---|---|---|
| `type` | `Type` | `HxTTuiEventType` / `EventType`. |
| `handle` | `Handle` | The widget for widget events; the focused panel for keys; the panel under the mouse for clicks. 0 when none. |
| `key` | `Key` | `KEY`: a code point or an `HxTTuiKey`. `MOUSE`: `HxTTuiMouseButton` flags. |
| `modifiers` | `Modifiers` | `HXTTUI_MOD_SHIFT` (1), `ALT` (2), `CTRL` (4). |
| `x`, `y` | C only | `MOUSE`: the cell, from the top-left. |
| `width`, `height` | C only | `RESIZE`: the new size. |
| `text` | `Text` | UTF-8, valid only during the callback. `NULL` / `null` when unused. |
| `mouse_action` | C only | `PRESS`, `RELEASE`, `DRAG` (moved with a button held), `WHEEL`. |
| `index` | `Index` | `SELECT`/`ACTIVATE`: the item. `TOGGLE`, `FOCUS`: 1 or 0. -1 otherwise. |

| Event | From | `text` / `index` |
|---|---|---|
| `KEY` | a key no widget used | |
| `MOUSE` | a click, drag or wheel no widget used | |
| `RESIZE` | the terminal | |
| `CLOSE` | the terminal window closed | |
| `SUBMIT` | text box, text area (Enter), form | the text; for a form, the recap |
| `SELECT` | list, tabs, choice | `index`: the item or option |
| `ACTIVATE` | list, buttons | `index`: the item |
| `PASTE` | a paste no widget took, or one a text area folds | the text, newlines as `\n` |
| `COPY` | Ctrl+C or a right click on marked or selected text | the copied text, already on the clipboard |
| `TOGGLE` | expander, tool card | `index`: 1 open, 0 closed |
| `CANCEL` | form | |
| `LINK` | a clicked link in a text view | the URL; opening it is up to you |
| `QUERY` | completer | the typed word, without its trigger |
| `CHANGE` | text area (typing or a paste) | the whole content |
| `FOCUS` | the terminal window | `index`: 1 got the focus, 0 lost it |

### Keys

`HxTTuiKey`: `UP`, `DOWN`, `LEFT`, `RIGHT`, `HOME`, `END`, `PAGE_UP`, `PAGE_DOWN`, `INSERT`,
`DELETE`, `F1` to `F12`. They start at `0x110000`, above Unicode. Control chars come as themselves:
Ctrl+C is `0x03`, Esc `0x1B`, Tab `\t`.

.NET has a few in `Keys` (`CtrlC`, `Esc`, `Up`, `Down`, `Tab`, `Shift`, `Alt`, `Ctrl`) and helpers
for keys terminals send in two ways (`Keys.IsPaste`, `Keys.IsCtrlB`, `Keys.IsCtrlS`).
