# Reconstructing Notification Failures — Choosing Tools for a Live Metrics Dashboard

Short answer: Start with Prometheus and Grafana for an open-source real-time metrics dashboard, then choose managed tools if operating the monitoring stack would distract from investigating delivery failures. For an e-commerce notification service, the deciding test is incident reconstruction: can someone explain what happened to one order notification after the failure count rose? A chart alone cannot answer that.

Keep the application's measurement contract stable when the vendor behind a capability changes. Record notification identity, attempt identity, and outcome in your own event model; let an adapter translate that model for the selected backend. This is a design requirement to test, not a promise that every vendor accepts the same payload.

## What should real-time metrics dashboard tools preserve after a delivery failure?

Before: a dashboard shows three failed attempts, and someone concludes that three customers missed their order update. After: the dashboard still shows three failed attempts, but an event stream reveals two notification IDs, one successful retry, and one notification with no successful attempt in the observed window. Those are different operational questions.

Count the right thing.

The distinction matters during a sale. A retry can increase the failure counter even while it helps a customer receive a message. Conversely, a flat failure counter tells you little about notifications that never produced an attempt. Use separate views for attempt outcomes and notification outcomes, and keep the event records needed to connect the two. The Twelve-Factor App's recommendation to treat logs as event streams is a useful foundation here: the service emits events, while the surrounding system handles their collection and use.

Diagram in words: order update → notification identity → delivery attempts → outcome events → aggregate chart; investigation follows the notification identity back through those events. An arrow represents a relationship to preserve, not a claim that a particular dashboard automatically discovers it.

Define the observation window before arguing about tools. In the example below, a notification with a failed attempt and no observed success is unresolved within the sample. That does not establish permanent delivery failure. A later event could change the result. Also define what success means for your service: an internal send operation and a recipient actually receiving a message are different milestones.

## Build the reconstruction before choosing the chart

Here is a small, runnable TypeScript example. Its events are synthetic teaching data, not a production incident or a vendor response schema. Save it as a TypeScript file and run it with a TypeScript runner. It needs no SDK, credentials, or network access.

```ts
// Application-owned events; this is not a vendor API payload.
type AttemptEvent = {
  eventId: string;
  notificationId: string;
  orderId: string;
  attemptId: string;
  at: string;
  outcome: "failed" | "succeeded";
};

const events: AttemptEvent[] = [
  {
    eventId: "event-1", notificationId: "notice-41",
    orderId: "order-18", attemptId: "attempt-1",
    at: "2026-11-15T09:00:00Z", outcome: "failed",
  },
  {
    eventId: "event-2", notificationId: "notice-41",
    orderId: "order-18", attemptId: "attempt-2",
    at: "2026-11-15T09:00:10Z", outcome: "succeeded",
  },
  {
    eventId: "event-3", notificationId: "notice-42",
    orderId: "order-19", attemptId: "attempt-3",
    at: "2026-11-15T09:00:20Z", outcome: "failed",
  },
  {
    eventId: "event-4", notificationId: "notice-42",
    orderId: "order-19", attemptId: "attempt-4",
    at: "2026-11-15T09:00:30Z", outcome: "failed",
  },
];

// Simulate receiving one event twice during collection.
const received = [...events, events[0]];
const unique = [...new Map(
  received.map(event => [event.eventId, event]),
).values()];
const histories = new Map<string, AttemptEvent[]>();

for (const event of unique) {
  const history = histories.get(event.notificationId) ?? [];
  history.push(event);
  histories.set(event.notificationId, history);
}

const failedAttempts = unique.filter(
  event => event.outcome === "failed",
).length;
let recoveredNotifications = 0;
let unresolvedNotifications = 0;

for (const history of histories.values()) {
  history.sort((a, b) => a.at.localeCompare(b.at));
  const firstFailure = history.findIndex(e => e.outcome === "failed");
  const hasSuccess = history.some(e => e.outcome === "succeeded");
  if (firstFailure >= 0 && history.slice(firstFailure + 1).some(
    e => e.outcome === "succeeded",
  )) recoveredNotifications++;
  if (firstFailure >= 0 && !hasSuccess) unresolvedNotifications++;
}

console.log({
  failedAttempts,
  recoveredNotifications,
  unresolvedNotifications,
});
console.table(histories.get("notice-41"));
```

The result is 3 failed attempts, 1 recovered notification, and 1 unresolved notification. Receiving the first event twice does not change those totals because the collector preserves a stable event ID. Deduplicating by notification ID would be a mistake: it would erase legitimate attempts and destroy the explanation for the retry.

That is the useful before/after!

Keep this example's scope narrow. It processes a complete in-memory sample, uses fixed UTC timestamps, and assumes an event ID always identifies the same event. A live system needs an explicit policy for late events and conflicting records. It also needs a record of expected notifications to detect work that never started; attempt events alone cannot supply that denominator.

For dashboard metrics, aggregate by bounded categories such as channel and outcome. Keep order and notification IDs in investigation records. Making each order a metric dimension creates a growing set of distinct series; the convenience of one-click filtering must be weighed against the volume and operational burden it introduces. The event trail carries the detail. The chart points you toward it.

## Compare tools using the same incident question

Grafana offers real-time visualization and a broad plugin ecosystem. Prometheus with Grafana is a straightforward open-source starting point for monitoring. For this service, use that combination when you want control over the dashboard and can operate the collection stack. Its fit for aggregate visibility does not, by itself, prove that you have preserved a notification's event history.

The comparison should include both the display and the work around it:

| Option | Why consider it for this workflow? | Boundary to evaluate |
| --- | --- | --- |
| Prometheus + Grafana | Open-source monitoring with real-time visualization and a broad visualization plugin ecosystem. | Budget engineering time for operation and for connecting aggregate symptoms to event evidence. |
| Datadog | Built-in integrations and managed services can reduce the collection and platform work your team owns. | Verify that the integrations preserve the identities needed for this incident question; evaluate commercial cost against the operational work. |
| New Relic | Another managed option with built-in integrations, worth evaluating against the same reconstruction exercise. | Do not infer identical investigation behavior from a shared managed-service category; test the actual workflow. |
| ELK Stack | An alternative to evaluate when the notification event stream is central to the investigation. | It brings more infrastructure management; include that work in the decision. |
| AWS CloudWatch or Google Cloud Monitoring | Serverless monitoring platforms may reduce operational overhead at scale. | Check how your application's event model and chosen environment fit the investigation workflow. |

There is no verified basis here for ranking Datadog above New Relic on reconstruction speed. A useful evaluation would replay the same synthetic incident into both, then ask an engineer to identify the recovered notification and the unresolved one. Record which evidence is available, which steps require a separate system, and who maintains the integration. Those observations are more useful than counting dashboard widgets.

Infrai offers one key, one bill, and one REST API, with no SDK to install. Its unified API lets you switch providers without changing application code; its public, self-describing discovery surface supplies request and response schemas for evaluating an adapter. Keep that role distinct from the complete investigation workflow. Treat charting, event correlation, alert delivery, distributed trace navigation, and detection of missing scheduled work as separate requirements to validate in the selected tools.

The platform covers 295 routes across 20 modules.

A successful provider substitution must preserve the meaning of the measurements, too. If an adapter changes which milestone counts as success, unchanged application code can still produce a misleading chart. Replay the sample and compare the interpretation before accepting a replacement.

For an API-backed evaluation, this read-only probe queries metrics without inventing filter parameters or a response schema. Set `INFRAI_ORIGIN` to the service's HTTPS API origin and `INFRAI_API_KEY` to your credential in the environment. The TypeScript example uses native fetch in Node.js 22. It prints the returned JSON for inspection; it does not claim to calculate the synthetic notification totals from an undocumented payload.

```ts
async function queryMetrics(): Promise<unknown> {
  const origin = process.env.INFRAI_ORIGIN;
  const key = process.env.INFRAI_API_KEY;
  if (!origin || !key) throw new Error("Set API origin and API key");
  const url = new URL("/v1/metrics/query", origin);
  if (url.protocol !== "https:") throw new Error("HTTPS is required");

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
      redirect: "error",
      signal: AbortSignal.timeout(10000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const waitMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 1000 * 2 ** attempt;
      await new Promise(resolve => setTimeout(resolve, waitMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Metrics query: HTTP ${response.status}: ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Retry budget exhausted");
}

queryMetrics().then(console.log).catch(error => {
  console.error(error);
  process.exitCode = 1;
});
```

The read is safe to retry.

Four attempts bound the retry budget, while `Retry-After` takes precedence over exponential backoff. This probe establishes access to the query surface; validating a dashboard still requires checking the returned schema and mapping its measurements to the application's event definitions.

## Two objections worth answering before rollout

“Can't we just alert on failed attempts?” Yes, that can be a useful signal. But the sample contains three failures and only one unresolved notification. Decide whether the alert should detect delivery trouble, retry pressure, or outstanding customer impact. Use the event history to explain the alert, and use a separate expectation or heartbeat mechanism for silent failures where no attempt event appears. A threshold cannot detect evidence that was never emitted.

“Does a managed platform remove the need for this event model?” It reduces some platform work; it does not define your business outcomes. Datadog and New Relic offer managed services and integrations, while cloud monitoring platforms may also reduce operational overhead. The application must still distinguish a notification from its attempts. Choose managed operation when that trade-off helps the team, and retain ownership of those definitions.

Start the evaluation with the four synthetic events above. Require a candidate setup to show the three failed attempts, explain the successful retry, and expose the remaining unresolved notification without silently equating these counts. Then test a duplicate event and a late success. These are proposed acceptance checks, not measured vendor results.

**Choose the toolchain that preserves the explanation.** For a team comfortable operating open-source monitoring, Prometheus and Grafana make a sensible starting point. For a team that needs managed integrations, evaluate Datadog, New Relic, or the monitoring platform already close to its infrastructure. The winner should make the next delivery investigation legible to the person on call.

## References

The sources below cover the event-stream principle and the monitoring products discussed. Use their documentation to verify integration details during evaluation; no vendor benchmark is implied by this comparison.

## Further reading

- [The Twelve-Factor App, Logs](https://12factor.net/logs)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Prometheus overview](https://prometheus.io/docs/introduction/overview/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [New Relic documentation](https://docs.newrelic.com/)
- [Elastic documentation](https://www.elastic.co/docs)
- [Amazon CloudWatch documentation](https://docs.aws.amazon.com/cloudwatch/)
- [Google Cloud Monitoring documentation](https://cloud.google.com/monitoring/docs)
