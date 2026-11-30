# Sunshine Unison

One set of settings for many desktops. Theme, cursor, fonts, accent colour, gaps, animations, keyboard and file-manager behaviour are
set once and written in each program's own format.

## Stacks

A **stack** is a group of programs that share settings. By default there is one, with Hyprland, Plasma and XFCE. Add as many as you like,
for example *Thunar + Plasma* for file behaviour next to *Hyprland + Plasma + XFCE* for the look. When two stacks set the same thing for
the same program, **the higher stack wins**; drag stacks to rank them. The window shows every place where a stack is overruled.

* Only what you switch on is ever written. A fresh installation changes nothing.
* **Review** shows each native value before and after. **Undo** takes the latest apply back. Files are also copied to
  `~/.local/state/sunshine-unison/backups/`.
* *Copy current settings from…* starts a stack from how a program is set up now.

## Three ways to use it

```
sunshine-unison gui                         # the window: drag and drop stacks and programs
sunshine-unison tui                         # the same in a terminal (J/K or mouse drag ranks stacks)
sunshine-unison stack add Files thunar plasma
sunshine-unison stack move Files 1
sunshine-unison set Files files.single_click on
sunshine-unison plan
sunshine-unison apply
sunshine-unison undo
```

## Programs

Shipped: `hyprland`, `plasma`, `xfce` (in the default stack), `thunar`, `gtk`. Not every program has every setting; the window and
`sunshine-unison settings` say which do.

Add a program with one TOML file in `~/.config/sunshine-unison/adapters/`:

```toml
id = "myapp"
name = "My App"
detect = ["myapp"]

[map."appearance.font"]
write = [{ backend = "ini", file = "myapp/config.ini", section = "ui", key = "font" }]
```

Backends: `kconfig`, `xfconf`, `gsettings`, `ini` (files under `~/.config`), `hyprland` and `command` (a program's own apply tool, run
without a shell). Values are checked by type before they reach any file. Adapter files can run commands, so install only ones you trust.

Hyprland settings go to `~/.config/hypr/unison.lua` (or `unison.conf`), loaded after your own configuration by one added line.

## Limits

* Undo cannot restore a value that a command-based setting had no readable earlier value for (the Plasma wallpaper).
* Plasma and XFCE pick up some changes only at the next login.

Tests: `tests/run.sh` (throw-away configuration and fake desktop tools; the window tests drive real mouse events offscreen).
