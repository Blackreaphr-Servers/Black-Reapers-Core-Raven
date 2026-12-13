# Punishing: Gray Raven private server

**Windows x64 · English 4.9.1 content · Index 1824265 · December 12, 2026**

## Choose a server

| Windows x64 download | Starting point | Save folder |
| --- | --- | --- |
| [Progression 3×](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/download/pgr-4.9.1-1824265-20261212/PGR-4.9.1-Progression-3x-Windows-x64.zip) | Level 1 with Lucia. Earn characters and R&D tickets through play. Story battles that award Commandant EXP grant three times the usual amount. | `progression-data` |
| [Regular server](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/download/pgr-4.9.1-1824265-20261212/pgr-4.9.1-portable-server-windows-x64.zip) | Original December 12 rules, regular EXP and starter currency. | `data` |

Both downloads include the local solo server, .NET runtime, PowerShell and MongoDB. Bring your own compatible game client and setup. Neither download includes game files, accounts or saved progress. The server is based on [InfiniteLoop / AscNet 1.0.35](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35).

[Release notes and downloads](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/tag/pgr-4.9.1-1824265-20261212) · [Regular server source coverage](SOURCE-COVERAGE.md)

## Start and stop

1. Close any running local server. Download one of the **Windows x64** ZIPs above. The ZIPs in the Code tab contain source changes.
2. Extract the whole ZIP into a new writable folder. Keep any earlier installation and its login intact.
3. Double-click **Start server.cmd**. Wait for the loopback message and keep the window open while playing. Use a fresh local login for a new campaign.
4. Close the game, then press **Enter** in the server window. Wait for shutdown before switching editions or backing up the entire save folder listed above.

The server uses local TCP ports **8080**, **2335** and **27017**. Run one edition at a time. A fresh installation starts a separate campaign. It leaves completed saves and their claimed rewards intact. Automatic migration between editions has not been tested.

## Progression 3×

Finish the prologue to start Chapter 1. First clears of Normal 1-1 through 1-8 each grant **18 Commandant EXP**. Claim Liv after 1-3 and earn 250 Basic R&D tickets from the guide after 1-8. Replaying a stage keeps its normal replay rewards. The multiplier leaves character EXP, item quantities and non-story battles unchanged.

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
| Progression 3× | Three game logins and clean exits on test followed by three on stable. Isolated server checks through 1-8 reached level 12 at 3× and level 7 at 1×, with 210 Black Cards at either rate. The exported ZIP passed integrity checks. A separate PC and full playthrough remain untested. |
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
| Progression 3× Windows server | `8c675fb7deb83b0d399aaf8272d2d2335e8c8dccde3394a343d21e5d0f755067` |
| Regular Windows server | `ba79be342f0d111230cab94428f3dd8099aa31833f9e2d77fad0843b79d2aad5` |
| Regular server source changes | `840e394fd7fe84b5dc9e4b5d3a70b6bb3be1e451caa3b2f7e64d757a4ab6b06d` |
| Dormitory source | `c803346c58960fd4fa2d7e7370fca05f9164f6f06d5ba3d761a38b80f7b77d0c` |
