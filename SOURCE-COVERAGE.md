# Black-Reapers Core | Raven source coverage

**December 12, 2026 · English content 1824265 · InfiniteLoop 1.0.35**

Download [pgr-4.9.1-reviewed-source.zip](pgr-4.9.1-reviewed-source.zip) for the full set of reviewed server changes. The [Windows server](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/latest) is ready to run and does not require this archive.

| Area | What the archive covers |
| --- | --- |
| Server code | 39 C# files across GameServer and SDKServer. Includes 29 edits against the pinned upstream source and 10 new files. |
| Server data | 28 configuration and table files, including the English version mapping, Shop catalogs, resident reward rules, Mood table, Guide settings, furniture, progression, mail, events, multi-run limits and Quick Clear maps. |
| Dorm subset | The smaller [Dorm archive](SOURCE.md) overlaps this one. Use either this full set or the subset for review. Applying both is unnecessary. |

## Reconstruct the changes

1. Obtain the source for [InfiniteLoop 1.0.35](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35). The baseline directory should contain `AscNet.GameServer` and `AscNet.SDKServer`.
2. Extract the reviewed source archive separately. From that directory, run the command below with Python 3.10 or newer. Replace the first path with the baseline directory and the second with a directory that does not yet exist.

```powershell
py -3 replay_reviewed_source.py "..\InfiniteLoop-1.0.35" "..\PGR-server-edits"
```

The script verifies each edited file's baseline hash, applies the edits in reverse order and checks the results before creating the output directory. C# hashes use UTF-8 with LF line endings and a final newline. Resources retain their original bytes. The output contains only changed files. Integrate those paths into a separate working copy of the pinned source to build the project.

`source-edits.json` records zero-based, end-exclusive line ranges. `custom-src/` holds new C# files and resources. `SHA256SUMS` covers the archive contents and `excluded-source.json` records exclusions.

## Edition settings

Both editions use the same server logic. The Progression package sets `ASCNET_PROGRESSION_STORY_XP` to `3` and uses the six-item starter list in `edition/Progression/default_items.json`. Copy that list to `Resources/Configs/default_items.json` only for Progression. Its portable save directory is `progression-data`. Regular keeps its default items, unsets that variable and uses `data`. Packaging and client setup are separate from these source changes.

## Verification

All 39 C# changes and 28 resources were reconstructed against the pinned baseline and checked against the source or deployed data. The serum suite used isolated records and simulated results. A full rebuild from a clean checkout has not been tested. No game client, launcher settings, profiles, saves, logs or debug symbols are included.
