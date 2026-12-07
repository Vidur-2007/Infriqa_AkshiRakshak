# Akshi Rakshak: Infriqa submission

**Infriqa: Design. Build. Operate. Challenge** · Theme: AI Engineering

| Deliverable               | Where                                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Problem and solution      | [Section 1](#1-problem-statement) and [section 2](#2-solution-overview)                                                  |
| Architecture design       | [Section 3](#3-architecture-design): application, AI workflow, data and cloud                                            |
| Public GitHub repository  | <https://github.com/Vidur-2007/Infriqa_AkshiRakshak>                                                                     |
| Live deployment           | <https://akshi-rakshak.vercel.app> (no account needed)                                                                   |
| Demo video (5 min)        | [Watch on Google Drive](https://drive.google.com/file/d/1sMioioNXDy5U3xnM3syM0EzKM_i20y0r/view?usp=sharing)              |
| Team                      | **Maximus Decimus Meridius**: Vidur Bandaru, Anugnya.S, Murari Geddam                                                    |

## 1. Problem statement

UPI lets anyone in India pay in seconds, and lose money to a stranger just as fast. Scams arrive by SMS, WhatsApp, calls, QR codes and payment requests, often in the user's own language. Common tricks are "enter your PIN to receive money", fake KYC threats and "digital arrest" calls.

A person has seconds to decide. They need a checker that answers quickly, explains why in plain words, works on a weak connection, and doesn't upload their private messages.

**Who it is for:** UPI users, especially older people and those who read Hindi, Telugu or Bengali rather than English, and families looking out for them.

## 2. Solution overview

Akshi Rakshak checks messages, chats, emails, links, UPI IDs, QR codes, screenshots and bank statements for scams. It gives a verdict, a risk score from 0 to 100, the exact phrases that caused it, and what to do next.

**User journey**

```mermaid
flowchart LR
    A["Suspicious message,<br/>QR or request arrives"] --> B["Paste, scan, share<br/>or upload it"]
    B --> C["Checked on the phone"]
    C --> D["Verdict, risk score<br/>and reasons"]
    D --> E["Block, report<br/>or warn family"]
    D --> F["Money already lost?<br/>SOS: call 1930, then report"]
```

**What makes it different**

- **On the device first.** Rules and our own trained model run in the browser, so text checks work offline.
- **The LLM is optional and limited.** It sees masked text and can add at most 15 points to the score.
- **Measured.** 95.7% F1 on 527 held-out synthetic test messages, without the LLM. Expect lower on real messages. Full results and weak spots are in the [README](../README.md#5-our-ml-model-and-results).

## 3. Architecture design

### 3.1 Application and cloud

```mermaid
flowchart LR
    subgraph Device["User's browser (PWA, works offline)"]
        UI["React 19 app"] --> ENG["Detection engine<br/>rules, model, links, UPI"]
        UI --> OCR["On-device OCR"]
        UI --> INS["Statement scan"]
        UI --> DB[("IndexedDB<br/>history, blocklist")]
    end
    subgraph Vercel["Vercel"]
        CDN["Static app"]
        FN["Serverless functions<br/>/api"]
    end
    CDN --> UI
    UI -. "optional" .-> FN
    FN --> GROQ["Groq (primary LLM)"]
    FN -. "fallback" .-> GEM["Gemini"]
    FN --> RDAP["RDAP (domain age)"]
    FN -. "not enabled yet" .-> REDIS[("Upstash Redis<br/>report counts")]
```

| Part      | Choice                                  | Why                                                             |
| --------- | --------------------------------------- | --------------------------------------------------------------- |
| Detection | TypeScript library in the browser       | Private, offline, and no server cost for a normal check         |
| Backend   | Vercel serverless functions             | Scales with use; only needed for the optional online extras     |
| LLM       | Groq, then Gemini                       | A failure at one provider doesn't stop the second opinion       |
| Storage   | IndexedDB on the phone                  | No accounts and no central store of personal messages           |
| Cost      | Free tiers and open-source packages     | ₹0 to run at the current scale                                  |

### 3.2 AI workflow

This is a fixed pipeline with guardrails, not an autonomous agent: a fraud verdict should be repeatable and explainable.

```mermaid
flowchart TD
    IN["Input"] --> RULES["Rules<br/>43 signals, 4 languages"]
    IN --> MODEL["Our model<br/>TF-IDF + logistic regression"]
    IN --> LINKS["Link, UPI and<br/>known-indicator checks"]
    RULES --> FUSE{"Fusion"}
    MODEL --> FUSE
    LINKS --> FUSE
    FUSE --> OUT["Verdict, score, reasons, actions"]
    FUSE -. "optional" .-> MASK["Mask personal details"]
    MASK --> LLM["LLM second opinion"]
    LLM --> GUARD["Schema check and evidence guard"]
    GUARD -. "at most +15 points" .-> OUT
```

**LLM guardrails:** the message is treated as untrusted data to resist prompt injection, replies must match a schema, quotes must appear in the message, and unsupported claims are dropped.

### 3.3 Data and retrieval

- **Training data:** 3,579 synthetic messages from 250 hand-written template families. Families never cross the train, validation and test splits. See the [dataset card](dataset-card.md).
- **Ask Akshi (RAG):** BM25 search on the device picks up to three answers from our FAQ. The LLM may use only those, and the reply lists its sources. Offline, the FAQ answer is shown as written. With 34 FAQ answers, keyword search is enough, so there is no vector database.

## 4. Build

- **Monorepo:** web app, engine, model, statement insights, content, API and evaluation, sharing [typed contracts](../packages/contracts).
- **Tests:** about 870 Vitest tests, plus Playwright end-to-end, accessibility and performance tests.
- **CI:** [GitHub Actions](../.github/workflows) runs type checks, lint, tests, the build and end-to-end tests on every push and pull request to `main`.
- **Repeatable evaluation:** `npm run eval` reproduces the published results.

## 5. Deploy and operate

| Area            | What is in place                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| Deployment      | Vercel, configured in [`vercel.json`](../vercel.json)                                                         |
| Health          | [`/api/health`](https://akshi-rakshak.vercel.app/api/health): engine version and which LLMs are configured    |
| Release check   | `npm run smoke -- https://akshi-rakshak.vercel.app`: 11 checks on the live app and API                        |
| Logs            | LLM provider, response time and outcome; never message text                                                   |
| Security        | Rate limits, SSRF protection, security headers, input validation                                              |

**When something fails**

| Failure                     | What the user sees                                                |
| --------------------------- | ----------------------------------------------------------------- |
| No internet                 | Text checks still work                                            |
| Groq is down or rate-limited | Gemini is tried, with an 8-second limit for each provider        |
| Both LLMs are down          | The on-device verdict, without a second opinion                   |
| Report counts unavailable   | Everything else works, without report counts                      |

**Latest release check (7 December 2026):** 9 passed, 0 failed, 2 warnings. The warnings are optional features that are not switched on: the Telegram bot and report counts.

**Not in place yet:** automatic uptime monitoring and alerts. Rate limits are kept per server instance, not shared across all of them.

## 6. Try it in 2 minutes

1. Open [the scan page](https://akshi-rakshak.vercel.app/scan) and choose **Fake KYC SMS**: Scam, 95.
2. Open [the collect-request guard](https://akshi-rakshak.vercel.app/modules/collect?sample=refund) and tap **Check this request**: see why a PIN never receives money.
3. Turn off the internet and scan again: same verdict.

To run it locally, see the [README](../README.md#9-run-it-locally).
