# Cantarella Solver — CAPTCHA Solver API

[![Website](https://img.shields.io/badge/Website-cantarellasolver.me-0ea5e9?style=for-the-badge)](https://cantarellasolver.me)
[![Telegram](https://img.shields.io/badge/Telegram-@cantarellasolves-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/cantarellasolves)
[![Pass Rate](https://img.shields.io/badge/Pass%20Rate-99.1%25%20Verified-22c55e?style=for-the-badge)](https://cantarellasolver.me)
[![Average Speed](https://img.shields.io/badge/Avg%20Speed-~3s-orange?style=for-the-badge)](https://cantarellasolver.me)

> **High-performance CAPTCHA solver API for Cloudflare Turnstile, IUAM, Kasada, AWS WAF, and Akamai Bot Manager.**
> Built for web scrapers, automation bots, and data pipelines. Get valid tokens and clearance cookies in **~3 seconds** with **99.1%+ verified pass rate**.

| Requests Processed | Verified Pass Rate | Average Solve Time | PAYGO Rate |
| :----------------: | :----------------: | :----------------: | :--------: |
| **1M+** | **99.1%** | **~3s** | **$0.05 / 1K** |

> **Failed solves are never billed.** Only pay for verified, valid tokens and clearances.
> 🎁 **Free Trial:** 1,000 free solves automatically included upon signup — no credit card required.

---

## 🔍 Why Cantarella Solver

- ⚡ **Fast Solving:** Average solve time of **~3 seconds** across all engines.
- 🛡️ **5 Solver Engines:** Cloudflare Turnstile, Cloudflare IUAM, Kasada, AWS WAF, and Akamai Bot Manager — all through one `/task` endpoint.
- 💸 **Lowest Cost:** Just **$0.05 per 1,000 solves** ($0.00005/solve). Failed challenges cost nothing.
- 📈 **High Concurrency:** Scale from 1 free thread to 1,000+ concurrent threads with unlimited plans.
- 🌐 **Proxy Support:** Solve directly or pass your own HTTP/HTTPS/SOCKS5 proxies for IP-matched clearance.
- 🔄 **Drop-in Migration:** Compatible with CapSolver, 2Captcha, Anti-Captcha — just swap the base URL.
- 🔒 **Secure:** Google OAuth login only, HMAC-SHA256 session tokens, NoSQL injection protection, IDOR guards, rate limiting, and full Helmet CSP headers.

---

## 🧩 Supported Engines

| Engine | Mode | Output |
| :----- | :--- | :----- |
| **Cloudflare Turnstile** | `turnstile` | Valid `cf-turnstile-response` token |
| **Cloudflare IUAM** | `iuam` | `cf_clearance` cookie + User-Agent |
| **Kasada** | `kasada` | `x-kpsdk-ct`, `x-kpsdk-cd`, `x-kpsdk-v` headers |
| **AWS WAF** | `aws-waf` | `aws-waf-token` cookie |
| **Akamai Bot Manager** | `akamai` | Validated `_abck` cookie |

---

## 💰 Pricing & Plans

### 1. Pay-As-You-Go (PAYGO)

Pay only for successful solves. No monthly commitments.

- **Rate per solve:** $0.00005
- **Rate per 1,000 solves:** $0.05
- **Free trial:** 1,000 solves included at signup

| Solves | Cost |
| -----: | ---: |
| 1,000 | **$0.05** |
| 10,000 | **$0.50** |
| 50,000 | **$2.50** |
| 100,000 | **$5.00** |
| 500,000 | **$25.00** |
| 1,000,000 | **$50.00** |

---

### 2. Unlimited Concurrency Plans

Dedicated thread pools with **zero per-solve fees**. Solve 24/7 without counting requests.

| Plan | Threads | Daily (24h) | Weekly (7d) | Monthly (30d) |
| :--- | :-----: | ----------: | ----------: | ------------: |
| **Core** | 100 | $4.25 | $30.00 | $120.00 |
| **Growth** | 200 | $8.50 | $60.00 | $240.00 |
| **Scale** | 500 | $21.50 | $150.00 | $600.00 |
| **Unlimited** ⭐ | 1,000 | $42.50 | $300.00 | $1,200.00 |

All plans include auto load-balancing, ~3 second solve times, and all 5 solver engines.

---

### 3. Custom Thread Pools

Need a specific thread count? Custom pools scale linearly:

| Duration | Rate Per Thread | Example (250 Threads) |
| :------- | :-------------: | :-------------------- |
| Daily | $0.0425 / thread | 250 × $0.0425 = **$10.63** |
| Weekly | $0.30 / thread | 250 × $0.30 = **$75.00** |
| Monthly | $1.20 / thread | 250 × $1.20 = **$300.00** |

---

## ⚡ Quick Start

All requests use a single endpoint:

```http
POST https://cantarellasolver.me/task
Wuwa-Api-Key: YOUR_API_KEY
Content-Type: application/json
```

### Cloudflare Turnstile (Python)

```python
import requests

response = requests.post(
    "https://cantarellasolver.me/task",
    headers={"Wuwa-Api-Key": "YOUR_API_KEY"},
    json={
        "mode": "turnstile",
        "url": "https://target-website.com/login",
        "sitekey": "0x4AAAAAAA48l90EkbvST26P",
    },
    timeout=30
)

print(response.json())
# → {"token": "0.3g00PIzENb3goEq4...", "elapsed": "2.8s", "status": "completed"}
```

### Cloudflare IUAM (Python)

```python
import requests

response = requests.post(
    "https://cantarellasolver.me/task",
    headers={"Wuwa-Api-Key": "YOUR_API_KEY"},
    json={
        "mode": "iuam",
        "url": "https://target-website.com/",
        # "proxy": "socks5://user:pass@host:port"  # Optional
    },
    timeout=35
)

print(response.json())
# → {"headers": {"Cookie": "cf_clearance=...", "User-Agent": "..."}, "elapsed": "2.1s", "status": "completed"}
```

### Node.js / TypeScript

```typescript
const response = await fetch("https://cantarellasolver.me/task", {
  method: "POST",
  headers: {
    "Wuwa-Api-Key": "YOUR_API_KEY",
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    mode: "turnstile",
    url: "https://target-website.com/login",
    sitekey: "0x4AAAAAAA48l90EkbvST26P"
  })
});

const data = await response.json();
console.log("Token:", data.token);
```

### cURL

```bash
curl -X POST https://cantarellasolver.me/task \
  -H "Wuwa-Api-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "mode": "turnstile",
    "url": "https://target-website.com/login",
    "sitekey": "0x4AAAAAAA48l90EkbvST26P"
  }'
```

---

## 📋 API Reference

### Request Parameters

| Field | Required | Engines | Description |
| ----- | :------: | ------- | ----------- |
| `mode` | ✅ | All | Engine mode: `turnstile`, `iuam`, `kasada`, `aws-waf`, `akamai` |
| `url` | ✅ | All | Target URL hosting the challenge |
| `sitekey` | ✅ | Turnstile | Turnstile public sitekey (`0x4AAA...`) |
| `action` | ❌ | Turnstile | Optional widget `action` parameter |
| `cdata` | ❌ | Turnstile | Optional custom `cData` string |
| `proxy` | ❌ | All | Optional proxy: `http://`, `https://`, or `socks5://` format |

### Success Response (200)

**Turnstile:**
```json
{
  "token": "0.3g00PIzENb3goEq4-D.....",
  "elapsed": "2.8s",
  "status": "completed"
}
```

**IUAM:**
```json
{
  "headers": {
    "Cookie": "cf_clearance=cZ3ow5J194Lyer0BTI64.....;",
    "User-Agent": "Mozilla/5.0 ..."
  },
  "elapsed": "2.1s",
  "status": "completed"
}
```

### Error Response

Failed solves are **never billed**:
```json
{
  "message": "Challenge solve failed or timed out",
  "status": "failed"
}
```

---

## 🔄 Drop-in Migration

Coming from CapSolver, 2Captcha, Anti-Captcha, or any other solver?

1. Change your base URL to `https://cantarellasolver.me`
2. Set your API key header to `Wuwa-Api-Key: YOUR_KEY`
3. Done — the request/response format is compatible.

---

## 🔒 Security

- **Google OAuth only** — zero passwords stored on the server
- **HMAC-SHA256 session tokens** with constant-time signature verification
- **NoSQL injection protection** on all request bodies, queries, and params
- **IDOR/BOLA protection** — users can only access their own account data
- **Rate limiting** — sliding window IP-based rate limiter on auth endpoints
- **Helmet CSP** — strict Content Security Policy, HSTS (1 year + preload), X-Frame-Options
- **CORS whitelist** — only allowed origins can make credentialed requests
- **SSRF protection** — blocks requests to private/internal IP ranges
- **Server-side pricing** — plan costs calculated exclusively on backend, never trusts client

---

## ❓ FAQ

<details>
<summary><b>How to solve Cloudflare Turnstile?</b></summary>

Send a POST request to `https://cantarellasolver.me/task` with `mode: "turnstile"`, the target `url`, and the Turnstile `sitekey`. You'll receive a valid token in ~3 seconds.
</details>

<details>
<summary><b>How to bypass Cloudflare IUAM (Under Attack Mode)?</b></summary>

Send a request with `mode: "iuam"` and the target URL. The solver navigates the challenge and returns a valid `cf_clearance` cookie and matching `User-Agent` for session continuity.
</details>

<details>
<summary><b>What's the pricing?</b></summary>

Free single-thread solving up to 1,000 solves. Pay-As-You-Go at $0.05 per 1,000 solves. Unlimited thread plans for high-volume 24/7 solving.
</details>

<details>
<summary><b>Is single-thread solving really free?</b></summary>

Yes. Register, get an API key, and solve with zero balance on a single thread — up to 1,000 solves.
</details>

<details>
<summary><b>Can I use my own proxies?</b></summary>

Yes — HTTP, HTTPS, and SOCKS5. For IUAM, proxies ensure cookies match your scraper's IP address.
</details>

<details>
<summary><b>Can I migrate from another solver?</b></summary>

Yes. Drop-in compatible with CapSolver, 2Captcha, and Anti-Captcha. Just switch the base URL and API key header.
</details>

---

## 💳 Payment Methods

- **Crypto:** USDT, BTC, ETH, SOL, TRX via CCPayment (instant crediting)
- **Minimum top-up:** $5

---

## 🤝 Support & Community

| Channel | Link |
| :------ | :--- |
| **Website & Dashboard** | [cantarellasolver.me](https://cantarellasolver.me) |
| **Telegram** | [@cantarellasolves](https://t.me/cantarellasolves) |

---

© 2026 Cantarella Solver. High-performance CAPTCHA solving API.
