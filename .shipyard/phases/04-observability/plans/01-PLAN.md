---
phase: 04-observability
plan: "1"
wave: 1
dependencies: []
must_haves:
  - Trace.md is a comprehensive reference with all 18 spans, common tags, ActivitySource setup, propagation, non-ASP.NET host, IWorkerNotification.Tracer child spans
  - Logging.md typo fixed; ILogger scope claim verified or qualified
  - Metrics.md has SDM instrument type clarification and meter name casing note
  - Admin.md verified correct (IAdminApi pattern, QueueStatusAdmin documented)
  - MessageHistory.md Memory transport support confirmed; config properties verified
  - MessageInterception.md security warnings present; IMessageInterceptor docs complete; typos fixed
files_touched:
  - Trace.md
  - Logging.md
  - Metrics.md
  - Admin.md
  - MessageHistory.md
  - MessageInterception.md
tdd: false
---

# Plan 1 -- Observability and Message Pages

**Wave 1 -- Foundation.** No dependencies. Scheduler pages (Plan 2) and the Monitoring page (Plan 3) cross-reference Trace.md and Metrics.md, so these must be correct first.

---

## Context for the builder

**Trace.md** was rewritten in Phase 2/3 from a 4-line stub to ~70 lines. It now has the ActivitySource name, ASP.NET/non-ASP.NET setup, propagation paragraph, and all 17 activity names in a table. However, it is still missing:
- The `SendMessage` span (Memory transport, 18th span -- see RESEARCH.md section 1)
- Common span tags (`Server`, `Queue`, `CorrelationId`, `Route`, `MessageId`, user-defined `TraceTags`)
- `IWorkerNotification.Tracer` for creating child spans inside handlers
- The `{DisplayName}` suffix explanation could be more specific (e.g., `GZip`, `TripleDes`)

**Logging.md** has a typo on line 3 (`explictly` should be `explicitly` per MANIFEST) -- but reading the current file, this typo may already be fixed by Phase 2. The ILogger scope claim (MessageId/CorrelationId auto-pushed) was flagged as unverified. RESEARCH.md does not confirm or deny `BeginScope` -- builder must check source or qualify the claim.

**Metrics.md** is already comprehensive. Three minor issues from MANIFEST: (1) SDM instrument type note, (2) meter name casing note, (3) Grafana screenshot external dependency note. All three are additive notes, not rewrites.

**Admin.md** was rewritten in Phase 2/3 to use `IAdminApi` pattern with `AddQueueConnection` and `QueueStatusAdmin` filtering. Verify it matches RESEARCH.md section 3 findings. If it already does, no changes needed.

**MessageHistory.md** was rewritten in Phase 2/3 to be comprehensive (125+ lines). Two MANIFEST findings: (1) Memory transport support claim -- RESEARCH.md section 6 **confirms** Memory transport supports history (via `MemoryMessageQueueInit.cs` lines 55-57). (2) Config properties -- RESEARCH.md section 6 lists all `HistoryTransportOptions` properties with defaults. Verify the page matches.

**MessageInterception.md** was updated in Phase 2/3 with security warnings and `IMessageInterceptor` interface docs. Five typo findings from MANIFEST may already be fixed. Verify completeness against RESEARCH.md section 5.

---

## Task 1: Enhance Trace.md with missing spans, common tags, and child span guidance

<task id="1" files="Trace.md" tdd="false">
  <action>
  Add three sections to the existing Trace.md content:

  1. **Add `SendMessage` to the activities table.** Insert a row for `SendMessage` with description "Message send (Memory transport)" between the existing rows. The table should now list 18 activities total (17 from audit + SendMessage from RESEARCH.md).

  2. **Add "Common Span Tags" section** after the Activities Reference table. Content from RESEARCH.md section 1 "Common Span Tags":

  ```markdown
  ###### Common Span Tags

  Every activity is tagged with contextual metadata:

  | Tag | Source | Notes |
  |-----|--------|-------|
  | `Server` | `IConnectionInformation.Server` | Transport server/host |
  | `Queue` | `IConnectionInformation.QueueName` | Queue name |
  | `CorrelationId` | Message headers | Cross-system correlation |
  | `Route` | Message route | Only present when routing is enabled |
  | `MessageId` | Queue message ID | Added by message-specific activities |

  You can also attach custom tags via `IAdditionalMessageData.TraceTags` when sending a message. These tags are propagated to all downstream activities for that message.
  ```

  3. **Add "Creating Child Spans" section** after Common Span Tags. Content:

  ```markdown
  ###### Creating Child Spans

  Inside a consumer handler, `IWorkerNotification` exposes the queue's `ActivitySource` via the `Tracer` property. Use it to create child spans that are automatically parented to the queue's current activity:

  ```csharp
  consumer.Start<MyMessage>((message, notification) =>
  {
      using var activity = notification.Tracer.StartActivity("ProcessOrder");
      activity?.SetTag("orderId", message.Body.OrderId);
      // your processing logic
  }, notifications);
  ```

  These child spans appear in your tracing backend as children of the `MessageHandler` or `MessageHandlerAsync` span.
  ```

  4. **Clarify `{Name}` suffix** in the existing table. Change the description for the serializer/interceptor rows to mention specific examples: "(e.g., `MessageSerializerMessageToBytesJsonSerializer`, `MessageInterceptorMessageToBytesGZip`)".
  </action>
  <verify>grep -c "SendMessage\|Common Span Tags\|Creating Child Spans\|Tracer" /mnt/f/git/dotnetworkqueue.wiki/Trace.md</verify>
  <done>Trace.md contains 18 activity rows in the table (including SendMessage). "Common Span Tags" section lists Server, Queue, CorrelationId, Route, MessageId, and TraceTags. "Creating Child Spans" section shows IWorkerNotification.Tracer usage. grep returns a count of 4 or more.</done>
</task>

## Task 2: Apply minor fixes to Logging.md, Metrics.md, and Admin.md

<task id="2" files="Logging.md, Metrics.md, Admin.md" tdd="false">
  <action>
  **Logging.md:**
  - Fix typo `explictly` to `explicitly` on line 3 (if not already fixed).
  - For the ILogger scope claim (lines 34-47): the claim that `MessageId` and `CorrelationId` are auto-pushed via `ILogger` scope is unverified by audit. Either verify by checking DotNetWorkQueue source for `BeginScope` in the message handler pipeline decorators, OR qualify the claim by changing "automatically pushed" to "pushed when the logging scope decorator is active" and adding a note: "> **Note:** Scope injection depends on the message handler pipeline. If you bypass the standard consumer `Start()` method, scope values may not be present."

  **Metrics.md:**
  - After line 3 ("Metrics use `System.Diagnostics.Metrics`..."), add a note clarifying the SDM instrument mapping:

  ```markdown
  > **Note for advanced users:** The library's metric abstractions map to `System.Diagnostics.Metrics` (SDM) types as follows: Counter = `UpDownCounter<long>`, Meter = `Counter<long>` (monotonic), Histogram = `Histogram<long>`, Timer = `Histogram<double>` (unit: ms), Gauge = `ObservableGauge<double>`. Some metric backends display the SDM type name rather than the library's abstraction name.
  ```

  - On line 13, where the wiki says metrics are prefixed with `dotnetworkqueue.{queueName}`, add a parenthetical: "All metrics are published under the **`DotNetWorkQueue`** meter name (PascalCase as registered; some backends normalize to lowercase)."

  - At line 104 (Grafana screenshot), add a note after the image: "> This screenshot is hosted in the [samples repo](https://github.com/blehnen/DotNetWorkQueue.Samples). If the image fails to load, visit the samples repo directly."

  **Admin.md:**
  - Verify the page matches RESEARCH.md section 3: `IAdminApi` with `AddQueueConnection` returning `Guid`, `Count(Guid, QueueStatusAdmin?)`, `QueueStatusAdmin.Waiting`/`.Processing` filter. The current page already shows this pattern. If accurate, no changes needed. If `QueueStatusAdmin` enum values are not explicitly listed, add a brief note: "`QueueStatusAdmin` has two values: `Waiting` (queued, not yet picked up) and `Processing` (currently being handled by a consumer)."
  </action>
  <verify>grep -c "UpDownCounter\|PascalCase\|samples repo directly\|QueueStatusAdmin" /mnt/f/git/dotnetworkqueue.wiki/Metrics.md /mnt/f/git/dotnetworkqueue.wiki/Admin.md</verify>
  <done>Metrics.md contains the SDM instrument type note (mentions UpDownCounter), the PascalCase clarification, and the Grafana screenshot fallback note. Admin.md has QueueStatusAdmin enum values documented. Logging.md typo is fixed and ILogger scope claim is either verified or qualified. grep returns at least 1 match per file.</done>
</task>

## Task 3: Verify MessageHistory.md and MessageInterception.md against research findings

<task id="3" files="MessageHistory.md, MessageInterception.md" tdd="false">
  <action>
  **MessageHistory.md:**
  - RESEARCH.md section 6 **confirms** Memory transport supports history. The current page (line 125) claims "all 6 transports" -- this is now verified correct. No change needed for transport support claim.
  - Verify the configuration table (lines 98-111) matches RESEARCH.md `HistoryTransportOptions` defaults: `RetentionDays=30`, `MaxExceptionLength=4000`, `StoreBody=false`, `TrackEnqueue=true`, `TrackProcessing=true`, `TrackComplete=true`, `TrackError=true`, `TrackDelete=true`, `TrackExpire=true`, `MonitorTime=1 day`. Also verify `Enabled=false` default. If all match, no changes needed. If any property is missing, add it.
  - The RESEARCH.md shows the interface is `IHistoryTransportOptions` (on `IBaseTransportOptions`), not `IHistoryConfiguration`. Verify the wiki's `consumer.Configuration.History` property path is accurate -- if the actual path differs, update accordingly.

  **MessageInterception.md:**
  - Verify security warnings are present (lines 32 and 51 in current file show `> **Security warning:**` blocks). If present, no changes needed.
  - Verify `IMessageInterceptor` interface is fully documented including `DisplayName`, `BaseType`, `MessageToBytes`, `BytesToMessage`, and `MessageInterceptorResult` with `Output`, `AddToGraph`, `BaseType`. The current page (lines 58-83) already has this. If complete, no changes needed.
  - Check for remaining typos from MANIFEST: `seriaization`, `messsage`, `initalization`, `decyrpt`, `requries`. If any remain, fix them. If already fixed in Phase 2/3, no changes needed.
  - Verify that the page explains interceptor ordering (compression before encryption). Current page has this at line 84.
  </action>
  <verify>grep -c "Security warning\|IMessageInterceptor\|DisplayName\|AddToGraph" /mnt/f/git/dotnetworkqueue.wiki/MessageInterception.md && grep -c "RetentionDays\|TrackEnqueue\|TrackExpire\|MonitorTime" /mnt/f/git/dotnetworkqueue.wiki/MessageHistory.md</verify>
  <done>MessageInterception.md has security warnings (at least 2), complete IMessageInterceptor interface docs, and no remaining typos from MANIFEST. MessageHistory.md configuration table matches all HistoryTransportOptions defaults from RESEARCH.md. grep returns 4+ for MessageInterception.md and 4+ for MessageHistory.md.</done>
</task>
