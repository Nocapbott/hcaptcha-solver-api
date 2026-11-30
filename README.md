<p align="center">
  <img src="logo.png" width="96" alt="NoCap">
</p>

<h1 align="center">hCaptcha Solver API &mdash; 100 free credits for new clients</h1>

<p align="center"><b>Limited: the 100 credits are valid 24 hours from signup.</b></p>

<p align="center">
  <a href="https://nocap.bot/">
    <img src="https://img.shields.io/badge/service-nocap.bot-e8112d" alt="Service">
  </a>
  <a href="https://nocap.bot/#pricing">
    <img src="https://img.shields.io/badge/pricing-%2410%20%2F%201k%20solves-22C55E" alt="Pricing">
  </a>
  <a href="https://nocap.bot/docs">
    <img src="https://img.shields.io/badge/docs-nocap.bot%2Fdocs-6C5CE7" alt="Docs">
  </a>
  <a href="https://nocap.bot/register">
    <img src="https://img.shields.io/badge/trial-100%20credits%20%C2%B7%2024h-e8112d" alt="Trial">
  </a>
</p>

One call. One token. Send a sitekey and your proxy to the [NoCap API](https://nocap.bot/) — get
back a valid hCaptcha token, minted on your exit IP. No browser, no SDK, no account glue. Plain
HTTPS.

## Get started

**Create a key** at the [dashboard](https://nocap.bot/customer) and start with 100 free credits —
50 on signup, 50 on email confirmation, valid 24 hours. Then send one request:

```bash
curl -X POST https://nocap.bot/api/submit \
  -H "X-API-Key: sk_your_key_here" \
  -H "Content-Type: application/json" \
  -d '{
    "sitekey": "sitekey",
    "domain":  "example.com",
    "proxy":   "http://user:pass@host:port",
    "rqdata":  "optional, when the site issues one"
  }'
```

Response:

```json
{ "captcha_key": "P1_eyJ0eXAiOiJKV1Q..." }
```

The same value is also returned as `captcha_token`, `token` and `solution`, so a client written
for another service works unchanged.

The call holds open until a token is minted, so give it a read timeout of at least 90 s. Use the token wherever the site expects its
`h-captcha-response` value, and redeem it from the same exit IP.

## What it does

- **hCaptcha and hCaptcha Enterprise.** `rqdata` passes through unchanged.
- **Proxy-bound tokens.** HTTP, HTTPS, SOCKS4, SOCKS5 and SOCKS5h. Timezone, WebRTC and locale
  follow the proxy's exit IP, so the session matches where the token is used.
- **Real proof-of-work.** Computed by hCaptcha's own code, not emulated.
- **No browser in the loop.** Every solve goes out as plain HTTP requests.
- **Pay per success.** One credit per token returned. Failed tasks cost nothing.

## Async flow

For fan-out workloads use `createTask` + `getResult`. There are no webhooks — poll every 2–3 s.

```python
import requests, time

API = "https://nocap.bot"
KEY = "sk_your_key_here"
H   = {"X-API-Key": KEY, "Content-Type": "application/json"}

task = requests.post(f"{API}/createTask", headers=H, json={
    "type": "hcaptcha_enterprise",
    "data": {
        "sitekey": "sitekey",
        "siteurl": "https://example.com/signup",
        "proxy":   "http://user:pass@host:port",
        "rqdata":  "...",                  # optional, when the site issues one
    },
}).json()

tid, t0 = task["taskId"], time.time()
while time.time() - t0 < 180:
    r = requests.post(f"{API}/getResult", headers=H, json={"taskId": tid}).json()
    if r["status"] == "success":
        print(r["solution"])
        break
    if r["status"] == "failed":
        print("retry:", r["message"])
        break
    time.sleep(3)
```

## Endpoints

| Method | Path          | Purpose |
|--------|---------------|---------|
| POST   | `/api/submit` | Single call. Holds the connection until solved. Use a read timeout of 90 s or more. |
| POST   | `/createTask` | Queue a task. Returns `taskId`. |
| POST   | `/getResult`  | Poll a task by `taskId`. Statuses: `processing`, `success`, `failed`. |
| GET    | `/listTasks`  | List your tasks. Returns a dict, not an array. No token content. |
| POST   | `/deleteTask` | Cancel a task. No refund. |
| GET    | `/health`     | Public. `{"status":"online","active_tasks":N}`. |

Base URL: `https://nocap.bot`.

## Parameters (`createTask.data`)

| Field   | Required | Notes |
|---------|----------|-------|
| sitekey | yes      | Aliases: `siteKey`, `websiteKey` |
| siteurl | yes      | Aliases: `website`, `siteUrl`, `websiteURL`, `domain`, `url`, `website_host`, `websiteHost` |
| proxy   | yes      | `[scheme://][user:pass@]host:port` or `host:port:user:pass` |
| href    | no       | Aliases: `pageurl`, `pageUrl`, `page_url`. Must be on the same host as `siteurl`. |
| rqdata  | no       | Alias: `rqData`. The site's own field — we pass it through untouched. Send the freshest one you have. |

The wrapper key can be `data`, `task` or `payload`, or the fields can sit at the top level.

## Auth

`X-API-Key: sk_...` as a header is the recommended form. Also accepted: `?key=` in the query,
`apikey` or `key` in the body, and `Authorization: Bearer`.

## Errors

| Code | When |
|------|------|
| 400  | Missing field, bad proxy, or missing `taskId`. |
| 402  | Out of credits. |
| 403  | Invalid, disabled or blocked key. |
| 404  | `taskId` not found. |
| 429  | Per-key concurrency ceiling reached, when one is set. |

A failed task returns `status: "failed"` with a `message`. Retry, normally with a different proxy.

## Pricing

- **Trial** — 100 free credits on signup, full API access, valid 24 hours.
- **Pay as you go** — $10 per 1,000 credits. Pay in LTC through NOWPayments. Failed solves are
  never charged.
- **Volume** — high-throughput pools, bring your own proxies, custom sitekeys:
  [business@nocap.bot](mailto:business@nocap.bot).

## Links

- Website — https://nocap.bot/
- Docs — https://nocap.bot/docs
- Dashboard — https://nocap.bot/customer
- Discord — https://discord.gg/bvbXaRZph
- Business — business@nocap.bot
