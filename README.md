# Punishing: Gray Raven private server

Status as of **December 9, 2026**. The local Windows setup uses **InfiniteLoop / AscNet 1.0.35**, a local MongoDB save, and the **English 4.9.1 Steam client** with asset index **1760520**. The existing desktop shortcut starts the stack, reuses the local sign-in, and reaches the lobby at 2560 × 1440 fullscreen. [InfiniteLoop upstream project](https://github.com/reiserFSs/InfiniteLoop)

## What works

| Area | Verified behavior |
| --- | --- |
| Opening story and navigation | All 12 Normal Chapter 1 stages were cleared on the local profile. The launcher reopened the lobby with saved sign-in. Members, Battle, Study, Trial Zone, and solo training were reached through the normal menus. |
| Solo combat and settlement | 2B and Leia were tested in Dummy Training. Seven additional sessions, covering Simulated Battlefield, War Zone, and Phantom Pain Cage, entered and settled through the backend. All six distinct stages were marked passed in MongoDB, with War Zone bests and Pain Cage scores saved. |
| Roster and account progression | The local profile retains 86 frames, their equipment, CUBs, Memories, and Awakening state. The provisioned save includes 464 character coatings, five alternate colors, 151 weapon coatings, and 17 home scenes. Character and equipment progression survived restart, and the locally eligible achievement rewards were claimed. |
| Dormitory | The room, furniture, and residents load. Chores completed and paid Decor Coins. The December 9 server update sets the daily reset to **05:00 UTC**, lets regular jobs start with enough Stamina, and shows Quick Substitute’s **10 bonus Decor Coins per worker** and **60 Mood** cost. The reset time was checked in-game and 25 isolated checks covered reset, carryover, and duplicate claims. Commissions showed active timers and prior payout receipts. |
| Leia assets and practice | The client accepted the matching asset index and loaded the shipped hotfix. Both outfits rendered distinct effects in native practice. Basic strings, sample orb chains, Ribbon Circuit, and both Signature variants were exercised on the regular outfit. |
| Music Player | A favorite was added successfully after the fix, and the newly unlocked track played in-game. |

## Gaps and unverified behavior

- Main-story coverage beyond Normal Chapter 1, co-op, and full retail scoring parity remain unverified. Only selected stages and training characters were tested. Pain Cage score writes were checked in the database, with in-game score readback after relog still unverified.
- Earlier War Zone and Nozzle fights showed position, animation, audio, or result-camera warnings. The newer asset index and representative practice runs worked, while a same-stage War Zone retest and Nozzle’s result transition remain open. There is no captured audio comparison.
- Achievement entries without local server rules still lack progression tracking. The tested Dormitory room also needs enough décor before occupants start recovering Stamina and Mood.
- Game login and gameplay traffic used loopback. The client also made external connections during startup, so a fully internet-disconnected run remains unverified. Other regions and client versions were outside this validation.

## Repository contents

The [custom server source archive](pgr-4.9.1-dormitory-custom-source.zip) contains the Dormitory Chores C# changes across four server files, with baseline hashes and reconstruction notes. [Source notes](SOURCE.md) document the baseline and verification. The full upstream server tree, game client, game assets, runtime binaries, saves, and credentials are separate from this archive.
