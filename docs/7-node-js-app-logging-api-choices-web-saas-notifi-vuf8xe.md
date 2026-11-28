# 7 Node.js App Logging API Choices: Web SaaS Notification Failure Forensics

A good app logging API should let a responder reconstruct one failed healthtech notification from request receipt to final delivery, with the same request and trace identifiers at every handoff. The deciding constraint is incident evidence, not the prettiness of the logger interface.

Short answer: choose an API that emits structured events, carries correlation fields through async work, records a stable delivery outcome, and lets you control sensitive fields before they leave the process. Test those four behaviors with a deliberately failed notification.

The mental model is simple. Before: a timestamp, a sentence, and a vague "notification failed" alert. After: a small event trail that answers who initiated the request, which notification job ran, which provider boundary was reached, and what the service knew when it stopped. The latter is useful during an incident. The former is archaeology.

## How should I choose an app logging API for web SaaS?

Start with the reconstruction, then work backward into API features. For a healthtech service, the log record should identify a request without carrying a patient name, message body, token, or other unnecessary payload. A request ID groups the HTTP exchange. A trace ID groups the wider operation when the request crosses services. A notification ID identifies the business object. Those identifiers answer different questions; collapsing them into one field makes filtering ambiguous.

Use a small event vocabulary. Five lifecycle names are enough for a first pass: `notification.accepted` means the service accepted work. `notification.queued` means the asynchronous handoff succeeded. `notification.attempted` records an outbound attempt. `notification.completed` or `notification.failed` records the terminal result known to this service. Keep the outcome and reason separate: `failed` is a state, while `timeout`, `rejected`, and `invalid_configuration` are reasons.

This is the first useful trade-off. More fields can improve reconstruction, but high-cardinality labels can make metric systems expensive or hard to operate. Put IDs in structured log fields for event correlation; use bounded dimensions such as operation and outcome for metrics. Prometheus explicitly warns that every additional label value adds cardinality, so an ID should not become a metric label.

## 2. What does the smallest useful Node.js interface look like?

The interface should make the correct context easy to pass and the dangerous payload hard to pass. Here is a deliberately generic TypeScript shape. It does not prescribe a transport or a hosted service.

```ts
type LogContext = {
  requestId: string;
  traceId: string;
  notificationId?: string;
  operation: string;
};

type LogEvent = {
  name: string;
  outcome?: "accepted" | "queued" | "attempted" | "completed" | "failed";
  reason?: string;
  attempt?: number;
  durationMs?: number;
};

interface AppLogger {
  event(context: LogContext, event: LogEvent): void;
}

function recordFailure(
  logger: AppLogger,
  context: LogContext,
  error: unknown,
  attempt: number,
  durationMs: number,
): void {
  logger.event(context, {
    name: "notification.failed",
    outcome: "failed",
    reason: classifyFailure(error),
    attempt,
    durationMs,
  });
}

function classifyFailure(error: unknown): string {
  if (error instanceof Error && error.name === "TimeoutError") return "timeout";
  return "unknown";
}
```

Notice what is absent: raw error text, recipient details, and a free-form serialized request. The classifier can preserve a useful category while a separate, access-controlled diagnostic path handles details. It also records an attempt number and duration, because a retry changes the meaning of a failure.

The interface is intentionally boring. That is a feature. A test can assert that a failed delivery includes `requestId`, `traceId`, `notificationId`, `attempt`, and `reason`, without knowing where the event is stored.

## 3. How do you test incident reconstruction before production?

Create one integration test that forces a notification attempt to fail, then inspect the emitted events as a set. The test should verify identity continuity: the request, queue handoff, attempt, and terminal event share the expected request and trace IDs, while the notification ID remains stable. It should also verify that the terminal event is emitted once for the service's decision, even if a retry creates multiple attempt events.

A useful failure test has three assertions that catch different bugs:

1. The `notification.attempted` event carries the same correlation fields as the request.
2. The terminal event contains a bounded reason and no message body or recipient secret.
3. A retry increments `attempt` instead of overwriting the earlier evidence.

Run the test during deployment checks as well as in the normal suite. A logger API can compile cleanly while an async boundary silently drops context. That is why a real failed path matters more than a snapshot of a successful log line.

## 4. What should alerts, heartbeats, and objections add to the story?

Logs explain individual failures. Metrics show shape: failure count, attempt count, and duration by bounded operation or outcome. An alert should point to a time window and a queryable event family, not demand that someone search arbitrary text.

Scheduled notification work needs a second signal. If a worker stops polling, there may be no failed delivery event at all. A heartbeat from the scheduled job or worker can show that the expected process ran; a missed heartbeat is a different incident from a rejected notification. Healthchecks.io documents this cron-heartbeat pattern, and the distinction is valuable regardless of which monitoring endpoint receives the signal.

Keep these paths separate in the runbook: "the worker ran and delivery failed" versus "the worker did not report". They lead to different first checks.

That distinction is the whole test.

The first objection is volume. The answer is sampling only after defining the events needed for reconstruction. Keep lifecycle and terminal events predictable; sample verbose diagnostic detail separately. Never sample away the only record that connects a failed attempt to its request.

The second objection is privacy. The answer is field discipline at the logging boundary. Allow identifiers that are necessary for operations, document their sensitivity, and redact before serialization. A retention policy cannot repair a secret that was emitted into an unrestricted event stream.

The trap is treating a successful log line as proof that the contract works. A deliberately failed notification is the five-minute check that exposes dropped async context, duplicated terminal events, and accidental payload logging.

The final selection rule is concrete: reject an app logging API if it cannot preserve request ID, trace ID, notification ID, bounded outcome, and retry attempt across the asynchronous failure test. Choose the interface that makes that evidence consistent and reviewable. The storage destination can change later; missing context cannot reconstruct itself.

## References

- https://prometheus.io/docs/practices/instrumentation/
- https://healthchecks.io/docs/
- https://www.w3.org/TR/trace-context/
