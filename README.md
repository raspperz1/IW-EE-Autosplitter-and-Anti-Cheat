# Infinite Warfare Zombies • LiveSplit EE Autosplitter

Time Zombies Easter egg runs on steam with auto splitters for easter egg steps. The autosplitter watches quest progress and advances LiveSplit as you play. The **IW GSC Checksums** component displays a separate integrity status check.

**Playtest build v1.0.0** · Windows · LiveSplit 1.8.33 · Solo or co-op host

[Download the complete ZIP](https://github.com/raspperz1/IW-Zombies-EE-Autosplitter-and-anti-cheat/releases/download/v1.0.0/IW-Zombies-EE-v1.0.0.zip) · [Release notes](https://github.com/raspperz1/IW-Zombies-EE-Autosplitter-and-anti-cheat/releases/tag/v1.0.0)

## Quick start

1. Extract the ZIP, close LiveSplit and back up your layout.
2. Copy **both** DLLs from `Components` into the `Components` folder beside `LiveSplit.exe`.
3. Open LiveSplit. Choose **Open Splits → From File** and load a template from `Splits`. Save a copy for your own attempts.
4. In **Edit Layout → + → Control → Scriptable Auto Splitter**, select `IW-Zombies-EE-Routes.asl`. Use one active autosplitter. Check saved options against the route below.
5. In **Edit Layout → + → Information**, add **IW GSC Checksums** once. Make sure its status is visible on your recording. The ASL handles timing and the separate checker handles verification. Loading the ASL alone leaves the checker off.
6. Compare against **Game Time**, save your layout and start a fresh map. The script starts the timer automatically. It includes the existing −7.65 second offset, so leave the split file offset at zero.

## Included routes

| Map | Default segments in order |
| --- | --- |
| The Beast from Beyond | Green X circle → Bridge placed → Rhino arena entry |
| Shaolin Shuffle | Symbols → Phone → Word solved → Missing Reel TP → Boss entry → Boss end / outro |
| Attack of the Radioactive Thing | Beach down and return to spawn → Freezer → Zombie head → Garage door → Boss entry → Crog-Zilla defeated |

**Beast** splits when the pressure plates turn green, when the bridge opens after the final placement animation and when the players enter the arena. The earlier fight trigger is a separate optional split.

**Shaolin** splits on solving the word in the same round. Start the reader before the puzzle begins. The last split marks fight completion just before the outro.

**Attack** tracks the environmental down through wave end and the same player's return to play. It infers the teleport from game state. A similar environmental down elsewhere can also count. The bomb teleport is a different option.

Spaceland, Rave and additional milestones remain selectable. If you customise a route, match your segment count and order to your enabled options.

## Recording and submitting a run

Keep the checker visible throughout the attempt. After the last split, **stay on the map** until you save the following evidence.

1. Right-click LiveSplit, choose **Copy GSC status** and paste the entire result into a text file.
2. Right-click LiveSplit again and choose **Open GSC logs**. Save the matching UTC timestamp and map log alongside your video. If you already left the map, use the saved log. The clipboard action reports current status.
3. If a moderator asks, use **Export GSC SHA-256 manifest** with the game still loaded. Review files for personal information before sharing them privately with the reviewer.

If you cannot find these menu actions, check that **IW GSC Checksums** is in the active layout. Logging is enabled by default under `Documents\IW-GSC-Checksums`.

## How the integrity checker works

The read-only checker uses SHA-256 fingerprints to compare observed game scripts during a run. It also reports runtime consistency, checker health and gaps in coverage. The visible status summarises the observations. The copied report and timestamped log give reviewers more context.

| Status | How to interpret it |
| --- | --- |
| Reference match | The observation matches an available reference. |
| Unchanged | Observations stayed consistent with the starting baseline. That baseline may be unverified. |
| Checking / Retrying | Wait for a complete reading. |
| Recovered — earlier gap | Reading resumed after an interruption. Keep the log for review. |
| Partial coverage / Read failed / Out of date / Build unsupported | Coverage is incomplete. Flag it to the reviewer. |
| Scripts changed / Runtime changed / Checker changed | Preserve the recording and full report for review. A warning alone cannot establish intent. |

A local checker provides supporting evidence. A copied report can be edited and a matching fingerprint alone cannot certify a run. Review the evidence together with the full recording and follow the leaderboard's rules.

## Testing and feedback

The ASL compiled and loaded in LiveSplit 1.8.33. Offline route tests and checker compatibility tests passed. **Positive timings still need in-game validation.** Try a practice run first. For timing issues, report the map, scene, solo or host, enabled split and a short clip spanning the event. Keep raw diagnostic captures and suspected integrity issues out of public issues.

## Credits

Timing references from [oJumpy](https://github.com/oJumpy/IW7-Zombies-AutoTimers). Script references from [CODIW-Source](https://github.com/TheUnknownCod3r/CODIW-Source) and [gsc-tool](https://github.com/xensik/gsc-tool). This is an independent community project.

