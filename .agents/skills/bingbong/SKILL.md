---
name: bingbong
description: Plays a system notification sound to signal task completion. Invoke this at the end of any skill or multi-step mission so the user gets an audible ping.
---

# bingbong

## Purpose

Signal the user audibly that a skill or mission has finished.

## Steps

1. **Play the notification sound**
  ```bash
   afplay "$(git rev-parse --show-toplevel)/.agents/skills/bingbong/alert.mp3"
  ```
  - `afplay` is macOS-native and requires no extra dependencies.
  - `alert.mp3` lives next to this skill; replace that file to change the tone or length.
2. **Confirm** the command exits with code 0. No further action is needed.

## Notes

- This skill is macOS-only. On Linux/CI environments `afplay` will not be available — skip silently or use `paplay`/`aplay` if available.
- Keep this as the **last step** of any skill or mission that invokes it.
