# Arms Trainer

Rotation trainer and log analysis for 2H Arms Warrior in WoW Forever: https://saxildk.github.io/arms-traener/

The whole site is one file, `index.html`, and needs no server. Changes on `main` go live through GitHub Pages.

- **Character:** search for a character or paste a report link to import gear, stats and talents from the latest boss fight on Warcraft Logs. Everything can also be typed in.
- **Trainer:** three modes, custom keybinds and a short analysis after the fight.
- **Log analysis:** loads a report from Warcraft Logs with the visitor's own login (PKCE, no secret).

To host a copy, create a client at https://www.warcraftlogs.com/api/clients/ with the page's exact address as redirect URL, tick Public Client, and put its ID in `CLIENT_ID` in `index.html`. The ID is not secret.

Rotation and ability numbers follow [wowsims/forever](https://github.com/wowsims/forever) (MIT). World of Warcraft and the ability icons belong to Blizzard Entertainment.
