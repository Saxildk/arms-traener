# Warrior Trainer

Rotation trainer and log analysis for Arms (two-handed) and Fury (dual wield) Warrior in WoW Forever: https://saxildk.github.io/arms-traener/

The whole site is one file, `index.html`, and needs no server. Changes on `main` go live through GitHub Pages.

- **Spec:** the menu in the top left switches between Arms and Fury. Each has its own gear, talents, keys and bar. The log analysis finds the spec from the log.
- **Character:** gear, enchants, talents and buffs, or an import of them from a Warcraft Logs report. The trainer and the comparison in the log analysis use the result.
- **Trainer:** three modes, stances, extra abilities, custom keybinds and a short analysis after the fight.
- **Log analysis:** loads a report from Warcraft Logs with the visitor's own login (PKCE, no secret).

To host a copy, create a client at https://www.warcraftlogs.com/api/clients/ with the page's exact address as redirect URL, tick Public Client, and put its ID in `CLIENT_ID` in `index.html`. The ID is not secret.

Rotation, ability and item data follow [wowsims/forever](https://github.com/wowsims/forever) (MIT). World of Warcraft and the ability icons belong to Blizzard Entertainment.

DPS is for one target with fixed armor. Race, procs and set bonuses aren't counted, so use it to compare, not as an exact answer.
