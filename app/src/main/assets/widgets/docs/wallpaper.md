# An animated wallpaper

Part of the widget docs: README.md, one folder up, comes first, and paths here are from the widgets folder.

Home's background is a picture, the theme's or one of your own (`background` in the style file). A
`wallpaper "…" { }` file (owl 31) draws over that picture and behind everything else on home: the tiles, the
faces, the strip and the prompt bar. The launcher shows the one named `wallpaper.owl`; there is none until that
file exists, and Settings › style › animated wallpaper (`home.animated-wallpaper` in the style file) turns it
off without removing the file. `examples/wallpaper-rain` is a digital rain: move it up into this folder as
`wallpaper.owl` to use it.

```owl
wallpaper "glow" {
  meta { owl: 31 }
  fps: 15
  Canvas {
    fill: true
    circle(screenWidth / 2 + sin(time / 3) * 80, screenHeight / 3, 160, fill: alpha(accent, 0.12))
  }
}
```

The file is the whole screen, edge to edge under the system bars: `screenWidth` and `screenHeight` are its size in
dp. Its nodes are drawn like a screen's, so a `Canvas { fill: true }` or a `Shader { fill: true }` is the usual
wallpaper, and sources, `state`, `let`, `every` and `at` work as in any file. Whatever it doesn't paint shows the
background picture, so a wallpaper can be a few moving things over a picture, or cover it with a `Box` of its own.

What a wallpaper doesn't have:

- **No touch.** It is behind home's pages, so no tap or drag reaches it: handlers (`onTap`, `onDrag` and the rest)
  are an error, at the top of the file and on its nodes, and so are `screen { }` and `Terminal`. `Browser` belongs
  on a tile or a face.
- **No properties but `fps`.** The launcher places and sizes it. `fps` is the frames a second a `time` animation
  needs, as on a widget (docs/declarations.md): a wallpaper is drawn the whole time home shows, so ask for as few as
  the motion needs. 15 to 20 is plenty for drifting shapes and falling glyphs; 60 costs battery all day.

The launcher holds a wallpaper still, on the frame it had, while home is covered (the drawer open, an app's or a
widget's screen over it) and while the phone is in battery saver, and stops it when home isn't showing. Like any
file, one that draws slowly animates at half rate, and the limits of a screen apply (1000 nodes, 4000 drawing calls
a frame). A `Shader` needs Android 13, where a Canvas draws on every phone.

Three things stay with the background picture, not the wallpaper: frost (`frost: true` and `widgets.frost` blur
the picture, so glass doesn't show the wallpaper's motion behind it), the colors Android takes from the wallpaper
for the rest of the phone, and what other apps and the lock screen show when the launcher is also the phone's live
wallpaper. Pick a picture that goes with the animation: a dark one under bright moving things.

`owl-check wallpaper.owl` draws the wallpaper alone, on the theme's background color, at the phone's size. A face
draws on the wallpaper too: one with a `background:` of its own covers it.
