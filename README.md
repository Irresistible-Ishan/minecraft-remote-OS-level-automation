# minecraft-remote-OS-level-automation

Drive a locally running Minecraft Java client through OS-level keyboard and mouse input. No mods, no memory access, no internal APIs: only `pyautogui`/`pydirectinput`, timed input, and screenshots for feedback.

Built in 2021 to find out how far blind input simulation can get inside a 3D game, and what has to be measured to make it repeatable.

## What it does

- Walks, jumps, crouches, turns, mines, and interacts with blocks
- Runs scripted routines: tree felling, 1x3x1 tunnel, 5x5 area clearing, wall mining
- Accepts commands from local hotkeys or from a Discord bot
- Returns screenshots cropped to the HUD and F3 debug regions as feedback

## Layout

```
Local-automation/LocalAutomation.py       hotkey-driven routines
Discord-automation/DiscordRemoteV1.py     early Discord movement control
Discord-automation/DiscordAutomationV2.py scriptable Discord command runner
experimentals/mcpipytest.py               abandoned Minecraft Pi attempt
ssh-suppport/ssh-automate.py              placeholder, not implemented
```

## Calibration

Every timing value below was measured by hand and is hardcoded in the scripts.

| Constant | Value |
| --- | --- |
| Yaw per 90 degrees | 600 px |
| Stone, stone pickaxe | 1.0 s |
| Stone, diamond pickaxe | 0.6 s |
| Wood, diamond axe | 0.5 s |

Mining is `select hotbar slot -> hold LMB -> wait -> release`. Turning is a relative mouse move, so routines compose by rotating and walking forward.

## Discord commands

- `.pos` sends the position screen
- `.blockahead` sends the crosshair block and the F3 target line
- `.run <steps>` executes a sequence, for example `.run w5 j1 m tl90 m`

Steps: `w/a/s/d<n>` walk, `j<n>` jump, `c<n>` crouch, `m` mine, `i` interact, `h` hit, `tl90/tr90/tu90/td90` and 45 degree variants turn.

## Setup

```
pip install pyautogui pydirectinput pillow keyboard discord
```

Python 3.9+, Windows, Minecraft Java Edition focused in the foreground. Put your bot token at the bottom of the Discord script.

## Limitations

- Fragile by design: any change in GUI scale, FOV, or server latency breaks the timings
- The game window must stay focused, otherwise input goes to whatever is active
- Constants were measured on one machine, at one resolution and FOV
- There is no state tracking, no error recovery, and no pathfinding
