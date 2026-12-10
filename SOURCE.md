# Punishing: Gray Raven 4.9.1 Dormitory custom source

The archive contains the December 9 custom server edits for the Dormitory daily reset, regular Chores eligibility and carryover, Quick Substitute payouts, and refresh notifications during a session. It includes 26 edits across four C# server files.

The base is the [InfiniteLoop 1.0.35 release](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35). The archive stores the literal C# insertions and the original line positions. It reconstructs the four installed files exactly after newline normalization, and each installed file matches a document hash in the deployed server's portable PDB.

To inspect or replay the delta, normalize the matching upstream file to UTF-8 with LF and a terminal newline, then check its baseline SHA-256. In descending start-line order, replace the given number of lines at each one-based position with the listed source lines. The reconstructed file must match the modified SHA-256. Use a separate working copy for reconstruction. The account bootstrap, client patch, upstream checkout, and local data are separate from this archive.
