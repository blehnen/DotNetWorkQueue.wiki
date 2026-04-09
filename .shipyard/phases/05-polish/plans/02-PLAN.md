---
phase: 05-polish
plan: 02
wave: 2
dependencies: ["01"]
must_haves:
  - Zero wiki pages reference net48, netstandard2.0, .NET Framework 4.8 as supported targets
  - Zero wiki pages reference Schyntax or dynamic LINQ as current features (MigrationGuide may reference historically)
  - All sidebar links resolve to existing pages
  - No remaining MANIFEST typos in wiki content pages
  - RetryDelayConfiguration.md "explictly" typo fixed
files_touched:
  - RetryDelayConfiguration.md
  - _Sidebar.md
  - _Footer.md
tdd: false
---

# Plan 02 — Consistency Pass + Final Verification (Wave 2)

## Context

All wiki pages have been updated through Phases 2-4, and Plan 01 created the two new pages (`MigrationGuide.md`, `DashboardDocker.md`) and updated the sidebar. This plan performs the final consistency pass to catch any remaining issues and verify the full wiki is clean.

### Pre-Pass Audit Results

Grep scans performed during planning confirmed the following current state:

| Check | Result |
|-------|--------|
| `net48` / `netstandard2.0` / `.NET Framework 4.8` / `.NET Standard 2.0` in wiki pages | **CLEAN** -- matches only in `.shipyard/` files, zero in wiki content |
| `AbortWorkerThreadsWhenStopping` in wiki pages | **CLEAN** -- matches only in `.shipyard/` files |
| `DotNetWorkQueue.Logging.LogLevel` / `Log.Log(` in wiki pages | **CLEAN** -- matches only in `.shipyard/` files |
| Sidebar typos ("Additonal", "Posion") | **CLEAN** -- already fixed in previous phases |
| Home.md "loose" typo | **CLEAN** -- already fixed in Phase 2 |
| MANIFEST typos in wiki content | **1 REMAINING**: `RetryDelayConfiguration.md` line 9 "explictly" |
| `DotNetWorkQueue.Samples` links | Present on 18+ wiki content pages (all transport pages, consumer/producer pages, Dashboard, Monitoring, Metrics) |
| `_Footer.md` | Single line pointing to GitHub issues -- adequate, no changes needed |

### Remaining Work

1. Fix the one remaining typo (`RetryDelayConfiguration.md`)
2. Verify all sidebar links resolve to existing `.md` files
3. Run the full ROADMAP Phase 5 verification suite to confirm all success criteria are met

---

## Tasks

<task id="1" files="RetryDelayConfiguration.md" tdd="false">
  <action>
  Fix the last remaining MANIFEST typo in `/mnt/f/git/dotnetworkqueue.wiki/RetryDelayConfiguration.md`:

  - Line 9: Change "explictly" to "explicitly"

  This is the only unfixed typo from the Phase 1 audit MANIFEST across all 60 wiki pages.
  </action>
  <verify>grep -i "explictly" /mnt/f/git/dotnetworkqueue.wiki/RetryDelayConfiguration.md; echo "exit: $?"</verify>
  <done>Grep returns no matches (exit code 1), confirming the typo is fixed. The word "explicitly" is now spelled correctly.</done>
</task>

<task id="2" files="_Sidebar.md" tdd="false">
  <action>
  Verify every link in `/mnt/f/git/dotnetworkqueue.wiki/_Sidebar.md` resolves to an existing wiki page.

  Extract all page names from wiki links (pattern: `wiki/PAGENAME)`) and confirm each `PAGENAME.md` file exists in `/mnt/f/git/dotnetworkqueue.wiki/`.

  Expected pages that must exist (44 total from current sidebar):
  - Home, Usage, Producer, ProducerMethod, ProducerConfiguration
  - Consumer, ConsumerMethod, ConsumerConfiguration
  - ConsumerAsync, ConsumerMethodAsync, ConsumerAsyncConfiguration, ConsumerAsyncWorkGroup
  - Logging, Admin, Metrics, Trace, Monitoring
  - MessageInterception
  - Dashboard, DashboardConfiguration, DashboardApi, DashboardUi, DashboardClient, DashboardDocker (NEW)
  - MaintenanceMode, MessageHistory
  - Transports, SqlServerTransport, UserDequeueColumns, RedisTransport, RedisPoisonMessages
  - SQLiteTransport, SQLiteInMemoryDB, PostGreTransport, LiteDbTransport, MemoryTransport
  - Scheduler, JobScheduler, SchedulerTimeSettings, SchedulerQueueCreation, SchedulerRedundancy
  - MigrationGuide (NEW)

  If any link target is missing, report it. Do NOT create missing pages -- report the broken link for investigation.

  Also verify no Schyntax references remain in non-MigrationGuide wiki pages by running:
  `grep -rli "schyntax" /mnt/f/git/dotnetworkqueue.wiki/*.md | grep -v MigrationGuide | grep -v .shipyard`

  And verify the MigrationGuide.md only references Schyntax historically (in a "before" context), not as a current feature.
  </action>
  <verify>cd /mnt/f/git/dotnetworkqueue.wiki && grep -oP 'wiki/\K[^)]+' _Sidebar.md | while read page; do [ ! -f "${page}.md" ] && echo "BROKEN: ${page}.md"; done; echo "---"; grep -rli "schyntax" *.md | grep -v MigrationGuide.md | grep -v _Sidebar.md; echo "exit: $?"</verify>
  <done>Link verification outputs nothing before the separator (all sidebar links resolve). Schyntax grep returns no matches outside MigrationGuide.md (exit code 1). All 44+ sidebar link targets exist as files.</done>
</task>

<task id="3" files="" tdd="false">
  <action>
  Run the complete Phase 5 verification suite from ROADMAP.md to confirm all success criteria are met. This is a read-only verification task -- no files are modified.

  Execute these verification commands from the ROADMAP:

  1. **New pages exist:**
     `ls /mnt/f/git/dotnetworkqueue.wiki/MigrationGuide.md /mnt/f/git/dotnetworkqueue.wiki/DashboardDocker.md`

  2. **Full stale reference scan across ALL wiki pages:**
     `grep -rl "net48\|netstandard2\.0\|\.NET Framework 4\.8\|\.NET Standard 2\.0" /mnt/f/git/dotnetworkqueue.wiki/*.md`
     Expected: no results

  3. **AbortWorkerThreadsWhenStopping removed:**
     `grep -rl "AbortWorkerThreadsWhenStopping" /mnt/f/git/dotnetworkqueue.wiki/*.md`
     Expected: no results

  4. **Broken logging API removed:**
     `grep -rl "DotNetWorkQueue\.Logging\.LogLevel" /mnt/f/git/dotnetworkqueue.wiki/*.md`
     Expected: no results

  5. **All MANIFEST typos fixed:**
     `grep -ri "requries\|canelazation\|amoong\|explictly\|seriaization\|messsage\|initalization\|decyrpt\|seperate\|accssed\|Additonal\|Posion" /mnt/f/git/dotnetworkqueue.wiki/*.md`
     Expected: no results

  6. **Migration guide content verification:**
     `grep -c "cron\|Cronos\|Thread\.Abort\|Schyntax\|LINQ.*removed\|Previous()" /mnt/f/git/dotnetworkqueue.wiki/MigrationGuide.md`
     Expected: multiple matches (6+)

  7. **Sidebar entries for new pages:**
     `grep -c "DashboardDocker\|MigrationGuide" /mnt/f/git/dotnetworkqueue.wiki/_Sidebar.md`
     Expected: 2

  If any check fails, report the specific failure. Do NOT fix issues in this task -- this is verification only.
  </action>
  <verify>cd /mnt/f/git/dotnetworkqueue.wiki && ls MigrationGuide.md DashboardDocker.md && echo "---CHECK2---" && grep -rl "net48\|netstandard2\.0\|\.NET Framework 4\.8\|\.NET Standard 2\.0" *.md; echo "exit2: $?" && echo "---CHECK3---" && grep -rl "AbortWorkerThreadsWhenStopping" *.md; echo "exit3: $?" && echo "---CHECK4---" && grep -rl "DotNetWorkQueue\.Logging\.LogLevel" *.md; echo "exit4: $?" && echo "---CHECK5---" && grep -ri "requries\|canelazation\|amoong\|explictly\|seriaization\|messsage\|initalization\|decyrpt\|seperate\|accssed\|Additonal\|Posion" *.md; echo "exit5: $?" && echo "---CHECK6---" && grep -c "cron\|Cronos\|Thread\.Abort\|Schyntax\|LINQ.*removed\|Previous()" MigrationGuide.md && echo "---CHECK7---" && grep -c "DashboardDocker\|MigrationGuide" _Sidebar.md</verify>
  <done>All 7 checks pass: (1) both new files exist, (2-4) exit codes are 1 (no stale references), (5) exit code is 1 (no remaining typos), (6) count is 6+, (7) count is 2. Phase 5 success criteria are fully met.</done>
</task>
