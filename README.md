# BearHUD — 2026 edit by raykoshima

A personal edit of **BearHUD**, a custom HUD for Team Fortress 2, updated so that it works with the current game, mainly in Mann vs. Machine.

- **Original HUD:** [BearHUD on TF2 HUDs](https://tf2huds.dev/hud/BearHUD)
- **Original creator:** Bearnaut (BearHUD is itself an edit of broeselhud_blue)
- **This edit:** raykoshima

## What this edit changes

The first commit holds the original files, unmodified. Each change after it is one commit, so the history shows exactly what differs from the original.

| File | Change |
| --- | --- |
| `resource/clientscheme.res` | `HudFontMediumSecondary` size reduced from 24 to 10 |
| `resource/ui/hudcurrencyaccount.res` | MvM cash label repositioned, widened, and right-aligned |
| `resource/ui/huditemeffectmeter_powerupbottle.res` | MvM canteen meter moved and resized |
| `resource/ui/hudmediccharge.res` | Vaccinator: resistance icon drawn on top, stale percentage shadow removed so only the charge count shows |
| `resource/ui/hudupgradepanel.res` | MvM upgrade panel backgrounds made darker and more opaque |
| `resource/ui/mvmscoreboard.res` | MvM scoreboard layout adjusted |
| `resource/ui/scoreboard.res` | Server name shown on the MvM scoreboard |
| `scripts/hudlayout.res` | `CurrencyStatusPanel` added |
| `basefiles/hudlayout.res` | `HudScope` alpha set to 0, trailing whitespace removed |
| `sound/` | Custom sandwich eating sound removed |

## Install

1. Copy the `bearhud_final` folder into `Team Fortress 2/tf/custom/`.
2. If you play at 4:3 or 16:10, copy the `resource` folder from `bearhud_final 4x3 fixes` or `bearhud_final 16x10 fixes` over `bearhud_final/resource`.
3. Restart the game.

The aspect-ratio fix folders are the original ones and do not include the changes from this edit.

For crosshairs, the 32-player scoreboard, transparent viewmodels, and damage number colors, see [`customization.txt`](customization.txt). The original author's notes are in [`readme.txt`](readme.txt).

## Credits

All credit for the HUD goes to Bearnaut. This repository is a non-commercial personal backup of the HUD with small compatibility fixes. If you are the original author and want it changed or removed, open an issue.
