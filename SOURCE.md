# Black-Reapers Core | Raven Dormitory changes

**December 12, 2026 · English content 1824265**

The [Dormitory source archive](pgr-4.9.1-dormitory-custom-source.zip) covers 14 C# files and 9 related resources. It includes the original Chores fixes plus the newer Guide and mission checks, special residents, furniture placement, recovery, conversation rewards and Good Mood threshold.

| Behavior | Local rule |
| --- | --- |
| Chores | Daily reset at 05:00 UTC. Quick Substitute costs 60 Mood and grants 10 bonus Decor Coins per worker. |
| Room recovery | Uses the room's Beauty, Utility and Comfort scores. A rate can stay negative in a room with insufficient decoration. |
| Resident events | Single and bulk completion share payout handling. Repeating a completed event does not grant a second reward. |
| Mood | Good Mood starts at 80 on the English scale. Conversation gifts use the resident's Mood before the conversation. |

The Mood bands come from the client table. Gift eligibility, coin allowances and the choice of follow-up rewards are local rules. The official server's complete award table is unavailable.

## Inspect or restore

Extract the archive and use Python 3.10 or newer with a local copy of [InfiniteLoop 1.0.35](https://github.com/reiserFSs/InfiniteLoop/releases/tag/1.0.35).

```powershell
py -3 replay_reviewed_source.py "..\InfiniteLoop-1.0.35" "..\PGR-Dorm-edits"
```

The output path must be new. The script verifies the baseline and reconstructed hashes before writing. The archive includes shared handlers that also contain changes used by other features. This subset is for review. Use the [full source changes](SOURCE-COVERAGE.md) for integration, or the [Windows download](https://github.com/Blackreaphr-Servers/Black-Reapers-Core-Raven/releases/latest) to run the server.
