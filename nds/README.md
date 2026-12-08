# MLP Card Game — Nintendo DS homebrew 0.1.0

Designed by **RyogaTwo**. Unofficial personal-play companion. Not for sale.

This separate DS prototype uses the R36S/Switch rules and AI, including Nightmare Night and Hearth's Warming Eve. It includes 704 card records, 26 built-in decks, human-versus-computer play, AI-versus-AI, custom deck creation/saving, match resume, ability messages, the first-turn guide, retirement inspection, and the illustrated rules guide. Windows, Mac, R36S and Switch builds are unchanged.

## Install

1. Extract the release ZIP. Copy `mlp-card-game-ds-0.1.0.nds` onto your DS homebrew flashcart's microSD card, or the SD card used by your existing TWiLight Menu++ installation.
2. Launch the ROM from your homebrew menu. All cards and guide images are inside the ROM; there is no separate asset folder to copy.
3. Check that the startup screen says **SD saves available**. A loader with working DLDI/FAT access is needed for persistent saves. Without writable storage, matches still run but saves do not persist.

Target: original DS / DS Lite (4 MB RAM), with extra heap available in DSi mode. The ROM has been tested in an original-DS emulator; physical flashcart and DSi compatibility still need hardware testing. This is DS homebrew, not a retail cartridge image, and no Nintendo BIOS or firmware is included.

## Two screens

- **Top:** both players' tables, active player, Main Character names, Story stage and deck/hand/retirement counts, plus selected-card preview. Card Details shows larger artwork. Guide illustrations can be zoomed and panned here.
- **Touch screen:** legal actions and pending choices, your hand, retirement/discard piles, match log, table-card inspection, deck workshop and guide text.

`MD`, `SD`, `H`, `R` mean Main Deck, Scene Deck, Hand and Retirement. Scene markers `U` / `D` mean face up / face down; `*` means tapped. Lane markers include inspiration (`i`), Treat tokens, attached Items (`+I`) and Presents (`P`). Select a table card and open Card Details for its full ability and attached Item text.

## Controls

| Control | Action |
| --- | --- |
| D-pad up/down | Select a row; scroll long text |
| D-pad left/right | Move one page in lists |
| A | Confirm the selected action or choice |
| B | Open your hand during a match; go back in menus |
| X | Open/close Card Details; read a full log entry |
| Y | Pause/resume AI while on the match screen |
| L / R | Actions, Hand, Retirement, Match Log and Both Tables tabs |
| Start | Main menu / continue match |
| Touch | Tap a list row to select; tap it again to confirm |

The lower footer also accepts a tap on its left half for A and right half for B. Buttons remain useful for text scrolling and guide navigation. Holding A does not repeatedly play cards.

Ability messages pause the computer for at least two seconds per entry. Up/down scrolls long messages. The complete messages remain in Match Log. Open **Current turn guide** from the menu during a match for the current phase and first-turn restrictions. The DS processor can take a moment to resolve a complicated play; wait for its next prompt before pressing again.

In the guide, L/R changes topic, X opens its diagram, A zooms in, Y zooms out, D-pad pans, L/R changes diagram and B/X returns to the text. All 55 topics and eight credited illustrations work offline.

## Decks and saves

Choose Your deck and Opponent deck before starting a new match. Deck workshop can view built-in decks read-only, copy one, create an empty deck, edit its Main Character/Story/Scene/Main Deck cards, rename, save and delete custom decks. In **Add cards**, L/R selects a card type, A adds a card and X shows its details. In a deck zone, A removes the selected copy. Save validates deck rules first.

Files are written under **`/mlp-nds/`** at the root of the mounted homebrew storage. Back up that entire folder for match progress and custom decks. Match saves contain the deck snapshot and an action journal; Resume replays that journal to restore the match. On DS FAT storage, replacement saves retain a `.previous` recovery generation. Do not remove the card or power off while saving. Other platform save folders are not touched.

## Credits and licenses

My Little Pony © Hasbro. Cards/artwork © KAYOU and their respective owners. This project is unofficial and is not affiliated with or endorsed by Nintendo, Hasbro or KAYOU.

Illustrated guide text and diagrams: **Hope Starchild**, with thanks to Pony Plays Card Games and community wiki contributors. Adapted from the Mac/web illustrated guide and community Rules v1.3.0 reference under **CC BY-SA 4.0**. The DS adaptation reflows text, uses text abbreviations and converts diagrams to DS RGB15 with zoom/pan. See `guide-attribution.json` for original sources and revision details and `CC-BY-SA-4.0.txt` for the license. This documentation license does not grant rights to the game artwork or software.

QuickJS: Fabrice Bellard and Charlie Gordon, MIT (`vendor/LICENSE`). Pixel font: Adafruit GFX, BSD (`PIXEL-FONT-LICENSE.txt`). BlocksDS/libnds and bundled toolchain notices are included in the release's `licenses` directory. No Nintendo system software is redistributed.

Download the complete ZIP for the license and attribution files mentioned above.
