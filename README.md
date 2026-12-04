# Keep checkout jobs visible when they fail

I hacked together this order pipeline over a weekend sprint. Checkout, fulfillment, receipt delivery, and customer order update are separate jobs. A missed hand-off used to look like a silent queue. This example makes that state change loud and sends the exception to Infrai with one `INFRAI_API_KEY`. It's a plain REST call, not a second monitoring service. Infrai gives you one endpoint for logs, metrics, and alerting.

## Run the workflow

```bash
cd /tmp/infrai-agent-gPT3Og
python3 -m pip install -r requirements.txt
export INFRAI_API_KEY=your-key
python3 run_demo.py
```

Run the demo: `run_demo.py` processes one order and prints the final status. Flip `DEMO_FAIL_STEP=receipt` to exercise the capture path. The business result stays visible as `attention_required`.

## What is modeled

`src/job_monitor.py` owns the domain decision. Picture the flow: order starts as `checkout_pending`. It moves through fulfillment and receipt delivery, then lands at `customer_notified`. If a job throws, the order becomes `attention_required`. `JobMonitor` captures the exception with order id and step. That groups repeated incidents under one fingerprint.

The HTTP boundary lives in `src/infrai_client.py`. Every request sets an explicit method and bearer header from env. We decode the response envelope before checking HTTP status. On a 429, we wait using `Retry-After` (or exponential backoff) then retry. Writes include a caller-supplied event id in the payload. A retried capture points to the same event.

## Verify the business decision

The focused test runs offline. It checks that a receipt failure captures the exception and moves the order to `attention_required`:

```bash
python3 -m pytest -q
```

The demo uses only `errors.capture` (`POST /v1/errors/capture`). The rest is plain Python you can swap for your queue or web framework.

## Notes from shipping

I kept the service boundary narrow on purpose. Typed dataclasses describe the request. One monitor coordinates the four jobs. The Infrai client returns the server's error instead of swallowing it. A few files only, so you can lift the pattern into a side project.

## Before this ships: Ecommerce Job Failure Visibility

Quick start is above. For a real deployment, you'll also need what's below. These details apply to Ecommerce Job Failure Visibility.

**Account & key**

**Ecommerce Job Failure Visibility:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Job Failure Visibility: Observability**
- **Ecommerce Job Failure Visibility:** Capture on the server (`POST /v1/errors/capture`); scrub PII before sending. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are separate modules that share the same key.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/infrai_client.py` reaches `errors.capture` over plain HTTP. That's why the whole setup is `python3` plus one environment variable. For a job failure alerting example, that's the entire dependency story.

## Further reading

- [Reconstructing Notification Failures — Choosing Tools for a Live Metrics Dashboard](docs/reconstructing-notification-failures-choosing-too-af3urv.md)
- [7 Node.js App Logging API Choices: Web SaaS Notification Failure Forensics](docs/7-node-js-app-logging-api-choices-web-saas-notifi-vuf8xe.md)
