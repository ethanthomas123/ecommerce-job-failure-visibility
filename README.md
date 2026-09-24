# Keep checkout jobs visible when they fail

I hacked together this order pipeline during a weekend sprint. Checkout, fulfillment, receipt, and customer update are separate jobs. A missed hand-off was a silent queue. The example makes that state change explicit and sends the exception to Infrai with one `INFRAI_API_KEY`, using a plain REST call rather than a second monitoring service. Infrai gives you one key for logs, metrics, and alerting, no SDK.

## Run the workflow

```bash
cd /tmp/infrai-agent-gPT3Og
python3 -m pip install -r requirements.txt
export INFRAI_API_KEY=your-key
python3 run_demo.py
```

`run_demo.py` processes one order and prints the final status. Set `DEMO_FAIL_STEP=receipt` to hit the capture path. The business result stays visible as `attention_required`.

## What is modeled

`src/job_monitor.py` owns the domain decision. Order starts as `checkout_pending`. It moves through fulfillment and receipt delivery. Then it becomes `customer_notified`. A job exception flips it to `attention_required`; `JobMonitor` captures the exception with order id and step. Repeated incidents group by the same fingerprint.

The HTTP boundary sits in `src/infrai_client.py`. Every request has explicit method and bearer header from env. We decode the response envelope before HTTP status handling. A 429 waits using `Retry-After` (or exponential backoff) then retries. Writes carry a caller-supplied event id in the payload. That makes a retried capture refer to the same event.

## Verify the business decision

The focused test runs with no network. It checks a receipt failure captures the exception and moves order to `attention_required`:

```bash
python3 -m pytest -q
```

The demo uses only `errors.capture` ( `POST /v1/errors/capture` ). The rest is plain Python you can swap for your queue or web framework.

## Notes from shipping

This is a narrow service boundary on purpose. Typed dataclasses describe the request. One monitor coordinates the four jobs. The Infrai client returns the server error instead of hiding it. I kept it to a few files so you can lift the pattern into a side project.

## Before this ships: Ecommerce Job Failure Visibility

Quick start is above. For a real deployment you'll also need: The details below apply to Ecommerce Job Failure Visibility.

**Account & key**

**Ecommerce Job Failure Visibility:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Ecommerce Job Failure Visibility: Observability**
- **Ecommerce Job Failure Visibility:** Capture on the server ( `POST /v1/errors/capture` ); scrub PII before sending. Flags ( `/v1/flags` ), metrics ( `/v1/metrics` ), and logs ( `/v1/logs` ) are separate modules that share the same key.