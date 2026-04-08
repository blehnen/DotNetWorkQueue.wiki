# Phase 3 Plan Critique: Transport Pages
**Date:** 2026-04-08  
**Type:** Plan feasibility review  
**Verdict:** READY

---

## Plan Summary

| # | Plan | Wave | Tasks | Files | Depends | Status |
|---|------|------|-------|-------|---------|--------|
| 1 | Transports Overview | 1 | 1 | 1 | none | READY |
| 2 | SQL Server | 2 | 3 | 4 | [1] | READY |
| 3 | Redis | 2 | 3 | 3 | [1] | READY |
| 4 | PostgreSQL | 2 | 3 | 3 | [1] | READY |
| 5 | SQLite | 2 | 3 | 4 | [1] | READY |
| 6 | LiteDb | 2 | 3 | 3 | [1] | READY |
| 7 | Memory | 2 | 1 | 1 | [1] | READY |

**Total Tasks:** 17  
**Constraint Compliance:** All plans ≤3 tasks. Wave 2 plans depend only on Wave 1. No circular dependencies.

---

## Per-Plan Analysis

### Plan 1: Transports Overview (Wave 1)
- **Files touched:** 1 (Transports.md)
- **Tasks:** 1
- **File existence:** ✓ Transports.md exists
- **Scope:** Remove version claims, add NuGet packages and init class table
- **Verification:** Task includes explicit grep checks for removed content (Redis 3.0.x, Windows 2008R2, SQL Server 2008/2014, NSQ, Disque)
- **Status:** READY

---

### Plan 2: SQL Server (Wave 2)
- **Files touched:** 4 (SqlServerTransport.md, SqlServerOptions.md, SqlServerQueueCreationOptions.md, UserDequeueColumns.md)
- **Tasks:** 3 (all ≤3 ✓)
- **File existence:** ✓ All 4 files exist in wiki root
- **Coverage:**
  - Task 1: Logging API fix, feature list, cross-references, samples link, typo "requries"
  - Task 2: Full property documentation (EnablePriority, EnableStatus, EnableHeartBeat, EnableDelayedProcessing, EnableStatusTable, EnableRoute, EnableMessageExpiration, EnableHoldTransactionUntilMessageCommitted, EnableHistory, QueueType, AdditionalColumns, AdditionalConstraints, AdditionalColumnsOnMetaData + HistoryOptions sub-properties)
  - Task 3: **Critical spelling fix** `EnableHoldTransactionUntilMessageCommitted` (double t), EnableRoute, cross-references, typos (seperate → separate, automaticly → automatically). UserDequeueColumns already verified as correct.
- **Roadmap criteria coverage:** ✓ Criterion 2 (double-t spelling), ✓ Criterion 5 (full Options documentation)
- **Verification commands:** All three tasks include explicit exit code checks
- **Status:** READY

---

### Plan 3: Redis (Wave 2)
- **Files touched:** 3 (RedisTransport.md, RedisOptions.md, RedisPoisonMessages.md)
- **Tasks:** 3
- **File existence:** ✓ All 3 files exist
- **Coverage:**
  - Task 1: Logging API fix (ILogger pattern), feature list (add History tracking), cross-references (ConsumerMethod, MessageHistory), samples link
  - Task 2: **Critical property path fix** `DelayedProcessingConfiguration.MonitorTime` (currently wrong as `DelayedProcessingMonitorTime`). Full documentation: ClearExpiredMessagesBatchLimit, ClearErrorMessagesBatchLimit, MoveDelayedMessagesBatchLimit, ResetHeartBeatBatchLimit, SntpTimeConfiguration nested properties, MessageIdLocation
  - Task 3: Consumer code API update (QueueConnection, ConsumerQueueNotifications), typo fixes (messges, implemenations, belive, posion)
- **Roadmap criteria coverage:** ✓ Criterion 3 (correct property path), ✓ Criterion 5 (full Options documentation)
- **Verification commands:** grep counts for key properties, exit code checks
- **Status:** READY

---

### Plan 4: PostgreSQL (Wave 2)
- **Files touched:** 3 (PostGreTransport.md, PostGreOptions.md, PostGreQueueCreationOptions.md)
- **Tasks:** 3
- **File existence:** ✓ All 3 files exist
- **Coverage:**
  - Task 1: Logging API verification (already correct), feature list (add Routing, History tracking), cross-references, samples link
  - Task 2: Full property documentation (identical structure to SQL Server: EnablePriority, EnableStatus, EnableHeartBeat, EnableDelayedProcessing, EnableStatusTable, EnableRoute, EnableMessageExpiration, EnableHoldTransactionUntilMessageCommitted, EnableHistory, QueueType, AdditionalColumns, AdditionalConstraints, AdditionalColumnsOnMetaData + HistoryOptions)
  - Task 3: **Critical spelling fix** `EnableHoldTransactionUntilMessageCommitted` (already correct in code but needs verification), add EnableRoute, add cross-references, fix typos (seperate, automaticly)
- **Roadmap criteria coverage:** ✓ Criterion 2 (double-t spelling), ✓ Criterion 5 (full Options documentation)
- **Status:** READY

---

### Plan 5: SQLite (Wave 2)
- **Files touched:** 4 (SQLiteTransport.md, SQLiteOptions.md, SQLiteQueueCreationOptions.md, SQLiteInMemoryDB.md)
- **Tasks:** 3
- **File existence:** ✓ All 4 files exist
- **Coverage:**
  - Task 1: Logging API verification (already correct), feature list (add Routing, History, WAL mode), cross-references (ConsumerMethod, MessageHistory, SQLiteInMemoryDB), samples link
  - Task 2: Full property documentation including SQLite-specific EnableWalMode and **critical note** that `EnableHoldTransactionUntilMessageCommitted` is permanently `false` (present but disabled). HistoryOptions sub-properties documented.
  - Task 3a (SQLiteQueueCreationOptions): Add EnableRoute, verify EnableHistory and EnableHoldTransactionUntilMessageCommitted already exist, add cross-references, fix typos (seperate, automaticly)
  - Task 3b (SQLiteInMemoryDB): Add Version=3 clarification (protocol version indicator), add Serilog note (ILoggerFactory flexibility), logging already correct
- **Roadmap criteria coverage:** ✓ Criterion 5 (full Options documentation with EnableWalMode and HoldTransaction note)
- **Verification commands:** grep counts, exit code checks
- **Status:** READY

---

### Plan 6: LiteDb (Wave 2)
- **Files touched:** 3 (LiteDbTransport.md, LiteDbOptions.md, LiteDbQueueCreationOptions.md)
- **Tasks:** 3
- **File existence:** ✓ All 3 files exist
- **Coverage:**
  - Task 1: **Critical tab character check** (connection string). Verify verbatim string @"Filename=c:\temp\queue.db;Connection=shared;" is correct. Logging already correct. Feature list: add Heartbeat (always on), verify Priority not supported. Cross-references. Samples link.
  - Task 2: Full property documentation including fixed/immutable options (EnablePriority=false, EnableStatus=true, EnableHeartBeat=true always). Configurable options: EnableDelayedProcessing, EnableStatusTable, EnableRoute, EnableMessageExpiration, EnableHistory. HistoryOptions sub-properties. **Explicit note** that HoldTransaction, QueueType, AdditionalColumns, AdditionalConstraints are absent.
  - Task 3: Clarify EnableStatusTable default (false, not auto-enabled unlike relational transports). Add Heartbeat/Status sections noting they're always-on. Verify EnableHistory. Add EnableRoute. Add cross-references. Fix typos (seperate).
- **Roadmap criteria coverage:** ✓ Criterion 4 (no unescaped \t in connection string), ✓ Criterion 5 (full Options documentation including fixed properties)
- **Verification commands:** Tab character check, grep counts
- **Status:** READY

---

### Plan 7: Memory (Wave 2)
- **Files touched:** 1 (MemoryTransport.md)
- **Tasks:** 1
- **File existence:** ✓ MemoryTransport.md exists
- **Coverage:**
  - Task 1: NuGet clarification (add init class `MemoryMessageQueueInit`). Logging already correct. **Feature list correction:** Remove "Delayed messages" from supported features and remove the misleading SetDelay() code sample (Memory transport has EnableDelayedProcessing=false always). Add new "Options" section documenting EnableHistory as the only configurable flag. Cross-references (ConsumerMethod). No samples link (correct - repo doesn't have Memory samples).
- **Roadmap criteria coverage:** ✓ Criterion 5 (clarification that only EnableHistory is configurable)
- **Verification command:** grep for broken logging, ConsumerLinq, SetDelay (all should be absent after task)
- **Status:** READY

---

## Criterion Coverage Matrix

| Roadmap Criterion | Plan(s) | Status |
|-------------------|---------|--------|
| 1. No broken `Log.Log()` in transport pages | 2, 3, 4, 5, 6, 7 | ✓ COVERED |
| 2. `EnableHoldTransactionUntilMessageCommitted` double-t spelling (SqlServer, PostGre) | 2, 4 | ✓ COVERED |
| 3. `RedisOptions.md` correct property path `.DelayedProcessingConfiguration.MonitorTime` | 3 | ✓ COVERED |
| 4. `LiteDbTransport.md` no unescaped `\t` in connection string | 6 | ✓ COVERED |
| 5. All 5 Options stub pages document full property surface | 2, 3, 4, 5, 6 | ✓ COVERED |
| 6. `Transports.md` removes Redis 3.0.x, Windows 2008R2, SQL Server 2008 | 1 | ✓ COVERED |
| 7. Every transport with history support links to MessageHistory | 2, 3, 4, 5, 6 | ✓ COVERED |
| 8. Every transport page links to ConsumerMethod (not ConsumerLinq) | 2, 3, 4, 5, 6, 7 | ✓ COVERED |

---

## File Conflict Analysis

### Wave 2 Plan Independence Check
- Plan 2 (SQL Server): SqlServerTransport.md, SqlServerOptions.md, SqlServerQueueCreationOptions.md, UserDequeueColumns.md (shared with other transports - verified as read-only in task descriptions)
- Plan 3 (Redis): RedisTransport.md, RedisOptions.md, RedisPoisonMessages.md (no overlap with other plans)
- Plan 4 (PostgreSQL): PostGreTransport.md, PostGreOptions.md, PostGreQueueCreationOptions.md (no overlap)
- Plan 5 (SQLite): SQLiteTransport.md, SQLiteOptions.md, SQLiteQueueCreationOptions.md, SQLiteInMemoryDB.md (no overlap)
- Plan 6 (LiteDb): LiteDbTransport.md, LiteDbOptions.md, LiteDbQueueCreationOptions.md (no overlap)
- Plan 7 (Memory): MemoryTransport.md (no overlap)

**Shared file:** `UserDequeueColumns.md` is touched by Plan 2 task 3, but task description explicitly states "The page already has transport-specific parameter type notes... If the note block is already present and accurate, no changes needed" -- treated as read-only verification.

**Shared file:** `Transports.md` is foundational (Plan 1). All Wave 2 plans link back to it (read-only cross-references).

**Conflict assessment:** ✓ NO CONFLICTS. Plans are independent.

---

## Complexity Assessment

| Plan | Files | Tasks | Avg Complexity |
|------|-------|-------|-----------------|
| 1 | 1 | 1 | Low |
| 2 | 4 | 3 | Medium |
| 3 | 3 | 3 | High (property path fix) |
| 4 | 3 | 3 | Medium |
| 5 | 4 | 3 | High (WAL mode, HoldTransaction note) |
| 6 | 3 | 3 | High (tab character check, fixed properties) |
| 7 | 1 | 1 | Medium (remove delayed messages) |

**Flag:** Plans 3 (Redis property path), 5 (SQLite WAL + disabled feature note), and 6 (LiteDb fixed properties + tab check) are moderately complex but well-scoped. Task descriptions are concrete with exact grep commands. No plan exceeds 4 files or 3 tasks.

---

## Verification Command Quality

All plans include concrete, runnable verification commands:
- Explicit grep patterns for removed content
- Exit code checks (e.g., `; echo "exit: $?"`)
- Property name counts (e.g., `grep -c "EnablePriority|EnableStatus|..."`)
- Tab character detection (Plan 6 Task 1)

Example (Plan 2 Task 3):
```bash
grep -i "Commited[^d]\|seperate\|automaticly" /mnt/f/git/dotnetworkqueue.wiki/SqlServerQueueCreationOptions.md; echo "exit: $?"
```
This is measurable and reproducible.

---

## Dependency Graph

```
Plan 1 (Transports.md)
  └── [Wave 1 foundation, no dependencies]

Plan 2 (SQL Server)       Plan 3 (Redis)         Plan 4 (PostgreSQL)
Plan 5 (SQLite)           Plan 6 (LiteDb)        Plan 7 (Memory)
  └── [All depend on Plan 1]
  └── [All Wave 2, can run in parallel]
```

**Ordering:** Plan 1 must complete before Wave 2. Within Wave 2, any order or parallelization works. No circular dependencies. ✓ VALID

---

## Gap Analysis

### Must-Haves Coverage
- All 7 must-have lists align with task descriptions ✓
- All tasks have concrete success criteria ✓
- No vague requirements like "verify it works" or "ensure quality" ✓

### Potential Risks (Minor)
1. **Plan 3 Task 2 (Redis property path):** Task description correctly identifies the wrong path but builder must verify the correct property path exists in source before updating. Mitigation: grep verify command will catch if corrected path is not in the final file.

2. **Plan 6 Task 1 (Tab character check):** The verify command uses `-P "\t"` (Perl regex) to detect literal tabs. If markdown was already corrupted with a real tab character, this needs careful handling. Task description shows verbatim string @"..." which is correct C# syntax, but the bash command is precise.

3. **Plan 5 Task 2 (EnableWalMode, HoldTransaction always-false note):** Task requires documenting that EnableHoldTransactionUntilMessageCommitted is permanently disabled for SQLite. The task description is clear, but builder must verify the actual source behavior matches this claim.

### Critical Path
- All Phase 3 criteria depend on Wave 1 being complete
- Phase 3 must complete before Phase 4 (Phase 4 references consumer/producer pages which Phase 2 updated; Phase 3 references must be in place)

---

## Verdict: READY

**Recommendation:** Proceed with execution.

| Aspect | Status | Notes |
|--------|--------|-------|
| Plan scope | ✓ PASS | 7 plans, 17 tasks, all ≤3 tasks per plan |
| File existence | ✓ PASS | All 29 referenced files exist in wiki |
| Dependency ordering | ✓ PASS | Wave 1 → Wave 2 linear; no circular deps |
| File conflicts | ✓ PASS | No plan touches the same file destructively |
| Criterion coverage | ✓ PASS | All 8 Phase 3 success criteria are addressed |
| Verification | ✓ PASS | All 17 tasks include concrete, runnable checks |
| Complexity | ✓ PASS | No plan exceeds 4 files or 3 tasks |

**Estimated execution time:** 2-3 hours (1 Wave 1 task + 6 Wave 2 plans running in parallel, ~20-30 min per plan for comprehensive options documentation)

**Parallelization:** Plans 2-7 can run simultaneously after Plan 1 completes.
