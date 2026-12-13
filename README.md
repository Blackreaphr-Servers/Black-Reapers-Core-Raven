# Black-Reapers Core | Raven

Unofficial local server for Punishing: Gray Raven.

**Windows x64 · English 4.9.1 content · Index 1824265 · December 12, 2026**

## Choose your v3 download

| Windows x64 download | Starting point | Save folder |
| --- | --- | --- |
| [Progression v3](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/download/pgr-4.9.1-1824265-20261212/Black-Reapers-Core-Raven-Progression-4.9.1-v3-Windows-x64.zip) | Start at level 1 with Lucia. Earn chapter characters, 3× story rewards and EXP, 90 daily and 500 weekly Black Cards. | `progression-data` |
| [Regular v3](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/download/pgr-4.9.1-1824265-20261212/Black-Reapers-Core-Raven-Regular-4.9.1-v3-Windows-x64.zip) | Standard rewards, EXP and starter currency. Includes the same serum fixes. | `data` |

Both downloads include the local solo server, .NET runtime, PowerShell and MongoDB. Bring your own compatible game client and setup. Neither download includes game files, accounts or saved progress. The server is based on [InfiniteLoop / AscNet 1.0.35](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35).

[Release notes and downloads](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/tag/pgr-4.9.1-1824265-20261212) · [Source coverage for both editions](SOURCE-COVERAGE.md)

## Start and stop

1. Close any running local server. Download one of the **Windows x64** ZIPs above. The ZIPs in the Code tab contain source changes.
2. Extract the whole ZIP into a new writable folder. Keep any earlier installation and its login intact.
3. Double-click **Start server.cmd**. Wait for the loopback message and keep the window open while playing. Use a fresh local login for a new campaign.
4. Close the game, then press **Enter** in the server window. Wait for shutdown before switching editions or backing up the entire save folder listed above.

The server uses local TCP ports **8080**, **2335** and **27017**. Run one edition at a time. A fresh installation starts a separate campaign. It leaves completed saves and their claimed rewards intact. Keep the two editions' saves separate.

**Upgrading an existing save**  
Close the game and stop your server. Back up the old folder and matching local login. Extract v3 into a new writable folder. Before the first launch, copy your entire `progression-data` (Progression) or `data` (Regular) folder from the stopped server next to the new **Start server.cmd**. Use the same local login. Keep each save with its own edition. For a fresh campaign, leave the save folder out and use a new local login.

## Serum in v3

| When you play | What you spend |
| --- | --- |
| Simulated Battlefield | 30 serum per successful attempt. Three attempts cost 90. |
| Story, resource and event battles | The displayed price for each successful run. Defeats and withdrawals cost zero. |
| First-clear-only stages | Pay once. Replays stay free. A story scene charges when first marked complete. |
| Quick Clear | Pay the displayed stage price once, even when the game loads a different map. |
| Auto Clear and queued Auto Fight | Pay once per run. Queued runs charge at the start. Collecting rewards is free. |

The server checks your balance before charging. Automatic runs are blocked on 19 older entries that have no repeat items or EXP. Free stages stay free.

**Why your balance might stay the same.** On Regular, Graffiti Blast costs 6 and awards 6 serum on first clear. Final Warning costs 10 and awards 20. Progression awards 18 and 60 respectively. The 3× bonus applies to eligible rewards and leaves prices unchanged. Missions count the amount spent before rewards.

## Progression v3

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

Both editions fix normal Research reruns when the same roster returns. Fate remains unavailable. Each Shop category rotates its own offers while retaining permanent listings, prices and purchase limits.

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
| Raven v3 | The installed test server passed 20 suites. Of 11,298 English stage records, 828 have a recurring cost and 629 charge only on the first clear. Isolated tests simulated 1,187 wins, 270 story scenes, 161 Quick Clears and 244 stages each for immediate and queued automatic runs. The data includes inactive stages. Three live Progression logins and clean exits on test were followed by three on stable. Both ZIPs passed integrity checks. Live paid clears, co-op and installation on another PC remain unverified. |
| Earlier Progression v2 | Three in-game logins and clean exits on test, then three on stable. The starting balance stayed at 590 Black Cards through repeat logins. All 19 targeted server suites passed, including isolated checks for all 44 milestones and simulated resets. First clears through Normal 1-8 earned 630 Black Cards and reached level 12 at 3×, compared with 210 and level 7 at 1×, excluding login bonuses. The ZIP passed integrity checks. A full playthrough, an upgrade on another PC and a fresh client setup remain untested. |
| Earlier Regular download | Extracted to a fresh folder. Three server starts and clean shutdowns. All three ports returned to idle. |
| Shop | 130 automated checks and four regression suites passed. Three complete in-game sessions on test, then three on stable. All 24 Daily and Voucher catalogs loaded. Reset boundaries used simulated time. |
| Dorm | Room, Guide, commissions and resident progress were checked across restarts. Isolated tests covered Mood boundaries, duplicate rewards and all 34 supplied room layouts. |
| Earlier gameplay checks | Normal Chapter 1, solo training, selected War Zone, Simulated Battlefield and Phantom Pain Cage stages, character progression and Music Player favorites worked on an existing local profile. |

## Known limits

- The official server's future shard selection, complete resident reward rules and Service certificate progress counter are unavailable. Service stays open locally. Event Shop was locked during comparison. Individual retail offers have not all been verified.
- Co-op, other regions, full story coverage, a completely disconnected client and fresh-client gameplay with these ZIPs remain unverified. The server binds to loopback. The game client can still make external requests.
- Some achievements lack progression rules. Earlier combat checks had occasional animation, audio, positioning and result-camera warnings. A saved score alone does not verify its display after relogging.

## Source and checksums

The [reviewed changes](pgr-4.9.1-reviewed-source.zip) include 39 C# files, 28 resources and the Progression starter list for this update. The [Dorm subset](pgr-4.9.1-dormitory-custom-source.zip) overlaps that archive. See [reconstruction instructions](SOURCE-COVERAGE.md) and [Dorm rules](SOURCE.md).

| v3 archive | SHA-256 |
| --- | --- |
| Progression Windows x64 | `7904161cf2aa73591d77877b00753acf3b13e9caaaf1a240038d7758382b1324` |
| Regular Windows x64 | `0cf6e1c766eaacd9180c4f8f1448d51ce5873b8b418e33d1bbd1f76d56e61928` |
| Reviewed changes | `c2cd6826f177f31d463bd768528faf2f0f766e0995e248cdb8e58eeeac4e02d4` |
| Dorm subset | `a4691970fa98e2c607c148de0222e0651bc364edcfb07dcaee68c89675cbf813` |

## Previous downloads

For rollback, use the original backup from that version.

[Progression v2](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/download/pgr-4.9.1-1824265-20261212/PGR-4.9.1-Progression-v2-Chapters-Windows-x64.zip) · [Progression v1](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/download/pgr-4.9.1-1824265-20261212/PGR-4.9.1-Progression-3x-Windows-x64.zip) · [Earlier Regular](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/download/pgr-4.9.1-1824265-20261212/pgr-4.9.1-portable-server-windows-x64.zip)

| Earlier archive | SHA-256 |
| --- | --- |
| Progression v2 Windows server | `b6be09cb244b896778427d372724d379fe14e9ccded0323a85c5c0bc186f194d` |
| Progression v1 Windows server | `8c675fb7deb83b0d399aaf8272d2d2335e8c8dccde3394a343d21e5d0f755067` |
| Regular Windows server | `ba79be342f0d111230cab94428f3dd8099aa31833f9e2d77fad0843b79d2aad5` |
