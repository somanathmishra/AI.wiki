# Personalized 8-Month AI Learning Plan (Azure & .NET Priority)

> **Target Role:** Senior AI Application Engineer → AI Solutions Architect (.NET & Enterprise AI)  
> **Weekly Commitment:** 6–8 hours/week (~250 total hours across 32 weeks)  
> **Duration:** 8 months (**Ready to contribute to real projects at Month 6 / Week 24**)  
> **Cloud Priority:** **Azure** (Microsoft Foundry, Azure AI Search, SQL Server 2025 / Azure SQL, Document Intelligence, Content Safety)  
> **Budget Strategy:** **Free tools first** — expect **\$0/month** for most phases, with small optional Pay-As-You-Go usage only when Azure requires it.

---

## 1. Your Skill Transfer Map

| Your Existing Strength (11 Yrs) | Direct AI & Architect Equivalent | New Skills You Need to Add |
| :--- | :--- | :--- |
| **C# & OOP Business Logic** | Structured outputs, tool definitions, orchestration middleware | Handling non-deterministic model outputs safely |
| **ASP.NET Core Web API** | AI API gateways, SSE streaming endpoints, MCP servers | Token streaming, fallbacks, prompt-injection defense |
| **Entity Framework & LINQ** | Vector search (`SqlVector<float>`, `EF.Functions.VectorDistance`), hybrid RAG | Chunking, embeddings, distance metrics, retrieval evals |
| **Angular** | Enterprise Copilot UIs, streaming chat, human-in-the-loop approvals | Real-time SSE/SignalR UX, citations, tool-call trace UI |
| **SDLC & Framework Design** | AI Evaluation, observability, cost/token governance, ADRs | Eval datasets, OpenTelemetry AI tracing, Responsible AI, Azure AI architecture |

> [!TIP]
> **Skip for now:** Deep ML math/calculus, training foundation models from scratch, and deep Python engineering. Keep Python at **reading level only** (3–4 hours total) so you can read Microsoft docs and `AI-103` exam examples comfortably.

---

## 2. Free-First Tooling Matrix (Azure Priority)

Use the **Free Option** by default. Only turn on the **Paid Option** briefly when a specific lab or architecture test requires it (and always set an Azure **Budget Alert** of \$10–\$20/month, then delete/stop unused resources immediately).

| Capability | Free Option (Use First) | Key Free Limits to Know | When to Use Paid Option |
| :--- | :--- | :--- | :--- |
| **Dev IDE & AI Coding** | **VS Code** / **Visual Studio Community** + **GitHub Copilot Free** | Free tier has monthly completion/chat caps | Paid only if you hit heavy daily usage (GitHub Copilot Pro ~\$10/mo) |
| **Local LLM & Embeddings** | **Ollama** (run small chat + embedding models locally) | Limited only by your RAM/GPU; no Azure-specific telemetry | Not needed for local dev |
| **Azure Cloud Onboarding** | **Azure Free Account** (first-time signup credits) + **Microsoft Learn Sandboxes** | Free credits expire (typically 30 days) + 12-month popular free services | **Pay-As-You-Go** after credits expire for small Foundry labs |
| **AI Platform & Models** | **Microsoft Foundry** portal (free to use) + **Azure OpenAI Free Tier / GitHub Models free prototyping** | Low RPM/TPM quota limits on free/starter tiers | **Pay-As-You-Go** tokens on a mini/small model (usually **\$2–\$10/mo** while studying) |
| **Vector Database** | **SQL Server 2025 Enterprise Developer Edition (\$0)** locally (or **Standard Developer Edition \$0**) + **EF Core 10** | Non-production license only (dev/test/demos) | **Azure SQL Database** (serverless/free offer if eligible, else low DTU/vCore for short cloud deployment tests) |
| **Enterprise Search / RAG** | **Azure AI Search — Free Tier (F0)** | **50 MB**, max **3 indexes**, no semantic ranker, no Managed Identity, deleted if inactive | **Basic Tier** *only* for 1–2 days to test semantic ranking & Managed Identity, then delete |
| **PDF / Form Extraction** | **Azure Document Intelligence — F0** (or open-source C# PDF libraries for local chunking) | **500 pages/mo**, max **4 MB/file**, **silently drops pages after page 2** of any PDF | **S0 Pay-As-You-Go** only when testing multi-page enterprise PDFs |
| **Safety & Prompt Shields** | **Azure AI Content Safety — F0** | **5,000 text records/mo** (1,000 chars each), **5,000 images/mo**, 5 RPS; auto-stops at limit (no surprise bills) | Only for production load testing |
| **Observability** | **.NET Aspire Dashboard** (local, free OpenTelemetry viewer) | Local/self-hosted | **Azure Monitor / Application Insights** (includes free monthly ingestion allowance before PAYG kicks in) |
| **Auth & Secrets** | **User Secrets** locally + **Azure Key Vault** (very low PAYG cost) / **Microsoft Entra ID** free tier | Standard dev auth is free | Minimal cents for Key Vault operations in dev |
| **Certification** | **Microsoft Learn** (`AI-103T00` modules + official Practice Assessment) — **\$0** | Free self-paced prep | **AI-103 Exam fee** (Watch for Microsoft Cloud Skills Challenges / employer vouchers to reduce or waive cost) |

> [!WARNING]
> **Cost-Control Rule:** Never leave paid Azure AI Search tiers, dedicated GPU endpoints, or unmonitored App Services running between weekend study sessions. Build in **Ollama + SQL Server 2025 Developer Edition** locally first, then deploy to **Azure** in short, focused lab sessions.

---

## 3. 8-Month Roadmap (with 6-Month "Contribute Ready" Gate)

```mermaid
flowchart LR
    subgraph C["Months 1-6: Ready to Contribute (24 Wks)"]
        direction LR
        P1["M1 (W1-4)<br/>Foundations &amp;<br/>MEAI"] --> P2["M2 (W5-8)<br/>RAG &amp; SQL 2025<br/>Vector Search"]
        P2 --> P3["M3-4 (W9-15)<br/>MCP, Tools &amp;<br/>Agent Framework"]
        P3 --> P4["M4-5 (W16-19)<br/>Angular AI UX<br/>&amp; Streaming"]
        P4 --> P5["M5-6 (W20-24)<br/>Azure Foundry,<br/>Evals &amp; Security"]
    end

    subgraph A["Months 7-8: Architect Mastery (8 Wks)"]
        direction LR
        P6["M7 (W25-28)<br/>Enterprise AI<br/>Architecture"] --> P7["M8 (W29-32)<br/>Capstone, ADRs<br/>&amp; AI-103 Exam"]
    end

    P5 ==>|"WEEK 24 GATE:<br/>Contribute on<br/>Real Projects"| P6
```

---

## 4. Months 1–6: Build to Contribute (Weeks 1–24)

### Month 1 (Weeks 1–4): AI Foundations & `Microsoft.Extensions.AI`
*Budget: **\$0** (Ollama + VS Code + .NET 10)*
- **Learn:**
  - Tokens, context windows, temperature, system vs. user prompts, reasoning vs. fast/cheap models, structured JSON outputs.
  - **`Microsoft.Extensions.AI` (MEAI):** `IChatClient`, `IEmbeddingGenerator`, DI wiring, logging/caching middleware, streaming responses.
  - Prompt engineering basics (few-shot, grounding rules, defensive instructions).
- **Build:** A `.NET 10` Web API that classifies support tickets into strongly typed C# `record` objects (category, priority, summary, confidence) with swappable config between **Ollama** and **Azure OpenAI / GitHub Models**.
- **Weekly Habit Start:** Use GitHub Copilot Free for spec-driven coding and practice reviewing AI-generated C# PRs for edge cases and security.

---

### Month 2 (Weeks 5–8): Enterprise RAG & Vector Search
*Budget: **\$0** (SQL Server 2025 Developer Ed. + Ollama embeddings + Azure AI Search F0)*
- **Learn:**
  - Embeddings, cosine vs. Euclidean vs. dot distance, chunking strategies, overlap, metadata enrichment.
  - **SQL Server 2025 + EF Core 10:** `SqlVector<float>`, `EF.Functions.VectorDistance(...)`, vector indexes, and **hybrid search** (semantic + traditional SQL `WHERE` RBAC/tenant filters).
  - **Azure AI Search (F0 Free Tier):** How indexes, vector fields, and keyword+vector hybrid queries work on Azure (note the 50 MB / 3-index limit).
  - Document ingestion basics + **Document Intelligence F0** *(remember the 2-page PDF cap—split test PDFs to 2 pages during free practice)*.
- **Build (Project 1 — Grounded Doc Q&A API):** Ingest sample company policy/SOP docs, store embeddings in **SQL Server 2025**, and return cited answers filtered by user role/department in the same LINQ query.

---

### Month 3–4 (Weeks 9–15): Tool Calling, MCP C# SDK & Agentic Workflows
*Budget: **\$0** (local + free starter quotas)*
- **Learn:**
  - Function/tool calling with `Microsoft.Extensions.AI` (typed parameters, clear descriptions, read-only vs. write tools).
  - **Official MCP C# SDK (`ModelContextProtocol`, `ModelContextProtocol.AspNetCore`):** Expose your ASP.NET Core business logic via `[McpServerToolType]` / `[McpServerTool]` using `stdio` and stateless HTTP transports.
  - **`Microsoft Agent Framework` (`Microsoft.Agents.AI`):** `AIAgent`, session state, multi-agent coordination, graph workflows, and **human-in-the-loop approvals**.
  - **Semantic Kernel (2 hrs only):** Understand what legacy `.NET` AI apps look like and how they map to MEAI + Agent Framework.
- **Build (Project 2 — MCP Server + Multi-Agent Support API):** Wrap a mock ERP/Order service as an ASP.NET Core MCP Server. Build a coordinator workflow routing between a *Policy RAG Agent* and an *Order Action Agent* that pauses for human approval before modifying data.

---

### Month 4–5 (Weeks 16–19): Full-Stack AI UX with Angular
*Budget: **\$0***
- **Learn:**
  - Token streaming from ASP.NET Core to **Angular** using **Server-Sent Events (SSE)** or **SignalR**, with proper cancellation (`CancellationToken` / `AbortController`).
  - Safe Markdown rendering, inline clickable citations, live tool-execution status chips, and **Approve/Reject action cards** for human-in-the-loop workflows.
  - Capturing thumbs-up/down user feedback and storing traces for evaluation.
- **Build:** An **Angular AI Workspace** connected to Projects 1 & 2—giving you end-to-end full-stack AI credibility.

---

### Month 5–6 (Weeks 20–24): Azure Foundry, Evals, Observability & Security
*Budget: **\$0–\$10** (Content Safety F0 + Aspire Dashboard free + tiny Foundry PAYG usage)*
- **Learn:**
  - **Microsoft Foundry:** Project setup, model catalog, deployments, **Managed Identity**, **Key Vault**, **Azure OpenAI** starter quotas, and cost estimation basics.
  - **Evaluation (Evals):** Build a 30–50 question golden dataset measuring retrieval recall, groundedness/faithfulness, answer relevance, latency, and token cost.
  - **Observability:** OpenTelemetry instrumentation viewed locally in **.NET Aspire Dashboard** (and mapped to **Application Insights** in Azure).
  - **AI Security & Responsible AI:** OWASP Top 10 for LLM Apps (prompt injection, indirect injection, sensitive data leakage, excessive agency), **Azure AI Content Safety (F0)** Prompt Shields & moderation, strict RBAC enforcement outside the LLM.
  - **Reading-Level Python (3–4 hrs total):** Enough to read Microsoft Learn / `AI-103` code examples without switching away from C#.

> [!IMPORTANT]
> ### 🎯 Month 6 Milestone Check — "Ready to Contribute"
> By the end of **Week 24**, you should be able to join a real enterprise AI project and independently:
> - Build and integrate an **ASP.NET Core AI Web API** using `Microsoft.Extensions.AI` and Azure OpenAI / Foundry.
> - Design and implement a **RAG pipeline** with SQL Server 2025 (EF Core 10) or **Azure AI Search**.
> - Wrap internal APIs as an **MCP Server** and build safe **human-in-the-loop agent workflows**.
> - Ship a streaming **Angular AI chat/copilot UI** with citations and approvals.
> - Instrument **OpenTelemetry tracing**, guard against prompt injection, and run a basic **eval suite**.

---

## 5. Months 7–8: AI Solutions Architect Depth & Certification (Weeks 25–32)

### Month 7 (Weeks 25–28): Enterprise AI Architecture Patterns
*Budget: **\$0–\$15** (short-lived Azure tests, delete right after)*
- **Focus Areas (Leveraging your 11 years of Design & SDLC experience):**
  - **Reference Architectures on Azure:** Single-app RAG vs. Agentic Hub vs. AI Gateway (rate limiting, multi-region failover, token quotas per team/tenant, semantic caching).
  - **Build vs. Buy & Model Routing:** When to use deterministic code vs. small/cheap models (SLMs) vs. frontier reasoning models vs. Copilot Studio / Foundry Agent Service.
  - **Legacy .NET Modernization with AI:** Patterns for incrementally adding AI capabilities (MCP wrappers, sidecar APIs) to existing `.NET Framework` / `ASP.NET MVC` applications without a risky rewrite.
  - **Enterprise Governance & FinOps:** Cost-per-conversation modeling, chargeback tracking, PII/data residency rules, private networking (VNet/Private Endpoints concepts), and compliance review checklists.
  - **Optional Short Paid Lab (1–2 days, then delete):** Spin up Azure AI Search **Basic** briefly to test **Semantic Ranker** & **Managed Identity**, and Document Intelligence **S0** briefly to extract a multi-page enterprise PDF.

---

### Month 8 (Weeks 29–32): Capstone Showcase, ADRs & `AI-103` Certification
*Budget: **\$0** prep (+ `AI-103` exam fee unless voucher-covered)*
- **Capstone Project (Unified Portfolio Piece):**
  - Combine everything into one clean, production-styled repo (e.g., *Enterprise IT Incident / Policy & Operations Copilot*).
  - **Include Architect Artifacts (what makes a senior hire stand out):**
    - Mermaid **System Architecture Diagram** (Azure-aligned).
    - **3–5 ADRs (Architecture Decision Records):** e.g., *"Why SQL Server 2025 Hybrid Search vs. Azure AI Search"*, *"Why `Microsoft.Extensions.AI` + Agent Framework over Semantic Kernel"*, *"Prompt Injection & Human-in-the-Loop Threat Model"*.
    - **FinOps Cost Sheet** estimating monthly Azure spend at 100 / 1,000 / 10,000 users.
    - Automated **eval results** + short demo GIF/video.
- **Certification Prep — `AI-103` (Developing AI Apps and Agents on Azure):**
  - Skip `AI-900` / `AI-901` (not needed at your experience level).
  - Complete **Microsoft Learn `AI-103T00`** learning path (free).
  - Focus on exam weights: Generative AI & Agents / MCP (30–35%), Planning & Managing Azure AI / Foundry (25–30%), Vision (10–15%), Text Analysis (10–15%), Information Extraction / Document Intelligence (10–15%).
  - Pass the free **Microsoft Learn Practice Assessment** consistently at 80%+ before booking.

---

## 6. Weekly Time Template (7 Hours/Week)

| Block | Hours | Activity |
| :--- | :--- | :--- |
| **Weekday Sessions (2× 1.5 hrs)** | 3.0 hrs | Microsoft Learn / docs + small focused code labs |
| **Weekend Build Block** | 3.0 hrs | Hands-on feature work on your evolving RAG → MCP → Agent → Angular repo |
| **Architect Reflection** | 1.0 hr | Update notes, ADRs, cost/security tradeoffs, and GitHub README |

---

## 7. Quick-Start Checklist (Week 1)
- [ ] Install **.NET 10 SDK**, **Ollama** (pull one small chat model + one embedding model), and **SQL Server 2025 Enterprise Developer Edition** (when reaching Month 2).
- [ ] Set up a **GitHub** repo for your evolving 8-month AI Copilot project.
- [ ] Create an **Azure account** (keep Budget Alert enabled at \$10–\$20/month before provisioning any paid resource).
- [ ] Bookmark Microsoft Learn: *AI for .NET developers* and the *`AI-103T00` learning path*.
- [ ] Bookmark the MCP C# SDK: [github.com/modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk).
