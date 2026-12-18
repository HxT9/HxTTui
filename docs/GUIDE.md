# HxTTui guide

HxTTui draws a full-screen UI in a terminal: panels, text views with markdown, inputs, lists,
pop-ups, and chat-style widgets. It runs on the Windows console and on POSIX terminals (Linux,
macOS), with mouse support, true colors and wide chars (CJK, emoji).

It is a C++ library that exports a **C API** (`HxTTui/HxTTui.h`), so any language can use it.
`HxTTui.Net` is the binding for .NET.

The full list of functions is in [API.md](API.md).

## The main ideas

### The app

`HxTTui_create` takes over the terminal: raw input, the alternate screen, the mouse. It returns
`NULL` when there is no usable console (output redirected, no terminal). `HxTTui_destroy` gives the
terminal back as it was.

`HxTTui_run` blocks. It reads input, hands it to the widgets, calls your callback, and redraws what
changed. It returns when you call `HxTTui_stop`, or when the terminal closes.

### Panels and handles

Everything on screen is a **panel**. Each one has a handle (a `long`). Handles are never reused.

- `HxTTui_root` is the panel that fills the screen.
- Every `*_create` function takes a **parent** and returns the new panel's handle. It returns 0 when
  the parent doesn't exist.
- `HxTTui_panel_destroy` removes a panel and everything under it.

Some panels are plain containers (`HxTTui_panel_create`). The others are widgets: text views, text
boxes, lists, expanders and more.

### Layout

A container lays its children out in a **column** (top to bottom) or a **row** (left to right),
in the order they were created. Each child's size along that direction comes from `HxTTui_set_size`:

| `fixed` | `flex` | Size |
|---|---|---|
| > 0 | any | exactly `fixed` cells |
| `HXTTUI_SIZE_FIT` (-1) | any | as tall as its content (in a column) |
| 0 | > 0 | a share of what's left, by weight |

A typical chat screen is a column: a flexible chat view (`0, 1`), then a prompt that fits its text
(`HXTTUI_SIZE_FIT, 0`), then a one-row status bar (`1, 0`).

`HxTTui_set_max_size` caps a fitted panel. Past the cap, a text view scrolls. `HxTTui_set_shrink`
lets a fitted panel give up rows when the screen is short, so the panels below it stay visible.

A **scroll view** (`HxTTui_scroll_view_create`) is different: it stacks its children, each as tall
as its content, and scrolls them. It sticks to the bottom while the user is there. Use it for a
chat made of messages.

### Events

You get events through one callback (`HxTTui_set_callback`). Widgets use the input they
understand first. You get:

- **Widget events**: `SUBMIT` (Enter in an input), `SELECT` and `ACTIVATE` (lists, buttons),
  `TOGGLE` (expanders), `CHANGE` (typing in a text area), `QUERY` (completers), `LINK` (a clicked
  link), `COPY`, `PASTE`, `CANCEL` (forms). `handle` is the widget.
- **Input no widget used**: `KEY` and `MOUSE`. For a key, `handle` is the focused panel.
- **Screen events**: `RESIZE`, `FOCUS` (the terminal window got or lost the focus), `CLOSE`.

`text` is UTF-8 and is valid **only during the callback**. Copy it if you keep it.

Keys are Unicode code points. Control chars come as themselves (Ctrl+C is `0x03`). Other keys are
`HxTTuiKey` values (`HXTTUI_KEY_UP` and on), above the Unicode range. `modifiers` combines
`HXTTUI_MOD_SHIFT`, `HXTTUI_MOD_ALT` and `HXTTUI_MOD_CTRL`.

Ctrl+C with marked text or a mouse selection copies it (a `COPY` event). With nothing selected, it
reaches you as a key, so you decide what it does (quit, cancel...).

### Focus

Tab and Shift+Tab move the focus between focusable panels. Inputs, lists and choices are
focusable. Plain panels, spinners and messages are not.

- `HxTTui_set_focus` / `HxTTui_get_focus` move it and read it.
- `HxTTui_set_modal` keeps the focus inside one panel while it's shown (a question that waits for
  an answer). Pass 0 to clear it.

### Threads

The UI is **single-threaded**. Call every function from the thread that runs `HxTTui_run`, or
before `HxTTui_run` starts. There are two exceptions:

- `HxTTui_stop` is safe from any thread.
- `HxTTui_post` runs a callback on the UI thread. Use it to update the screen from a worker, for
  example to stream text as it arrives.

Posts still queued when the app is destroyed run first, so the memory you hand them is freed.

### Text

- A **text view** shows read-only text. It follows new output (`HxTTui_text_follow_tail`).
  `HxTTui_append_text` adds to it, and `HxTTui_append_styled_text` adds colors and attributes
  (bold, italic, underline, dim, strike, reverse).
- `HxTTui_set_markdown` renders the view as markdown: headings, code blocks with colors for common
  languages, lists, task boxes, quotes, tables and links.
- `HxTTui_set_diff` shows a unified diff with line numbers and colors.
- The mouse selects text in a view. Ctrl+C or a right click copies it.

### Colors and theme

Colors are `0xRRGGBB`, or `HXTTUI_COLOR_DEFAULT` (-1) for the terminal's own color.

The **theme** holds the colors widgets draw with: borders, selection, code, markdown and more
(`HxTTuiThemeColor`). Change one with `HxTTui_set_theme_color`, or go back to the built-in colors with
`HxTTui_reset_theme`. The theme is shared by the whole process. Setting `TEXT` and `BACKGROUND`
paints every cell, for a full-screen color scheme.

`HxTTui_set_colors` changes one panel's text and background. `HxTTui_set_effect` animates a
panel's empty cells (stars, snow, rain, fireflies, aurora).

### Telling the user

- `HxTTui_toast` shows a short note in the top-right corner for a while.
- `HxTTui_notify` rings the bell, and/or shows a desktop notification (and flashes the taskbar
  button on Windows), for when the user is looking at another window.
- `HxTTui_set_clipboard` puts text on the clipboard. On Windows it uses the system clipboard.
  Elsewhere it goes through the terminal (OSC 52), so it works over SSH too.

## Hello world in C

A log that fills the screen, and a prompt under it. Enter adds the line to the log. Ctrl+C quits.

```c
#include "HxTTui.h"

static long chat_log, prompt;

static void on_event(const HxTTuiEvent* e, void* user_data)
{
    HxTTuiApp* app = (HxTTuiApp*)user_data;
    if (e->type == HXTTUI_EVENT_SUBMIT && e->handle == prompt) {
        HxTTui_append_text(app, chat_log, e->text);
        HxTTui_append_text(app, chat_log, "\n");
    }
    else if (e->type == HXTTUI_EVENT_KEY && e->key == 0x03)  // Ctrl+C
        HxTTui_stop(app);
}

int main(void)
{
    HxTTuiApp* app = HxTTui_create();
    if (!app)
        return 1;  // no usable console

    long root = HxTTui_root(app);
    chat_log = HxTTui_text_view_create(app, root);
    HxTTui_set_size(app, chat_log, 0, 1);          // takes the free space
    prompt = HxTTui_text_box_create(app, root);
    HxTTui_set_size(app, prompt, 3, 0);            // 3 rows: the border and one line
    HxTTui_set_border(app, prompt, 1);
    HxTTui_set_title(app, prompt, "Say something");
    HxTTui_set_focus(app, prompt);

    HxTTui_set_callback(app, on_event, app);
    HxTTui_run(app);
    HxTTui_destroy(app);
    return 0;
}
```

On Windows, link `HxTTui.lib` and put `HxTTui.dll` next to your program. On Linux and macOS, link
`libHxTTui`.

## Hello world in C#

Reference `HxTTui.Net/HxTTui.Net.csproj`. `HxTTui.dll` is copied to your output with it.

```csharp
using HxTTui;

using Tui? tui = Tui.Create();
if (tui == null)
    return 1; // no usable console

long log = tui.TextView(tui.Root);
tui.SetSize(log, 0, flex: 1);
long prompt = tui.TextBox(tui.Root);
tui.SetSize(prompt, 3);
tui.SetBorder(prompt, true);
tui.SetTitle(prompt, "Say something");
tui.Focus(prompt);

tui.Event += e => {
    if (e.Type == EventType.Submit && e.Handle == prompt)
        tui.AppendText(log, e.Text + "\n");
    else if (e.Type == EventType.Key && e.Key == Keys.CtrlC)
        tui.Stop();
};
tui.Run();
return 0;
```

In .NET:

- `Tui` wraps the app. `Dispose` destroys it.
- `Tui.Post(action)` is `HxTTui_post`: safe from any thread. Posts after `Dispose` are dropped.
- An exception thrown in an event handler or a post can't cross into C. It stops the loop, and
  `Run` throws it again.
- `UiEvent` carries `Type`, `Handle`, `Key`, `Modifiers`, `Text` and `Index`. It has no mouse
  position or size: read them in C if you need them.
- Some C functions have no `Tui` method yet. [API.md](API.md) marks them **C only**. Add the
  binding when you need one (see [CLAUDE.md](../CLAUDE.md)).

## Recipes

### Stream text from a worker thread

```c
typedef struct { long view; char* chunk; } Chunk;

static void append_chunk(HxTTuiApp* app, void* user_data)
{
    Chunk* c = (Chunk*)user_data;
    HxTTui_append_text(app, c->view, c->chunk);
    free(c->chunk);
    free(c);
}

// On the worker thread, for each piece that arrives:
Chunk* c = malloc(sizeof *c);
c->view = view;
c->chunk = strdup(piece);
HxTTui_post(app, append_chunk, c);
```

Never split a UTF-8 sequence between two chunks.

In C#: `tui.Post(() => tui.AppendText(view, piece));`

### A chat

1. A scroll view for the messages, with `HxTTui_scroll_view_set_gap(app, chat, 1)`.
2. For each message, `HxTTui_message_create(app, chat, "You", color)`. A message is a markdown
   text view with a colored bar and a label. Append the reply's text to it as it streams.
3. Panels created under a message stack between its label and its text: a thinking expander
   (`HxTTui_expander_create`), tool cards (`HxTTui_tool_create`), a plan (`HxTTui_todo_create`).
4. Under the chat: a completer, then the text area for the prompt, then a status bar.

### Commands with `/`

1. Create a completer with the trigger `'/'` and `at_start` 1, right **before** the text area.
2. `HxTTui_completer_attach(app, completer, area)`.
3. Add each command with `HxTTui_completer_add` or `HxTTui_completer_add_with_arguments`.
4. `HxTTui_completer_set_submit(app, completer, 1)`: Enter puts the command in and submits it.
5. For a command's argument values, use `HxTTui_completer_set_choices`.

For file names, make another completer with the trigger `'@'` and `at_start` 0. Refill it on each
`QUERY` event.

### Ask a question

- Yes or no: hide the prompt, show a buttons row (`HxTTui_buttons_create`, then
  `HxTTui_list_add` for each label), and wait for `ACTIVATE`. Use `HxTTui_set_modal` so the
  focus stays on it.
- One pick from a list: a choice (`HxTTui_choice_create`), maybe as a dropdown.
- Several questions: a form (`HxTTui_form_create`). It shows one page per question and a recap
  page, then raises `SUBMIT` with the recap or `CANCEL`.

### A picker that filters

A list with `HxTTui_list_set_filterable(app, list, 1)`. Typing filters by "contains". Events
still carry the items' own indexes.

## Build

- **Windows**: open `HxTTui.slnx` in Visual Studio 2022 or later. The DLL goes to
  `x64\<Configuration>\` (x86: `<Configuration>\`), whichever solution builds it.
- **Linux / macOS**: `cmake -S . -B build && cmake --build build`.

`dotnet build` can't build the C++ project. Build the DLL with Visual Studio or MSBuild first. Then
`HxTTui.Net` copies it to the output of every project that references it.

## The demo

`HxTTui_TestConsole` uses most widgets: a chat with streamed markdown, tool cards with a diff, a
plan, commands and files completion, a question form, tabs, a progress bar and a status bar.
Read it as a working example.
