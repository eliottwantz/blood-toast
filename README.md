# blood-toast

> [!IMPORTANT]
> This moved to [blood-kin](https://github.com/eliottwantz/blood-kin/tree/main/toast), as its package `toast`, with the
> same code. This repository is only here for apps that still get a tag from it.

Toasts for macOS apps written in Blood: small messages in a bottom corner of the window, with a sign, buttons and a ✕.

![An update to download, above a review that's being sent](docs/toasts.png)

- One says that something is done, is going on, or went wrong, with a spinner or a ring that fills if you like.
- They leave after the time it takes to read them, or stay until you take them away. None leaves while the pointer is on
  one of them.
- What's beside them stays clickable, and nothing below them is hidden from screen readers.

The main inspiration for how they look is [Rex](https://www.superlogical.com/rex).

It works with Blood 0.0.27, on Apple silicon and macOS 15 or later.

## In an app

Add it to `package.blood`, and run `blood pkg lock`:

```blood
Dep { name: "toast", source: .Git { url: "https://github.com/eliottwantz/blood-toast.git", tag: "v0.1.1", path: "toast" } }
```

The app keeps the toasts in its state, and has one message for what happens to them:

```blood
namespace app

pub enum Msg {
    Save
    Toast(toast.Event)
}

pub struct State { pub toasts: toast.Toasts<Msg> = toast.Toasts.new<Msg>() }

fn update(mut s: State, move msg: Msg, mut cmds: ui.Cmds<Msg>) {
    match move msg {
        .Save => s.toasts.tell(toast.done("Saved"))
        .Toast(e) => s.toasts.take(e)
    }
    // After every message: it starts the clocks of what's new.
    s.toasts.run(mut cmds) { move e => .Toast(move e) }
}

fn draw(s: State, mut v: ui.View<Msg>) {
    // A stack that fills the window, with the toasts last.
    v.stack("root", ui.Box { h: .Fill }) { mut v =>
        v.button("save", "Save", .Save)
        s.toasts.draw(mut v, toast.Look.dark(), toast.Place {}) { move e => .Toast(move e) }
    }
}

pub fn main() -> u8 {
    provide { std.sys.Host, ui.WindowHost } { ui.app.run("App", 600.0, 400.0, State {}, draw, update) }
}
```

`Msg` has to be cloneable and own what it holds, as messages usually do.

## What to show

`tell` says one thing at a time: `done`, `busy`, `hint` or `bad`, and the next takes its place. `put` shows a toast under
a name of its own, beside the others, until its time is over or you `drop` it:

```blood
s.toasts.put("update", toast.Toast<Msg> {
    sign: .Ring { part: 0.42 }, text: "Downloading 2.0.0", note: "42%"
    stay: .Always
    close: toast.action("Stop the download", .Stop)
})
```

- `act` is the button that stands out, and `more` the quiet one. They send your message, and don't take the toast away.
- `close` is what the ✕ does, and what it's called when the pointer rests on it. Without one, it takes the toast away.
- Those with `stay: .Always` are above the ones that leave. At most five that leave are up: the oldest makes room.

`Look` has the colors: start from `Look.dark()` or `Look.light()`, or fill it from your theme. `Place` has the side
(`.Left`, `.Center` or `.Right`), the distance from the edges, and how wide a text gets before it wraps. They're always at
the bottom.

## Working on it

With [mise](https://mise.jdx.dev): `mise run check`, `mise run test`, `mise run demo` for a window with every kind of
toast, and `mise run shots` to draw them to `build/shots`.

MIT.
