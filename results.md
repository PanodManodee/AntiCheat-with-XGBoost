## Results

LagSwitch and HitRedirection are learned as cheats, not as cheaters: they keep their quality on unseen matches and unseen players. FixedDelay tracks the cheat but depends on the players it was trained on. When the session itself is new, LagSwitch and FixedDelay fall to 0.28-0.37 average precision; HitRedirection occurs in one session only and cannot be tested this way.

Each subsection reports one held-out scheme from Evaluation, from the easiest test to the hardest, then the final test. All but the final test use the 9 development matches. The schemes decide what is held out. The final test is reported level by level; the development schemes give one headline column per level: AP (window-level ranking), clean false alarms per player-hour (window-level detection), use recall and median detection delay (use-level detection), cheaters caught and clean flagged (player-level verdict), and alignment lift (temporal alignment).

### Unseen matches (leave one match out)

The main estimate. Each development match is scored by a model trained on the other eight, with thresholds chosen from the other matches' scores.

| Cheat | Operating point | AP (per-match range) | Use recall | Median detection delay | Clean false alarms per player-hour | Cheaters caught | Clean flagged | Alignment lift |
|---|---|---|---|---|---|---|---|---|
| LagSwitch | precision >= 0.9 | 0.84 (0.11-0.97) | 59 of 77 | 3.3 s | 0.78 | 13 of 18 | 0 of 46 | 3.3 |
| FixedDelay | precision >= 0.9 | 0.68 (0.35-0.88) | 21 of 40 | 5.7 s | 0.16 | 5 of 11 | 0 of 46 | 2.2 |
| HitRedirection | best F1 | 0.66 (0.51-0.85) | 12 of 15 | 2.2 s | 0.94 | 5 of 7 | 0 of 13 | 5.2 |
| Aimbot | best F1 | 0.14 (0.08-0.19) | 16 of 28 | 4.3 s | 9.9 | 10 of 11 | 0 of 13 | 1.3 |
| Wallhack | best F1 | 0.08 (0.05-0.15) | 9 of 13 | 4.6 s | 9.7 | 9 of 10 | 0 of 13 | 2.2 |
| DOS | best F1 | 0.05 (0.01-0.23) | 4 of 13 | 4.9 s | 6.6 | 5 of 8 | 1 of 46 | 1.7 |

Chance-level AP equals the prevalence, 0.01-0.05. Cheaters caught and clean flagged use the three-window rule; clean flagged is out of the clean player-matches of the sessions where the cheat occurs. Alignment lift is measured at the best-F1 threshold.

- **The average hides the spread between matches.** LagSwitch scores 0.11 on Session 3 Match 4 and 0.41 on Match 5. At best F1 it catches 52 of 54 Session 2 uses but 16 of 23 in Session 3, and none of the 4 uses longer than 6 s.
- **Aimbot and Wallhack verdicts look good for the wrong reason.** They flag 10 of 11 and 9 of 10 cheating players with no clean player flagged, but their window precision is 0.10-0.13 and only 18% of their alarms fall near the player's own uses. The alarms fire across the cheaters' whole matches.
- **Aimbot, Wallhack and DOS never fire at precision >= 0.9:** no threshold reaches the target.
- **False alarms per match:** a 10-player, 10-minute match is about 1.7 player-hours, so LagSwitch at precision >= 0.9 raises about 1.3 false alarms on clean play per match before the three-window rule.

### Unseen players (player ids grouped)

Five folds of player ids, so a player's windows are never in training when they are scored. This separates detecting the cheat from recognising the people who use it.

| Cheat | Operating point | Player ids with the cheat | AP, unseen match | AP, unseen player | Change | Use recall | Cheaters caught | Clean flagged | Alignment lift |
|---|---|---|---|---|---|---|---|---|---|
| LagSwitch | precision >= 0.9 | 13 | 0.84 | 0.77 | -8% | 58 of 77 | 13 of 18 | 1 of 46 | 3.4 |
| FixedDelay | precision >= 0.9 | 10 | 0.68 | 0.43 | -36% | 12 of 40 | 3 of 11 | 0 of 46 | 3.0 |
| HitRedirection | best F1 | 7 | 0.66 | 0.75 | +14% | 13 of 15 | 5 of 7 | 0 of 13 | 4.7 |
| Aimbot | best F1 | 7 | 0.14 | 0.14 | -3% | 12 of 28 | 9 of 11 | 0 of 13 | 1.2 |
| Wallhack | best F1 | 7 | 0.08 | 0.07 | -19% | 4 of 13 | 7 of 10 | 0 of 13 | 1.6 |
| DOS | best F1 | 8 | 0.05 | 0.04 | -15% | 7 of 13 | 4 of 8 | 6 of 46 | 3.3 |

Operating points as in the unseen-match table. Cheaters caught and clean flagged use the three-window rule. Alignment lift is measured at the best-F1 threshold.

- **LagSwitch and HitRedirection are learned as cheats:** they lose little or nothing on unseen players, and their alarms follow the uses. LagSwitch still catches 13 of 18 cheaters, with 1 of 46 clean player-matches flagged.
- **FixedDelay depends on its training players.** It loses 36% AP. At the deployed precision >= 0.9 threshold it flags no clean player but catches only 3 of 11 cheaters and 12 of 40 uses; at best F1 it catches 4 of 11 but flags 5 of 46 clean player-matches (11%). Most misses are in Session 2 (6 of 17 uses detected at best F1), where one player made most of the uses.
- **Aimbot's verdict survives unseen players but fails the timing test:** it still catches 9 of 11 players, but its alarms ignore when the cheat is on (lift 1.2). It most likely responds to something about those players' matches as a whole rather than to the cheat.

### Unseen session (session transfer)

Transfer works from Session 3 to Session 2 but not the other way.

| Cheat | Tested on | Chance (prevalence) | AP, session seen (match-wise CV) | AP, session unseen (transfer) | Change |
|---|---|---|---|---|---|
| LagSwitch | Session 2 | 0.093 | 0.95 | 0.85 | -0.10 |
| LagSwitch | Session 3 | 0.025 | 0.49 | 0.37 | -0.12 |
| FixedDelay | Session 2 | 0.035 | 0.68 | 0.75 | +0.07 |
| FixedDelay | Session 3 | 0.025 | 0.67 | 0.28 | -0.40 |

Both AP columns score the same windows. "Session seen" is match-wise cross-validation, where other matches of the tested session were in training; "session unseen" is a model trained only on the other session. Chance-level AP equals the prevalence, which differs between sessions, so AP values are comparable within a row, not across rows. The Session 3 model is trained on 6 development matches and the Session 2 model on 3.

- **Session 3 is the hard direction.** A model that never saw Session 3 reaches 0.28 for FixedDelay and 0.37 for LagSwitch there. LagSwitch's drop looks small (-0.12) only because Session 3 LagSwitch is hard even with Session 3 in training (0.49), mostly because of Session 3 Match 4 (0.11).
- **FixedDelay's small gain on Session 2 (+0.07) is within the difference between the two methods.** The match-wise score pools windows scored by three separate models, whose score levels differ, while the transfer score comes from one model. Session 2's FixedDelay examples also come mostly from one player.
- **DOS is at chance in both directions** (AP 0.05 against a chance level of 0.02 on Session 2, 0.01 against 0.004 on Session 3) and is omitted. Aimbot, Wallhack and HitRedirection occur in Session 2 only and cannot be tested this way.

The likely cause is the client send rate. Session 3 clients send at less than half Session 2's rate (256 against 575 client packets per 10 s) with 5-12 times the clock drift. A cheat-free window can be assigned to its session with an AUC of 0.999.

### Held-back matches (final test)

Two matches, Session 2 Match 2 and Session 3 Match 8, were held back from the thresholds and decision rules: the model and the thresholds come from the nine development matches only. The final test is reported at all five levels, using the deployed rules: LagSwitch and FixedDelay at precision >= 0.9, HitRedirection at best F1, and a player flagged after three alarming windows. Aimbot, Wallhack and DOS are not deployed and are shown at best F1 for comparison.

#### Level 1, window-level ranking: are cheat windows scored above normal ones?

Threshold-free. A dash means the cheat was not used in that match.

| Cheat | Positive windows | AP, S2 M2 | AP, S3 M8 |
|---|---|---|---|
| LagSwitch | 50 | 0.89 | 0.95 |
| FixedDelay | 35 | 0.91 | 0.98 |
| HitRedirection | 12 | 0.97 | - |
| Aimbot | 18 | 0.24 | - |
| DOS | 18 | 0.28 | 0.03 |
| Wallhack | 12 | 0.08 | - |

The three network cheats rank almost perfectly; the other three stay near chance.

#### Level 2, window-level detection: what would an operator see?

| Cheat | Threshold | Window precision | Window recall | False-alarm runs, clean | False-alarm runs, wrong cheat | Clean false alarms per player-hour |
|---|---|---|---|---|---|---|
| LagSwitch | 0.578 | 0.97 | 0.72 | 1 | 0 | 0.59 |
| FixedDelay | 0.337 | 0.97 | 0.83 | 1 | 0 | 0.59 |
| HitRedirection | 0.149 | 0.80 | 1.00 | 2 | 0 | 1.18 |
| Aimbot | 0.033 | 0.20 | 0.44 | 17 | 4 | 10.0 |
| DOS | 0.012 | 0.16 | 0.17 | 10 | 4 | 5.9 |
| Wallhack | 0.013 | 0.05 | 0.17 | 18 | 6 | 10.6 |

A false-alarm run is a stretch of consecutive alarming windows for a player not using that cheat: "clean" if they were not cheating at the time, "wrong cheat" if they were using a different one. The test covers 1.7 player-hours.

#### Level 3, use-level detection: is each cheating episode noticed, and how fast?

| Cheat | Use recall | Median detection delay | 90th percentile detection delay |
|---|---|---|---|
| LagSwitch | 16 of 16 | 4.8 s | 6.4 s |
| FixedDelay | 10 of 10 | 2.0 s | 4.5 s |
| HitRedirection | 4 of 4 | 1.5 s | 2.5 s |
| Aimbot | 4 of 7 | 5.9 s | 8.0 s |
| DOS | 2 of 5 | 4.4 s | 5.4 s |
| Wallhack | 2 of 4 | 9.6 s | 12.0 s |

Detection delay runs from the start of the use to the end of the first alarming window.

#### Level 4, player-level verdict: who gets flagged?

Three alarming windows in a match flag the player.

| Cheat | Cheaters caught | Players flagged | Verdict precision | Wrong-cheat flags | Clean flagged |
|---|---|---|---|---|---|
| LagSwitch | 4 of 6 | 4 | 100% | 0 | 0 of 11 |
| FixedDelay | 2 of 2 | 2 | 100% | 0 | 0 of 11 |
| HitRedirection | 2 of 2 | 2 | 100% | 0 | 0 of 4 |
| Aimbot | 3 of 3 | 4 | 75% | 1 | 0 of 4 |
| DOS | 1 of 3 | 3 | 33% | 2 | 0 of 11 |
| Wallhack | 2 of 2 | 3 | 67% | 1 | 0 of 4 |

Clean flagged is out of the clean player-matches in the sessions where the cheat occurs. The two LagSwitch players missed raised exactly two alarming windows each: a two-window rule would catch all 6, with no clean player flagged in this test (1 of 46 in development).

#### Level 5, temporal alignment: do the alarms follow the cheat?

| Cheat | Cheaters with alarms | Alarms | Observed near own uses | Expected near own uses | Alignment lift |
|---|---|---|---|---|---|
| LagSwitch | 6 | 36 | 100% | 35% | 2.8 |
| FixedDelay | 2 | 29 | 100% | 34% | 2.9 |
| HitRedirection | 2 | 15 | 87% | 12% | 7.1 |
| Aimbot | 3 | 37 | 30% | 12% | 2.6 |
| DOS | 2 | 6 | 50% | 6% | 8.0 |
| Wallhack | 2 | 22 | 18% | 11% | 1.7 |

"Near" means overlapping the use widened by one stride (5 s) on each side; both columns are shares of the alarms. Alignment lift well above 1 means the alarms follow when the cheat is on, not just who is using it.

#### What the final test shows

The test is small: 46 cheat uses, 21 player-matches and 1.7 player-hours. The feature set was fixed before the two matches were held back; the thresholds and decision rules were chosen on the development matches only.

- **The deployed detector works on the held-back matches:** the three network cheats reach window precision 0.80-0.97, catch every use, and flag 8 of 10 cheating players with no clean player flagged.
- **LagSwitch's Session 3 weakness did not appear here:** all 10 Session 3 uses in Match 8 were caught, including one 6-10 s and one over-10 s use, both of which were missed in development (0 of 4). Match 8 may simply be an easier Session 3 match; the development misses were concentrated in Matches 4 and 5.
- **FixedDelay's result rests on two players.** It confirms the cheat is tracked in time (every alarm on a use) but cannot test the dependence on training players seen in development.
- **HitRedirection at precision >= 0.9 catches 3 of 4 uses, with a 5.7 s delay** against 1.5 s at best F1, which supports deploying it at best F1.
- **Aimbot's lift rose to 2.6 from 1.2-1.3 in development,** but from 37 alarms across 3 players with window precision 0.20 and 17 false-alarm runs on clean players. One small match does not overturn the development result; Aimbot stays undeployed.
- **DOS and Wallhack remain unusable:** DOS caught none of Match 8's 3 uses, and its lift of 8.0 comes from 6 alarms. Wallhack's alarms mostly miss the uses.
