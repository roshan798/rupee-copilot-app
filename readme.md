# Rupee Copilot

> **AI-Powered Personal Finance Assistant for Indian Users (INR / ₹ · UPI)**  
> A full-stack, multi-agent fintech application combining a **Spring Boot + Spring AI** backend with a **React + TypeScript + Tailwind CSS** frontend, featuring Human-in-the-Loop (HITL) transaction drafts, live SSE streaming, RAG-backed analytics, observability, and dynamic DB-driven AI quota enforcement.

---

## Table of Contents
- [Key Features](#key-features)
- [Architecture Overview](#architecture-overview)
- [Multi-Agent AI Orchestration](#multi-agent-ai-orchestration)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Observability, Usage Tracking & Quotas](#observability-usage-tracking--quotas)
- [Prompt Engineering & Externalization](#prompt-engineering--externalization)
- [API Overview & SSE Protocol](#api-overview--sse-protocol)
- [Getting Started (Local Development)](#getting-started-local-development)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
  - [Database Seed (AI Quotas)](#database-seed-ai-quotas)
- [Security & Multi-Tenancy](#security--multi-tenancy)
- [Roadmap / Future Enhancements](#roadmap--future-enhancements)

---

## Key Features

### Personal Finance Core
- **Expense, Income & Category Management:** Full CRUD with Indian Rupee (`₹`) formatting and `UPI` as the default payment method.
- **Budgets & Dashboards:** Monthly budget tracking, category spending breakdowns, recurring entries, and snapshots backed by Caffeine caching (`dashboardSummary`, 10-min TTL).
- **Secure Auth:** JWT access tokens with cookie-based refresh token rotation, global `ApiResponse` wrapper, and centralized `GlobalExceptionHandler`.

### AI Copilot Experience
- **Multi-Agent Intent Routing:** Automatically routes user queries to the right specialist agent (including multi-intent turns like *"Show my food spending and log a ₹450 dinner expense"*).
- **Human-in-the-Loop (HITL) Transaction Drafts:** The AI extracts structured transaction drafts (`PENDING`) and presents an interactive confirmation card so users review and explicitly `CONFIRM` or `CANCEL` before anything touches the ledger.
- **Real-Time SSE Streaming:** Streams responses token-by-token along with live routing/agent status updates.
- **Collapsible Execution Steps Drawer:** Lightweight 7-day persisted history (`ai_execution_steps`) displaying how each response was routed and processed—automatically purged daily via a scheduled job.
- **Rich Markdown & Tables:** User-facing agents respond in clean Markdown with tables for category spending, budget comparisons, and financial allocations.

### Production Hardening & Observability
- **Async Token & Latency Logging:** Custom Spring AI `UsageTrackingAdvisor` captures prompt/completion/total tokens, latency, provider, model, status, and Langfuse `traceId` into `ai_usage_logs` without blocking responses.
- **Dynamic DB-Driven Quotas:** `ai_usage_limits` enforces daily and monthly token caps per user (with a global default row `user_id = NULL` and per-user overrides), cached via Caffeine with a 2-minute TTL so limit changes take effect live without restarts.
- **Performance Logging:** AOP `PerformanceLoggingAspect` flags slow service calls (> 200 ms) alongside split Spring profiles (`dev` / `prod`) and structured `logback-spring.xml`.

---

## Architecture Overview

```text
┌─────────────────────────────┐         REST / SSE          ┌──────────────────────────────────────────┐
│     React + TypeScript      │ ◄─────────────────────────► │        Spring Boot + Spring AI 2.1       │
│  Tailwind CSS + Vite UI     │   (Cookies / JWT / Stream)  │                                          │
│                             │                             │  ┌────────────────────────────────────┐  │
│  • Dashboard & Budgets      │                             │  │        CopilotServiceImpl          │  │
│  • Transactions & Categories│                             │  │  (Quota Check → Router → Agents)   │  │
│  • AI Copilot Chat (SSE)    │                             │  └─────────────────┬──────────────────┘  │
│  • HITL Confirmation Cards  │                             │                    │                     │
│  • Collapsible Steps Drawer │                             │  ┌─────────────────▼──────────────────┐  │
│  • Markdown & GFM Tables    │                             │  │      UsageTrackingAdvisor          │  │
└─────────────────────────────┘                             │  │  (Tokens, Latency, Model, TraceID) │  │
                                                            │  └──────┬──────────────────────┬──────┘  │
                                                            │         │                      │         │
                                                            │   Groq / Gemini          Vector Store    │
                                                            │   (LLM Providers)      (RAG w/ Filter)   │
                                                            └─────────┼──────────────────────┼─────────┘
                                                                      │                      │
                                                               ┌──────▼──────────────────────▼──────┐
                                                               │   PostgreSQL / Relational DB       │
                                                               │  • users, transactions, budgets    │
                                                               │  • copilot_chat_messages           │
                                                               │  • ai_usage_logs                   │
                                                               │  • ai_execution_steps (7d TTL)     │
                                                               │  • ai_usage_limits (DB quotas)     │
                                                               └────────────────────────────────────┘
```

---

## Multi-Agent AI Orchestration

| Agent | Provider / Model | Role | Tools / Advisors |
| :--- | :--- | :--- | :--- |
| **`CopilotRouterAgent`** | Groq | Classifies user message & history into ordered intents (`GENERAL`, `ANALYTICS`, `ACTION`) with a short user-facing `reason`. | Structured JSON output |
| **`GeneralAgent`** | Groq / Gemini | Handles greetings, personal finance concepts (SIP, 50/30/20, tax regimes), and profile lookups. | `UserProfileTool` |
| **`AnalyticsAgent`** | Gemini | Answers spending, income, and budget questions with grounded Indian Rupee figures and Markdown tables. | `QuestionAnswerAdvisor` (RAG), `FinanceCopilotTools`, `UserProfileTool` |
| **`TransactionDraftAgent`** | Gemini | Extracts structured `DraftTransaction` objects for atomic HITL confirmation (`PENDING` → `CONFIRMED`/`CANCELLED`). | `CategoryLookupTool` (`listCategories`) |

> **Strict Multi-Tenant Isolation:** `userId` is always injected via Spring AI's `ToolContext` and RAG `filterExpression`—never trusted from LLM-generated arguments.

---

## Tech Stack

### Backend
- **Java & Spring Boot** (Web, Security, Data JPA, Validation, Scheduling, Async, AOP)
- **Spring AI 2.1** (`ChatClient`, `CallAdvisor`, `StreamAdvisor`, `QuestionAnswerAdvisor`, `PromptTemplate`, `@Tool`, `ToolContext`)
- **LLM Providers:** Google Gemini & Groq (OpenAI-compatible)
- **Caching:** Caffeine (`dashboardSummary` 10-min TTL, `aiLimits` 2-min TTL)
- **Database:** Relational SQL (JPA/Hibernate) + Vector Store for RAG
- **Observability:** Langfuse `traceId` via MDC, Logback, AOP `PerformanceLoggingAspect`

### Frontend
- **React** with **TypeScript** & **Vite**
- **Tailwind CSS** (dark slate + emerald minimalist fintech theme)
- **SSE Streaming Client** for live `meta`, `status`, `token`, `action`, `done`, and `error` events
- **Markdown Rendering** with table support (`react-markdown` + `remark-gfm`)

---

## Project Structure

### Backend (`src/main/...`)
```text
src/main/
├── java/com/roshan798/rupee_copilot/
│   ├── advisor/          # UsageTrackingAdvisor (CallAdvisor + StreamAdvisor)
│   ├── aspect/           # PerformanceLoggingAspect (>200ms warnings)
│   ├── config/           # AiConfig, CacheConfig, SecurityConfig
│   ├── controller/       # Auth, Dashboard, Transactions, Budgets, Copilot
│   ├── copilot/          # Router, General, Analytics, TransactionDraft agents & tools
│   ├── dto/              # ApiResponse, Copilot DTOs, ExecutionStepDto
│   ├── entity/           # Core finance entities, AiUsageLog, AiExecutionStep, AiUsageLimit
│   ├── exception/        # GlobalExceptionHandler
│   ├── job/              # AiExecutionStepCleanupJob (daily 3:00 AM purge)
│   ├── repository/       # Spring Data JPA repositories
│   └── service/          # CopilotServiceImpl, AiUsageService, AiExecutionStepService, AiUsageLimitService
└── resources/
    ├── application.yaml
    ├── application-dev.yaml
    ├── application-prod.yaml
    ├── logback-spring.xml
    └── prompts/
        ├── router-system.st
        ├── general-system.st
        ├── analytics-system.st
        └── transaction-draft-system.st
```

### Frontend (`src/...`)
```text
src/
├── api/                  # REST client & SSE stream helper
├── components/           # Chat bubbles, collapsible Steps drawer, HITL Draft card, Tables
├── pages/                # Dashboard, Transactions, Recurring, Budgets, Snapshots, Categories, AI Copilot
└── types/                # TypeScript interfaces for messages, execution steps, usage
```

---

## Observability, Usage Tracking & Quotas

1. **Token & Latency Logs (`ai_usage_logs`)**
   - `UsageTrackingAdvisor` is registered in `AiConfig` at `Ordered.HIGHEST_PRECEDENCE + 200` on both `groqChatClient` and `geminiChatClient`.
   - Captures `promptTokens`, `completionTokens`, `totalTokens`, `latencyMs`, `status`, `model`, `provider`, and `traceId` asynchronously via `AiUsageService`.
   - Handles both synchronous calls and streaming responses (extracting final-chunk token counts).

2. **7-Day Execution Steps (`ai_execution_steps`)**
   - Records high-level `ROUTER` and `AGENT` steps per assistant message via `AiExecutionStepService` (`@Async`).
   - Automatically purged daily at **3:00 AM** by `AiExecutionStepCleanupJob` to keep the database lean.
   - Returned on conversation history for the collapsible **Show steps** drawer (hidden automatically when empty/expired).

3. **Dynamic AI Quotas (`ai_usage_limits`)**
   - Supports a **global default row** (`user_id = NULL`) and optional **per-user override rows**.
   - Checked at the entry of both `ask(...)` and `askStream(...)` in `CopilotServiceImpl` before invoking any LLM—returning HTTP `429 Too Many Requests` when exceeded.
   - Cached in Caffeine (`aiLimits`) with a **2-minute TTL**, allowing live SQL updates without redeploying.

---

## Prompt Engineering & Externalization

All system prompts are externalized as Spring AI StringTemplate (`.st`) resources under `src/main/resources/prompts/` for clean Git diffs and zero hardcoded Java text blocks:
- **`router-system.st`** — Intent classification rules, multi-intent ordering (`ACTION` always last), and concise user-friendly `reason` guidance (no Markdown instructions to preserve structured output).
- **`general-system.st`** — Friendly Indian finance assistant, mandatory `UserProfileTool` usage for personal details, INR formatting, and clean Markdown/table rules.
- **`analytics-system.st`** — Dynamic `{today}` binding via `PromptTemplate`, strict separation of RAG qualitative context vs. tool-computed exact figures, honest handling of unsupported date ranges (e.g., full-year queries), INR formatting, and Markdown table rules.
- **`transaction-draft-system.st`** — Dynamic `{today}` binding, `listCategories` matching, strict empty-string handling for missing fields (never literal `"null"`), and `UPI` default.

---

## API Overview & SSE Protocol

### Key Endpoints
- **Auth:** `/api/auth/*` (login, register, refresh token rotation, logout)
- **Finance Core:** Transactions, Categories, Budgets, Recurring, Snapshots, Dashboard summary
- **AI Copilot:**
  - `POST /api/copilot/ask` — Synchronous chat response
  - `POST /api/copilot/ask/stream` — Real-time Server-Sent Events (SSE) stream
  - Conversation history & HITL draft confirmation/cancellation endpoints

### SSE Events (`/ask/stream`)
| Event | Payload | Purpose |
| :--- | :--- | :--- |
| `meta` | `{ conversationId, intent, intents }` | Initial routing metadata |
| `status` | `{ step, label }` | Live transition indicator (e.g., *"Now analyzing your financial data..."*) |
| `token` | `{ text }` | Streamed assistant answer chunks |
| `action` | `CopilotAskResponse` | Pending HITL transaction draft for user confirmation |
| `done` | `{ conversationId, intent, intents }` | Stream completion signal |
| `error` | `{ message }` | Graceful error reporting |

---

## Getting Started (Local Development)

### Prerequisites
- **Java 21+** & Maven
- **Node.js 18+** & npm
- **Database** (as configured in `application-dev.yaml`)
- API keys for **Google Gemini** and **Groq**

### Backend Setup
1. Configure environment variables / `application-dev.yaml` with your database URL, JWT secret, Gemini API key, and Groq API key.
2. Start the Spring Boot backend with the `dev` profile:
   ```bash
   ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
   ```

### Frontend Setup
1. Navigate to the frontend directory and install dependencies:
   ```bash
   npm install
   ```
2. Start the Vite development server:
   ```bash
   npm run dev
   ```
3. Open `http://localhost:5173` in your browser.

### Database Seed (AI Quotas)
Insert the global default quota row into `ai_usage_limits`:
```sql
INSERT INTO ai_usage_limits (user_id, daily_token_limit, monthly_token_limit, enabled, updated_at)
VALUES (NULL, 50000, 500000, TRUE, NOW());
```

---

## Security & Multi-Tenancy
- **JWT + Refresh Token Rotation:** Secure cookie-based authentication flow.
- **Tenant Isolation:** Every tool call (`ToolContext`) and RAG similarity search (`filterExpression`) is strictly scoped to the authenticated `userId`.
- **Human-in-the-Loop Writes:** No LLM agent can directly mutate the ledger—writes require explicit user confirmation against atomic `PENDING` → `CONFIRMED`/`CANCELLED` state transitions.
- **Prompt Injection / Leak Guardrails:** System prompts explicitly forbid revealing internal instructions, tool names, or RAG mechanics.

---

## Roadmap / Future Enhancements
- [ ] Expose `GET /api/copilot/usage?days=30` and add an **AI Usage Dashboard** card in the UI.
- [ ] Add granular `@Tool`-level step logging (`ExecutionStepCollector` via `ToolContext`).
- [ ] Add optional model thought summaries via Spring AI 2.1 `getReasoning()`.
- [ ] Expand analytics tools to support full-year and custom date-range summaries.
- [ ] Prepaid AI credit wallet (`user_ai_wallet` + `ai_credit_ledger` via Razorpay).