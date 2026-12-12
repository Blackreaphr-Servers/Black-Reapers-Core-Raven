# Punishing: Gray Raven private server

**Windows x64 · English 4.9.1 content · Index 1824265 · December 12, 2026**

[Download the portable Windows server](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/latest/download/pgr-4.9.1-portable-server-windows-x64.zip) · [Release notes](https://github.com/Blackreaphr-Servers/pgr-private-server/releases/latest) · [Reviewed source](SOURCE-COVERAGE.md)

This is a local, solo server built on [InfiniteLoop / AscNet 1.0.35](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35). It includes the server, .NET runtime, PowerShell and MongoDB. You supply a compatible game client and its setup. No game files, accounts or saved progress are bundled.

## Start and stop

1. Download **pgr-4.9.1-portable-server-windows-x64.zip** from Releases. The two ZIPs on the Code tab contain source changes.
2. Extract the whole download to a new writable folder on Windows x64.
3. Double-click **Start server.cmd**. Wait for the message that the server is running on loopback. Keep the window open while playing.
4. Press **Enter** in that window to stop. Wait for shutdown to finish before copying your save.

The server uses local TCP ports **8080**, **2335** and **27017**. If startup reports a busy port, close any other running copy first.

**Upgrading from an earlier release?** Stop the old server, back up its entire `data` folder and keep the old installation intact. A new extraction starts with a fresh local database. Automatic save migration has not been tested.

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
| Portable download | Extracted to a fresh folder. Three server starts and clean shutdowns. All three ports returned to idle. |
| Shop | 130 automated checks and four regression suites passed. Three complete in-game sessions on test, then three on stable. All 24 Daily and Voucher catalogs loaded. Reset boundaries used simulated time. |
| Dorm | Room, Guide, commissions and resident progress were checked across restarts. Isolated tests covered Mood boundaries, duplicate rewards and all 34 supplied room layouts. |
| Earlier gameplay checks | Normal Chapter 1, solo training, selected War Zone, Simulated Battlefield and Phantom Pain Cage stages, character progression and Music Player favorites worked on an existing local profile. |

## Known limits

- The official server's future shard selection, complete resident reward rules and Service certificate progress counter are unavailable. Service stays open locally. Event Shop was locked during comparison. Individual retail offers have not all been verified.
- Co-op, other regions, full story coverage, a completely disconnected client and fresh-client gameplay with this ZIP remain unverified. The server binds to loopback. The game client can still make external requests.
- Some achievements lack progression rules. Earlier combat checks had occasional animation, audio, positioning and result-camera warnings. A saved score alone does not verify its display after relogging.

## Source and checksums

The [full source changes](pgr-4.9.1-reviewed-source.zip) cover 25 C# files and 26 resources. The [Dormitory subset](pgr-4.9.1-dormitory-custom-source.zip) is included for focused review. Both reconstruct against the same pinned upstream release. See [source coverage](SOURCE-COVERAGE.md) and [Dormitory notes](SOURCE.md).

| December 12 archive | SHA-256 |
| --- | --- |
| Portable Windows server | `ba79be342f0d111230cab94428f3dd8099aa31833f9e2d77fad0843b79d2aad5` |
| Full source changes | `840e394fd7fe84b5dc9e4b5d3a70b6bb3be1e451caa3b2f7e64d757a4ab6b06d` |
| Dormitory source | `c803346c58960fd4fa2d7e7370fca05f9164f6f06d5ba3d761a38b80f7b77d0c` |
