# raygui for Dazzle

[raygui](https://github.com/raysan5/raygui) 5.0 for [Dazzle](https://github.com/dazzle-lang/Dazzle),
over the [raylib binding](https://github.com/dazzle-lang/raylib): `gui::button` calls the
header's `GuiButton`, takes an `rl::Rectangle`, and each function's doc comment names the
one it calls and its C declaration.

```toml
[dependencies]
rl  = { git = "https://github.com/dazzle-lang/raylib", version = "0.2.0" }
gui = { git = "https://github.com/dazzle-lang/raygui", version = "0.2.0" }
std = { open = true }
```

```dz
fn main() {
    rl::init_window(400, 200, "Dazzle + raygui")
    defer rl::close_window()
    rl::set_target_fps(60)

    let mut clicks = 0
    let mut loud = false
    let mut volume: f32 = 0.5
    while !rl::window_should_close() {
        rl::begin_drawing()
        rl::clear_background(rl::RAYWHITE)
        if gui::button(rl::Rectangle{ x: 20, y: 20, width: 120, height: 30 }, "Press") != 0 {
            clicks += 1
        }
        gui::check_box(rl::Rectangle{ x: 20, y: 70, width: 20, height: 20 }, "Loud", &mut loud)
        gui::slider_bar(rl::Rectangle{ x: 80, y: 110, width: 200, height: 20 }, "Volume", "", &mut volume, 0, 1)
        let said = format!("{} clicks", clicks)
        rl::draw_text(said.as_cstr(), 160, 26, 20, rl::DARKGRAY)
        rl::end_drawing()
    }
}
```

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
- **`icon_text` returns a copy**, since raygui writes it into one buffer its next call
  overwrites.
- **What raygui indexes and does not check, this binding checks**, and panics on what would
  reach past it: a style's control and property (`set_style`, `get_style`), the state
  (`set_state`, which every control reads its colors by), an icon (`draw_icon`), a grid's
  subdivisions, the item a dropdown or a toggle slider shows (kept among its items), and
  text raygui copies into a buffer of its own: a control's items, `"One;Two"`, under 1024
  bytes, each of a toggle group's under 256, and `icon_text`'s under 1019.
- **`load_font(file, size)` gives raygui a font it owns**, as it owns a style's:
  `load_style_default` frees it, so an `rl::Font`, which frees itself, is not taken.
  `font_base_size` is what `GuiGetFont` gives a program.

What is not reviewed is still under `#[review]`, and a program that calls it does not
compile. `dz check` in this folder lists every one: `load_icons` and
`load_icons_from_memory`, since raygui then reads the file's icons while a text may name
any of 512, and its own files hold 256; `get_icons`, raygui's own array; and `list_view_ex` and `tab_bar_ex`, which take an array of C strings, where
`list_view` and `tab_bar` take them as one text, `"One;Two;Three"`.

## Working on it

`dz check` lists what awaits review, and `dz test` runs the tests. To review a function, answer its `#[review]` question
in the code and remove the attribute.

When raygui has a new release, change the recipe's `version` and run `dz bind native --out .
--strip-prefix Gui` in this folder: what a person wrote is kept, functions the header added go in
`src/added.dz` under review, and those it changed or removed are marked for review again.

## License

MIT, as Dazzle is: see [`LICENSE`](LICENSE). raygui itself is under the zlib license, and
is fetched from [its own repository](https://github.com/raysan5/raygui), not copied here.
