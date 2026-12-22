# tmuxin

tmuxin gives tmux Zellij-style modal key bindings in a single configuration
file. It requires tmux 3.2 or later and runs without Zellij. The bindings
follow the author's Zellij setup.

The key bindings were checked on Linux with tmux 3.2a, 3.3a, 3.4, 3.5a, and
3.8. Mouse clicks and macOS are untested.

## Try it or install it

To try it in a separate tmux server, run this from a checkout.

```sh
tmux -L tmuxin -f ./tmux.conf new-session
```

To install it, back up any existing `~/.tmux.conf` first. The download
overwrites that file.

```sh
curl -fsSL https://raw.githubusercontent.com/myshevchuk/tmuxin/main/tmux.conf -o ~/.tmux.conf
```

Start a fresh tmux server to use the installed configuration. Reloading the
file in a running server can leave bindings from its previous configuration.

Put personal settings and plugins in `~/.tmux.local.conf`. tmuxin reads that
file last if it exists, so its settings override the defaults. There is no
prefix key, so bind plugin commands in a mode's key table, such as `session`.

## Use the modes

A Ctrl shortcut changes the active mode without a tmux prefix key. The line
below the tabs shows the current mode and its key hints. Tabs are tmux windows.

| Key | Mode or action | What it does |
| --- | --- | --- |
| `Ctrl+p` | Pane | Create, focus, and manage panes |
| `Ctrl+t` | Tab | Create, switch between, and manage tabs |
| `Ctrl+n` | Resize | Resize the focused pane |
| `Ctrl+h` | Move | Move the focused pane |
| `Ctrl+s` | Scroll | Read, search, and copy earlier output |
| `Ctrl+o` | Session | Switch sessions, detach, or edit options |
| `Ctrl+b` | Tmux | Use familiar tmux prefix bindings |
| `Ctrl+g` | Locked | Pass the other Ctrl shortcuts to the program in the pane |
| `Ctrl+q` | Quit | End the session after confirmation |

In Pane, Tab, Resize, Move, Session, and Tmux mode, press `Enter`, `Esc`, or
the same Ctrl shortcut again to return to Normal. These modes ignore unbound
keys, and many actions return to Normal automatically. Press `Ctrl+g` again
to unlock.

Scroll uses tmux's copy mode. Press `v` to start selecting, use `h`, `j`,
`k`, or `l` to extend the selection, and press `y` or `Enter` to copy and
leave. Press `Esc` or `Ctrl+s` to leave without copying.

## Use Alt shortcuts

You can use the Alt shortcuts even in Locked mode.

| Key | Action |
| --- | --- |
| `Alt+h` or `Alt+Left` | Focus left, or switch to the previous tab at the left edge |
| `Alt+l` or `Alt+Right` | Focus right, or switch to the next tab at the right edge |
| `Alt+j` or `Alt+Down` | Focus down |
| `Alt+k` or `Alt+Up` | Focus up |
| `Alt+n` | Split the current pane along its longer dimension |
| `Alt+f` | Show or hide a popup with the persistent `scratch` session |
| `Alt+i` / `Alt+o` | Move the current tab left / right |
| `Alt++` or `Alt+=` | Grow the focused pane |
| `Alt+-` | Shrink the focused pane |
| `Alt+[` / `Alt+]` | Cycle backward / forward through tmux's preset layouts |
| `Alt+?` | Open help |

## Find a key

Press `Alt+?` for the built-in help. In Pane, Tab, Resize, Move, Scroll,
Session, or Tmux mode, you can press `?`. Help groups actions by mode using
the descriptions on the bindings. It opens in `less` when available and uses
`more` otherwise.

## Differences from Zellij

- The tabs and mode hints share the tmux status area. Changing
  `status-position` moves both rows together.
- Clients attached to the same session share its mode setting.
- Zellij's stacked panes, pane groups, floating panes, and plugin screens
  are unavailable. The scratch terminal opens in a popup.

### Known quirks

- On tmux 3.4, a `$` in a pane name can appear with a backslash before it.
- For the first few seconds after attaching, pause briefly after pressing
  `Esc`. Otherwise tmux may interpret it and the next key as an Alt shortcut.

## License

[MIT](LICENSE)
