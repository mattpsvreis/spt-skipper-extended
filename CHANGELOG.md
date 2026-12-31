# Changelog

## 2.1.0 - 2026-12-31

- Reuse objective rows, child counts and progress checkers while looking for existing buttons and open objectives.

## 2.0.2

- Holding the display hotkey no longer searches the whole scene for the STORY tab. That search ran on every CTRL press while the STORY tab was closed, which hitched the menu and raids.
- The display hotkey is ignored in a real raid.

## 2.0.1

- After leaving a trader's 3D scene, the STORY tab is no longer searched for with `FindObjectsOfType` every frame. That search ran until the STORY tab was opened and could drop the hideout and raids to a handful of FPS.

## 2.0.0

SPT 5.0 upgrade, renamed to **Skipper - Extended**. This build is for SPT 5.0.x only (EFT 1.3.5 / Unity 6 / IL2CPP / BepInEx 6). It is not compatible with SPT 4.x.

- Ported the client plugin and server mod to SPT 5.0. Requires Skipper 1.1.6 or later.
- Tasks-menu Skip / Finish buttons follow the SPT 5.0 IL2CPP quest UI.
- Merged Story Skipper into this mod. Hold the display hotkey on the native STORY tab to skip open story objectives, including objectives that appear after a chapter progresses and after a trader visit.
- **Story Skipper was originally created by Kaz** ([kaze.moe/kaz/story-skipper](https://kaze.moe/kaz/story-skipper), also published as Skipper - Story Mode). The STORY tab skip feature, skip logic, and related behaviour in this release come from Kaz's work and are included here with credit to Kaz.
- Plugin name in F12 and in the log is **Skipper - Extended**. Plugin ID is now `com.dark.skipperextended`.
- Because this release includes Story Skipper by Kaz, the combined mod is licensed **GPL-3.0-or-later**. Kaz remains the original creator of Story Skipper.

## 1.2.0

- Last SPT 4.x release.
