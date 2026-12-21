# Changelog

All notable changes to **kiro-scroll** are documented here.
Format: one dated entry per day (`YYYY.MM.DD`), newest first.

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- Super+Ctrl+Space was `focus mode_toggle`; that key is gone, not moved (Erik).

### Files Modified
- `etc/skel/.config/scroll/config.d/60-keybindings`
- `etc/skel/.config/scroll/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/scroll/config.d/60-keybindings`, `etc/skel/.config/scroll/keybindings.txt`

## 2026.12.06

### What Changed
- **Brightness keys only change the screen.** `brightnessctl` now runs with `-c backlight`. Without it, it takes the first device it finds, and on a PC without a screen backlight that is a keyboard LED (picard: the caps-lock light). Found by the new `bright:` check of the desktop test (2026-12-06, picard, en_US).

### Technical Details
- The two `bindsym --locked XF86MonBrightness*` lines.

### Files Modified
- `etc/skel/.config/scroll/config.d/60-keybindings`

## 2026.12.05

### What Changed
- **The keyboard layout picked in the installer is used.** Before, the edition always started on US + Belgian (`us,be`), so a user who picked e.g. Belgian or German in Calamares typed US until Alt+Shift. On Belgian AZERTY, Super+1..9 (and with Ctrl/Shift) now switch workspaces (tested on picard: Super+2 did nothing).
- **App menu: leftwm's** (Erik, same as labwc/mango/river): Super+D, Super+Space and Super+F11/F12 open rofi with leftwm's `launcher2.rasi` look, and the bar gets an app-menu icon at top left that opens the same menu.
- **pavucontrol tiles** (Erik): its floating rule is gone.
- **Super+Shift+R (reload) no longer stacks a second bar.** Each reload started one more waybar on top of the old one (seen on picard).
- **Super+Ctrl+L opens the lock-screen wallpaper picker (archlinux-betterlockscreen), as on every X11 edition; it
  no longer locks** (Erik: the same key on all systems, never a lock). Locking: archlinux-logout (Lock) or idle
  (hypridle). keybindings.txt says "Lock-screen wallpaper (archlinux-betterlockscreen)".
- **The app menu highlights the selected entry** (Erik: amber). leftwm's launcher2 theme colours it with `@sa`,
  which colors.rasi did not define: rofi warned on every start and drew no highlight.

### Technical Details
- `kiro-scroll-session` replaces the untouched shipped `xkb_layout "us,be"` line in `~/.config/scroll/config.d/10-input` with `XKBLAYOUT` (+ `xkb_variant`) from `/etc/vconsole.conf`. A changed line is kept; no stamp; no-op on the live ISO.
- Every digit binding in `config.d/60-keybindings` is a `bindcode` (keycode 10..18 = 1..9, 19 = 0): the physical key, on any layout. `bindsym --to-code` was tried first and failed on picard: it only looks at the unshifted level of the first layout, and on `be` that is `é`.
- A config from before this change gets its digit lines converted to `bindcode` by the session, so an existing user switched to `be` keeps working workspace keys.
- The waybar line in `config.d/40-autostart` is `exec_always sh -c 'pkill -x -u "$(id -u)" waybar; exec … waybar …'`: the old bar closes before the new one starts. Three reloads on picard: 1 waybar. Users with the old file keep it until they restore the defaults.
- `swaybg_command -` in `config.d/20-output`: on reload the compositor also started a bare `swaybg` of its own; the wallpaper stays with the `swaybg` from `40-autostart`. Three reloads on picard: 1 swaybg, 1 waybar, wallpaper intact.
- The super+ctrl+L line runs archlinux-betterlockscreen instead of loginctl lock-session; the comment about the
  hypridle lock path is replaced. Existing users keep their seeded config until skell.
- colors.rasi: `sa: #ffb30033` (the existing `bga` amber). Checked on picard (labwc): amber block on the selected entry.

### Files Modified
- `usr/bin/kiro-scroll-session`, `etc/skel/.config/scroll/config.d/60-keybindings`, `etc/skel/.config/scroll/config`, `etc/skel/.config/scroll/config.d/50-window-rules`, `etc/skel/.config/scroll/rofi/` (new: `launcher2.rasi`, `colors.rasi` from kiro-leftwm), `etc/skel/.config/waybar/config-scroll.jsonc`, `etc/skel/.config/scroll/config.d/40-autostart`, `etc/skel/.config/scroll/config.d/20-output`
- `etc/skel/.config/scroll/config.d/60-keybindings`, `etc/skel/.config/scroll/keybindings.txt`
- `etc/skel/.config/scroll/rofi/colors.rasi`

## 2026.12.03

### What Changed
- **The new ohmychadwm keys** (MASTER_TODO P2 "Wayland keybindings", twin first): 11 new binds, only where free, never overwriting: super+K cheatsheet, super+shift+F/B/N/M files, browser, editor, spotify; super+ctrl+A volume control; super+ctrl+shift+A AI agent (`claude` in alacritty); super+ctrl+L lock; alt+volume keys 1%; XF86AudioMicMute. `keybindings.txt` updated. Tested on picard with real key presses (a uinput keyboard, so through the compositor's own `us,be` keymap) as a second user: all 11 pass.
- New testing twin `kiro-scroll-nemesis` (opt-in, not on any ISO), cloned with full history from
  production `0d907f9`. First change: a user without the edition's config (made before it was installed, or a
  deleted folder) gets it at login; before, scroll then runs on /etc/scroll/config, without Kiro's config.

### Technical Details
- Keys: one block at the end of `config.d/60-keybindings`, `bindsym` with the edition variables (`$keybindings`, `$files`, `$editor`, `$term`); volume keys `--locked` like the existing ones. Lock = `loginctl lock-session`, so hypridle runs its lock_cmd (hyprlock); mic and volume through `wpctl`, like the existing audio keys.
- its own session entry "Kiro Scroll" (`usr/share/wayland-sessions/kiro-scroll.desktop` → `usr/bin/kiro-scroll-session`)
  seeds `.config/scroll .config/waybar/config-scroll.jsonc` with `kiro-seed-config`, exports `DESKTOP_SESSION=scroll` and execs scroll; the upstream entry
  is hidden (`kiro-scroll-hide-upstream-session` + pacman hook; the recipe's `.install` hides on install, un-hides on removal).

### Files Modified
- `etc/skel/.config/scroll/config.d/60-keybindings`, `etc/skel/.config/scroll/keybindings.txt`
- `usr/bin/kiro-scroll-session`
- `usr/bin/kiro-scroll-hide-upstream-session`
- `usr/share/wayland-sessions/kiro-scroll.desktop`
- `usr/share/libalpm/hooks/kiro-scroll-hide-upstream-session.hook`
- `CLAUDE.md`, `README.md`, `CHANGELOG.md`

## 2026.11.17

### sway-scroll now comes from chaotic-aur

**What Changed.** The scroll compositor (`sway-scroll`) is built by chaotic-aur now instead of nemesis_repo. The docs say so; the package itself is unchanged (it only `depends` on `sway-scroll`, wherever it comes from).

**Technical Details.** Docs only, no rebuild.

**Files Modified.** `CLAUDE.md`, `README.md`

## 2026.11.01

### The waybar clock follows the system language

**What Changed.** The clock in the bar showed English day and month names ("Sun 01 Nov") on every system, whatever language was chosen. It now uses the system's date format, so a French system shows "dim. 01 nov.". Found in the KiroTux language test on a French and a Japanese install.

**Technical Details.** waybar formats the clock with C++ `std::format`, which ignores the locale for `%a`/`%b` unless the format carries the `L` flag: `{:%a %d %b  %H:%M}` → `{:L%a %d %b  %H:%M}`. waybar takes the language from `LC_TIME`, which Calamares writes from the region chosen at install. Tested live on a wayfire install: `L` + `LC_TIME=fr_FR.UTF-8` gave "dim. 01 nov.", either one alone stayed English. Only `/etc/skel` changes, so existing users keep their own `~/.config/waybar` (run `skell` or add the `L` by hand).

**Files Modified.** `etc/skel/.config/waybar/config-scroll.jsonc`, `CHANGELOG.md`

## 2026.10.23

### What Changed

- **Variety + recolour works on every wallpaper, with the right colours.** Same two fixes as kiro-wayfire 26.10-12:
  - The theme now uses **pywal16** (`python-pywal16`), the maintained fork of pywal. The old pywal 3.3 (archived
    upstream) gave up on flat wallpapers with few colours and then nothing was recoloured (about 1 in 25 Variety
    wallpapers). `set-theme.sh` is unchanged.
  - Alt+Shift+N, Alt+Shift+P, Alt+Shift+T and Alt+Shift+F wait 3 seconds instead of 1 before asking Variety for the
    new wallpaper: after 1 second Variety could still report the previous one, so the colours lagged one wallpaper
    behind. New installs only; existing users can change `sleep 1` to `sleep 3` in their `~/.config/scroll/config.d/60-keybindings`.

### Technical Details

- pywal 3.3's imagemagick backend needs 16 distinct colours and exits 1 when it can't find them; `set-theme.sh` runs
  under `set -e`, so it stopped before waybar and the borders. The package dependency (KIRO-PKG-BUILD-APPS
  PKGBUILD) moves to `python-pywal16`, built from its AUR recipe into nemesis_repo. It `provides`/`conflicts`
  `python-pywal`, so an update replaces the old package. Both fixes were tested on wayfire on bare metal.

### Files Modified

- `etc/skel/.config/scroll/config.d/60-keybindings`

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-scroll` to `~/KIRO/kiro-scroll` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-scroll`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.09.05

### What Changed
- **Print now leaves a file behind.** The screenshot binds ran `grim … | wl-copy`, which put the
  image on the clipboard and nowhere else — no file, no notification, so the key looked dead next to
  chadwm's scrot bind that writes into `~/Pictures`. Both binds now call the shared
  `kiro-screenshot region` / `kiro-screenshot screen`, which saves a timestamped PNG in
  `~/Pictures/Screenshots`, still copies to the clipboard, and notifies with a thumbnail.

### Technical Details
- The helper is `/usr/bin/kiro-screenshot`, shipped by `kiro-wayland-dotfiles` — already a dependency
  of this package. The same clipboard-only line had been copy-pasted into twelve editions, so it now
  lives in exactly one place instead of being fixed twelve times.
- `scroll/config.d/60-keybindings`: `bindsym Print exec kiro-screenshot region`.
- **Build `kiro-wayland-dotfiles` first**: it provides the binary this edition's binds call.

### Files Modified
- `etc/skel/.config/scroll/config.d/60-keybindings`
- `etc/skel/.config/scroll/keybindings.txt`

## 2026.07.07

### Keyboard: US default + Alt+Shift layout toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Added **`grp:alt_shift_toggle`** to the xkb options (now `grp:alt_shift_toggle,compose:caps`) so **Alt+Shift** switches `us`↔`be`. Before, the second layout was loaded but had no switch key — unreachable.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `xkb_layout` / `xkb_options` in `config.d/10-input`.

**Files Modified**
- `etc/skel/.config/scroll/config.d/10-input`

## 2026.07.05

### Fixed
- **Config-error red banner on first boot (`scrollnag`).** Three directives in `30-appearance` were
  taken from a newer `~/Public/scroll` `config.in` than the shipped `sway-scroll 1.12.15` accepts:
  `titlebar_border_radius 8` ("Invalid size specified") and `center_horizontal_if_fits` /
  `center_vertical_if_fits` ("Unknown/invalid command"). Removed all three (rounded corners already
  come from `default_decoration border_radius`; the center-if-fits defaults apply anyway). Verified
  on the riker test box: `scroll --validate` clean, live `scrollmsg reload` → `success`, banner gone.

### What Changed
- **Initial config package for the Kiro scroll edition.** Stands up the scrollable-tiling Wayland
  edition built on [scroll](https://github.com/dawsers/scroll) (a fork of sway with a PaperWM-style
  scrolling column layout). Modelled on `kiro-sway` — scroll shares sway's config grammar and IPC —
  with the scrolling-layout differences authored from scroll's own vocabulary.

### Technical Details
- **Config tree** `etc/skel/.config/scroll/config` + `config.d/{10-input,20-output,30-appearance,
  35-colors,40-autostart,50-window-rules,60-keybindings}`, loaded via a sorted glob.
- **Keybindings rebuilt, not ported.** Kiro's SUPER launcher grammar (CTRL+ALT + SUPER+F1..F12 +
  workspaces + system) is identical to kiro-sway for cross-edition muscle memory; the
  window-management section is authored from scroll's verbs — `set_mode h/v` (scroll direction),
  `cycle_size` (column/row sizing), `align`/`fit_size`/`jump` modes, `scale_workspace overview`,
  `toggle_size` (maximize) — on chords free in the Kiro grammar. Kiro launcher chords win; scroll
  verbs take free chords, so the duplicate-chord scan passes by design.
- **waybar** ships as `config-scroll.jsonc` using the native `sway/workspaces`/`sway/mode`/
  `sway/window` modules — scroll's `ipc-server.c` sets `SWAYSOCK` as well as `SCROLLSOCK`, so they
  work unchanged.
- **Appearance** uses scroll's own `default_decoration` (rounded corners + shadow) and `animations
  {}` block — scroll is not swayfx, so no `blur`/`corner_radius`/`layer_effects`.
- **pywal theming** via `scripts/set-theme.sh` (waybar SIGUSR2 + `makoctl reload` + `scrollmsg
  reload`); GTK mirror via `scripts/import-gsettings.sh`.
- **`autotiling` dropped** — it picks i3 split direction, meaningless in scroll's scrolling layout.
- **Shared base** via `depends=('kiro-wayland-dotfiles')` (mako, hyprlock/hypridle, waybar
  style/colors, dconf) — no shared files shipped here, so co-installing editions never conflicts.

### Files Modified
- `etc/skel/.config/scroll/` (new), `etc/skel/.config/waybar/config-scroll.jsonc` (new)
- `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `up.sh`, `setup.sh`, `.gitignore`, `kiro.jpg` (new)
