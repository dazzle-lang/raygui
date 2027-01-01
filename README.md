# raygui for Dazzle

[raygui](https://github.com/raysan5/raygui) 5.0 for [Dazzle](https://github.com/dazzle-lang/Dazzle),
over the [raylib binding](https://github.com/dazzle-lang/raylib): `gui::button` calls the
header's `GuiButton`, takes an `rl::Rectangle`, and each function's doc comment names the
one it calls and its C declaration.

```toml
[dependencies]
rl  = { git = "https://github.com/dazzle-lang/raylib", version = "0.6.0" }
gui = { git = "https://github.com/dazzle-lang/raygui", version = "0.6.0" }
std = { open = true }
```

0.6.0 needs Dazzle 0.7, as raylib's binding 0.6.0 does, which until its release is a `dz` built
from Dazzle's `master`. On Dazzle 0.6, use `version = "0.5.0"`, over raylib's binding 0.5.1; on
0.5.0, 0.3.3, over raylib's binding 0.3.3; on 0.4.1, 0.2.0. A program names the version of raylib's binding
that this one is built over, since a program has one of each module.

```dz
struct App {
    pub window: rl::Window
    pub save:   String
    pub clicks: i32 = 0
    pub loud:   bool = false
    pub volume: f32 = 0.5
}

on start() !-> App {
    let mut window = rl::Window::open(400, 200, "Dazzle + raygui") or return
    window.set_target_fps(60)
    gui::set_default_style(.TEXT_SIZE, 20)
    return App{ window: window, save: gui::icon_text(.FILE_SAVE, "Save") }
}

on tick(app: &mut App) -> Flow {
    if app.window.should_close() {
        return .Stop
    }
    let d = app.window.begin_drawing()
    d.clear_background(.RAYWHITE)
    if gui::button(rl::Rectangle{ x: 20, y: 20, width: 120, height: 30 }, app.save.as_cstr()) == .PRESSED {
        app.clicks += 1
    }
    gui::check_box(rl::Rectangle{ x: 20, y: 70, width: 20, height: 20 }, "Loud", &mut app.loud)
    gui::slider_bar(rl::Rectangle{ x: 80, y: 110, width: 200, height: 20 }, "Volume", "", &mut app.volume, 0, 1)
    d.draw_text(format!("{} clicks", app.clicks), 160, 26, 20, .DARKGRAY)
    return .Continue
}
```

## What 0.6.0 changed

It is built over raylib's binding 0.6.0, for Dazzle 0.7, where a program starts at `on start` and
its frames are `on tick`: the program above is written so. raygui itself is as it was.

## What 0.5.0 changed

It is built over raylib's binding 0.5.1. `load_style` and `load_style_from_memory` return a
`bool`: a style is checked before raygui reads it, and one raygui cannot read changes nothing
and is `false`, as `load_icons` says it, where raygui read and wrote past its tables. raygui
is given the open window's font, so a text measures the same in a second window as in the
first; loading a style after a window has closed panics.

## What 0.4.0 changed

It is built over raylib's binding 0.5.0, which owns what raylib hands out: the window is a
value, `rl::Window::open(…)`, drawing happens in the frame it begins, and raygui's controls
draw into that frame as they did between `begin_drawing` and `end_drawing`. raylib's
binding's vectors, matrix and quaternion are `std`'s `Vec2`, `Vec3`, `Vec4`, `Mat4` and
`Quat`, so `scroll_panel` and `grid` take a `&mut Vec2`, and `color_picker_hsv` and
`color_panel_hsv` a `&mut Vec3`, where they took raylib's `Vector2` and `Vector3`.
`load_icons` takes its path as a `&str`, as raylib's binding takes a path.

## What 0.3.3 changed

It is built over raylib's binding 0.3.3, which binds rlgl, raymath and rcamera and reaches
every field of raylib's structs. raygui itself is as it was.

## What 0.3.2 changed

The side a scroll bar is on is a `ScrollBarSide`, set by `set_scroll_bar_side(.LEFT)` and read
by `get_scroll_bar_side()`, in place of 0.3.1's `SCROLLBAR_LEFT_SIDE` and
`SCROLLBAR_RIGHT_SIDE` constants.

## What 0.3.1 changed

raygui's enums are this binding's own, so each has `name()`, `from_value` and `variants()`
(Dazzle's spec §7.4), and the module exports nothing of raygui's header: `gui::` is only
what this binding declares.

- **The enums drop raygui's `Gui`**, which `gui::` says, and **each variant the prefix every
  variant of its enum shares**: `gui::State::DISABLED` was `GuiState::STATE_DISABLED`, and
  `gui::TextAlignment::CENTER` was `TEXT_ALIGN_CENTER`. They are `Result`, `State`,
  `TextAlignment`, `TextAlignmentVertical`, `TextWrapMode`, `Control`, `ControlProperty`,
  `DefaultProperty`, a `…Property` for each control that has its own (`ToggleProperty`,
  `SliderProperty`, `ProgressBarProperty`, `ScrollBarProperty`, `CheckBoxProperty`,
  `ComboBoxProperty`, `DropdownBoxProperty`, `TextBoxProperty`, `ValueBoxProperty`,
  `TabBarProperty`, `ListViewProperty`, `ColorPickerProperty`), and `Icon`, raygui's
  `GuiIconName`. Three names are written by hand: `Icon::ONE_UP` (`ICON_1UP`, as a name
  cannot start with a digit), and the lone variants `CheckBoxProperty::PADDING`
  (`CHECK_PADDING`) and `TextBoxProperty::READONLY` (`TEXT_READONLY`). Where the enum is
  wanted, a variant is written `.DISABLED`.
- **A style's property is an enum, for the control that has it**, so every call is one raygui
  can make, and none is checked at run time any more. `set_style(control, property, value)`
  and `get_style` take the properties every control has; each control's own have a pair of
  their own, the control fixed: `set_default_style`, `set_toggle_style`, `set_slider_style`,
  `set_progress_bar_style`, `set_scroll_bar_style`, `set_check_box_style`,
  `set_combo_box_style`, `set_dropdown_box_style`, `set_text_box_style`,
  `set_value_box_style`, `set_tab_bar_style`, `set_list_view_style` and
  `set_color_picker_style`, each with its `get_…`. A property whose value is an enum is set
  and read as it: `set_text_alignment(control, …)`, `set_text_alignment_vertical`,
  `set_text_wrap_mode` and `set_scroll_bar_side`, with their getters.

  ```dz
  gui::set_style(.BUTTON, .BORDER_WIDTH, 3)
  gui::set_default_style(.TEXT_SIZE, 20)
  gui::set_toggle_style(.PADDING, 8)
  gui::set_scroll_bar_side(.LEFT)
  gui::set_text_alignment(.LABEL, .CENTER)
  gui::set_text_wrap_mode(.WORD)
  if gui::get_text_alignment(.LABEL) == .CENTER { … }
  ```
- **An icon is an `Icon`**: `draw_icon(.HEART, x, y, 2, .RED)` and
  `icon_text(.FILE_SAVE, "Save")`. A loaded icon set's slots that no `Icon` names are
  `draw_icon_id(300, …)`, which panics on a slot past raygui's 512, and
  `icon_text_id(300, "Mine")`.
- **Every control returns a `Result`**, since raygui 5.0's controls return nothing else:
  `.NONE`, `.PRESSED` (a button, a box clicked into or out of, a message box's button),
  `.CHANGED` (a value, a check box, an active item), or `.TAB_CLOSE` (a tab bar).

  ```dz
  if gui::button(bounds, "Save") == .PRESSED { … }
  if gui::check_box(bounds, "Loud", &mut loud) == .CHANGED { … }
  ```
- **raygui's version is `gui::RAYGUI_VERSION`**, and its parts `RAYGUI_VERSION_MAJOR`,
  `_MINOR` and `_PATCH`, written here with raygui's values. `GUI_BUTTON_DOWN` and the other
  input macros are gone: they let a C build replace raygui's input, and are nothing a program
  calls.

raygui is one header. `dz build` fetches it, and this module, at the commits your project's
`dazzle.lock` pins, and compiles it once against the raylib the raylib binding builds (its
recipe `uses = ["raylib"]`), for every system raylib's binding builds for.

## What is reviewed

`dz bind` wrote the first draft from `raygui.h`, over the raylib binding (Dazzle's spec
§15.2): raylib's own declarations, which `raygui.h` includes, are that binding's, so they
are not here, and raygui's functions take its types, `rl::Rectangle` and `rl::Color`. What a
person has reviewed since, against raygui 5.0's source:

- **Every control's state is a `&mut`**: `gui::check_box(…, &mut checked)`,
  `gui::slider(…, &mut value, 0, 1)`, `gui::color_picker(…, &mut color)`. raygui reads and
  writes one value through each pointer during the call and keeps none.
- **Text a control edits is a buffer**, `&mut []i8` for `text_box` and `text_input_box`,
  whose length raygui is given and stays inside; `value_box_float`'s is `&mut [33]i8`, the
  32 characters and a 0 it writes at most.
- **`set_tooltip` takes text that lives as long as the program**, a literal: raygui keeps
  the pointer and draws it with the controls after it.
- **raygui's enums are parameter types where one holds every value raygui takes**:
  `gui::set_state(.DISABLED)`, `gui::set_style(.DEFAULT, .TEXT_PADDING, 4)`,
  `gui::draw_icon(.HEART, …)`, as above.
- **`icon_text` returns a copy**, since raygui writes it into one buffer its next call
  overwrites.
- **What raygui indexes and does not check, this binding checks**, and panics on what would
  reach past it: an icon's slot (`draw_icon_id`), a grid's
  subdivisions, the item a dropdown or a toggle slider shows (kept among its items), and
  text raygui copies into a buffer of its own: a control's items, `"One;Two"`, under 1024
  bytes, each of a toggle group's under 256, and `icon_text`'s under 1019.
- **`load_font(file, size)` gives raygui a font it owns**, as it owns a style's:
  `load_style_default` frees it, so an `rl::Font`, which frees itself, is not taken.
  `font_base_size` is what `GuiGetFont` gives a program.
- **Icons load whole**: `load_icons(file)`, whose path is a `&str` as raylib's binding's
  are, and `load_icons_from_memory(bytes)` give `false`, changing nothing, for a file that
  cannot be read, or what is not a `.rgi` of 16×16 icons or is shorter than its header
  says, which raygui reads unchecked. raygui sizes its table by the file while a text names
  any icon below 512 (`"#300#"`), and its own file holds 256, so it is given the file's icons
  and blank ones after them: one the file lacks draws as nothing.
- **A style loads whole**: `load_style(file)` and `load_style_from_memory(bytes)` give
  `false`, changing nothing, for a file that cannot be read, a binary `.rgs` shorter than it
  says, and a property no control has, each of which raygui takes unchecked. The font a text
  style names, as `load_font`'s, is raylib's to read: load one you made or trust.
- **`list_view_ex` and `tab_bar_ex` take a slice of entries**, `&[]&cstr`, raygui's
  `char **` and its count, which it only reads, and `&mut i32` for the first shown, the one
  chosen and the one under the pointer. A tab bar with no tabs draws nothing and changes
  none of them.
- **Every control needs an open window**, as raylib's drawing does, and panics before
  `rl::Window::open` or after the window closes. A `text_box` too narrow for any text, its
  width no more than its border and padding, is drawn as one not being edited: raygui's
  editing would scroll past the text's end.
- **A font is its window's.** raygui keeps the one it draws with from call to call, and
  `CloseWindow` frees raylib's default one, so in each window raygui is given the font raylib
  has then: load a font or a style with one again. The properties of a style stay. With no
  window open `get_text_width` gives 0, and a style with a font does not load, as no style
  does once a window has closed: that panics.
- **Every control was run** in a window on ordinary, negative, zero, huge and NaN bounds and
  values, and on empty, long, many-item, many-line and icon-naming text.

- **`icons()` is raygui's icon table as it is**, a `const &[][8]u32` of its 512 icons with no
  copy: raygui never frees a table nor writes one, and a load leaves the one before it as it
  was, so a view of it stays valid for the whole program (Dazzle's `static_slice`, D-0176).

Nothing is left under `#[review]`.

## Working on it

`dz check` lists what awaits review, and `dz test` runs the tests. To review a function, answer its `#[review]` question
in the code and remove the attribute.

When raygui has a new release, change the recipe's `version` and run `dz bind native --out .
--strip-prefix Gui` in this folder: what a person wrote is kept, functions the header added go in
`src/added.dz` under review, and those it changed or removed are marked for review again.

## License

MIT, as Dazzle is: see [`LICENSE`](LICENSE). raygui itself is under the zlib license, and
is fetched from [its own repository](https://github.com/raysan5/raygui), not copied here.
