# SaxSims

Trainer and log analysis for Arms and Fury Warrior and Restoration Druid in WoW Forever: https://saxildk.github.io/saxsims/

The whole site is one file, `index.html`, and needs no server. Changes on `main` go live through GitHub Pages.

- **Login:** the site opens once you log in with Warcraft Logs (PKCE, no secret). The login and all data stay in your browser.
- **Characters:** the box in the bottom left switches between your characters. Each keeps its own gear, talents, keys and bar.
- **Spec:** the menu in the top left switches class and spec. Each has its own gear, talents, keys and bar. The log analysis finds the spec from the log.
- **Character:** gear, enchants, talents and buffs, or an import of them from a Warcraft Logs report. The trainer and the comparison in the log analysis use the result.
- **Healing** (Restoration): the healing you can keep up for a fight, what to press, your mana and what each stat is worth. A slider sets the fight length from 1:00 to 9:30. The best in slot set is the one that holds up best across all lengths. In long fights the plan also uses lower ranks of Rejuvenation, Regrowth and Wild Growth. Save gold holds potions and runes back until you need them.
- **Trainer:** three modes, stances, extra abilities, custom keybinds and a short analysis after the fight. Restoration heals ten raid frames by mouseover, click or arrow keys, and can add lower ranks and Tranquility to the bar. Mouse buttons 4 and 5 can be bound and don't move the browser back or forward.
- **Log analysis:** lists the raids and dungeons of your characters. Open one to see every boss and pull, and open a pull for damage, healing, deaths and the analysis.
- **Automatic gear:** after login the site finds your characters on Warcraft Logs and imports gear and talents from the newest raid, again whenever there is a newer one. A set you chose yourself stays on, and gear you had entered by hand is kept as "Before import".
- **Character image:** the gear tab shows Blizzard's own render of your character. The address is built from the region, realm and character id in the logs. Without them, the tab shows the gear alone.
- **Other classes:** characters that aren't Warriors or Druids show their gear, item level and image from the newest raid. The trainer, talents and the detailed analysis are for Warrior and Druid only.
- **Log files:** upload `WoWCombatLog.txt` from `World of Warcraft\_forever_\Logs`, or drop it on the page. It is read and kept in your browser and sent nowhere, so it works when the Warcraft Logs quota is used up. When Warcraft Logs has the same raid, the list shows it once and adds the parses. Turn on Advanced Combat Logging in the game for the full analysis.

To host a copy, create a client at https://www.warcraftlogs.com/api/clients/ with the page's exact address as redirect URL, tick Public Client, and put its ID in `CLIENT_ID` in `index.html`. The ID is not secret.

Rotation, ability and item data follow [wowsims/forever](https://github.com/wowsims/forever) (MIT). The healing model, the raid averages for overhealing and casts, and Restoration's best in slot sets follow [sim.decades.gg](https://sim.decades.gg/). World of Warcraft and the ability icons belong to Blizzard Entertainment.

DPS is for one target with fixed armor. Race, procs and set bonuses aren't counted, so use it to compare, not as an exact answer.
