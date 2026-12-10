# Reviewed custom server source

The server baseline is [InfiniteLoop 1.0.35](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35), paired locally with the English PGR 4.9.1 client.

This expanded backup includes one additional Dormitory notification edit in the account handler, for five changed C# server files in total. The only new AccountModule content sent here is the Dormitory reset/load notification change. The authentication implementation is provided separately by the baseline. All five reconstructed files match the installed source after newline normalization, and their source document hashes match the deployed server's portable PDB. The client patch, launcher, runtime configuration and assets are outside this server source backup.

## Source layout

- custom-src contains local source files that can be read directly.
- source-edits.json contains our literal changes and positions in the pinned baseline. Substantive lines reused from the baseline are represented by file and line references.
- excluded-source.json lists the scoped changes kept separate.
- SHA256SUMS records the archive's source and metadata checksums.

To reconstruct the reviewed files, unpack the archive and run `py -3 replay_reviewed_source.py BASELINE NEW-DIRECTORY` with the matching local baseline checkout. The script verifies baseline hashes and writes a new directory containing only the reconstructed files. Keep the baseline and the local runtime dependencies separately for a full build.
