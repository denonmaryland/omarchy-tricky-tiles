# Changelog

## 1.0.5 (2026-12-01)

- Paste in the panel now reads at most 65 bytes from the clipboard and gives up after
  2 seconds. A share code is under 20 characters, so codes paste as before, but a huge or
  never-ending clipboard from another app can no longer fill the shell's memory. Found in
  the Omarchy plugin marketplace review.

## 1.0.4 (2026-12-01)

Omarchy 4.6 support; 4.5 and 4.0.6 keep working as before.

- Omarchy 4.6 adds default touchpad swipes (three fingers: workspaces, the Quake console, the
  menu; four fingers: move the window, fullscreen), registered before your config. Hyprland
  refuses a later swipe on the same fingers and direction, so every Tricky Tiles swipe was left
  out. Tricky Tiles now reads which swipes Omarchy set (`default/hypr/gestures.lua`) and unsets
  only the ones its own swipes cover, right before adding them. The rest of Omarchy's swipes
  stay, and none is unset when Tricky Tiles' swipes are off or `omarchy_default_gestures = false`.
- If you replaced one of Omarchy's swipes with your own on the same fingers and direction,
  Tricky Tiles' swipe there replaces yours while its swipes are on.

## 1.0.3 (2026-11-05)

Omarchy 4.5 support; Omarchy 4.0.6 keeps working as before.

- Also set `specialWorkspaceIn` and `specialWorkspaceOut`. Omarchy 4.5 sets both for its Quake
  console, and they override `specialWorkspace`, so the scratchpad and console lost the spring.
  Hyprland 0.56.2 already has both leaves, so this is the same on 4.0.6.
- Per-monitor workspaces (Omarchy 4.5, detected through `o.workspaces.slots`): *One per swipe*
  stays in the focused monitor's block of workspaces instead of `r+1`/`r-1` walking into the next
  monitor's block; *Follow fingers* turns off `workspace_swipe_use_r` there, so Hyprland's tracker
  visits this monitor's workspaces. Without the 4.5 module nothing changes.
- The layout used for the suggested swipe setup asks `omarchy-hyprland-workspace-layout-default`
  first when it exists (Omarchy 4.5 keeps the default layout there), then reads the Hyprland files
  as before.
- When Hyprland's animations are off (Omarchy 4.5's `omarchy toggle animations`), the panel says so
  in a note, the header and the bar tooltip instead of describing springs that cannot play.

## 1.0.2 (2026-11-03)

- Rework the Swipes tab so it says what each swipe does: pick one of three setups (windows and
  workspaces, workspaces side to side, workspaces up and down), each with a small trackpad
  glyph, and the one that fits your layout is marked as suggested.
- "Customise each direction" opens the per-direction controls, each with a one-line description;
  up and down stays visible (greyed out) while left and right switch workspaces.
- Feel is two cards with a small picture each: follow fingers, or one per swipe.
- New helper action `setup` changes both directions at once, so picking a setup reloads Hyprland once.

## 1.0.1 (2026-11-02)

- Make the main switch suspend both motion and trackpad swipes, restoring the user's configured behavior while keeping settings for re-enabling.
- Keep Tricky Tiles off when adjusting settings, choosing presets or importing share codes.

## 1.0.0 (unreleased, 2026-10-28)

First public version.

- Native Hyprland springs for window moves, workspace switches and the special workspace,
  set as duration and bounce (damping ratio = 1 − bounce).
- Five presets drawn as their own curves: Spring, Glide, Snappy, Lively, Reduced. Sliders for
  duration, bounce and workspace slide (full slide, lift and fade, or a plain crossfade), and a
  focus fade that eases the arriving window up to its focused opacity.
- Live preview that runs the same closed-form spring as Hyprland, using stills of your own
  windows, with hold-to-compare against stock Omarchy and "Try it on my desktop".
- Trackpad swipes that follow your fingers (Hyprland's own trackers, finished by the spring) or
  move one window/workspace per swipe, with optional wrap-around; 3 or 4 fingers; finger travel.
  Lists any swipes already defined in your config, since those take precedence.
- Optional "Everything" scope: opening, closing, menus and fades share the same duration.
- Power saver: swap to Snappy or Reduced while the power-saver profile is on.
- Share codes (`TT1-290-15-30-1`) to copy and paste a motion.
- Nothing touches Hyprland until you press Allow; Remove takes the line and module out again.
- Works in Omarchy's stock popup, or the frosted host from the denon.bar plugin when present.
- Keyboard: every control on every tab is reachable (arrows, Enter/Space, `1`/`2`/`3` for tabs),
  with visible focus rings.

Fixed before release (code review, 2026-10-31): Paste threw instead of importing; a failed
install or change left files or saved settings out of step with Hyprland; leaving "Everything"
kept its animations until the next reload; symlinked `hyprland.lua` was replaced by a copy;
multi-line swipes in your config went undetected; a trackpad scroll over a slider jumped it to
the end; changes sent in the same moment could be dropped; the Fingers control hung below the Swipes card.

Fixed after an independent review (Codex, 2026-10-31): swipes you already define are skipped
instead of making Hyprland refuse the config, and the panel shows them with a one-click switch
to the free finger count; every change, Remove included, is one transaction that puts files
and the running desktop back if any step fails, and install checks the module really loaded;
`XDG_CONFIG_HOME` is honoured; install and Remove keep `hyprland.lua` byte for byte (CRLF,
trailing blank lines); the carousel wraps correctly on special workspaces and rotated
monitors; "Up and down" no longer snaps back while swipes are off; paths with quotes no longer
break live changes; the panel scrolls on short screens; Compare, Try it and the windows toggle
are reachable by keyboard; controls no longer snap back while changes queue; Remove asks twice;
demo media are WebP (5 MB instead of 13 MB).

Second review pass: a reload now has to prove this module ran (fresh points on a `ttLoaded`
curve), and Remove has to prove it stopped, so a config that fails to parse can no longer fake
success; remembered config errors are tied to the exact config they came from; only files your
config actually loads count as conflicts, using Hyprland's directional overlap rule; bare-CR
line endings round-trip; power saver never retries a failed change in a loop; the panel
watches the settings file under `XDG_CONFIG_HOME`.

Third review pass: Tricky Tiles no longer guesses from your Lua files. It reloads and asks
Hyprland, reading the errors in the same request as the reload (Omarchy's shell traffic empties
Hyprland's error list moments later), skips exactly the swipe directions Hyprland refused, and
takes them back once you free them. Only errors that point at Tricky Tiles block a change;
others are reported. Every change, Apply included, proves it ran with fresh `ttLoaded` points,
and Remove first reloads a do-nothing stand-in and proves that before deleting anything.

Release polish: nothing in the panel changes before its settings load; the preview never plays
while the panel is closed; "Workspaces travel" is locked, with a reason, whenever swipes move
workspaces; the panel mentions errors elsewhere in your Hyprland config. Checked on Omarchy's
stock bar (added with `omarchy plugin enable`) and stock popup, in Tokyo Night and Catppuccin
Latte. New preview.png from the stock popup.
