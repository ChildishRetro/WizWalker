# WizWalker

[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

Wizard101 scripting library

## Installation
`pip install wizwalker`

## Documentation
you can find the documentation [here](https://starrfox.github.io/wizwalker/)

## Discord
you can join the offical discord [here](https://discord.gg/JHrdCNK)

## Console commands
```shell
wizwalker start-wiz # start wizard101 instances
wizwalker wad       # edit and extract wizard101 wad files
```

## About this fork
Modified copy of [MajorPain1/wizwalker](https://github.com/MajorPain1/wizwalker) (`development` branch),
itself derived from StarrFox's WizWalker. Licensed under the GNU General Public License v3.0 or later; see `LICENSE`.

Changes (November 2026):
- Teleport: `wizwalker.client.TELEPORT_STEP_DISTANCE` (0 = one hop); the teleporting flag is always cleared.
- Optional newer-game hooks no longer abort `activate_all_hooks`; failed hook installs give their autobot bytes back; looser `ClientHook` pattern.
- `CombatParticipant.boss_mob` never reports a player; `Fish.is_chest` reads `0xF0`.
- Mouseless: failed installs roll back; `MOUSELESS_PATCH_SECOND_FLAG` (default on); `33 FF`/`33 F6` patterns.
- Mouseless: `MOUSELESS_PATCH_TRACK_MOUSE_EVENT` (default off).
