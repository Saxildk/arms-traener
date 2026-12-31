# Arms-træner

Rotationstræner og loganalyse til 2H Arms Warrior i WoW Forever. Hele siden er én fil, `index.html`, og kræver ingen server.

## Læg den på nettet med GitHub Pages
1. Læg `index.html` i et offentligt repo.
2. Vælg Settings > Pages > Deploy from a branch > `main` / root.
3. Opret en klient på https://www.warcraftlogs.com/api/clients/ med sidens præcise adresse (også skråstregen til sidst) som redirect-URL, og sæt flueben i Public Client.
4. Indsæt klient-ID'et på siden, eller sæt det i `CLIENT_ID` i `index.html`, så besøgende slipper for at oprette deres eget. ID'et er ikke hemmeligt.

Rotation og evnetal følger [wowsims/forever](https://github.com/wowsims/forever) (MIT). World of Warcraft og evneikonerne tilhører Blizzard Entertainment.
