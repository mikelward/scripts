---
title: macOS desktop setup
---

# macOS desktop setup

How the KDE/Krohnkite setup in `setup-kde` is reproduced on macOS by
`setup-macos`, what carries over, what doesn't, and why Amethyst was chosen
over the alternatives. tide for macOS, tide's tiling on Hammerspoon, has since
replaced it as the default (see [tide for macOS, the default](#tide-for-macos-the-default));
`--wm amethyst` still sets up Amethyst, which most of this file describes.

The window manager config itself lives in the `conf` repo as `amethyst.yml`,
which `confinst` symlinks to `~/.amethyst.yml`. This file covers the setup
around it.

For why Amethyst rather than yabai or AeroSpace, skip to the
[window manager evaluation](#window-manager-evaluation) at the end.

## Contents

- [Running it](#running-it)
  - [Full bootstrap](#full-bootstrap)
  - [Desktop configuration on its own](#desktop-configuration-on-its-own)
  - [What `setup-macos` requires](#what-setup-macos-requires)
  - [Install backends for Amethyst](#install-backends-for-amethyst)
  - [tide for macOS, the default](#tide-for-macos-the-default)
- [Do these by hand first](#do-these-by-hand-first)
  - [And afterwards](#and-afterwards)
- [Key mapping](#key-mapping)
  - [Modifier rotation](#modifier-rotation)
  - [The one binding the rotation inverts](#the-one-binding-the-rotation-inverts)
- [How desktop switching works](#how-desktop-switching-works)
  - [Reliability](#reliability)
- [What doesn't carry over](#what-doesnt-carry-over)
- [Troubleshooting](#troubleshooting)
- [Window manager evaluation](#window-manager-evaluation)
  - [Focus follows mouse](#focus-follows-mouse)
  - [Layout model](#layout-model)
  - [Amethyst](#amethyst)
  - [yabai](#yabai)
  - [AeroSpace](#aerospace)
  - [Recommendation: Amethyst](#recommendation-amethyst)

## Running it

There are two entry points. `setup` is the full machine bootstrap and calls
`setup-macos` at the end; `setup-macos` is the desktop configuration on its
own and is safe to run directly.

### Full bootstrap

```sh
setup
```

On macOS this installs Homebrew if it's missing, then, by category:

| Category | Examples |
| --- | --- |
| Core CLI packages | ripgrep, shellcheck, p7zip, atool; git, python3, vim, zsh, curl and unzip are macOS's own |
| Directory jumping | zoxide |
| Node toolchain | node, typescript (skip with `--no-npm`; an Intel Mac gets them from conda-forge via `homepkg`, as Homebrew would compile them) |
| Android CLI tools | android-platform-tools (adb, fastboot) |
| Graphical apps | kitty, iTerm2 (skip with `--no-gui`); `setup-macos` installs Hammerspoon for tide for macOS, or Amethyst with `--wm amethyst` |
| Heavyweight extras | helix, jj, nushell (`--minimal` skips, `--brew` / `--release` picks the source) |
| Dotfiles | clones the `conf` repo and symlinks it via `confinst`, then clones `vcs` into `conf/vcs` and builds it for the prompt |

Then it hands off to `setup-macos` for the desktop configuration described in
this file.

If Santa is in Lockdown mode (`santactl status` says `Mode | Lockdown`), each
new version of a command-line tool needs an administrator's approval, so
`setup` warns once and skips them: Homebrew's formulae (the core packages,
zoxide, lf, node and the extras) and everything it would download into
`~/.local` (the extras' releases, atuin, carapace, the `homepkg` tools, `uv`
and fnm). Santa allows signed apps by their developer, so Homebrew and the
casks (kitty, iTerm2, android-platform-tools) still install, and the weekly
pass runs `brew upgrade --cask` instead of `brew upgrade`. `setup-macos`
changes nothing: Hammerspoon, Karabiner-Elements, LinearMouse, Amethyst,
blueutil and the DDC tool change rarely and have no good stand-ins, so they
install as usual. Without Go from Homebrew, `vcs` isn't built either.

A re-run installs what's missing and leaves what's installed at its version,
since a managed Mac can need each new version of a binary approved before it
runs. Once a week, or the first time, it also runs `brew update` and `brew
upgrade` and upgrades the release binaries, the `homepkg` tools and `uv`;
`~/.local/state/setup/last-upgrade` records the last pass that didn't fail.
`setup-macos` on its own upgrades nothing. tide for macOS's checkout is config, so
it's pulled on every run.

`setup` flags that matter here:

| Flag | Effect |
| --- | --- |
| `--no-gui` | Skip graphical packages *and* the whole desktop configuration |
| `--no-install` | Configure only; install nothing. Forwarded to `setup-macos` |
| `--ignore-errors` | Keep going past failures. Forwarded to `setup-macos` |
| `--minimal` / `--full` | Skip or force the heavyweight extras |
| `--brew` / `--release` | Take the extras from Homebrew bottles, or from GitHub releases into `~/.local` via `homepkg` |
| `--no-root` | Unprivileged install; CLI tools come from conda-forge via `homepkg` instead |
| `--no-npm` | Skip node and tsc |
| `--upgrade` | Upgrade installed packages now, even if they were upgraded less than a week ago |
| `--no-upgrade` | Don't upgrade installed packages this run, even if a week has passed; the next run catches up |

`--no-sudo` and `--no-root` change little on macOS. Homebrew never wants sudo
and installing Amethyst needs write access to an Applications directory rather
than privilege. The exceptions are Karabiner, whose cask is backed by a `.pkg`,
so Homebrew hands it to the system installer, which asks for an administrator
password; the hostname on the lock screen; and keeping a desktop Mac awake
(below). Under `--no-sudo` the last two are listed as optional steps at the end.

On a Mac with no battery, such as a Mac mini, `setup-macos` stops it sleeping
while plugged in and has it start up again after a power cut. With tide, the
first is tide's "Stay awake when plugged in", turned on in
`~/.config/tide/awake.local.json` where there's no file yet, and the second is
`sudo pmset -c autorestart 1`; without tide, both are `sudo pmset -c sleep 0
autorestart 1`. The displays still sleep on macOS's timer. Asleep, a
Mac can't be reached from elsewhere, and it misses a keyboard and mouse that
come back while it sleeps, as they do when a monitor's KVM switches back to it.
A laptop keeps macOS's settings.

The default is to try anyway. If you have admin rights you'll get the usual
password prompt; if you don't, the install fails, the run warns and carries on,
and everything except the Karabiner rules (Ctrl+Tab, and the Ctrl and Win arrow
keys) still applies. Pass `--no-sudo` only if
you want to skip the attempt outright — `setup` promises that flag never
prompts or stalls, so it has to skip rather than try.

### Desktop configuration on its own

```sh
setup-macos
```

With Amethyst, the run opens with the step to do by hand first, creating nine
Spaces, then waits for Enter; tide has nothing to do first. It ends with a
numbered list of what's left for you: Accessibility, Karabiner's setup,
LinearMouse and logging out. Its own output is a line per step.

| Flag | Effect |
| --- | --- |
| `--no-install` | Configure whatever tide for macOS (or Amethyst) is already there; don't install |
| `--ignore-errors` | Keep going past failures instead of aborting on the first |
| `--yes` | Skip the preflight pause |
| `--no-sudo` | Skip anything needing administrator rights — only Karabiner's installer does |
| `--wm tide\|amethyst` | The tiling window manager; `tide` by default. See [tide for macOS, the default](#tide-for-macos-the-default) |
| `--help` | Usage |

`setup` forwards `--no-install`, `--no-sudo` and `--ignore-errors` when it
dispatches here, but not `--wm`, so a plain `setup` sets up tide for macOS. For
Amethyst, run `setup-macos --wm amethyst` again after `setup`. `--wm timo`,
tide for macOS's old name, still works. The
preflight pause is skipped automatically when stdin isn't a terminal, so an
unattended bootstrap doesn't block on an Enter that can never arrive.

### What `setup-macos` requires

It's standalone: it doesn't need `setup` to have run, doesn't need root, and
degrades with a warning rather than failing when an optional piece is absent.

**Hard requirements**, checked up front so running it on the wrong OS says so
instead of failing several steps in:

- `defaults` and `hidutil` — i.e. macOS.

**Optional, each with a stated fallback:**

| Missing | Consequence |
| --- | --- |
| `brew` and no staged bundle | Amethyst isn't installed; the tiling settings have no effect until it is |
| `activateSettings` | Shortcuts are written but need a logout to take effect |
| `launchctl` | The modifier remap applies at next login rather than now |
| `pbs` | Launch shortcuts need a logout to register |
| `killall` / `pgrep` | Finder, the Dock and SystemUIServer (the screenshot settings) need a manual restart or a logout |
| Launcher helpers | Those launch shortcuts are skipped; the rest are configured |
| `~/.amethyst.yml` | Warns; Amethyst runs with its own defaults instead of this setup's layouts and keybindings |

The launcher helpers (`browser1`, `browser2`, `terminal`,
`terminal_on_workstation`, `music`) are found on `PATH` or beside the script,
so running out of a fresh clone works before anything is on `PATH`.

`~/.amethyst.yml` is symlinked out of the `conf` repo by `confinst`. Without
the `conf` repo cloned, everything else still applies — only the window
manager's own layouts and keybindings are missing.

### Install backends for Amethyst

`setup-macos` tries these in order:

1. **Homebrew** — `brew install --cask amethyst`. The normal path.
2. **Staged bundle** — offline. Run `brew fetch --cask amethyst` on a
   connected machine and drop the zip at `$AMETHYST_BUNDLE`, `./amethyst.zip`,
   or `~/amethyst.zip`. It's unpacked to `/Applications`, falling back to
   `~/Applications` when that isn't writable, with the quarantine attribute
   cleared.

There's no third backend. If Amethyst is already installed in either location,
both are skipped.

### tide for macOS, the default

`setup-macos` sets up [tide for macOS](https://github.com/mikelward/tidemo) unless
`--wm amethyst` says otherwise: a Hammerspoon config with tide's tiling, named
workspaces done by minimizing windows rather than with Spaces, focus follows
mouse, and a launcher. tide installs itself, with its own
`install/tide-setup`; the run gets its checkout, runs that, then adds this
setup's own choices:

- **tide's installer.** It installs Hammerspoon, `blueutil` and the DDC
  tool from Homebrew, copies tide into `~/.hammerspoon/tide`, writes
  `~/.hammerspoon/init.lua` where there's none, frees the keys tide takes
  from macOS (Spotlight on Control+Option+Shift+Space, reached via physical
  Alt+Space through tide's Karabiner rule, with the previous-input-source key
  off so Control+Space stays free for terminals and apps; Switch to Desktop
  1–9, move-a-Space, Mission Control and App Exposé off at their stock keys),
  keeps the menu bar shown, and warns about Amethyst and Rectangle. Its
  README and `SPEC.md` (§7.3) say more. The run passes on `--no-install`,
  `--no-sudo`, `--ignore-errors` and `--verbose`; the installer's warnings join the
  run's, and its Accessibility and log-out steps join the list at the end.
- **Mission Control.** tide for macOS uses one Space per display, so there's no
  nine-Spaces step; extra Spaces can be removed in Mission Control.
- **macOS's own settings are tide's.** The run writes its choices to tide's
  `~/.config/tide/macos.json`, and tide applies them as the file changes
  (Tide Settings › macOS; tide for macOS SPEC.md §15): Finder's hidden files,
  path bar, extensions and animations; screenshots to
  `~/Pictures/Screenshots` with no thumbnail; the Spaces order pinned; the
  hot corners and Mission Control's swipes off for tide's overview; Stage
  Manager, Sequoia's edge and Option-drag tiling and click-wallpaper-to-show-desktop
  off; windows that don't animate; expanded dialogs that save to disk;
  no typing corrections; and light font smoothing. A change made in Tide
  Settings goes to `macos.local.json`, which the run leaves alone. With
  `--wm amethyst`, the run writes these with `defaults` itself, as before,
  less the tide-only ones.
- **The checkout.** tide for macOS is cloned to `$TIDEMO_DIR` (default
  `~/tidemo`) if it isn't there. An existing checkout is pulled first,
  fast-forward only, as `setup` pulls tide, so a plain `setup` keeps it
  current. One with commits of its own, or changes a pull would overwrite,
  is installed as it stands, with a warning. `--no-install` skips the clone
  and the pull. A checkout from before tide had its installer gets a
  warning to pull it.
- **Renamed from tilemo and timo.** A `~/tilemo` or `~/timo` checkout an
  earlier run cloned is used when there's no `~/tidemo`, rather than cloning
  a second copy, and `$TILEMO_DIR` and `$TIMO_DIR` are still read when
  `$TIDEMO_DIR` isn't set. `--wm tilemo` and `--wm timo` still mean tide.
- **Super.** The run passes tide's installer `--super win`, so tide's own
  Karabiner rule makes the physical Win key tide's Super
  (Ctrl+Option+Command): the rotation makes Win into Option, which the rule
  takes over. The installer copies the rule into Karabiner's folder, and
  tide turns it on. Karabiner is installed first, by this run, so its
  setup steps are listed once.

Hammerspoon then needs Accessibility access granted by hand, as Amethyst does.
Hammerspoon and tide for macOS are free and open source, and nothing here touches the
network after the install. If Hammerspoon is missing or not granted
Accessibility, nothing tiles and the workspace keys do nothing; the rest of the
setup still applies.

## Do these by hand first

**Create nine Spaces** in Mission Control: open it (`open -a 'Mission
Control'`), then click `+` at the top right until there are nine. There is no API that creates a Space — not for this script, not for
any window manager. macOS accepts a "switch to desktop 7" binding whether or
not desktop 7 exists, and the key simply does nothing when it doesn't. The
script counts the Spaces afterwards and names which of `Option+1..9` are dead,
but it can't fix it for you.

With "Displays have separate Spaces" enabled, each display needs its own nine
— the numbering is per display, so five Spaces on each of two displays leaves
`Option+6..9` dead on both. The count is reported per display for that reason.

**System Settings is quit for you.** It holds the keyboard shortcut registry
in memory while open and can flush its cached copy back over the script's
writes when it closes, silently reverting them. So the run quits it before
writing the shortcuts, and says so if it won't go.

### And afterwards

The run ends with a numbered list of what's left for you, printed last so it
doesn't scroll away under the run's own output, with where to click for each.
Most of it can only be done *after* the run: on a first run the apps aren't
installed yet, so there's nothing to grant a permission to. What's on it:

**Accessibility for Amethyst**, or for Hammerspoon with `--wm tide`: System
Settings > Privacy & Security > Accessibility, turn it on, or click `+` to add
it if it isn't listed. Amethyst moves and resizes windows through the
Accessibility API and is completely inert without it — it will run, show its
menu bar icon, and tile nothing. tide for macOS needs Hammerspoon's Reload Config
after, to start again with it.

**Karabiner-Elements' setup.** Its own Setup page, in its sidebar, lists what
it needs allowed — its driver extension, background services, input capture
— each with a button that opens the System Settings page for it.

**Karabiner's rules.** With tide for macOS, the default, there's nothing to do: tide for macOS
turns conf's rules on itself, editing `karabiner.json`, keeps Karabiner's
copies up to date with conf, and has each On or Off under Keyboard in tide's
settings. Karabiner's Devices page needs Modify events turned on for each
mouse and trackpad, for tide for macOS's Win+click and Win+drag.

With `--wm amethyst`: in Karabiner-Elements, Complex Modifications, then **Add
predefined rule** — not "Add your own rule", which opens an editor. Each of
conf's rules is listed under its file's title, such as "PC keyboard Ctrl+Tab",
with an Enable button; the box at the top filters the list. The run names each
rule and the order to enable them in (see [The one binding the rotation
inverts](#the-one-binding-the-rotation-inverts)).

**LinearMouse's Accessibility, and its Start at login**, from its menu bar
icon.
macOS can't say how far a mouse wheel notch scrolls (System Settings' speed
only changes the acceleration), so a notch barely moves a page. The run
installs LinearMouse (free, open source), writes
`~/.config/linearmouse/linearmouse.json` with nine lines a notch for a mouse
and nothing for a trackpad, and starts it. LinearMouse reads
`~/Library/Application Support/linearmouse/linearmouse.json` instead when
that exists, so that one is written then. The config is written only when
there's none, or only the empty one LinearMouse makes as it first starts:
LinearMouse rewrites it whenever its settings change, so its Scrolling
settings are where to tune the number. Without LinearMouse, or without the
permission, the wheel scrolls as stock macOS does: a line or so a notch,
faster as you spin it. With `--wm tide`, tide's settings window has a
LinearMouse settings button under Mouse, and tide for macOS says when LinearMouse
isn't installed or isn't running.

## Key mapping

Both columns are the **physical keys you press** on a PC keyboard — not the
modifier macOS receives. That distinction matters here, because the rotation
below means the two are never the same thing: pressing `Win` sends Option,
pressing `Ctrl` sends Command.

Reading it this way is also the point of the whole arrangement. The columns
match on all but two rows, which is the muscle memory being preserved.

| Action | Linux (KDE) | macOS | Provided by |
| --- | --- | --- | --- |
| Switch to desktop 1–9 | `Win+1`…`9` | `Win+1`…`9` | symbolichotkeys (IDs 118–126) |
| Move window to desktop 1–9 | `Win+Shift+1`…`9` | **`Win+Alt+1`…`9`** | Amethyst `throw-space-N` |
| Switch to adjacent desktop | `Win+Left`/`Right` | `Win+Left`/`Right` ‡ | Karabiner rule + symbolichotkeys (IDs 79, 81) |
| Move window to adjacent desktop | `Win+Shift+Left`/`Right` | `Win+Shift+Left`/`Right` ‡ | Karabiner rule + Amethyst `throw-space-left`/`right` |
| Grow main pane | `Win+\` | `Win+\` | Amethyst `expand-main` |
| Shrink main pane | `Win+/` | `Win+/` | Amethyst `shrink-main` |
| Monocle / fullscreen layout | ``Win+` ``, `Win+O` | ``Win+` `` | Amethyst `select-fullscreen-layout` (one key per command, so no `Win+O`) |
| Previous layout | `Win+,` | `Win+,` | Amethyst `cycle-layout-backward` |
| Next layout | `Win+.` | `Win+.` | Amethyst `cycle-layout` |
| Set master window | `Win+Return` | `Win+Return` | Amethyst `swap-main` |
| Launcher / Spotlight | `Win+Space` (`tide-launcher`: tide's launcher, or KRunner) | `Win+Space` | symbolichotkeys (ID 64) |
| Browser 1 | `Win+G` | `Win+G` | Automator Quick Action |
| Browser 2 | `Win+F` | `Win+F` | Automator Quick Action |
| Terminal | `Win+T` | `Win+T` | Automator Quick Action |
| Terminal on workstation | `Win+W` | `Win+W` | Automator Quick Action |
| Music | `Win+Y` | `Win+Y` | Automator Quick Action |
| Chat | `Win+C` | `Win+C` | Automator Quick Action |
| Calendar | `Win+Shift+C` | `Win+Shift+C` | Automator Quick Action |
| Clipboard history, pasting the entry chosen | `Win+V` (`clipboard-menu`) | `Win+V` | tide for macOS's picker (with tide for macOS); not configured without it |
| Snippets and Bitwarden logins, typing the field chosen | `Win+Shift+V` (`fill-menu`) | — | not yet on macOS |
| Close window | `Win+Backspace` | **`Ctrl+W`** | macOS default, not configured |
| Switch applications | `Alt+Tab` | right `Ctrl+Tab` † | the rotation alone; the Tab rule takes only left Ctrl |
| Next tab in app | `Ctrl+Tab` | `Ctrl+Tab` † | Karabiner rule |
| Move by word | `Ctrl+Left`/`Right` | `Ctrl+Left`/`Right`, `Alt+Left`/`Right` ‡ | Karabiner rule |
| Shell keys in kitty | `Ctrl+U`, `Ctrl+K`, `Alt+B`, … | `Ctrl+U`, `Ctrl+K`, `Alt+B`, … § | Karabiner rule |
| Home, End, Page Up, Page Down | `Caps Lock`+arrow (keyd) | `Caps Lock`+arrow, `Fn`+arrow | Karabiner rule |
| Start / end of the document | `Caps Lock`+`Alt`+arrow, `Alt+Home`/`End` (keyd) | `Caps Lock`+`Alt`+arrow, `Fn`+`Alt`+arrow, `Alt+Home`/`End` | Karabiner rule |
| Copy / paste in kitty | `Ctrl+C` / `Ctrl+V` | `Ctrl+C` / `Ctrl+V` § | conf's `kitty.conf` |

‡ These rows come from the conf repo's second Karabiner rule (see
`config/karabiner/README.md` there). Physical `Ctrl+arrow` becomes
Option+arrow, macOS's move-by-word, as does physical `Alt+arrow`. Left to
the rotation, `Alt+arrow` is Control+arrow, which Cocoa's standard key
bindings map to `moveToLeftEndOfLine:` and `moveToRightEndOfLine:`, the line
ends. Physical `Win+arrow` becomes
Control+Option+arrow, which `setup-macos` binds to switching Spaces. The Space
shortcut can't be plain Option+arrow, although that's what `Win+arrow` sends
after the rotation: the hotkey would also catch the Option+arrow the rule
makes from `Ctrl+arrow`. Physical `Win+Shift+arrow` likewise gets a chord of
its own, Control+Option+Shift+arrow, which `amethyst.yml` binds to
`throw-space-left`/`right` (as `mod3`); left to the rotation it would be
Option+Shift+arrow, select-by-word. Without the rule, `Win+arrow` moves by word,
`Win+Shift+arrow` selects by word, and `Ctrl+arrow` jumps to the line ends.

§ In kitty only, the conf repo's terminal rule makes physical `Ctrl` Control
and `Alt` Option, which kitty takes as Alt (Meta), so the shell's keys work
as on Linux; everywhere else `Ctrl` stays Command. Copy and paste are
kitty's own `Ctrl+C` and `Ctrl+V` maps, from the same `kitty.conf` as Linux;
`Ctrl+C` with nothing selected sends the interrupt. Without the rule,
`Ctrl+U` is Cmd+U and never reaches the shell.

† Physical `Alt+Tab` no longer switches applications: it goes to the next tab,
as left `Ctrl+Tab` does, and with `--wm tide` it is tide for macOS's swap with the
master instead. Right `Ctrl+Tab` switches applications. Without Karabiner,
left `Ctrl+Tab` does too. Its driver
extension is the one part of this setup a managed Mac can refuse; see
[the one binding the rotation inverts](#the-one-binding-the-rotation-inverts).

Only two rows differ from the Linux keys:

**Move-to-desktop is `Win+Alt+N`, not `Win+Shift+N`.** With `Win` sending
Option, macOS treats `Option+Shift+1` as its dead-key layer and emits `⁄`
rather than registering a modifier combination. Krohnkite's `Meta+Shift+N` has
no clean equivalent, so `amethyst.yml` uses `mod2` (Option+Control) — which is
`Win+Alt` under the fingers.

**Close window is `Ctrl+W`.** `Cmd+W` is the macOS convention and it isn't
rebound; after the rotation it lands under the physical Ctrl key, which is
where a Linux hand already reaches for close.

### Modifier rotation

`hidutil` applies a three-key rotation, not a swap:

| Physical key | Sends | Used for |
| --- | --- | --- |
| Ctrl (pinky) | Command | copy, paste, tabs, close |
| Win / Super | Option | launcher, desktop switching, window management |
| Alt (by space) | Control | free for per-app shortcuts |

With tide, it's tide's PC keyboard type (`"keyboard": { "type": "pc" }` in
`~/.config/tide/macos.json`, under Keyboard on Tide Settings' macOS page),
which `setup-macos` sets: tide applies the rotation at login, after a wake and
as the file changes, and its Karabiner rule first swaps option and command on
a Mac keyboard, the built-in one included, so control, option and command sit
in Ctrl, Win and Alt's places there too. Once tide is installed, an earlier
run's `com.local.KeyRemapping` login agent is removed; until it is, as with
`--no-install` and no checkout, `setup-macos` maps the keys itself.

Without tide, `setup-macos` applies it with `hidutil` and a login agent. That
assumes a PC keyboard: it applies to every attached keyboard, including a
laptop's built-in one, whose keys then act in the order Ctrl, Alt, Win.

### The one binding the rotation inverts

The rotation works because macOS uses Command wherever Linux uses Control, so
`Ctrl+C`, `Ctrl+V`, `Ctrl+T` and `Ctrl+W` all stay under the same physical key.

Tab is the exception. macOS switches applications with `Cmd+Tab`, which Linux
does with `Alt+Tab` — the one common binding where macOS uses Command for
something Linux does with Alt. Left alone, the rotation swaps the two round:

| | Linux (PC keyboard) | After the rotation alone |
| --- | --- | --- |
| physical `Ctrl+Tab` | next tab in app | **switch applications** |
| physical `Alt+Tab` | switch windows | **next tab in app** |

`setup-macos` installs Karabiner-Elements, and the conf repo ships a complex
modification, "Ctrl+Tab goes to the next tab", that puts the next tab back
on physical `Ctrl+Tab`. Physical `Alt+Tab` is tide for macOS's, in tide for macOS's own rule
(the conf repo's `config/karabiner/README.md`, tide for macOS's SPEC.md §7.2):

| Physical keys | Rotation alone | With the Tab rule | With tide for macOS's rule too |
| --- | --- | --- | --- |
| `Ctrl+Tab` | switch applications | **next tab in app** | next tab in app |
| `Alt+Tab` | next tab in app | next tab in app | **swap with the master** |

So `Alt+Tab` no longer switches applications. The rule used to swap the two
both ways, making `Alt+Tab` switch applications, and gave that up when
tide for macOS took the key. The rule takes only left Ctrl, so physical right
`Ctrl+Tab`, which the rotation makes Cmd+Tab, still switches applications on
a keyboard that has a right Ctrl. tide for macOS's switcher has a Windows tab for it
too. A Mac keyboard's own `Cmd+Tab` doesn't: `hidutil` applies the rotation
to every keyboard, so its Command key sends Option. Without tide for macOS, physical `Alt+Tab` is
left to the rotation: the next tab. `Shift+Ctrl+Tab` goes to the previous
tab, and so does `Shift+Alt+Tab`, which tide for macOS's rule leaves alone.

**This is the one part of the setup that a managed Mac can refuse.** Karabiner
installs a driver extension, and an MDM profile can block system extensions
outright — which is why the key mapping table qualifies both Tab rows. It's
free and open source, so there's no cost beyond disk, but it is a heavier
commitment than an ordinary app: a driver extension loading at boot plus a
background service, and a macOS upgrade can require re-approving the
extension. If it's blocked, fails, or is uninstalled, the keyboard keeps
working — the `hidutil` rotation is independent of it — and the only effect is
that the Tab bindings revert to the "rotation alone" column above, and the
arrow keys to plain macOS: `Ctrl+arrow` jumps to the line ends, `Win+arrow`
moves by word instead of switching Spaces, and `Win+Shift+arrow` selects by
word instead of moving the window a Space.

The rule maps left Ctrl+Tab to **`left_option`**+Tab, which reads wrong until
you follow the layering: Karabiner grabs the keyboard and sees the *physical*
key, and its output then passes through the `hidutil` rotation. So it has to
name the key the rotation turns into Control — left Option.

Karabiner needs two things done by hand, neither of them scriptable: what its
Setup page lists allowed (the driver extension, background services and input
capture), and the rules enabled under Complex Modifications > Add predefined
rule, each under its file's title ("PC keyboard Ctrl+Tab", "PC keyboard
arrows", "PC keyboard terminals", "tide for macOS"). The run's closing list says how.
Until then Ctrl+Tab keeps switching applications and the arrow keys behave as
plain macOS. Enabling copies the rule into
`karabiner.json`, so after a conf update changes one, remove it and add it
again. The full reasoning, and what to flip if the layering differs on your macOS
version, is in the conf repo's `config/karabiner/README.md`.

Removing Karabiner outside Homebrew, with its own uninstaller or by deleting the
app, leaves brew's record behind, and brew can't reinstall over it: the upgrade
runs the old version's uninstall script, which is gone. A stale record can
strand Amethyst, Hammerspoon and LinearMouse too, as brew skips a cask it thinks
is current. `setup-macos` skips the install then and names the fix, such as
`brew uninstall --cask --force karabiner-elements`, then run it again. Amethyst
still tries a staged bundle meanwhile.

Karabiner doesn't feed its own output through its manipulators, so the
Control+Tab the rule makes isn't matched again.

Only left Alt is mapped; right Alt stays a plain modifier.

## How desktop switching works

macOS has no public API to switch Spaces — nothing can say "go to desktop 3".
The only scriptable route is to hijack the system's own shortcut registry.

`com.apple.symbolichotkeys` is the preference domain behind System Settings >
Keyboard > Keyboard Shortcuts. Its `AppleSymbolicHotKeys` dictionary is keyed
by integer IDs, one per built-in action:

| ID | Action |
| --- | --- |
| 64 | Spotlight |
| 65 | Finder search window (disabled here, to free Option+Space) |
| 79, 81 | Move left / right a space |
| 118–126 | Switch to Desktop 1–9 |

Each entry carries `enabled` plus `parameters = [ASCII code, virtual keycode,
modifier bitmask]`. The bitmask values are Shift 131072, Control 262144,
Option 524288, Command 1048576 — so the `524288` throughout `setup-macos` is
"Option, nothing else". Arrow keys also carry the function-key flag 8388608,
so Control+Option+Left/Right is `9175040`, with `65535` in the ASCII slot. The
number-row virtual keycodes aren't sequential
(`1=18 2=19 3=20 4=21 5=23 6=22 7=26 8=28 9=25`), which is why the script
carries an explicit table.

The Dock reads this domain, so it's restarted after the writes.

### Reliability

Once live, these bindings are solid. They aren't a third-party grab layered on
top of macOS — they're the same registry the stock `Ctrl+1..9` uses, enforced
by WindowServer, so they beat every application and need no daemon running.

Getting them live is the fragile part:

- **cfprefsd caching.** `defaults write` doesn't reach the running
  WindowServer by itself. `activateSettings -u` is the nudge, but it's an
  unsupported private-framework binary that Apple is free to move. The script
  falls back to advising a logout, which always works.
- **System Settings write-back.** See above — quit it before running.
- **Spaces that don't exist.** The write succeeds and the key does nothing.
  This is the most common apparent failure.
- **Per-display numbering.** With "Displays have separate Spaces" enabled,
  desktop numbers are per-display, so `Option+5` can land somewhere
  unexpected on a multi-monitor setup.

The script pins the Spaces order (`mru-spaces false`) because "Automatically
rearrange Spaces based on most recent use" is on by default and reorders the
desktops behind the numbered bindings.

To check the current state:

```sh
defaults read com.apple.symbolichotkeys AppleSymbolicHotKeys   # bindings
defaults read com.apple.spaces                                 # Spaces
```

## What doesn't carry over

These are macOS platform limits — no window manager fixes them — with one
exception, focus follows mouse, which is Amethyst's own limitation and is
marked as such below.

**Window decorations.** There is no equivalent of KWin's "No titlebar and
frame" rule. Every tile keeps its titlebar and rounded corners. Only per-app
opt-outs exist — kitty, Alacritty and iTerm2 can hide their own.

**Exact sizing.** Krohnkite sets geometry inside KWin. Amethyst goes through
the Accessibility API, so applications can refuse or round a requested size:
terminals that snap to a character grid, Electron and Java apps, and anything
with a minimum size will leave gaps or overlap.

**Relayout performance.** Accessibility calls are synchronous round-trips per
window, so retiling is visibly slower than Krohnkite's, and one unresponsive
application stalls the whole relayout.

**Space-switch animation** can't be disabled. Turning on Reduce Motion makes
it a crossfade rather than a slide, which is faster and less distracting.

**Focus follows mouse.** The script explicitly turns Amethyst's off, so this
is the one KDE behavior that's deliberately *not* reproduced.

Amethyst hit-tests only the windows it tracks and then focuses the topmost
match. An overlay it doesn't track — a Chrome extension popover, a panel that
floats by the `float-small-windows` rule — is invisible to that test, so the
window *underneath* the overlay wins and gets focused, which deactivates the
overlay's app and makes the overlay dismiss itself. Popovers close the instant
the pointer reaches them. It's [ianyh/Amethyst#277][amethyst-277], open since
2015.

KWin doesn't have this problem: `FocusFollowsMouse` exempts popups, which is
exactly why `setup-kde` picks it over `FocusUnderMouse`. Amethyst has no such
exemption, no dwell delay, and no per-app exclusions, so there's no setting
that softens it — the only fix is to leave it off.

**This one is Amethyst's, not the platform's.** yabai gets it right by asking
the window server what's under the pointer *first* and only then checking
whether it's a window it manages, so an overlay it doesn't track simply ends
the lookup. Amethyst filters to its tracked windows before the hit test, which
is what makes the overlay invisible. Same platform, opposite order. See
[focus follows mouse](#focus-follows-mouse) in the evaluation below.

There's also no equivalent of KWin's `NextFocusPrefersMouse` or its
focus-stealing prevention levels — that part *is* a platform limit.

[amethyst-277]: https://github.com/ianyh/Amethyst/issues/277

**Subpixel text.** macOS dropped subpixel antialiasing in Mojave, so on a
non-Retina display text is grayscale and bold smears. `setup-macos` sets font
smoothing to light (`AppleFontSmoothing` 1), which thins text toward sharp; it
takes effect as each app starts, or for everything at the next login. `0` turns
it off, for the thinnest text; there's nothing between 0 and 1. To undo it:
`defaults -currentHost delete -g AppleFontSmoothing`. conf's kitty also draws
text at Linux's size on macOS, and thickens it less than kitty's macOS default
(`text_composition_strategy 1.5 10`, not 1.7 30).

**Dim inactive windows.** No macOS equivalent of KWin's `diminactive` effect.
tide for macOS dims every window but the focused one itself; with Amethyst there's no
dim.


## Troubleshooting

**`Option+5..9` does nothing.** Fewer than nine Spaces exist on that display.
Create the rest in Mission Control; re-running `setup-macos` reports the count
per display.

**Shortcuts reverted after the run.** System Settings was opened during the
run and wrote its cached copy back. Quit it and re-run.

**Amethyst doesn't tile anything.** Accessibility access wasn't granted, or
was reset by an update. Re-grant it under System Settings > Privacy &
Security > Accessibility.

**Keyboard layout or modifiers unchanged.** Those are read by the login
session — log out and back in.

**Popovers and menus dismiss themselves as the pointer reaches them.**
Amethyst's focus-follows-mouse is on. `setup-macos` turns it off, but the
Preferences checkbox (Tweaks > Focus follows mouse) sets it back, and Amethyst
flushes its preferences on quit — so turn it off in the UI, or quit Amethyst
*before* writing the setting:

```sh
killall Amethyst
defaults write com.amethyst.Amethyst focus-follows-mouse -bool false
open -a Amethyst
```

See [focus follows mouse](#what-doesnt-carry-over) above for why it can't be
made to work.

**The keyboard doesn't wake the Mac after a KVM switch.** The Mac went to
sleep while the KVM had its keyboard and mouse, and it doesn't wake for
devices that come back while it sleeps. `setup-macos` keeps a Mac without a
battery awake while plugged in. With tide, check "Stay awake when plugged in"
under Idle in Tide Settings, or `~/.config/tide/awake.local.json`; without,
check `pmset -g | grep ' sleep'` (it should be 0), or run `sudo pmset -c sleep
0`.

**Numbered desktops switch to the wrong one.** The Spaces order drifted.
`setup-macos` pins it, but verify "Automatically rearrange Spaces based on
most recent use" is still off in Mission Control settings.

## Window manager evaluation

Three tiling window managers are realistic on macOS. This used to turn on a
single question — whether Spaces survive with SIP enabled — because yabai
couldn't move a window to a Space without disabling it. That changed in yabai
7.1.25 (May 2026), so the comparison now rests on two things instead:
**the layout model** and **focus follows mouse**. Amethyst and yabai each win
one of them.

### Focus follows mouse

Both implement it; only one does it without breaking popovers, and the
difference is two lines of ordering.

yabai asks the window server what is under the pointer, then checks whether
that window is one it manages:

```c
SLSFindWindowAndOwner(g_connection, 0, 1, 0, &point, &window_point, &window_id, &window_cid);
return window_manager_find_window(wm, window_id);
```

A Chrome extension popover isn't a managed window, so the lookup returns
nothing and focus stays put.

Amethyst reverses it — `WindowsInformation.topWindowForScreenAtPoint` narrows
to its tracked windows *before* hit-testing, so an untracked overlay never
enters the comparison and the window underneath it wins. Focusing that window
deactivates the overlay's app, and the overlay dismisses itself. It has been
[ianyh/Amethyst#277][amethyst-277] since 2015, and there is no delay or
exclusion setting to soften it, so `setup-macos` turns the feature off.

### Layout model

The reverse asymmetry, and the bigger one.

Amethyst ships the Krohnkite set and cycles it from a key: `tall` is
master/stack, plus `3column-left`, `column`, `wide` and `fullscreen`. That's
`amethyst.yml`'s current layout list, and it maps one-for-one onto Krohnkite's
Tile / ThreeColumn / Columns / Monocle.

yabai has bsp, stack and float. None of those is master/stack — its `stack`
layout is tabbed stacking, where each window fills the space and you cycle
between them, not a main pane beside a column of others. Nor is one planned:
the algorithm is binary space partitioning throughout, and upstream considers
dwm-style master-stack layouts out of scope ([yabai#908][yabai-908]). The
workarounds are float mode with scripted grid placement — losing BSP and
padding — or signal-driven plugins that re-tile on every window event.

So this isn't a question of extensibility. The ordinary layouts this setup
already uses have no yabai equivalent.

Amethyst will also load user-written layouts as JavaScript from
`~/Library/Application Support/Amethyst/Layouts/`, each defining
`getFrameAssignments(windows, screenFrame, state, extendedFrames)` alongside
`commands` and `initialState`. Not needed for the layouts above — they're
built in — but it's there if the set ever isn't enough.

[yabai-908]: https://github.com/koekeishiya/yabai/issues/908

### Amethyst

Uses native macOS Spaces and tiles within whichever is current. Space
*switching* isn't its job — that's symbolichotkeys, above. It can throw a
window to a Space, which is the part that matters.

**Pros**
- Throwing windows to a Space works with SIP fully enabled.
- **Ships master/stack and column layouts**, cycled from a key — a direct
  match for Krohnkite's Tile / ThreeColumn / Columns / Monocle, and the one
  thing yabai can't reproduce. See [layout model](#layout-model) above.
- User-written layouts in JavaScript if the built-in set ever isn't enough.
- Single app, no daemon, no separate hotkey program, YAML config.
- No SIP or boot-security changes of any kind.

**Cons**
- **Focus follows mouse is unusable** and has to stay off; see
  [above](#focus-follows-mouse).
- Throw-to-space relies on private APIs and has been flaky across macOS
  releases.
- No scripting or query interface, so behavior can't be prototyped without
  rebuilding the app — and it's Swift and Xcode if you do.
- Weaker per-app rules than the alternatives.
- Quieter development than yabai: 0.24.3 in April 2026, in bursts.

### yabai

The most capable of the three. Some features are still behind a scripting
addition that injects into the Dock, needing SIP partially disabled *and* the
boot security policy lowered to Reduced Security — but moving windows between
Spaces is no longer one of them.

**7.1.25 (May 2026) restored throw-to-space with SIP enabled**, via
`SLSBridgedMoveWindowsToManagedSpaceOperation`, validated on macOS 26.4
([yabai#2788][yabai-2788]). That had been the single reason this setup ruled
yabai out, and it no longer holds. It's a private window-server call, so it
carries the same across-releases risk as Amethyst's equivalent — check it
against your own macOS version rather than assuming.

**Pros**
- Throw-to-space works with SIP enabled as of 7.1.25.
- **Focus follows mouse that doesn't dismiss popovers** — see
  [above](#focus-follows-mouse). The one thing Amethyst can't currently do.
- Excellent scripting surface — `yabai -m query`, event signals — so behavior
  can be prototyped in shell before any code is written.
- Fine-grained gaps, padding, and per-app rules.
- Actively developed: roughly monthly releases through 2026.
- Builds from source with Command Line Tools and `make`, no Xcode.

**Cons**
- **No master/stack or column layout, and none planned** — see
  [layout model](#layout-model). This is now the disqualifier.
- Keybindings need skhd, a second daemon with its own config.
- Space create/destroy, window opacity and sticky windows still need the
  scripting addition, so still SIP for those.
- SIP changes are commonly blocked on managed Macs: on Apple Silicon,
  lowering the boot security policy requires a Volume Owner account, and
  every MDM/EDR agent reports SIP state as a compliance attribute.
- Leans harder on private window-server APIs than Amethyst, so it breaks more
  often on macOS major releases.

[yabai-2788]: https://github.com/koekeishiya/yabai/issues/2788

### AeroSpace

Rejects native Spaces entirely, emulating workspaces by moving windows to
far off-screen coordinates.

**Pros**
- Instant, animation-free workspace switching.
- Workspace count is config, not something created by hand in Mission
  Control.
- No SIP changes, no symbolichotkeys, no Dock restarts.
- i3-style tiling with a coherent config language.

**Cons**
- macOS still believes every window is on one Space, so **Cmd+Tab lists
  windows from workspaces you aren't looking at** and Mission Control shows
  all of them at once.
- Native-fullscreen apps behave oddly.
- Tools that query window position — screen recording, some accessibility
  software — can get confused.

### Recommendation: Amethyst

Still Amethyst, but the reasoning has changed and it's now a genuine
trade rather than a walkover:

- **AeroSpace is out** on the Cmd+Tab behavior. Breaking the system app
  switcher to gain faster workspace switching is a bad trade when the
  switching already works.
- **yabai is out on layouts.** It has no master/stack and no column layout,
  and upstream doesn't intend to add them. Those are the layouts this setup
  uses daily, so it's a hard regression — the same *kind* of objection that
  used to be aimed at its Spaces handling, just relocated.
- **Amethyst wins on layouts and loses on focus.** It matches Krohnkite's
  layout model one-for-one, which is the thing in daily use; the price is
  focus follows mouse, which has to stay off.

What changed: yabai's throw-to-space limitation was the previous
disqualifier, and 7.1.25 removed it. It's now the better *codebase* — correct
focus handling, a scripting interface, C and `make` rather than Swift and
Xcode, more frequent releases — and it's still the wrong choice here, because
a layout engine is a much larger thing to add to yabai than a corrected hit
test is to add to Amethyst.

That last point is the live one. Amethyst's focus bug is a localized ordering
mistake in a single function, and yabai is a working reference for the fix, so
the gap is closable upstream. If it closes, Amethyst wins outright. If yabai
ever grows a non-BSP layout, this decision is worth reopening — the layout
model is the only thing keeping it out.
