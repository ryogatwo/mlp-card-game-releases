# MLP Card Game — Downloads

Public compiled releases maintained by **RyogaTwo**. This repository contains downloads, checksums, rules, and usage notes.

## Version 4.1.3

Adds card-ability announcements with the acting player, separate actual draw and named discard results, and an on-screen phase/first-turn guide across website, desktop and handheld editions. Hidden drawn card names remain private. Messages remain readable during playback, and Instant mode retains recent information. The prior BP03/BP04 rules and AI fixes remain included. Release tests passed 1,109 checks. Four publisher-wording questions remain documented in RULES.md.

| Platform | Download | Checksum |
| --- | --- | --- |
| macOS Universal — app ZIP | [Download](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-4.1.3-macOS-Universal.zip) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-4.1.3-macOS-Universal.zip.sha256.txt) |
| macOS Universal — DMG installer | [Download](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-4.1.3-macOS-Universal.dmg) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-4.1.3-macOS-Universal.dmg.sha256.txt) |
| Windows x64 — portable ZIP | [Download](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-4.1.3-Windows-x64.zip) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-4.1.3-Windows-x64.zip.sha256.txt) |
| Windows x64 — installer | [Download](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-Setup-4.1.3-x64.exe) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/v4.1.3/MLP-Card-Game-Offline-Setup-4.1.3-x64.exe.sha256.txt) |

Mac app and DMG are Developer ID signed, Apple notarized, and stapled. Both the Windows installer and game EXE have verified timestamped signatures. Extract the entire Windows ZIP before running it; in Parallels, use a local Windows C: folder. Legacy package filenames retain “Offline” for upgrade compatibility; the app title is **MLP Card Game**.

Both LAN players must use **4.1.3**. Online Play supports website and compatible desktop players at [mlpccg.anilink.org](https://mlpccg.anilink.org/).

[Release notes](https://github.com/ryogatwo/mlp-card-game-releases/releases/tag/v4.1.3) · [All releases](https://github.com/ryogatwo/mlp-card-game-releases/releases) · [Rules reference](RULES.md)

## R36S handheld — Prototype 0.1.19

New: the current Mac/web illustrated how-to, including Treats, Presents, Explore and first-turn exceptions, plus the full rules reference. Eight original-resolution diagrams are stored once and compressed losslessly. The ZIP grew by only about 5 KB.

A separate handheld edition for **R36S RK3326, V12 Panel 0, running dArkOSRE-R36 10032026-r6**, with a 640×480 display. Other firmware and hardware variants are untested. R36S versions and release tags are independent of the Windows and macOS versions.

| Package | Download | Checksum |
| --- | --- | --- |
| R36S — ready-to-install ZIP | [Download R36S 0.1.19](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/r36s-v0.1.19/MLP-Card-Game-R36S-Prototype-0.1.19.zip) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/r36s-v0.1.19/MLP-Card-Game-R36S-Prototype-0.1.19.zip.sha256.txt) |

[Dedicated R36S release and notes](https://github.com/ryogatwo/mlp-card-game-releases/releases/tag/r36s-v0.1.19). Download the R36S ZIP above; GitHub's automatic “Source code” archives are not install packages.

### Install on the R36S

1. Shut down the handheld normally and connect its game SD card to your computer.
2. Open the **EASYROMS** partition, then its **ports** folder.
3. Extract the ZIP so these two items are directly inside **ports**, beside each other:

   ```text
   EASYROMS/
     ports/
       MLP Card Game R36S.sh
       mlp-r36s/
   ```

4. Safely eject the SD card and return it to the handheld.
5. Start the R36S and select **Ports → MLP Card Game R36S**.
6. On first launch, follow the welcome and controller-calibration screens. Release all controls, press a button to continue, and release it again. Then press each requested direction/button, releasing between steps. The continue press is not assigned as a control.

The ZIP includes the game runtime, artwork and illustrated rules. No internet connection or additional package installation is needed on the supported firmware.

### Update without losing saves

Before replacing files, back up **ports/mlp-r36s/userdata/** to your computer. Extract the new version into the same **ports** folder and overwrite the application files while preserving **userdata**. If your computer replaces whole folders instead of merging them, restore that backed-up **userdata** folder afterward.

This folder contains your match (`match.json`), custom decks and drafts (`decks.json`), and controller calibration (`controls.json`). Version 0.1.19 preserves 0.1.16, 0.1.17 and 0.1.18 matches. Upgrading from 0.1.15 or earlier requires a new match because the rules and AI changed. Custom decks, drafts and calibration are preserved. An attempted incompatible resume does not modify the saved file. Safely eject the SD card after updating.

### Handheld features and controls

- Startup menu shows seven items at once, with separate progress-saving and credits lines.
- Human vs computer and watchable AI vs AI, with 704 cards and 26 built-in decks.
- Saved matches and a controller-operated **Deck creator** for custom decks and drafts. Its first option, **View built-in decks**, opens a read-only overview of all 26 built-in decks, with artwork, copy counts and full card details; no edit, save or delete controls.
- **How to play / illustrated rules**, with topic navigation and eight zoomable diagrams. Hope Starchild's credits and the CC BY-SA 4.0 license are included.
- Actions and Hand cards show a type abbreviation and a space before the name: **C** Character, **I** Item, **E** Event, **S** Scene, **ST** Story, **MC** Main Character, **T** Token.
- **CARD DETAILS** spells out the type, such as **E - Event**. The footer shows **B/X back**.
- **Inspiration Boost** highlights the receiving Adventure card in gold with its lane, and its opponent in blue. The prompt includes the receiving card’s name and number; the preview shows the Scene being turned down.
- **B** opens Hand from Actions; press **B** again to return. The heading shows **CARD HAND - Your Hand / Main Character name** (or **P1 Hand** for AI vs AI).
- A bottom-right **selected-card preview** follows the highlighted legal card action or Hand card. **X** opens full details.
- **RETIREMENT DISCARD PILE** lists both players’ discarded cards with inspection.
- Actions shows both players’ counts as **MD34 SD12 H8 R0**: main deck, Scene deck, hand and retirement.
- **Both tables** shows both players’ Story, Plans, Adventure, Scenes and Retirement. Main Character portraits sit on their current Story stage with a purple highlight and **At ST1–ST4** markers. The bottom selection text omits repeated player names.
- Player labels include Main Character names: **You / Computer** for human play or **P1 / P2** for AI vs AI.
- Local offline play; the R36S prototype does not include LAN or website cross-play.

Use the **D-pad** to navigate, **A** to select, **B** for Hand from Actions or to go back elsewhere, **X** to inspect, and **Start** for the menu. Choose **Start → View both tables**, or cycle **Actions → Hand → Retirement discard pile → Log → Table** with **L/R**. During a match, **L/R** switches views and **Y** pauses/resumes AI. Deck creator and the illustrated guide show their own controls on screen.

This remains a prototype. Version 0.1.19 retains readable ability/result messages, phase/first-turn help, white tapped stripes and gold/purple Scene face indicators. All 14 UI tests passed, including complete guide navigation and zoom/pan while pausing AI. Installed over USB OTG with all 740 package files verified and saves/settings and menu artwork unchanged. Physical launch after transfer remains untested.

Guide controls: **A** read, **X** diagram, **L/R** topic or diagram, **A/Y** zoom, **D-pad** pan, **B** back, **Start** menu. The current how-to appears first; full rules topics are marked **Ref**. Hope Starchild and community contributors are credited under CC BY-SA 4.0.

## Switch homebrew — Version 0.3.8

A separate, self-contained Switch homebrew edition using nx.js, with 704 cards, 26 built-in decks, a controller-operated deck creator, saved matches and local AI play. It uses the desktop 4.1.3 rules/AI snapshot. LAN/website play is not included; Switch 2 compatibility is untested.

| Package | Download | Checksum |
| --- | --- | --- |
| Switch — ready-to-install SD ZIP | [Download Switch 0.3.8](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/switch-v0.3.8/MLP-Card-Game-Switch-0.3.8-SD.zip) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/switch-v0.3.8/MLP-Card-Game-Switch-0.3.8-SD.zip.sha256.txt) |

### Install or update on Switch

1. Use a Switch already configured to run homebrew. Back up `/switch/mlp-card-game/userdata/` before updating; keep this folder intact.
2. Extract the SD ZIP into the SD card root, merging its `switch` folder, or copy its contents using Sphaira USB file transfer.
3. The executable is `/switch/mlp-card-game-0.3.8/mlp-card-game.nro`. Keep the accompanying instructions and notices beside it.
4. End USB transfer and launch that NRO through Sphaira in full application mode, rather than Album applet mode.
5. An existing HOME forwarder to an older version still points to the old path. Update the forwarder to the new NRO before removing the old version folder. Preserve the shared `userdata` folder.

Use D-pad/left stick to select, **A** to choose, **B** to go back or open Hand from Actions, **X** for Card Details, **L/ZL** and **R/ZR** to switch views, **Y** to pause AI, and **Plus** for the match menu.

Version 0.3.8 adds the current Mac/web illustrated how-to and full rules reference with eight lossless, original-resolution diagrams. The guide totals about 1.6 MB; the SD ZIP grew about 1.35 MB. No browser, network access or full wiki is needed. Saves and decks from 0.3.7 remain compatible. Startup credits and NRO author show **RyogaTwo**.

Guide controls: **A** read, **X** diagram, **L/R** topic or diagram, **A/Y** zoom, **D-pad** pan, **B** text/back, **Minus** contents and **Plus** menu. AI pauses while reading. Credits and CC BY-SA 4.0 are included.

All 36 automated checks passed. The packaged NRO was verified for its version, author, 704 card images, 10 font images and eight guide diagrams. Installed over USB MTP with all seven files read back and verified, all five saved-data files unchanged, and 0.3.7 removed after backup. Physical launch after transfer remains untested. Download the SD ZIP above; automatic GitHub source archives are not installation packages.


## Nintendo DS homebrew — Prototype 0.1.2

A separate dual-screen DS / DS Lite homebrew edition with the shared rules and AI, 704 cards, 26 built-in decks, a deck workshop, saved matches, ability messages and the illustrated guide. Actions shows both Adventure rows above the action list; Both Tables shows the opponent’s complete field on top and yours below. Hand is a full list with a selected-card preview. This prototype has its own version and save folder. It does not include wireless multiplayer.

| Package | Download | Checksum |
| --- | --- | --- |
| DS — ROM, instructions and credits ZIP | [Download DS 0.1.2](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/nds-v0.1.2/MLP-Card-Game-DS-0.1.2.zip) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/nds-v0.1.2/MLP-Card-Game-DS-0.1.2.zip.sha256.txt) |
| DS — standalone homebrew ROM | [Download .nds](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/nds-v0.1.2/mlp-card-game-ds-0.1.2.nds) | [SHA-256](https://github.com/ryogatwo/mlp-card-game-releases/releases/download/nds-v0.1.2/mlp-card-game-ds-0.1.2.nds.sha256.txt) |

Extract the ZIP and copy the `.nds` file to your homebrew-capable DS flashcart, or the SD card used by an existing TWiLight Menu++ setup. All artwork and guide content are embedded. Writable DLDI/FAT access is required for saving; preserve `/mlp-nds/` when updating. D-pad selects, A confirms, B opens Hand from Actions and returns to Actions from other views, A/X inspects cards, Select opens Match Log, L/R switches views, Y pauses AI and Start opens the menu. Browsing controls remain available during ability messages, and the AI pauses while viewing cards. Tap a row to select and tap it again to confirm.

Passed 26 complete host QuickJS matches, 11 existing UI scenarios, 35 control/playfield checks and production-ROM DS emulator button tests. Earlier builds were tested on a physical DS; **0.1.2 physical gameplay and DSi testing are still pending.** Existing 0.1.0/0.1.1 saves remain compatible. [DS instructions and credits](nds/README.md) · [DS release notes](https://github.com/ryogatwo/mlp-card-game-releases/releases/tag/nds-v0.1.2). Download the ZIP or ROM above; GitHub's automatic source archives are not the game.

## About the game

An unofficial, personal-use implementation of KAYOU's My Little Pony Trading Card Game using the six North American Friendships Begin starter decks and four booster pools:

- SD01 — Friendships Begin starter decks
- BP01 — Fantasy Wonderland
- BP02 — Discord!!!
- BP03 — Nightmare Night
- BP04 — Hearth’s Warming Eve

The project has two deliberately separate play surfaces:

1. **Card Game Simulator module** — the tactile tabletop experience inside the separately installed Steam game.
2. **Rules + AI companion** — a local browser game for Human vs AI, AI vs AI, local Human vs Human, two-computer LAN play, and Online Play against website or desktop players.

This split is necessary because Card Game Simulator's public custom-game format defines cards, decks, zones, boards, and setup, but exposes no rules-scripting or bot API. The companion uses the same card/deck database and performs automated turns without changing or automating Steam itself.

## Desktop connection status · 4.1.3

The app window is titled **MLP Card Game**. The bottom bar shows separate green/red indicators for **Local LAN ready** and **Server online** (mlpccg.anilink.org). LAN checks the local adapter, listener and discovery service; it does not guarantee that another computer's firewall allows a connection. Online status checks the multiplayer API every 30 seconds without creating a player session or consuming any of the four seats allowed per IP. A protocol mismatch, timeout or server outage turns its indicator red. Solo play remains usable during an outage.

**Online Play** and **Local LAN Play** share one row on the main screen. The desktop client supports the current server's temporary-session expiry and recovers expired read/profile sessions without replaying game actions. Existing saved-deck locations and app identifiers are preserved.

## Website and desktop cross-play · 4.1.0

Click **Online Play** in the Mac or Windows app to join the same lobby as [mlpccg.anilink.org](https://mlpccg.anilink.org/). Both players choose a name and legal deck, enter the lobby, and Challenge/Accept. Website, Mac, and Windows players can play each other. Local custom decks can be used online; the selected deck is checked by the server.

Online matches use the website’s authoritative rules and compatible online protocol. Opponents’ hands and deck order stay private. Keep the app or browser tab open; temporary internet loss pauses the match and reconnecting resumes it. Refreshing the same window restores its online seat. Closing the app may end access to that seat. Leave the lobby/match before switching between Online and LAN. LAN still requires matching app versions, and offline AI play still works without internet. Online lobby sessions start only when Online Play is selected (or that window’s online session is restored). The connection indicator also makes a lightweight availability check without joining the lobby.

## Hearth’s Warming Eve update · 4.0.1

Adds 144 BP04 deck cards, six Present tokens, 47 alternate prints, four product specifications, and six custom decks from the [official Hearth’s Warming Eve gallery](https://www.kayouofficial.com/en-US/series/series-i9q374dz). Delivery, unwrap choices, upkeep order, Explore, triggered abilities, discard/Plan costs and retirement replacements share the human/AI engine. See BP04 audit and playtest report (bundled with the app). Version 4.0.1 requires the same version on both LAN peers. See release notes (bundled with the app) for the packaging and verification checklist.

## Nightmare Night update — 3.0.0

Adds 140 functional BP03 cards, 50 alternate prints, individual Story backs, Treat mechanics, six custom Treat showcase decks, and updated offline help. The AI uses mirrored lanes, avoids the identified wasteful Treat activations, and improves Fluttershy's target choices. Both platforms use the expanded card pool. LAN compatibility requires matching versions. See 3.0.0 release notes (bundled with the app) and AI verification (bundled with the app).

## Standalone Mac app

Double-click **MLP Card Game Offline.app** for the self-contained macOS version. Version 4.1.3 is a native SwiftUI/WebKit application with its own Swift local server, 704 English card entries, alternate art, official card backs, updated rules, illustrated guide, offline community wiki, 26 decks, animated AI playback, LAN play, and Card Game Simulator module bundled inside. It does not require Node, a Terminal window, an external web browser, or an internet connection for solo or LAN play. Online Play requires internet access.

The play screen shows one action at a time, including payments, card movement, abilities, Contact and promotion. Computer opponents proceed automatically; use **Pause AI**, playback speed, **Reduce motion**, or **Finish animation** to control the presentation. See 1.8.4 release notes (bundled with the app).

Version 4.1.3 retains the audited card-effect, partial-resolution, Plan-card conservation, reveal-timing and immediate-win fixes from 2.0.1. LAN matches require the same installed version, including 4.1.3 on both computers. Lobby chat, deck locking, and previous playfield improvements remain available.

The app is a Universal 2 build for both Apple Silicon and Intel Macs and requires macOS 13 or newer.

Custom decks and generated CGS files are kept in `~/Library/Application Support/MLP Card Game Offline/`. Use **Install CGS** in the native toolbar while Card Game Simulator is closed to copy the bundled module into CGS, or **Steam Simulator** to launch the installed Steam game.

## Standalone Windows app

The Windows edition provides the same simulator, rules engine, AI modes, deck creator, card library, local English images, alternate art, card backs, guide, and CGS module in a portable Electron application for 64-bit Windows 10 and Windows 11. It includes its own browser runtime and does not require Node.js, Edge WebView, or internet access for solo or LAN play. Online Play requires internet access.

Use the signed **MLP Card Game Offline Setup** installer for a standard Windows installation with desktop and Start Menu shortcuts, install-location selection, and an uninstall entry. The portable ZIP remains available; extract it completely, then run **MLP Card Game Offline.exe** without separating it from its `resources` folder. Custom decks are stored under `%APPDATA%\MLP Card Game Offline`. The Windows **Install CGS** button uses Card Game Simulator's documented Steam folder at `%USERPROFILE%\AppData\LocalLow\Finol Digital LLC\Card Game Simulator\games`; quit CGS before installing.

## Online play in Chrome

At **https://mlpccg.anilink.org**, choose **Online Play**. Both players choose a name and legal deck, enter the shared lobby, then challenge and accept. The website validates moves on the server and keeps hands, face-down Plans and deck order private. Keep the game tab open; refreshing reconnects to the same seat. Saved matches survive a multiplayer-service restart and expire after 15 minutes without a move or after 24 hours total.

## Local LAN play

Use **Local LAN Play** on two desktop apps connected to the same home or private local network. Each person enters a name, chooses a legal built-in or custom deck, and clicks **Enter lobby**. Select the other visible player and click **Challenge**; the challenged player must explicitly accept before the match starts. macOS may ask for Local Network access, and Windows Firewall may ask to allow the app on private networks.

During a match, the guest sends a private LAN heartbeat every 1.5 seconds. If either app cannot confirm the other player for six seconds, both game actions and choices are paused and a red **Disconnected** notice appears without erasing the match. The notice clears automatically after the connection returns.

The apps exchange each selected deck, seed, seats, and legal action journal directly over the LAN, so Mac-to-Mac, Windows-to-Windows, and Mac-to-Windows matches use the same deterministic rules engine. Each screen shows only its own hand and private card choices. A one-way 24-character machine ID is derived from the active adapter's MAC address; the raw MAC address is never displayed or broadcast. Lobby advertising stops after leaving the lobby or starting a match, and no internet service or account is used.

## Current reference status

Last verified against KAYOU's official North American pages on **October 29, 2026**:

- KAYOU's rules page still serves **My Little Pony Card Game Comprehensive Rules v1.3.0**.
- Official authority order is Card Paraphrase/Q&A, then printed card ability, then the comprehensive rules.
- Friendships Begin and Fantasy Wonderland list March 2026 releases. Discord!!! has two North American product specifications on the same official page: Version A is a 12-pack box released in August 2026, while Version B is a 20-pack box whose release date remains **TBD**. Both variants use the same published English card list.
- This app deliberately covers the SD01, BP01, BP02, BP03, and BP04 TCG pool only; other KAYOU My Little Pony collectible-card lines are separate products.

## What is included

- 704 database entries (698 deck cards and six Present tokens): all 126 cards required by the six Friendships Begin starters, plus 144 Fantasy Wonderland, 144 Discord!!!, 140 Nightmare Night cards, and 150 Hearth’s Warming Eve entries. Parallel/alternate-art prints with duplicate collector IDs are intentionally deduplicated.
- All 386 Character Inspiration values are included and checked against the official English card faces.
- Official English KAYOU card scans are stored locally for the complete 704-entry pool. All titles, printed character lines/traits, Harmony costs, Inspiration values, and rules text entries were audited against those card faces; the 288 booster entries were retranscribed from the printed cards instead of retaining the earlier machine translations.
- English-only local artwork: 704 base entries plus 229 locally cached parallel, promo, and day/night alternate-art printings for 171 cards. The Discord base set and 94 set alternates published on the official [Fantasy Wonderland](https://www.kayouofficial.com/en-US/series/series-2nicsllo) and [Discord!!!](https://www.kayouofficial.com/en-US/series/series-ry03llcx) galleries are cached from KAYOU's English files; English promo and starter variants use the reference archive as a fallback. Six Japanese-only Discord promo variants are intentionally omitted.
- Twenty-six legal decks: six Hearth’s Warming Eve showcases, six Nightmare Night Treat showcases, all six complete Friendships Begin starters, one BP01 + BP02 showcase for each Mane Six Main Character, and Twilight Sparkle and Applejack test builds.
- Correct 50-card Main Deck, 15-card Scene Deck, four-stage Story, and one Main Character stacks in CGS.
- A two-player playmat with three Adventure lanes, Story/Plan, Scene, Main Character, Main Deck, and Retirement areas.
- Deterministic AI with seeded matches, Harmony-aware play selection, activated abilities, target/discard/order choices, mirrored lane/contact evaluation, Plan intervention, Story promotion, and every printed effect family in the included card pool.
- Automated card-data and effect-family checks plus behavioral rules regressions, deck legality, official setup and phase rules, player choices, Resolution Area timing, simultaneous triggers, and repeated AI-vs-AI match completion.

## Play in Card Game Simulator

The module is already installed on this Mac. In Card Game Simulator:

1. Select **MLP Card Game**.
2. Choose **Single-player** for a local tabletop or **Multi-player** for another human.
3. Load **Twilight Sparkle — Test Build**, **Applejack — Test Build**, any `Friendships Begin Starter`, or any `Two-Set Showcase` deck.
4. Accept the five-card opening hand.
5. The game creates separate stacks containing 50 Main, 15 Scene, four Story, and one Main Character card.

CGS is a tabletop sandbox: players manually flip, tap, drag, draw, and resolve printed effects. Use the companion when you want enforced rules or a computer opponent.

## Opening a match

Use **Play** to open match setup. Start a match, Deck Creator, and Card Library have collapse controls. **New match** appears after cards are dealt; it clears the current in-memory match and returns to setup.

## Create or edit decks

Click **Deck Creator** in the launcher to open the local deck workshop. You can start with an empty deck or duplicate any included deck, then search all 698 deck cards, filter by release or type, and add or remove cards with their local English images visible.

Built-in decks are protected as read-only. Duplicate one to make an editable custom copy. The live validator checks the 50-card Main Deck, 15-card Scene Deck, four matching Story stages, one Main Character, card-copy limits, and all other construction rules. Incomplete work can be saved as a draft, but only legal custom decks appear in match setup or a generated Card Game Simulator module.

Use **Save custom decks** to keep changes on this Mac. Use **Save + build CGS files** when a legal deck is ready for Card Game Simulator, then quit Card Game Simulator and click **Install / Refresh CGS Module** in the launcher. The editor also supports JSON import and export for sharing or keeping a portable copy. Local custom deck data is stored in `data/custom-decks.json`.

## Play against the AI

The Play screen uses a compact mirrored table: each player's Adventure lanes face the opponent, with Story/Plan and Scene rows behind them. Your hand stays on your side during computer turns. Click a hand card to read its full text and legal actions; click a highlighted Adventure slot or drag a Character/Item onto it to play. Then click the highlighted Scene cards to pay the exact Harmony cost. Events use the selected-card action button. Card targets and discard choices can be selected directly on the table or in the choice panel below it. Ambiguous choices keep explicit buttons.

Blue outlines indicate legal plays or choices; gold marks the selected card. The opponent's Right lane faces your Left. The compact layout preserves all three lanes and four Story stages on narrow screens. Starting-phase untap/draw/Scene steps remain automatic in this app, unlike the separate taps in the official phone game.

Double-click `Launch MLP Card Game.command`, or run:

```sh
./Launch\ MLP\ Card\ Game.command
```

Then choose a mode, first-player method, and two decks. After the opening-hand mulligan decisions, use the play and ability buttons during Main Phase. A persistent four-step strip shows Starting, Main, Contact, and End; the highlighted step and explanation show what is resolving now. The choice panel handles Harmony payment, targets, discards, empty-slot movement, revealed-card selection, Plan/deck ordering, Inspiration Boost, and Contact actions. Contact must finish before End Phase becomes available. In AI vs AI mode, use **Run AI turn** to observe one complete turn or **Run AI match** to finish immediately.

An August 18, 2026 parity play-through against KAYOU's digital client confirmed the interaction and timing used here: Events are paid for, resolved, and retired; Items adorn a selected legal Character; temporary Inspiration clears in End Phase; rival-turn continuous Inspiration immediately recalculates after the active player changes; Contact resolves Inspiration Boosts before comparing the opposing Characters; and stage-IV promotion ends the match immediately. The Fluttershy starter regression covers Healthy Salad, Rabbit Pocket Watch, Angel (SD01B-U04), and the Dragonshy Story progression.

The companion enforces KAYOU Comprehensive Rules v1.3.0 for the SD01, BP01, BP02, BP03, and BP04 card pool included here. Human and computer players use the same legality checks and resolution engine. All printed abilities in the 704-entry pool are assigned to an enforced effect family; a regression test fails if an unknown ability form is added. Official Card Paraphrase/Q&A takes precedence over printed card text, which takes precedence over the general rulebook.

## Rules implemented

- Deck construction, opening five-card hand, first-player choice, one whole-hand mulligan in first-player order, and four face-down Plans
- One Main Character and Story stages I–IV
- First-player/second-player Scene orientation
- Starting, Main, Contact, and End phases, including a visible phase tracker, logged Starting actions, first-turn draw handling, and first-two-turn Contact skips
- Separate Scene face-up/face-down and tapped/untapped states; exact user-selected Harmony payment, including face-down Scenes
- Three physically opposing Adventure lanes resolved from the first mover's Left, Center, then Right
- Inspiration calculation, conditional/continuous modifiers, ties, retirement, protection, and equipped Item replacement
- Repeated, optional Scene Inspiration Boosts in active-player-then-rival order
- Explicit Promote, lowest-Plan Intervene, or Skip choices for each unopposed active Character
- Pre-plan, Appear, Farewell, activated, continuous, regulation, Story, Event, Item, draw/discard, reveal/search, Scene, Inspiration, Plan, return, movement, protection, and retirement effects
- Printed-order multi-action resolution, Resolution Area handling, and controller-selected order for simultaneous included triggers
- Ten-card End-phase hand limit
- Stage-IV victory and empty-Main-Deck loss

## Sources and rights

Rules and card data are derived from KAYOU's [official rules page](https://www.kayouofficial.com/en-US/latest-activities/8), [Comprehensive Rules v1.3.0](https://cdn.shopify.com/s/files/1/0957/9574/0955/files/MLP_TCG_Comprehensive_Regulation_v1.3.0.pdf?v=1779849947), [North American MLP TCG hub](https://www.kayouofficial.com/pages/us-pony-tcg), [Fantasy Wonderland gallery](https://www.kayouofficial.com/en-US/series/series-2nicsllo), [Discord!!! gallery](https://www.kayouofficial.com/en-US/series/series-ry03llcx), and KAYOU's six official Friendships Begin starter galleries. The exact starter quantities come from the [SD01 set list](https://kayoumylittleponycardgame.miraheze.org/wiki/SD01_set_list), while the official KAYOU card faces are the source of truth for printed titles, traits, stats, and rules wording. Official Q&A, card text, and later errata take precedence if KAYOU changes a ruling.

My Little Pony is © Hasbro. Card designs and game content are © KAYOU. Card Game Simulator is © Finol Digital LLC. This repository is an unofficial personal-play aid and is not for resale or public asset redistribution.
## Offline illustrated reference (September 3, 2026)

Open How to play (bundled with the app) for the illustrated guide, or the offline wiki index (bundled with the app) to search the community reference. Both Mac and Windows builds bundle `docs/`; the Guide and Rules buttons use local pages. See the 1.8.0 release verification (bundled with the app) for build and test status.

The snapshot contains 1,443 article/category pages and 1,178 images (approximately 820 MiB). It credits Hope Starchild, Pony Plays Card Games and other contributors, with the full CC BY-SA 4.0 license and separate KAYOU/Hasbro artwork notices. Credits and archive limits (bundled with the app) identify 198 source-missing image references. Later sets/translations in the wiki do not expand the game's English SD01/BP01/BP02/BP03/BP04 pool.

## Credits

Designed By: RyogaTwo  
Unofficial App for personal use only  
**NOT FOR SALE**  
My Little Pony © Hasbro  
Cards and Artwork © KAYOU
