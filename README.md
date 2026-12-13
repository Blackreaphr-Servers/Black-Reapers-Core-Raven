# Punishing: Gray Raven private server

**Windows x64 · English 4.9.1 content · Index 1824265 · December 12, 2026**

## Choose a server

| Windows x64 download | Starting point | Save folder |
| --- | --- | --- |
| [Progression v2](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/download/pgr-4.9.1-1824265-20261212/PGR-4.9.1-Progression-v2-Chapters-Windows-x64.zip) | Level 1 with Lucia. Earn a character for each completed story chapter, 3× story rewards, 90 daily and 500 weekly Black Cards. | `progression-data` |
| [Regular server](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/download/pgr-4.9.1-1824265-20261212/pgr-4.9.1-portable-server-windows-x64.zip) | Original December 12 rules, regular EXP and starter currency. | `data` |

Both downloads include the local solo server, .NET runtime, PowerShell and MongoDB. Bring your own compatible game client and setup. Neither download includes game files, accounts or saved progress. The server is based on [InfiniteLoop / AscNet 1.0.35](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35).

[Release notes and downloads](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/tag/pgr-4.9.1-1824265-20261212) · [Regular server source coverage](SOURCE-COVERAGE.md)

## Start and stop

1. Close any running local server. Download one of the **Windows x64** ZIPs above. The ZIPs in the Code tab contain source changes.
2. Extract the whole ZIP into a new writable folder. Keep any earlier installation and its login intact.
3. Double-click **Start server.cmd**. Wait for the loopback message and keep the window open while playing. Use a fresh local login for a new campaign.
4. Close the game, then press **Enter** in the server window. Wait for shutdown before switching editions or backing up the entire save folder listed above.

The server uses local TCP ports **8080**, **2335** and **27017**. Run one edition at a time. A fresh installation starts a separate campaign. It leaves completed saves and their claimed rewards intact. Keep the two editions' saves separate.

**Upgrading from Progression v1**  
Close the game and stop the server. Keep your v1 folder and its matching local login as a backup. Extract v2 into a new empty folder. Before the first launch, copy the entire `progression-data` folder from the stopped v1 server next to `Start server.cmd` in v2. Use the same local login. For a fresh campaign, leave that folder out and use a new login.

[Progression v1](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/download/pgr-4.9.1-1824265-20261212/PGR-4.9.1-Progression-3x-Windows-x64.zip) remains available for rollback with your original v1 backup.

## Progression v2

Finish the prologue to begin Chapter 1. First clears of Normal 1-1 through 1-8 each give **18 Commandant EXP**. Claim Liv after 1-3. Completing your first numbered chapter adds **Nanami: Storm**. The first S-rank reward is **Lee: Entropy** at 11 chapters. New frames start at level 1.

**44 main-story rewards.** Each distinct completed Normal story chapter advances the reward list once. The first frame is Nanami: Storm, the next nine are A-rank and the remaining 34 are S-rank. The server checks existing Progression clears at login. If you already own the scheduled frame, it looks for another eligible frame in that part of the list. An exhausted pool uses the usual duplicate shard conversion.

**3× story payouts.** Story battles, course rewards, story tasks and chapter chests grant triple item and equipment quantities. Story Commandant EXP stays at 3×. The one-time Research guide after Normal 1-8 gives 750 Basic R&D tickets. Characters are awarded once. Already claimed rewards stay claimed.

**Black Cards.** Get 90 each day and 500 each week automatically at login or while online. Daily reset is 07:00 UTC and weekly reset is Monday at 07:00 UTC. If both are due, you get 590. Playing every day earns 1,130 per week before story rewards. Missed periods do not accumulate.

<details>
<summary>All 44 chapter rewards in order</summary>

The number is your total of distinct completed Normal chapters, even if you play them out of order. This is the default order before any substitutions for characters you already own.

| Clears | Frame | Clears | Frame |
| ---: | --- | ---: | --- |
| 1 | Nanami: Storm | 23 | Liv: Empyrea |
| 2 | Lee: Palefire | 24 | Selena: Capriccio |
| 3 | Bianca: Zero | 25 | Nanami: Starfarer |
| 4 | Kamui: Bastion | 26 | Karenina: Scire |
| 5 | Karenina: Blast | 27 | Bianca: Stigmata |
| 6 | Lucia: Dawn | 28 | Lee: Hyperreal |
| 7 | Liv: Lux | 29 | Ayla: Kaleido |
| 8 | Watanabe: Astral | 30 | Lucia: Crimson Weave |
| 9 | Chrome: Arclight | 31 | No. 21: Feral |
| 10 | Vera: Rozen | 32 | Alisa: Echo |
| 11 | Lee: Entropy | 33 | Lamia: Lost Lullaby |
| 12 | Liv: Luminance | 34 | Watanabe: Epitaph |
| 13 | Kamui: Tenebrion | 35 | Qu: Shukra |
| 14 | Karenina: Ember | 36 | Luna: Oblivion |
| 15 | Nanami: Pulse | 37 | Hanying: Solacetune |
| 16 | Lucia: Crimson Abyss | 38 | Wanshi: Lucid Dreamer |
| 17 | Bianca: Veritas | 39 | Lucia: Pyroath |
| 18 | Lucia: Plume | 40 | Nanami: Startrail |
| 19 | Rosetta: Rigor | 41 | Ishmael: Parhelion |
| 20 | Luna: Laurel | 42 | Lilith: Daemonissa |
| 21 | Chrome: Glory | 43 | Selena: Pianissimo |
| 22 | Vera: Garnet | 44 | Vera: Geiravor |

</details>

These are local progression rules. A replay only pays eligible replay rewards. Character EXP and non-story rewards are unchanged.

This edition also fixes normal Research reruns when the same roster returns. Fate remains unavailable. Each Shop category rotates its own offers while retaining permanent listings, prices and purchase limits.

## Shop changes

| Shop | What changes | When |
| --- | --- | --- |
| Supply | All six slots restock. One 20,000-Cog shard rotates through 26 choices. Reopening the game preserves the current offer. | Daily at 05:00 UTC |
| Ore | The first 60 qualifying parts per offer cost 100,000 Tantalum Ore each. Further purchases cost 200,000. | Permanent purchase history |
| Service | Anabasis shards, Unforsaken Beacon and Kelpie are available for 40, 500 and 300 certificates respectively. | One-time limits |
| Voucher Exchange | First 20 of each listed S-rank shard cost 804 vouchers each, then 1,200. The first Memory Resonance Material Pick costs 1,020, then 3,000. | First of each month at 05:00 UTC |
| Weekly packs | Weekly Limited Pack and the two weekly R&D bundles become available again. | Monday at 07:00 UTC in the separate package store |

The server checks the current offer and price before spending currency. Reopening an expired listing cannot buy the previous shard. The daily order is local. Weekly packs and monthly discounts renew on the same products. Permanent Coating, Exchange, Recycle and Shard offers keep their own limits.

## Other changes since December 9

- **Dormitory.** The Guide and daily missions track more conditions. Restored special resident unlocks and missing furniture. Updated room placement checks, hourly recovery and single and bulk resident rewards. Conversation gifts use the resident's Mood before the event. Good Mood starts at 80. [Dorm details](SOURCE.md)
- **Guide and menus.** The instructor panel loads and saves recruitment preferences. The Monthly Pass screen receives prices and currency icons at login. Time Trace records progress and prevents a repeat claim.
- **Missions and mail.** Corrected 57 Beginner Guide rewards to 120 Squad EXP for eligible future claims. Previously claimed rewards stay claimed. Activation Date mail follows the English schedule. Updated gallery, sign-in, CUB, guild and feature data.
- **Login and notices.** Updated the English content mapping and startup notifications. Local play omits the extra project notice and links. Hosted warning behavior is preserved.

## What was tested

| Check | Result |
| --- | --- |
| Progression v2 | Three in-game logins and clean exits on test, then three on stable. The starting balance stayed at 590 Black Cards through repeat logins. All 19 targeted server suites passed, including isolated checks for all 44 milestones and simulated resets. First clears through Normal 1-8 earned 630 Black Cards and reached level 12 at 3×, compared with 210 and level 7 at 1×, excluding login bonuses. The ZIP passed integrity checks. A full playthrough, an upgrade on another PC and a fresh client setup remain untested. |
| Regular portable download | Extracted to a fresh folder. Three server starts and clean shutdowns. All three ports returned to idle. |
| Shop | 130 automated checks and four regression suites passed. Three complete in-game sessions on test, then three on stable. All 24 Daily and Voucher catalogs loaded. Reset boundaries used simulated time. |
| Dorm | Room, Guide, commissions and resident progress were checked across restarts. Isolated tests covered Mood boundaries, duplicate rewards and all 34 supplied room layouts. |
| Earlier gameplay checks | Normal Chapter 1, solo training, selected War Zone, Simulated Battlefield and Phantom Pain Cage stages, character progression and Music Player favorites worked on an existing local profile. |

## Known limits

- The official server's future shard selection, complete resident reward rules and Service certificate progress counter are unavailable. Service stays open locally. Event Shop was locked during comparison. Individual retail offers have not all been verified.
- Co-op, other regions, full story coverage, a completely disconnected client and fresh-client gameplay with these ZIPs remain unverified. The server binds to loopback. The game client can still make external requests.
- Some achievements lack progression rules. Earlier combat checks had occasional animation, audio, positioning and result-camera warnings. A saved score alone does not verify its display after relogging.

## Source and checksums

The source archives below cover the regular December 12 server. They predate the Progression changes. The [regular server changes](pgr-4.9.1-reviewed-source.zip) cover 25 C# files and 26 resources. The [Dormitory subset](pgr-4.9.1-dormitory-custom-source.zip) is included for focused review. Both reconstruct against the same pinned upstream release. See [source coverage](SOURCE-COVERAGE.md) and [Dormitory notes](SOURCE.md).

| December 12 archive | SHA-256 |
| --- | --- |
| Progression v2 Windows server | `b6be09cb244b896778427d372724d379fe14e9ccded0323a85c5c0bc186f194d` |
| Progression v1 Windows server | `8c675fb7deb83b0d399aaf8272d2d2335e8c8dccde3394a343d21e5d0f755067` |
| Regular Windows server | `ba79be342f0d111230cab94428f3dd8099aa31833f9e2d77fad0843b79d2aad5` |
| Regular server source changes | `840e394fd7fe84b5dc9e4b5d3a70b6bb3be1e451caa3b2f7e64d757a4ab6b06d` |
| Dormitory source | `c803346c58960fd4fa2d7e7370fca05f9164f6f06d5ba3d761a38b80f7b77d0c` |
