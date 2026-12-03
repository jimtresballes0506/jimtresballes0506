# Jim Tresballes

**Software Developer & AI Workflow Automation Specialist**

I build reliable AI workflows and web applications that reduce manual work for operations teams. On the web side, I fix bugs, improve forms, and maintain **PHP, JavaScript, Python, and MySQL** apps. On the automation side, I connect **Make, n8n, REST APIs, webhooks, and LLMs**—with built-in error handling, data-security guardrails, and plain-English SOPs that nontechnical teams can follow independently.

---

## Featured AI & Workflow Automation Projects

| Project | Stack | Key Reliability & Security Features | Docs |
| :--- | :--- | :--- | :--- |
| **[AI Email Triage & Draft Assistant](https://github.com/jimtresballes0506/ai-email-triage)** | Make.com, Gemini REST API, Google Sheets, Slack | Direct `POST` REST integration, structured JSON output, hybrid AI + keyword Urgent filter, `Break` auto-retries, human-in-the-loop `Pending Review` workflow | [Assistant SOP](https://github.com/jimtresballes0506/ai-email-triage/blob/main/docs/SOP-email-triage-assistant.md) |
| **[Meeting Notes → Action Items Tracker](https://github.com/jimtresballes0506/n8n-meeting-action-items)** | n8n, JavaScript, Gemini REST API, Notion, Slack | Code-level **PII redaction firewall** (masks emails, phones & card numbers before AI) with `node --test` unit tests, `1 → Many` array splitting, anti-spam aggregation, dedicated Global Error Notifier | [Assistant SOP](https://github.com/jimtresballes0506/n8n-meeting-action-items/blob/main/docs/SOP-meeting-action-items.md) |
| **[Executive Pre-Meeting Briefing API](https://github.com/jimtresballes0506/fastapi-executive-briefing-api)** | Python, FastAPI, `httpx`, BeautifulSoup, Gemini API, `pytest` | Timing-safe `x-api-key` header auth, **SSRF IP/redirect protection**, HTML cleaning with token cap, exponential-backoff retries, anti-hallucination grounding, 9 offline `pytest` tests | [Assistant SOP](https://github.com/jimtresballes0506/fastapi-executive-briefing-api/blob/main/docs/SOP-executive-briefing-api.md) |
| **[AI SOP & Training Q&A Assistant](https://github.com/jimtresballes0506/ai-sop-qa-assistant)** | Python, FastAPI, Vanilla JS, Gemini REST API, `pytest` | Transparent **grounded RAG** over real SOPs with multi-term retrieval guard, zero-LLM deterministic refusal, verified chunk-ID citations, XSS-safe Chat UI, live Training SOP-Gap log (`GET /gaps`), 10 `pytest` tests | [Indexed SOPs](https://github.com/jimtresballes0506/ai-sop-qa-assistant/tree/main/sops) |
| **[AI Tool-Calling Operations Agent](https://github.com/jimtresballes0506/ai-tool-calling-agent)** | Python, FastAPI, SQLite, Vanilla JS, Gemini Function Calling, `pytest` | Native **function-calling agent loop** from scratch preserving `thoughtSignature`, parameterized SQLite CRUD, **Human-in-the-Loop approval gate** for writes (`409` state lock), `MAX_STEPS` cap, live Tool Trace UI, 8 `pytest` tests | [Agent Docs](https://github.com/jimtresballes0506/ai-tool-calling-agent#readme) |

---

## Web Development Projects

- **[Document Tracking System](https://github.com/jimtresballes0506/dts-blockchain)** — A PHP application for document approvals and status tracking. Contributed a tracking-flow fix and updated tracking timestamps.
- **[RE:THREAD](https://jimtresballes0506.github.io/portfolio-index/thrift-store/)** — A storefront demo with a product catalog and shopping bag interface. Browse more demos in my [portfolio index](https://github.com/jimtresballes0506/portfolio-index).

---

## Core Skills & Tools

- **AI & Workflow Automation:** Make.com, n8n, AI Agents & Function Calling, Grounded RAG & Citations, Gemini REST API, Structured JSON Outputs, Webhooks, Error Handling & Retries
- **Development & APIs:** Python (FastAPI, SQLite, `pytest`), JavaScript (Node.js), PHP, MySQL, REST APIs (Client & Server), HTML/CSS
- **Business Systems & Ops:** Notion, Google Sheets, Slack, Data Privacy & PII Safeguards, Nontechnical SOP Documentation

---

## Contact

Have a website issue or a manual workflow you want to automate safely? [Message me on LinkedIn](https://www.linkedin.com/in/jim-tresballes-4076b1279/) or [email me](mailto:jimtresballes0506@gmail.com)—tell me how the process works today and what you'd like to improve.
