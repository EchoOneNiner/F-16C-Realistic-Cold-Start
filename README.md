**[Join Echo's Falcon Works Discord](https://discord.com/invite/Rv9mefpuxU)**

# Line Jet - F-16C Realistic Cold Start

In a cold DCS F-16C some switches are already in the position for flight. This mod puts 36 of them where they belong in a parked jet, so you do the whole startup yourself.

<img width="1920" height="1080" alt="DCS 2026-12-30 13-22-46_10" src="https://github.com/user-attachments/assets/2cc26df5-87e4-4e1d-a430-f6f05b2d9723" />

## What is changed

| Panel | Position in a cold jet |
|---|---|
| **Fuel** | FUEL MASTER OFF with the guard open, ENG FEED OFF |
| **EPU** | switch OFF with its guard open |
| **Engine and air** | ENGINE ANTI ICE OFF, AIR SOURCE OFF |
| **Oxygen** | supply lever OFF |
| **C & I** | BACKUP |
| **RF switch** | SILENT |
| **EXT LIGHTING** | ANTI-COLL, MASTER, FORM and AERIAL REFUELING OFF, position lights STEADY |
| **AUDIO 1** | COMM 1, COMM 2 and all volume knobs OFF |
| **AUDIO 2** | ILS and TACAN OFF, INTERCOM is not changed |
| **LIGHTING** | all console, instrument, DED and flood lights OFF |
| **HUD** | scales, FPM and DED data OFF, velocity GND SPD, altitude AUTO, brightness DAY |

It works only when the mission starts with a cold jet. Hot starts and air starts are not changed.

## Download

Get the zip from the **Releases** section on the right. "Source code" does not contain the mod.

## Installation

1. Close DCS and extract the zip.
2. Copy the folder `F-16C Cold Start` to `C:\Users\<name>\Saved Games\DCS\Mods\tech`. Create `Mods\tech` if you do not have it.

No mod manager is needed. The mod does not replace any file of the game.

## Do not forget during the startup

These switches are normally set for you. Now they are yours, and the engine does not start without fuel:

- [ ] FUEL MASTER to ON, close the guard
- [ ] ENG FEED to NORM
- [ ] EPU to NORM, close the guard
- [ ] AIR SOURCE to NORM
- [ ] Oxygen supply lever to ON
- [ ] ENGINE ANTI ICE to AUTO
- [ ] C & I to UFC
- [ ] RF switch to NORM
- [ ] Radios, ILS, TACAN and the volume knobs
- [ ] Interior and exterior lights
- [ ] HUD switches

## Change it to your liking

Open `F-16C Cold Start\Cockpit\Scripts\switches.lua` in a text editor. Every line is one switch:

```lua
{532, 11, 3002,  0,   "FLASH STEADY switch STEADY"},
```

The fourth number is the position. Delete a line to leave that switch as DCS has it.

## Good to know

- Tested with the PoBIT F-16V installed. The mod uses only switches of the standard DCS F-16C.
- The automatic startup of DCS may not move all of these switches. Check the list above if you use it.
- The switches are set once, when you enter the jet. After that the mod does nothing.
- For flight simulation only.

## Uninstall

Close DCS and delete `Saved Games\DCS\Mods\tech\F-16C Cold Start`.

## Credits

- **DCS F-16C:** Eagle Dynamics

Unofficial mod, not affiliated with Eagle Dynamics or the PoBIT team.
