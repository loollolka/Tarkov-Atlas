# Tarkov Atlas

English | [Русский](README.ru.md)

An offline atlas for the game **Escape from Tarkov** in one HTML file: maps with the goals of the quests you choose, extracts, short guides, a quest tree, the hideout, the items to hand over and the Kord Breach documents.

**The atlas itself is in Russian only.** An English version without the Kord Breach documents is in [release 1.0.0](https://github.com/loollolka/Tarkov-Atlas/releases/tag/v1.0.0).

## Download

**[Download Tarkov-Atlas.html](https://github.com/loollolka/Tarkov-Atlas/releases/latest/download/Tarkov-Atlas.html)** (6.4 MB, needs only a current browser)

1. Put the file in any folder. There is nothing to install.
2. Double-click it. It opens in your browser and works without the internet; only the photos of the document places are loaded from the web.
3. To update, replace the file with the new one: same name, same folder. Your marks stay.
4. To remove it, delete the file.

The SHA-256 of the file is in the release notes.

## Screenshots

| | |
|---|---|
| **Goals of the chosen quests**<br>[![Goals of the chosen quests](docs/map-ru.jpg)](docs/map-ru.jpg) | **Quest card: guide and keys**<br>[![Quest card](docs/guide-ru.jpg)](docs/guide-ru.jpg) |
| **Kord Breach documents**<br>[![Kord Breach documents](docs/documents-ru.jpg)](docs/documents-ru.jpg) | **Extracts and transits**<br>[![Extracts and transits](docs/extracts-ru.jpg)](docs/extracts-ru.jpg) |
| **Quest tree**<br>[![Quest tree](docs/tree-ru.jpg)](docs/tree-ru.jpg) | **Hideout**<br>[![Hideout](docs/hideout-ru.jpg)](docs/hideout-ru.jpg) |
| **Items for quests**<br>[![Items for quests](docs/items-ru.jpg)](docs/items-ru.jpg) | |

## What is inside

- **Atlas**: 13 maps with floors. Choose up to 20 quests and only their goals appear, each quest in its own color. There are 244 quests with places and 10 story chapters, 869 markers in total. A click on a goal shows where exactly to look.
- **Quest cards**: a short guide, the keys and items to bring, links to full guides. Goals can be marked as done.
- **Extracts and transits** for PMC, Scav or both, with their conditions: key, money, item, flare.
- **Kord Breach documents**: 379 places on 12 maps, with a hint and, for most of them, a photo. The layer is off until you switch it on. A document is not guaranteed to be there in every raid.
- **Quest tree**: 499 quests of 11 traders. For each one: what has to be done first, what it unlocks, the level and loyalty for the whole chain, Kappa.
- **Hideout**: 26 modules, what every level needs and what is left to collect.
- **Quests**: the items to hand over, filtered by your level, traders and loyalty. The needs of the hideout and the story can be added.

## Good to know

- The data is from October 19, 2026 (patch 1.2). On December 24 tarkov.dev had three quests that are not here (A Familiar Face..., Scope the Clearing, Ease the Move), other goals in Minibus and Hunting Trip, and another level for four quests (Cargo X - Part 3, A Fuel Matter, Booze, Audiophile). Preliminary Survey is still on the map, but tarkov.dev does not list it.
- Not every point is confirmed by two sources. On The Lab, Icebreaker and The Labyrinth the points are approximate. Terminal has only the map, without goals and extracts.
- Your marks are kept in this browser on this computer. There is no export, so another browser starts empty.
- It is only a web page. It does not read the game, its files or its memory, and it sends nothing. The internet is used only when you open a link or the card of a document: its photo comes from kordmap.wiki or the EFT Wiki.
- The hints for the documents are in English, as their authors wrote them.
- Checked in Microsoft Edge on Windows. Other browsers and real phones were not checked.

## Where the data comes from

- Quests, items, hideout and extracts: [tarkov.dev](https://tarkov.dev).
- Maps: Shebuka and The Hideout, [tarkov-dev-svg-maps](https://github.com/the-hideout/tarkov-dev-svg-maps), and [RE3MR](https://reemr.se/) for Icebreaker and The Labyrinth, both CC BY-NC-SA 4.0 and changed for the atlas.
- Kord Breach documents: [KordMap](https://kordmap.wiki/) by KalleLeskinen and its community, CC BY-NC-SA 4.0.
- The guides are based on [tarkov.help](https://tarkov.help), the [EFT Wiki](https://escapefromtarkov.fandom.com) and the pages linked in every quest card. Story markers: [Szepiz](https://github.com/szepiz/tarkov-quest-data).

The full list with licenses, and the pictures whose license is not known, is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Changing it

There is nothing to build: `Tarkov-Atlas.html` is the whole program. The lines with data are very long, so use an editor that can handle them.

Tarkov Atlas is a fan project. It is not affiliated with or endorsed by Battlestate Games.
