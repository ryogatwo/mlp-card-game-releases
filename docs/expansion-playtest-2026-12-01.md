# BP03/BP04 four-hour rules audit — completed

Completed the four-hour audit window from December 1, 2026 at 9:48:46 PM to December 2 at 1:48:46 AM America/Detroit (02:48:46–06:48:46 UTC December 2). This was a source-level rules audit and automated playtest. No release was built, installed, signed or published; no GitHub repository was updated.

## Final results

| Engine copy | Completed matches | Decisions checked | Deterministic replays |
| --- | ---: | ---: | ---: |
| Desktop | 163,920 | 31,443,234 | 4,098 |
| R36S | 81,960 | 15,635,170 | 2,049 |
| **Total** | **245,880** | **47,078,404** | **6,147** |

**Zero match-integrity failures, zero timeouts.** The supervised batch run lasted from 02:51:42 to 06:48:46 UTC (about 3 hours 57 minutes), following initial setup and baseline checks. Rules review, focused reproductions, fixes and regression tests were performed during the four-hour audit.

**Final corrected revision:** 171,480 matches, 33,383,270 decisions and 4,287 deterministic replays. Earlier revision totals are retained separately in the machine-readable summary. Manual A/B comparisons, the full regression suite and player-swap checks are additional and are not included in the table above.

Final engine revision SHA-256: `0f954dd3dbc099968b4a74d79260f070138c1f761ddaabe036e5a43f293a26e1`.

- All **216** BP03/BP04 Main Deck cards were played on the final revision (108 per expansion).
- All **36** printed activated/Explore card sources were exercised on that revision (14 BP03, 22 BP04), plus **31,178** Present-granted activations.
- All six Present kinds were observed. Rotating replays covered all 36 deck-category/starting-seat/policy combinations.
- The longest match reached **80 turns** and ended through normal rules.
- The final revision completed **57,162 normal-AI matches**: 47,635 Story-IV endings and 9,527 Starting Phase empty-deck endings, with no Main Phase empty-deck ending in that subset. Randomized choices intentionally can make losing plays.
- Final byte-for-byte parity checks passed for the desktop and R36S engine modules and card/deck data. Editions and version numbers remain separate and unchanged.

Generated evidence: `output/expansion-audit-2026-12-01/summary.json`, `status.json`, `runner.log`, per-batch reports, regression logs, and the controlled AI comparison reports. The output directory is ignored by Git; this report and the reproducible test scripts remain in the project.

## Scope and evidence

Focus: **Nightmare Night (BP03)** and **Hearth’s Warming Eve (BP04)**, including their interaction with earlier sets. Desktop and R36S remain separate editions. Relevant engine corrections are mirrored into the handheld’s frozen engine; versions are unchanged.

Sources checked:

- [Official BP03 gallery](https://www.kayouofficial.com/en-US/series/series-27z4pa09)
- [Official BP04 gallery](https://www.kayouofficial.com/en-US/series/series-i9q374dz)
- [Official rules page](https://www.kayouofficial.com/en-US/latest-activities/8), still linking Comprehensive Rules v1.3.0
- Printed English card images in `.cache/cards`, especially BP04-GR10, BP04-CR12 and BP03-SR05

## Corrections and consistency changes

1. **Simultaneous “When” triggers (501.1.3).** Switching two Characters is one simultaneous action: Flash Magnus BP04-GR10 draws once, and Rainbow Dash BP03-SR05 gains once. Each moved Character’s Anemometer still triggers separately. Rarity BP04-CR12 gains once when one action reduces several rivals, across both BP04 and older-set effects. Separate reduction actions still trigger separately. Several old test expectations encoded the incorrect double-trigger and were corrected against the printed wording and rules.
2. **Moving Hand cards versus Discard.** Randomly moving rival Hand cards to Retirement (e.g. BP03-SR12) no longer invokes BP04 discard observers. This matches the existing BP03 discard distinction. Actual discard effects and costs still trigger discard observers; End Phase hand-limit discards remain excluded.
3. **Farewell observers (614.1.2a).** An observer triggered during Farewell waits until the Character and Item finish their retirement process. A regression with an empty deck verifies that Flash Magnus’s triggered draw cannot interrupt the retiring Character before it reaches Retirement.
4. **Discard trigger timing and multiplicity (501.1.2, 501.1.3, 504.6).** BP03-CR07 now joins BP04 discard observers on the pending list after the current effect finishes. Each discarded card creates its own trigger, allowing the controller to order them with simultaneous Item effects. Four discards with Twilight and Alicorn Amulet produce eight separately orderable triggers, not one aggregate bonus applied early.
5. **Mixed-set ordering.** BP03 Treat placement/removal, movement, and Item-retirement rewards now enter the same pending-trigger system as BP04 observers. Both sides declare before either side resolves; trigger costs finish before the activated effect proceeds. Retirement replacements also flush their Item-retirement observers.
6. **Declare all simultaneous Appear/Farewell effects before resolution.** The older common trigger routine previously asked for the next effect after resolving the previous one. It now locks in the entire sequence first. A three-trigger test prevents drawing a hidden card before choosing the order of the remaining two triggers.

7. **Retirement follow-up ordering.** Rafting draws and Farewell-generated observers are declared together after retirement. The older BP02 Pet-retirement observer now shares ordering with BP04 Rainbow Dash. Multiple BP03-SR01 Event-use observers declare their order before the pending Event resolves.
8. **AI draw-loss safeguards.** The AI avoids known mandatory opening draws that exceed the remaining deck, unsafe Flash Magnus movement, optional exchanges that would overdraw, and unsafe Costume/Present choices. Additional boundary checks cover matching the rival’s Hand size (after the Event leaves Hand), Ponies in Disguise, and Baking Lesson’s rival-controlled extra draw, conditional Appear draws, and choosing safe Icy Lick/Sunbathe targets. Human legality is unchanged. These checks are conservative tactical safeguards, not a claim of perfect look-ahead.

9. **Cross-expansion Item dispatch.** The BP04 handler could dispatch an Item-granted activation as its host Character’s own effect. Dispatch now distinguishes printed Character text from granted Item/Present effects. Four older activated Items were tested on all 80 BP04 Characters, on both player sides (**640 cases**), while preserving real observers such as Flash Magnus drawing after Item-caused movement. The initial 32 representative cases all reproduced the defect before correction.

10. **Finish an Event before its follow-up triggers (403.3.1).** Events now move from Resolution to Retirement before their discard/retirement observers resolve. A nested-effect barrier also prevents observers raised during a victim’s Farewell from interrupting the outer Event. Tests cover both an orderable discard-trigger group and a Flash Magnus draw that ends the game only after the Event and victim have retired.

11. **AI uses granted Present abilities independently.** Applejack’s Present grants a Scene-untap activation; the AI incorrectly applied the host Character’s printed-ability conditions to it. Six reproductions (three affected hosts, both player sides) failed before correction and now pass. The scoring path now checks the granted ability’s own useful target.

`tests/expansion-trigger-audit.test.js` records focused before/after reproductions. It also verifies simultaneous versus separate Scene untaps and that already untapped Scenes do not generate a trigger. Logs are under `output/expansion-audit-2026-12-01/` (ignored generated artifacts).

## Sustained testing method

`scripts/playtest-expansions-timed.py` starts a fresh Node process per 120-match batch until the four-hour deadline. It alternates the desktop and R36S engine and records each engine source hash, so tests before and after a correction are distinguishable. Each batch uses new reproducible seeds. Both engine copies run locally under the host Node runtime. This is automated rules/AI testing, supplemented by R36S UI/session tests, not a four-hour physical handheld or graphical play session.

`scripts/playtest-expansions-batch.mjs` uses all 12 expansion showcase decks, opponents from all 26 built-ins, and legal randomized BP03-only, BP04-only and mixed decks. Three policies are recorded separately: normal AI, AI with varied legal choices, and randomized legal main actions/choices. Both starting seats are exercised. Games must end through Story IV or an actual empty-deck loss; no artificial turn-limit winner is accepted. The AI and randomized policy use the existing 12-Main-action safety bound per turn, so this corpus does not explore arbitrarily long same-turn combinations. A game exceeding 200 turns or 6,000 decisions is a test failure, not a declared winner.

The harness was expanded during the run: version 1 covered built-in and random decks; version 2 added low-Character control and legal Event-only decks; version 3 rotates all three policies through every deck category; version 4 rotates deterministic-replay samples through every category and both starting seats. Reports retain their harness version and engine revision. The added decks exercise long games and natural deck exhaustion, rather than only fast Story-IV finishes.

Every action checks physical-card uniqueness, legal choices and finite Inspiration; settled boundaries check complete card conservation, legal Story stages and Treat/Present zones. Periodic deterministic replays must reproduce the result. Coverage includes cards played, activations, choice types and tokens. Merely playing a card does not prove every branch of its text; focused rule tests complement the match corpus.

## Additional verification

- Full JavaScript suite after the latest trigger and AI corrections: **1,047 passed, 0 failed**, including desktop rules, built-in-deck matches, local networking, and R36S session tests.
- R36S Python/UI tests: **13 passed** with the host Node runtime explicitly selected.
- A player-swapping metamorphic audit exercises every expansion Main Deck card, legal activations, Story rewards and all six Present kinds against six board variants: **1,728 cases per edition**, with no ownership mismatch at the last completed run. It compares legal actions, choice ownership/options and resulting state, rather than using a copied implementation as its oracle.
- Controlled same-seed AI comparison: both policies used byte-identical current rules modules, with only `ai.js` replaced by the repository baseline for the control. On a 600-match endgame-heavy corpus (204 normal-AI matches), baseline AI had 5 Main Phase deck-out endings; corrected AI had 0. Both had 170 normal-AI Story-IV endings. Required Starting Phase empty-deck losses changed from 29 to 34. Varied-choice Main Phase deck-outs also fell from 14 to 0; fully randomized actions retained 10 in both runs. Artifacts: `batch-100005-desktop.json` and `batch-100005-baseline-ai-current.json`. These manual comparison matches are excluded from timed-run totals.
- The rendered rulebook page 24 was checked for rule 502.1.2. Its inline **Inspo Boost** and **Explore** labels disappear from plain-text extraction. Existing ordinary Event/activation legality correctly permits resolving as much as possible and was retained.

## Open interpretation questions

- Hand-to-Retirement movement versus explicit Discard: the BP04 observers now match the existing BP03 distinction for BP03-SR12. This is an internal consistency correction; rule 602 defines Discard but does not explicitly settle this wording distinction. A publisher clarification would remove the remaining ambiguity.
- BP04-CR12 and the zero floor: current behavior triggers on an explicit negative Inspiration modifier, including when the displayed total stays at zero. It does not treat continuous-aura changes or expiring bonuses as that action. Rule 607 defines the calculation and zero floor, but the reviewed material did not explicitly settle these trigger boundaries; retain this as a publisher-ruling question.
- Existing BP04-CR09 interpretation: “the Present” transfers one chosen token when several are attached. No separate official clarification was found.
- BP04-SPR15 (Ponies in Disguise) has an own-face-up-Scene play prerequisite, but its following target sentence omits an owner. The existing implementation targets the player’s own Scene. This needs clarification before changing that interpretation.

Full-match perspective replay completed **624 matched pairs per edition** on the final corrected revision, with no player-ownership mismatch after normalizing token allocation IDs. Each expansion showcase deck faced every built-in opponent with both starting seats.

## Before a future release

R36S saves reconstruct a match by replaying decisions, including abstract AI steps, and currently identify the save format rather than the engine rules revision. Changed AI decisions and trigger-order choices can make an older in-progress journal diverge. Check migration or explicitly require a new match before packaging these rules changes; no live saved match was modified or loaded during this audit. The package script will regenerate the handheld source-hash manifest when a release is requested.

The requested four-hour audit is complete. The confirmed defects above are corrected and tested locally. The four interpretation questions and pre-release R36S save-compatibility check remain explicitly documented. These results do not prove every possible board state or certify perfect AI play.
