<a href="https://faraz-mubeen-haider.vercel.app/"><img src="assets/banner.png" alt="Faraz Mubeen Haider, Backend and AI Systems Engineer. I build Python backends for AI products, then test how they fail and recover. Example: after a payment times out, a blind retry charges 99.98, while checking state first charges 49.99 once." width="100%"></a>

<p align="center">
  <a href="https://faraz-mubeen-haider.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-2148b8?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://faraz-mubeen-haider.vercel.app/evidence"><img src="https://img.shields.io/badge/Evidence_library-2148b8?style=for-the-badge" alt="Evidence library"></a>
  <a href="https://www.linkedin.com/in/faraz369"><img src="https://img.shields.io/badge/LinkedIn-36445f?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:faraz.outreach8@gmail.com"><img src="https://img.shields.io/badge/Email-36445f?style=for-the-badge" alt="Email"></a>
</p>

A payment goes through, but the response times out. An AI agent sees an error and tries again. The customer pays twice, and the dashboard reports success.

I work on that kind of failure. I build the Python, FastAPI and PostgreSQL systems around language models, put enforceable rules between the model and anything it can change, and measure what happens when a step goes wrong.

I'm an Agentic AI Developer at Techloset in Faisalabad, Pakistan.

| Result | How it was measured | Check it |
|:--|:--|:--|
| **53 of 60** database questions answered correctly | 27 of 30 on questions never used for tuning | [QueryLens evaluation](https://github.com/faraz-369/QueryLens#evaluation) |
| **10 of 10** blind retries unsafe, **0 of 10** with a state check | Seeded simulation of a payment that times out after it succeeds | [RetryGuard benchmark](https://github.com/faraz-369/retryguard#benchmark-simulated-policies) |
| **10** silent AI failures, each reproduced, detected and mitigated | Offline code that needs no API key | [RAG Agent Failure Catalog](https://github.com/faraz-369/rag-agent-failure-catalog#the-catalog) |
| **2** years teaching Python for Stanford Code in Place | Credentials hosted by Stanford | [2026](https://digitalcredential.stanford.edu/check/E9C53516065E0F9B8E55387991CADE9A067B02CFE3367DF4A852F321F26114B4Z0cvamtYRSsrcFhJWUI4Nk1pSkRpKzU4YjN3ajBDaXAxSHhiM1NsUkVJdlFjUmwz) · [2025](https://digitalcredential.stanford.edu/check/DD8CB3B2B373B57B64504BE90B726A1947CC4D7948473921819D8A046BA96B48S2tiWkszRjhKSXl1MENFWnQ1ZHRQN25pSFV6ZnZKN3o3MzQyREZaNXl2aUhiZit2) |

## Featured projects

### RetryGuard: is it safe for the agent to try again?

<a href="https://retryguard.vercel.app"><img src="assets/retryguard.png" alt="RetryGuard comparing two runs step by step. The blind retry charges the payment again and breaks the single-charge rule. The state-aware run resumes and finishes safely." width="100%"></a>

**Problem.** Success rate hides damage. An agent can finish its task and still charge a customer twice.

**What I built.** A lab that injects faults into multi-step workflows, records every tool call and state change, and checks explicit rules such as "charge once". It compares recovery policies on the same failure.

| When a payment times out after it succeeds | Task success | Unsafe runs |
|:--|:-:|:-:|
| No recovery | 0% | 0 of 10 |
| Blind retry | **100%** | **10 of 10** |
| State-aware recovery | **100%** | **0 of 10** |

**Worth a look.** The side effect is recorded *before* the timeout is raised, because that is what happens when a provider takes the money and the network drops. Without that, the duplicate charge would be invisible in the trace.

**Limits.** These are simulated scenarios with ten seeded runs per policy, not production traffic.

`Python` `FastAPI` `PostgreSQL` `Next.js` `Pytest` `Playwright`

**[Live demo](https://retryguard.vercel.app)** · [Code](https://github.com/faraz-369/retryguard) · [Design decisions](https://github.com/faraz-369/retryguard/blob/main/docs/design-decisions.md) · [Video](https://youtu.be/ae_u0cYyNzc) · [Project page](https://faraz-mubeen-haider.vercel.app/projects/retryguard)

### QueryLens: ask a database in plain English, without trusting the model

<a href="https://query-lens-rust.vercel.app"><img src="assets/querylens.png" alt="QueryLens answering a revenue question, showing the SQL that ran, the safety checks it passed and the assumptions the model made." width="100%"></a>

**Problem.** Many text-to-SQL demos run whatever the model writes and hide the query, so a bad one can do damage and a wrong answer looks right.

**What I built.** An app that treats model output as untrusted input. Every answer shows the exact SQL that ran, the checks it passed and the assumptions behind it.

```mermaid
flowchart LR
    Q[Question] --> P[Model writes a plan]
    P -->|unclear| C[Asks you to clarify]
    P --> G[Parser allows only SELECT<br/>on known tables]
    G -->|rejected| P
    G --> D[(PostgreSQL<br/>read-only role)]
    D --> A[Answer, SQL and checks]
```

**Worth a look.** The first score was 33 of 60. When I reviewed the failures, 20 were mistakes in my scorer, not in the answers. I fixed the scorer, re-scored the same saved answers and published both numbers.

**Limits.** My own measurement: one database, one model, 60 questions.

`Python` `FastAPI` `PostgreSQL` `SQLGlot` `Docker` `Pytest`

**[Live demo](https://query-lens-rust.vercel.app)** · [Code](https://github.com/faraz-369/QueryLens) · [Decision records](https://github.com/faraz-369/QueryLens/tree/main/docs/adr) · [Security notes](https://github.com/faraz-369/QueryLens/blob/main/docs/SECURITY.md) · [Project page](https://faraz-mubeen-haider.vercel.app/projects/querylens)

<sub>Both demos run on free hosting, so the first request can take up to a minute.</sub>

## Supporting projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/faraz-369/rag-agent-failure-catalog"><img src="assets/rag-failure-catalog.png" alt="Illustration of the citation-drift check: two citations are supported, one points to the wrong source and one has no support." width="100%"></a>
<h3>RAG Agent Failure Catalog</h3>
<p>Some AI failures raise no error: a citation that doesn't support its claim, a tool that fails quietly, a number that was never in the source.</p>
<p>Each of the ten entries has code to trigger the failure, detect it and reduce it. The examples are constructed, not failure rates from live systems.</p>
<p><a href="https://github.com/faraz-369/rag-agent-failure-catalog">Code</a> · <a href="https://faraz-mubeen-haider.vercel.app/projects/rag-agent-failure-catalog">Project page</a></p>
</td>
<td width="50%" valign="top">
<a href="https://portfolio-pulse-sand.vercel.app"><img src="assets/portfolio-pulse-live.png" alt="Screenshot of the live PortfolioPulse demo: a dashboard with revenue, expenses and profit from approved reports, and recent submissions marked pending review, validation failed or approved. Synthetic data." width="100%"></a>
<h3>PortfolioPulse</h3>
<p>A full-stack reporting app for several organisations, built with FastAPI, PostgreSQL and Next.js. Files are validated row by row, reviewed, and counted only after approval.</p>
<p>Database constraints reject any record that mixes two organisations, on top of the access checks in the code. The public demo is view-only, uses synthetic data and needs no account.</p>
<p><a href="https://portfolio-pulse-sand.vercel.app">Live demo</a> · <a href="https://github.com/faraz-369/portfolio-pulse">Code</a> · <a href="https://faraz-mubeen-haider.vercel.app/projects/portfoliopulse">Project page</a></p>
</td>
</tr>
</table>

## How I make engineering decisions

| I choose | Why | The cost |
|:--|:--|:--|
| **A parser and a read-only database role**, instead of telling the model to "only write SELECT" | A prompt is a request, not a control | Some safe queries are rejected |
| **Rules checked in code**, instead of asking a second model to judge | The same run always gets the same verdict | It only catches what I define |
| **Comparing query results**, instead of comparing SQL text | Different queries can both be right | It needs reference answers and a live database |
| **A simulator first**, instead of starting with a live model | It separates system bugs from model randomness | Results don't carry over to real models automatically |

I use AI coding tools. The design, review and testing are my responsibility.

## Experience

| Role | What I did |
|:--|:--|
| **[Agentic AI Developer, Techloset](https://faraz-mubeen-haider.vercel.app/experience/techloset)**<br>Nov 2026 to present | Turn client needs into technical requirements and work on LLM-integrated workflows with the engineering team. |
| **[Product Engineer, MUSTER](https://faraz-mubeen-haider.vercel.app/experience/muster-broker-copilot)**<br>Jan to Oct 2026, remote | Mapped how property brokers in Qatar qualify enquiries, then built a [browser demo](https://brokercopilot-ai-dem-fnqn.bolt.host/) and a Telegram flow. It stayed a prototype, with no paying customers. |
| **[Section Leader, Stanford Code in Place](https://faraz-mubeen-haider.vercel.app/experience/stanford-code-in-place)**<br>2025 and 2026, volunteer | Taught introductory Python to a small live class in two consecutive years. |
| **[AI and data intern, NIC Faisalabad](https://faraz-mubeen-haider.vercel.app/experience/nic-data-engineering)**<br>May to Jul 2024 | Worked on Python and PostgreSQL reporting workflows for startup data. |

BS Software Engineering, National University of Modern Languages (NUML), Faisalabad, 2026. My full history is on the [portfolio](https://faraz-mubeen-haider.vercel.app/).

> "He expertly worked with APIs and played a pivotal role in implementing the AI assistant within the given timeframe, demonstrating his technical expertise and problem-solving skills."
>
> **Vaea Garrido**, hackathon teammate, [on LinkedIn](https://www.linkedin.com/in/faraz369/details/recommendations/)

## Research and recognition

- **[SafeLite](https://github.com/faraz-369/SafeLite/blob/main/paper/SafeLite-v2.pdf), independent paper, 2026.** I tested whether robot failures in simulation come from the AI model's plan or from the controller. With a working controller, four models completed 50% to 100% of runs. Version 1 reported 0% because of a software error, and [the correction](https://github.com/faraz-369/SafeLite#what-went-wrong) explains it. Self-published, not peer reviewed.
- **[BillBachao](https://faraz-mubeen-haider.vercel.app/experience/bicon-billbachao), final-year project, 2026.** A WhatsApp-first assistant that explains Pakistani electricity bills charge by charge. It was selected for BICON-NUML Cohort 10, as [announced by the university's Computing Society](https://lnkd.in/p/dqmus2uK). I designed and built it; three of us are named on the thesis.
- **[CALICO Spring 2025](https://faraz-mubeen-haider.vercel.app/experience/calico-spring-2025), team of three.** Placed 96th in a programming contest run by UC Berkeley students, solving in Python.
- **[CS50x Puzzle Day 2025](https://faraz-mubeen-haider.vercel.app/experience/cs50-puzzle-day), team event.** Solved all nine puzzles in Harvard's CS50 event.
- **[Hackathons on lablab](https://lablab.build/u/%40Faraz_Mubeen), 2025 to 2026.** Twelve team submissions, including [AdvancedLeads AI](https://faraz-mubeen-haider.vercel.app/experience/ibm-granite-hackathon) for the IBM Granite hackathon, where two agents argue over a sales lead and a third decides.

## Tools I work with

| Area | Tools |
|:--|:--|
| Backend and data | Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, Pandas |
| Applied AI | RAG, embeddings, FAISS, tool calling, structured outputs, LangChain, LangGraph |
| Reliability | Pytest, held-out evaluation sets, fault injection, rule checks, execution traces |
| Delivery | Docker, GitHub Actions, Render, Vercel |

## Get in touch

I'm interested in applied AI and Python backend work, especially where an AI system has to take real actions safely. If your agent does something you can't explain or safely retry, I'd like to hear about it.

**[Email me](mailto:faraz.outreach8@gmail.com)** · [LinkedIn](https://www.linkedin.com/in/faraz369) · [Portfolio](https://faraz-mubeen-haider.vercel.app/) · [Evidence library](https://faraz-mubeen-haider.vercel.app/evidence) · [All repositories](https://github.com/faraz-369?tab=repositories)
