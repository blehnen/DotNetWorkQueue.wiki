---
phase: 04-observability
plan: "2"
wave: 2
dependencies: ["1"]
must_haves:
  - Scheduler.md uses cron expressions (Cronos) instead of Schyntax; no Schyntax references remain as current syntax
  - Scheduler.md removes LinqExpressionToRun string expression and Thread.Sleep example
  - Scheduler.md links to ConsumerMethod (not ConsumerLinq) for processing scheduled jobs
  - SchedulerTimeSettings.md has initialized list and fixed typo
  - SchedulerQueueCreation.md uses QueueConnection and cron expression; AddUpdateJob signature matches source
  - JobScheduler.md exists as new page covering IJobSchedule API, cron syntax (5-field and 6-field), Cronos library, Description property, Previous() returning DateTimeOffset?
files_touched:
  - Scheduler.md
  - SchedulerTimeSettings.md
  - SchedulerQueueCreation.md
  - JobScheduler.md
tdd: false
---

# Plan 2 -- Scheduler Pages and New JobScheduler.md

**Wave 2 -- Depends on Plan 1.** Scheduler pages reference Trace.md (for activity `SchedulerMessageHandler`) and Metrics.md (for `WaitingOnTaskCounter`). Plan 1 ensures those are accurate before this plan links to them.

---

## Context for the builder

**Scheduler.md** is the most work-intensive page in this plan. The current page (76 lines) has these issues:
- Uses Schyntax expressions: `sec(0,5,10,15,20,25,30,35,40,45,50,55)`, `second(0,15,30,45)`, `min(*)`. All must become cron expressions.
- Contains `LinqExpressionToRun("(message, workerNotification) => System.Threading.Thread.Sleep(20000)")` -- a dynamic LINQ string expression that was removed from the library. Replace with a compiled lambda.
- References `[Linq Consumer](ConsumerLinq)` -- must be `[Method Consumer](ConsumerMethod)`.
- Has dead "See the WIKI" references without actual links.
- Variable name `connectionStringSqlite` used with `SqlServerMessageQueueInit` (copy-paste error).
- Typo "seperate" appears twice.
- Opening paragraph references Schyntax by name and links to its GitHub repo.

**Cron expression equivalents** (from RESEARCH.md section 4):
- `sec(0,5,10,15,20,25,30,35,40,45,50,55)` = `0,5,10,15,20,25,30,35,40,45,50,55 * * * * *` (6-field with seconds) or more concisely `*/5 * * * * *`
- `second(0,15,30,45)` = `0,15,30,45 * * * * *` (6-field) or `*/15 * * * * *`
- `min(*)` = `* * * * *` (5-field, every minute)

The library uses **Cronos** for parsing and supports both 5-field (minute granularity) and 6-field (second granularity) cron expressions.

**SchedulerTimeSettings.md** has two issues: uninitialized `List<IDisposable>` (line 8) and typo "accssed" (not visible in current file -- may be in a section not shown, or already fixed).

**SchedulerQueueCreation.md** already uses `QueueConnection` and `EnableHoldTransactionUntilMessageCommitted` (correctly spelled). The schedule expression `min(*)` on line 22 must become `* * * * *`. The `AddUpdateJob` signature uses the pre-created queue creator overload, which matches RESEARCH.md section 4 overload 2.

**SchedulerRedundancy.md** -- no changes needed per MANIFEST.

**JobScheduler.md** is a new page. RESEARCH.md section 4 provides the full `IJobSchedule` interface, `IScheduledJob` properties, `JobSchedulerContainer` setup, `AddUpdateJob` overloads, events, and cron implementation details.

---

## Task 1: Rewrite Scheduler.md from Schyntax to cron

<task id="1" files="Scheduler.md" tdd="false">
  <action>
  Rewrite `Scheduler.md` to replace all Schyntax content with cron (Cronos). Preserve the page structure (intro, example, stopping section) but update all content.

  **Opening paragraph:** Replace:
  - "Jobs may be scheduled using Schyntax" with "Jobs may be scheduled using cron expressions (powered by the [Cronos](https://github.com/HangfireIO/Cronos) library)."
  - Remove the Schyntax GitHub link.
  - "standard LINQ consumers" becomes "standard [Method consumers](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerMethod)".
  - Remove "Any LINQ statement that a linq producer supports can be scheduled" sentence (dynamic LINQ removed).
  - Keep the redundancy and clock-sync paragraphs but fix "seperate" to "separate".
  - Replace "See Schyntax for event scheduling format" with "See [Job Scheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/JobScheduler) for cron expression format and the `IJobSchedule` API."

  **Code example:** Replace entire code block with:

  ```csharp
  var queueConnection = new QueueConnection(queueName, connectionString);
  using (var jobContainer = new JobSchedulerContainer(QueueCreation))
  {
      using (var scheduler = jobContainer.CreateJobScheduler())
      {
          scheduler.OnJobQueueException += SchedulerOnJobQueueException;
          scheduler.OnJobQueue += SchedulerOnJobEnQueue;
          scheduler.OnJobNonFatalFailureQueue += SchedulerOnJobNonFatalFailureEnQueue;

          // Every 5 seconds (6-field cron with seconds column)
          scheduler.AddUpdateJob<SqlServerMessageQueueInit, SqlServerJobQueueCreation>(
              "test job1",
              new QueueConnection("sampleSQL", connectionString),
              "*/5 * * * * *",
              (message, workerNotification) => Console.WriteLine(message.MessageId.Id.Value));

          // Every 15 seconds
          scheduler.AddUpdateJob<RedisQueueInit, RedisJobQueueCreation>(
              "test job2",
              new QueueConnection("sampleRedis", connectionStringRedis),
              "*/15 * * * * *",
              (message, workerNotification) => Task.Delay(20000).Wait());

          // Every 5 seconds
          scheduler.AddUpdateJob<SqLiteMessageQueueInit, SqliteJobQueueCreation>(
              "test job3",
              new QueueConnection("sampleSQLite", connectionStringSqlite),
              "*/5 * * * * *",
              (message, workerNotification) => Console.WriteLine(message.MessageId.Id.Value));

          scheduler.Start();
          Console.WriteLine("Running - press any key to stop");
          Console.ReadKey(true);
      }
  }

  private static void SchedulerOnJobNonFatalFailureEnQueue(IScheduledJob scheduledJob, IJobQueueOutputMessage jobQueueOutputMessage)
  {
  }

  private static void SchedulerOnJobEnQueue(IScheduledJob scheduledJob, IJobQueueOutputMessage jobQueueOutputMessage)
  {
  }

  private static void SchedulerOnJobQueueException(IScheduledJob scheduledJob, Exception error)
  {
  }
  ```

  Key changes in the code:
  - Schyntax `sec(0,5,...)` becomes cron `*/5 * * * * *`
  - Schyntax `second(0,15,30,45)` becomes cron `*/15 * * * * *`
  - `LinqExpressionToRun(...)` string expression removed; replaced with compiled lambda `(message, workerNotification) => Task.Delay(20000).Wait()`
  - Variable `connectionStringSqlite` on the SQL Server job renamed to `connectionString` (was a copy-paste error)
  - SQLite job now correctly uses `connectionStringSqlite`
  - Redis job uses `connectionStringRedis` (was missing a variable name)
  - Event handler names cleaned up (removed double "On" prefix: `OnOnJobQueueException` becomes `OnJobQueueException`)

  **Consumer reference:** Change "To consume / process scheduled jobs, a Linq Consumer is used" to "To consume / process scheduled jobs, a [Method Consumer](https://github.com/blehnen/DotNetWorkQueue/wiki/ConsumerMethod) is used."

  **Stopping section:** Keep as-is (content is correct).
  </action>
  <verify>grep -i "schyntax\|LinqExpressionToRun\|ConsumerLinq\|sec(0,5\|second(0,15\|Thread\.Sleep\|seperate" /mnt/f/git/dotnetworkqueue.wiki/Scheduler.md; echo "exit: $?"</verify>
  <done>Scheduler.md uses cron expressions throughout. No Schyntax references, no LinqExpressionToRun, no Thread.Sleep, no ConsumerLinq link, no "seperate" typo. grep returns no matches (exit code 1). Page links to ConsumerMethod and JobScheduler pages.</done>
</task>

## Task 2: Fix SchedulerTimeSettings.md and SchedulerQueueCreation.md

<task id="2" files="SchedulerTimeSettings.md, SchedulerQueueCreation.md" tdd="false">
  <action>
  **SchedulerTimeSettings.md:**
  - Line 8: Change `private static List<IDisposable> _extraQueueContainers = new List<IDisposable>();` -- the current code has `new List<IDisposable>()` missing. Fix to include initialization. (Check if already correct; if `= new List<IDisposable>();` is present, no change needed.)
  - Search for typo "accssed" and fix to "accessed" if found.

  **SchedulerQueueCreation.md:**
  - Line 22: Change the Schyntax expression `"min(*)"` to the cron equivalent `"* * * * *"` (standard 5-field cron for "every minute").
  - Verify the `AddUpdateJob` call on line 18 uses the correct overload. Current code:
    ```csharp
    scheduler.AddUpdateJob<SqlServerMessageQueueInit>(createQueue,
        "test job5",
        queueConnection,
        "min(*)",
        (message, workerNotification) => Console.WriteLine(message.MessageId.Id.Value));
    ```
    This matches RESEARCH.md overload 2 (pre-created queue creator). The signature is correct. Only the schedule expression needs updating.
  - Add a brief note after the code block: "The schedule uses a standard 5-field cron expression (`minute hour day-of-month month day-of-week`). For second-level granularity, use a 6-field expression with a leading seconds column. See [Job Scheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/JobScheduler) for cron syntax details."
  </action>
  <verify>grep -i "min(\*)\|schyntax\|accssed" /mnt/f/git/dotnetworkqueue.wiki/SchedulerTimeSettings.md /mnt/f/git/dotnetworkqueue.wiki/SchedulerQueueCreation.md; echo "exit: $?"</verify>
  <done>SchedulerTimeSettings.md has initialized list and no "accssed" typo. SchedulerQueueCreation.md uses `"* * * * *"` cron expression instead of `"min(*)"`. grep returns no matches (exit code 1).</done>
</task>

## Task 3: Create new JobScheduler.md page

<task id="3" files="JobScheduler.md" tdd="false">
  <action>
  Create `/mnt/f/git/dotnetworkqueue.wiki/JobScheduler.md` as a new reference page for the cron scheduling API. Content structure:

  ```markdown
  #### Job Scheduler Reference

  The job scheduler uses cron expressions to define when jobs run. Cron parsing is handled by the [Cronos](https://github.com/HangfireIO/Cronos) library.

  ##### Cron Expression Format

  **5-field (minute granularity):**

  ```
  * * * * *
  | | | | |
  | | | | +-- Day of week (0-6, Sunday=0)
  | | | +---- Month (1-12)
  | | +------ Day of month (1-31)
  | +-------- Hour (0-23)
  +---------- Minute (0-59)
  ```

  **6-field (second granularity):**

  ```
  * * * * * *
  | | | | | |
  | | | | | +-- Day of week (0-6, Sunday=0)
  | | | | +---- Month (1-12)
  | | | +------ Day of month (1-31)
  | | +-------- Hour (0-23)
  | +---------- Minute (0-59)
  +------------ Second (0-59)
  ```

  The library auto-detects the format based on the number of fields.

  | Expression | Meaning |
  |-----------|---------|
  | `* * * * *` | Every minute |
  | `*/5 * * * *` | Every 5 minutes |
  | `0 */2 * * *` | Every 2 hours |
  | `0 9 * * 1-5` | 9 AM on weekdays |
  | `*/5 * * * * *` | Every 5 seconds (6-field) |
  | `*/15 * * * * *` | Every 15 seconds (6-field) |

  All times are UTC.

  ##### IJobSchedule API

  Each scheduled job exposes its schedule via the `IJobSchedule` interface:

  ```csharp
  public interface IJobSchedule
  {
      string OriginalText { get; }           // the cron expression as provided
      string Description { get; }            // human-readable (via CronExpressionDescriptor)
      DateTimeOffset Next();                 // next occurrence from now
      DateTimeOffset Next(DateTimeOffset after);
      DateTimeOffset? Previous();            // last occurrence (null if none in lookback window)
      DateTimeOffset? Previous(DateTimeOffset atOrBefore);
  }
  ```

  The `Description` property returns a human-readable string (e.g., `"Every 5 seconds"`) generated by the [CronExpressionDescriptor](https://github.com/bradymholt/cron-expression-descriptor) library.

  `Previous()` scans backward over a 48-hour lookback window. Returns `null` if no matching time exists within that window.

  ##### IScheduledJob Properties

  After calling `AddUpdateJob`, you receive an `IScheduledJob` with:

  | Property | Type | Description |
  |----------|------|-------------|
  | `Name` | `string` | Job name passed to `AddUpdateJob` |
  | `Schedule` | `IJobSchedule` | The cron schedule (see above) |
  | `Route` | `string` | Message route, if set |
  | `IsScheduleRunning` | `bool` | Whether the schedule timer is active |
  | `IsCallbackExecuting` | `bool` | Whether a job enqueue callback is in progress |
  | `IsAttached` | `bool` | Whether the job is attached to a scheduler |
  | `Window` | `TimeSpan` | Duplicate detection window |
  | `NextEvent` | `DateTimeOffset` | Next scheduled fire time |
  | `PrevEvent` | `DateTimeOffset` | Last scheduled fire time |

  Methods: `StartSchedule()`, `StopSchedule()`, `UpdateSchedule(string cronExpression)`, `UpdateSchedule(IJobSchedule schedule)`.

  ##### Scheduler Events

  | Event | On | When |
  |-------|----|------|
  | `OnJobQueueException` | `IJobScheduler` | Fatal exception adding job to queue |
  | `OnJobNonFatalFailureQueue` | `IJobScheduler` | Job skipped (already running or already executed for time slot) |
  | `OnJobQueue` | `IJobScheduler` | Job successfully enqueued |
  | `OnException` | `IScheduledJob` | Per-job exception |
  | `OnNonFatalFailureEnQueue` | `IScheduledJob` | Per-job skip |
  | `OnEnQueue` | `IScheduledJob` | Per-job enqueue |

  ##### Managing Jobs

  ```csharp
  // List all registered jobs
  var jobs = scheduler.GetAllJobs();

  // Remove a job by name
  bool removed = scheduler.RemoveJob("test job1");

  // Check shutdown state
  if (scheduler.IsShuttingDown) { /* ... */ }
  ```

  ##### Related Pages

  - [Scheduler](https://github.com/blehnen/DotNetWorkQueue/wiki/Scheduler) -- setup and usage
  - [Queue Creation](https://github.com/blehnen/DotNetWorkQueue/wiki/SchedulerQueueCreation) -- custom queue options for scheduled jobs
  - [Time Settings](https://github.com/blehnen/DotNetWorkQueue/wiki/SchedulerTimeSettings) -- clock sync and time providers
  - [Redundancy](https://github.com/blehnen/DotNetWorkQueue/wiki/SchedulerRedundancy) -- running multiple schedulers
  ```
  </action>
  <verify>test -f /mnt/f/git/dotnetworkqueue.wiki/JobScheduler.md && grep -c "Cronos\|IJobSchedule\|Previous()\|DateTimeOffset\|CronExpressionDescriptor\|6-field" /mnt/f/git/dotnetworkqueue.wiki/JobScheduler.md</verify>
  <done>JobScheduler.md exists. It covers 5-field and 6-field cron syntax, the IJobSchedule interface with Previous() returning DateTimeOffset?, the Description property (CronExpressionDescriptor), IScheduledJob properties, scheduler events, and job management. grep returns 6+.</done>
</task>
