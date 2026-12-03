# Developer Revision Documents & Engineering Knowledge Base

> **A comprehensive knowledge base for core software engineering principles, cheat sheets, automated test-driven practice labs, and practical guides for RMIT Hackathon 2026.**

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](LICENSE)
[![Node: >=22.0.0](https://img.shields.io/badge/Node-%3E%3D22.0.0-green.svg)](https://nodejs.org/)
[![TypeScript: ^7.0.2](https://img.shields.io/badge/TypeScript-%5E7.0.2-3178C6.svg)](https://www.typescriptlang.org/)
[![Topics: 29 Domains](https://img.shields.io/badge/Knowledge%20Base-29%20Domains-orange.svg)](#knowledge-base-directory-29-domains)
[![AI Agent Ready](https://img.shields.io/badge/AI%20Agent-RTK%20%7C%20Headroom%20%7C%20ECC-purple.svg)](README-AI-TOOLS.md)
[![RMIT Hackathon 2026](https://img.shields.io/badge/RMIT%20Hackathon%202026-Champion%20Playbook-crimson.svg)](hackathon-rmit-2026/README.md)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Highlights](#key-highlights)
3. [Knowledge Base Directory (29 Domains)](#knowledge-base-directory-29-domains)
4. [Standardized Module Architecture](#standardized-module-architecture)
5. [Repository Structure](#repository-structure)
6. [Installation & Automated Testing](#installation--automated-testing)
7. [AI Agent Optimization & Standards (ECC + Token Stack)](#ai-agent-optimization--standards-ecc--token-stack)
8. [Imported GitHub Projects](#imported-github-projects)
9. [Documentation Roadmap](#documentation-roadmap)
10. [Contributing & License](#contributing--license)

---

## Project Overview

**Developer Revision Documents** is a comprehensive software engineering knowledge base systematically structured for:
- **Software Engineers & Developers**: Mastering core engineering principles and preparing for technical interviews (Coding, System Design, Security, Cloud) from Junior to Senior/Staff levels.
- **Students & Researchers**: Reviewing university curriculum topics (C/C++, Java, .NET, Databases, Testing SWT301, DevOps).
- **Hackathon Competitors & AI Engineers**: Complete end-to-end playbook for **RMIT Hackathon 2026** (Kaggle Offline, LLM Security, Red/Blue Teaming, Multilingual RAG, Quantization).
- **AI Coding Agents**: Integrated skills and rules to optimize context windows, minimize token usage, and enforce rigorous TDD and security workflows.

---

## Key Highlights

- **29 Technical Domains**: Spanning fundamental computer science (Memory, Pointers, Concurrency) to large-scale distributed systems (ByteByteGo patterns, Sharding, Saga, Kafka), Clean Architecture, and modern full-stack development (Next.js, RSC).
- **Practical Automated Testing (TDD & Assertions)**: Every practice lab includes executable test suites evaluated directly in the terminal via assertions.
- **Enterprise-Grade Security Standards**: Comprehensive coverage of OWASP Top 10, Zero Trust, OAuth2/OIDC, Cryptography, and DevSecOps best practices.
- **50% - 80% Token Reduction for AI Agents**: Native integration of token optimization tools (`RTK`, `Headroom`, `Caveman`, `Ponytail`) combined with the `ECC` engineering workflow.
- **RMIT Hackathon 2026 Master Handbook**: A curated curriculum featuring 15 technical modules, starter pipelines, mock datasets, 5-minute pitching scripts, and Kaggle OOM emergency runbooks.
- **Hallmark UI Design**: A complete upstream source snapshot with 50 themes, custom design guidance, redesign and audit workflows, and browser-based interface checks.
- **Claude SEO**: A complete upstream source snapshot with 29 skills, 20 specialist agents, and 11 extensions for technical SEO, content, structured data, and AI search.
- **Superpowers**: A complete upstream source snapshot with 15 development skills covering brainstorming, implementation plans, TDD, debugging, code review, and Git worktrees.
- **Imported GitHub Projects**: 12 additional source snapshots in root directories, with a Vietnamese catalog, pinned commits, and integrity checks; existing projects and integrations are skipped.

---

## Knowledge Base Directory (29 Domains)

| # | Domain & Technology | Core Topics | Documentation & Cheat Sheets |
| :-: | :--- | :--- | :--- |
| **01** | **JavaScript** | Core foundations, Scope & Closures, Async/Await & Event Loop, DOM & Web APIs, ES6+ to ES.Next, OOP & Prototypes, Meta-programming | [javascript/](javascript/README.md) \| [Cheat Sheet](javascript/summary.md) |
| **02** | **TypeScript** | Type System, Interfaces & Types, Generics, Utility Types, Decorators, TSConfig Tuning, Type Narrowing | [typescript/](typescript/README.md) \| [Cheat Sheet](typescript/summary.md) |
| **03** | **React** | Component Lifecycle, Modern Hooks (`useId`, `useTransition`), Context, State Management, Profiler & Performance Optimization | [react/](react/README.md) \| [Cheat Sheet](react/summary.md) |
| **04** | **Next.js & Modern Full-Stack** | App Router, React Server Components (RSC), Rendering (SSR/SSG/ISR/Streaming), Server Actions, 4-tier Caching, Web Vitals | [nextjs/](nextjs/README.md) \| [Cheat Sheet](nextjs/summary.md) |
| **05** | **Database & SQL** | SQL Querying, Aggregations, Complex Joins, Subqueries & Window Functions, B-Tree Indexes, ACID & Isolation Levels, SQLi Defense | [database/](database/README.md) \| [Cheat Sheet](database/summary.md) |
| **06** | **.NET / C#** | C# Core, OOP & Pattern Matching, Generics, LINQ to Objects, Memory Management (`Span<T>`, `ref struct`), Async/Await, C# Zero to Hero | [dotnet/](dotnet/README.md) \| [Cheat Sheet](dotnet/summary.md) |
| **07** | **Java & JVM** | Java Core, JVM Architecture & Memory Model (Heap/Stack/Metaspace), OOP, Exception Handling, I/O Streams, Collections, Concurrency | [java/](java/README.md) \| [Cheat Sheet](java/summary.md) |
| **08** | **C / C++** | Pointer Arithmetic, Stack vs Heap, Dynamic Memory Management, Structs & Data Structures, File I/O, Modern C++ (RAII, Smart Pointers) | [c-cpp/](c-cpp/README.md) \| [Cheat Sheet](c-cpp/summary.md) |
| **09** | **Git & VCS** | 3-Tree Architecture (HEAD, Index, Working Directory), Branching & Merging, Interactive Rebase, Conflict Resolution, Reflog, Hooks, LFS | [git/](git/README.md) \| [Cheat Sheet](git/summary.md) |
| **10** | **DevOps & Cloud Native** | Multi-stage Docker Builds, Docker Compose, Kubernetes Architecture, Pods/Deployments/Services/Ingress, PVC/PV, CI/CD, GitOps | [devops/](devops/README.md) \| [Cheat Sheet](devops/summary.md) |
| **11** | **AWS Cloud Architecture** | IAM Least Privilege, VPC Networking (Subnets, NAT, IGW), EC2 & Auto-Scaling, S3, RDS & Aurora, DynamoDB, SQS/SNS, CloudWatch, IaC | [aws/](aws/README.md) \| [Cheat Sheet](aws/summary.md) |
| **12** | **System Design** | Scalability, Caching Patterns, CAP & PACELC, Sharding, Kafka & Event-Driven Architecture, ByteByteGo Vol 1 & 2, Geohash, Double-Entry Ledger, 4-Step Framework | [system-design/](system-design/README.md) \| [Cheat Sheet](system-design/summary.md) |
| **13** | **Web & API Security** | OWASP Top 10, Authentication & Session Hijacking, OAuth2 & PKCE, OIDC, JWT Security, Cryptography (AES-GCM, TLS 1.3), DevSecOps, STRIDE/DREAD | [security/](security/README.md) \| [Cheat Sheet](security/summary.md) |
| **14** | **Rust Systems** | Ownership, Borrowing & Lifetimes, Structs & Enums, Pattern Matching, Generics & Traits, Fearless Concurrency (Send/Sync, Arc/Mutex), Smart Pointers | [rust/](rust/README.md) \| [Cheat Sheet](rust/summary.md) |
| **15** | **RMIT Hackathon 2026** | Security × Generative AI × Low-Resource Languages (Kaggle Playbook, Red/Blue Teaming, RAG Triad, Quantization NF4, 5-Minute Pitching) | [hackathon-rmit-2026/](hackathon-rmit-2026/README.md) \| [Master Handbook](hackathon-rmit-2026/MASTER_HANDBOOK_RMIT_2026.md) \| [RAG Guides](RAG/README.md) |
| **16** | **SWT301 - Software Testing** | Automated test case generation using LLMs, Prompt engineering for software testing, 2-slide defense presentation script | [swt301/](swt301/CAN_LLM_GENERATE_TEST_CASES.md) \| [Presentation Script](swt301/SCRIPT_THUYET_TRINH_2_SLIDES.md) |
| **17** | **Matt Pocock Agent Skills** | Standardized agent skill suites (TDD, Code Review, Refactoring, Best Practices) from Matt Pocock for AI coding assistants | [mattpocock-skills/](mattpocock-skills/README.md) \| [Scope & Rules](mattpocock-skills/SCOPE.md) |
| **18** | **Clean Architecture & Application Architecture** | Dependency Rule, .NET architectural boundaries, Hexagonal Architecture, DDD/CQRS, Vertical Slice, Transactions, Architecture testing, ADRs, and Migration | [clean-architecture/](clean-architecture/README.md) \| [Cheat Sheet](clean-architecture/summary.md) \| [18 Sources](clean-architecture/sources.md) |
| **19** | **Practical Agent Harnesses** | Skill selection, scope fencing, debug/verify prompts, tool evaluation, handoffs, and RED/GREEN labs | [harness-practice/](harness-practice/README.md) \| [Cheat Sheet](harness-practice/summary.md) |
| **20** | **API Contracts** | HTTP/DTO design, keyset pagination, input validation, Problem Details, versioning, contract compatibility, and .NET HTTP lab | [api-contracts/](api-contracts/README.md) \| [Cheat Sheet](api-contracts/summary.md) |
| **21** | **PostgreSQL Concurrency** | MVCC, isolation levels, conditional writes, row locks, deadlocks, retry strategies, and hands-on PostgreSQL race-condition lab | [postgresql-concurrency/](postgresql-concurrency/README.md) \| [Cheat Sheet](postgresql-concurrency/summary.md) |
| **22** | **Integration Testing in .NET** | API-Service-Repository testing, xUnit, WebApplicationFactory, Testcontainers, database isolation, and verified persistence tests | [dotnet-integration-testing/](dotnet-integration-testing/README.md) \| [Cheat Sheet](dotnet-integration-testing/summary.md) |
| **23** | **DDD & Modular Monolith** | Context mapping, Aggregates, Invariants, Bounded Context ownership, module contracts, domain events, and Ordering-Billing lab | [ddd-modular-monolith/](ddd-modular-monolith/README.md) \| [Cheat Sheet](ddd-modular-monolith/summary.md) |
| **24** | **Reliable Payments & Webhooks** | Signatures, idempotency keys, inbox/outbox patterns, retries, reconciliation, and PostgreSQL replay/rollback lab | [reliable-payments/](reliable-payments/README.md) \| [Cheat Sheet](reliable-payments/summary.md) |
| **25** | **Hallmark UI Design** | 50 visual themes, custom page design, content-preserving redesign, UI audits, responsive layouts, and accessibility checks | [hallmark/](hallmark/README.md) \| [Skill Guide](hallmark/skills/hallmark/SKILL.md) |
| **26** | **Claude SEO Skills** | Technical SEO, Core Web Vitals, E-E-A-T, Schema.org, AI search/GEO, local and international SEO, e-commerce, and Google APIs | [seo-skills/](seo-skills/README.md) \| [Skill Guide](seo-skills/skills/seo/SKILL.md) \| [Commands](seo-skills/docs/COMMANDS.md) |
| **27** | **Superpowers Development Skills** | Brainstorming, implementation plans, TDD, root-cause debugging, code review, Git worktrees, parallel execution, and skill authoring | [superpowers/](superpowers/README.md) \| [Skill Guide](superpowers/skills/using-superpowers/SKILL.md) \| [Testing](superpowers/docs/testing.md) |
| **28** | **VNZ Training Camp: CI/CD** | Manual deployment, CI build/test/security checks, Continuous Delivery vs Deployment, health checks, rollback, and deployment strategies | [vnz-ci-cd/](vnz-ci-cd/README.md) |
| **29** | **Imported GitHub Projects** | 3D visualization, agent skills, AI/RAG tutorials, public APIs, context tools, and interface components | [Vietnamese catalog](#imported-github-projects) \| [Pinned sources](github-sources.json) \| [Integrity check](verify-github-sources.py) |

---

## Standardized Module Architecture

Learning modules use a consistent 3-tier structure; imported upstream repositories retain their original layouts:

```mermaid
graph LR
    A["Module Structure"] --> B["<b>1. Theory & Knowledge Map</b><br/>README.md & summary.md"]
    A --> C["<b>2. Practical Code Examples</b><br/>01-*/, 02-*/ runnable code"]
    A --> D["<b>3. Hands-on Practice & Tests</b><br/>practice.* (Auto-graded assertions)"]

    style A fill:#0284c7,stroke:#38bdf8,stroke-width:2px,color:#ffffff
    style B fill:#0f172a,stroke:#38bdf8,stroke-width:1px,color:#f8fafc
    style C fill:#0f172a,stroke:#22c55e,stroke-width:1px,color:#f8fafc
    style D fill:#0f172a,stroke:#eab308,stroke-width:1px,color:#f8fafc
```

1. **`README.md` & `summary.md`**:
   - Concise, conceptual breakdown targeting core engineering mechanics.
   - **Knowledge Links**: Cross-discipline dependency maps.
   - **Interview Traps**: Common technical interview pitfalls, edge cases, and model answers.
2. **Runnable Code Examples**:
   - Standalone implementations illustrating core patterns, directly executable with `node`, `ts-node`, `dotnet`, `g++`, or `cargo`.
3. **`practice.*` (Self-Paced Labs)**:
   - Skeleton challenges containing pre-configured automated assertion checks that provide instant pass/fail feedback in the terminal.

---

## Repository Structure

```text
revision-document/
├── .agents/                      # AI Agent Skills, Rules & Workflows
│   ├── rules/                    # Context routing rules
│   ├── skills/                   # Core skills and open-source integrations
│   └── workflows/                # Code review and auditing workflows
├── aws/                          # 5 AWS Cloud & Solutions Architecture modules
├── c-cpp/                        # 5 C/C++ modules from raw pointers to modern C++20
├── clean-architecture/           # 8 application architecture guides, history & .NET labs
├── reliable-payments/            # Webhooks, inbox/outbox, idempotency & recovery lab
├── ddd-modular-monolith/         # Contexts, aggregates, boundaries & cross-module contracts
├── dotnet-integration-testing/   # xUnit, WebApplicationFactory & PostgreSQL Testcontainers
├── postgresql-concurrency/       # MVCC, locking, isolation levels & concurrency lab
├── api-contracts/                # HTTP contracts, schema evolution & .NET API lab
├── database/                     # 6 In-depth Database & SQL modules
├── devops/                       # 5 Docker, Kubernetes, CI/CD & GitOps modules
├── dotnet/                       # 5 .NET, C# & C# Zero to Hero modules
├── git/                          # 4 Git internals, workflow & advanced recovery modules
├── hallmark/                     # Complete Hallmark UI design skill, themes, scripts & site
├── harness-practice/             # Agent harness guides, prompting & RED/GREEN labs
├── hackathon-rmit-2026/          # RMIT Hackathon 2026 Master Handbook & Playbook
│   ├── 01-roadmap-leader/        # 4-week team leader roadmap
│   ├── 02-past-exams-analysis/   # Past challenges breakdown & SkywardAI rubrics
│   ├── 03-tech-knowledge/        # 15 LLM Security & RAG deep dives
│   ├── 04-starter-code/          # 8 starter scripts & Kaggle pipelines
│   ├── 05-team-strategy-and-ideas/# 14-hour game theory, strategy & notebook templates
│   ├── 06-mock-datasets/         # Synthetic datasets for Tasks 1, 2, and 3
│   ├── 07-pitching-and-slides/   # 5-minute pitch script & Q&A preparation
│   ├── 08-troubleshooting-faq/   # Kaggle offline debugging, OOM runbook & FAQs
│   ├── MASTER_HANDBOOK_RMIT_2026.md # End-to-end competition handbook
│   └── README.md                 # Strategic competition playbook
├── java/                         # 5 Java Core, JVM internals & Concurrency modules
├── javascript/                   # 11 JavaScript modules from fundamentals to meta-programming
├── mattpocock-skills/            # Agent skill suite curated from Matt Pocock
├── nextjs/                       # 4 Next.js App Router, RSC & Server Actions modules
├── RAG/                          # RAG architecture, evaluation & hands-on guides
├── react/                        # 4 Modern React, Hooks, State & Profiler modules
├── rust/                         # 5 Rust systems programming modules
├── security/                     # 8 Web Security, OWASP Top 10 & DevSecOps modules
├── seo-skills/                   # Complete Claude SEO source, skills, agents, extensions & tests
├── 3dviz-pro-max/                # viettranx/3dviz-pro-max
├── addyosmani-agent-skills/      # addyosmani/agent-skills
├── ai-clean-handoff/             # bentran1vn/ai-clean-handoff
├── ai-engineering-hub/           # patchy631/ai-engineering-hub
├── ai-website-cloner-template/   # JCodesMore/ai-website-cloner-template
├── anthropics-skills/            # anthropics/skills
├── context-mode/                 # mksglu/context-mode
├── impeccable/                   # pbakaus/impeccable
├── jakubkrehel-skills/           # jakubkrehel/skills
├── public-apis/                  # public-apis/public-apis
├── react-bits/                   # DavidHDev/react-bits
├── vietmap-testing-4pmm/         # bentran1vn/vietmap-testing-4pmm
├── superpowers/                  # Complete Superpowers source, 15 skills, hooks & tests
├── swt301/                       # Software testing & LLM test generation research
├── system-design/                # 8 System Design & ByteByteGo architectural patterns
├── typescript/                   # 4 Advanced TypeScript type gymnastics modules
├── vnz-ci-cd/                    # VNZ Training Camp P1: CI/CD, deployment & rollback
├── AGENTS.md                     # Context routing index for AI agents
├── CAVEMAN.md                    # Output token compression rules
├── DOCUMENTATION-ROADMAP.md      # Topic expansion roadmap, gaps & priority labs
├── ECC.md                        # Engineering & TDD workflow standardization framework
├── github-sources.json           # Pinned GitHub sources, file hashes & modes
├── HEADROOM.md                   # Input context compression rules
├── PONYTAIL.md                   # Code generation simplification rules
├── RTK.md                        # Terminal output token compression rules
├── README-AI-TOOLS.md            # AI agent token optimization guide
├── package.json                  # Project configuration & automated test scripts
├── verify-github-sources.py      # Source snapshot and Git index integrity check
└── tsconfig.json                 # TypeScript compiler configuration
```

---

## Installation & Automated Testing

### 1. Prerequisites
- **Node.js**: Version `>= 22.0.0` (supports native `--experimental-transform-types`).
- **npm**: Version `>= 10.0.0`.
- **TypeScript**: Version `^7.0.2` (configured in `devDependencies`).

### 2. Setup

```bash
# Clone the repository
git clone https://github.com/161seconds/revision-document.git
cd revision-document

# Install dependencies
npm install
```

### 3. Running Verification & Practice Tests

```bash
# 1. Type-check all TypeScript files without emitting build artifacts
npm run test:ts

# 2. Run all TypeScript practice labs (evaluated with automated assertions)
npm run test:ts:practice

# 3. Run all React practice labs
npm run test:react:practice

# 4. Run all Next.js App Router & Server Actions practice labs
npm run test:nextjs:practice
```

---

## AI Agent Optimization & Standards (ECC + Token Stack)

This repository comes pre-configured with a **5-tier token optimization and engineering standardization stack**, enabling AI coding agents (Google Antigravity, Claude Code, Cursor, Codex) to operate with maximum context efficiency:

```mermaid
flowchart TD
    User([User Prompt / Task]) --> ECC_Plan[1. ECC: Planning & Acceptance Criteria]
    ECC_Plan --> Headroom[2. Headroom: Context & History Compression]
    Headroom --> LLM([LLM Engine])
    LLM --> ECC_TDD[3. ECC: Strict TDD Red -> Green Cycle]
    ECC_TDD --> Ponytail[4. Ponytail: Prevent Bloat / Enforce Native APIs]
    Ponytail --> ECC_Review[5. ECC: Automated Code & Security Review]
    ECC_Review --> Caveman[6. Caveman: Remove Conversational Verbosity]
    Caveman --> Response([Concise & Accurate Output])
    Response -. Test / Build Commands .-> RTK[7. RTK: Terminal Output Compression]
    RTK -. Recycled Context .-> Headroom

    classDef tool fill:#1e293b,stroke:#38bdf8,stroke-width:2px,color:#f8fafc;
    class ECC_Plan,Headroom,ECC_TDD,Ponytail,ECC_Review,Caveman,RTK tool;
```

### Tool Allocation & Responsibilities

| Tool | Configuration File | Operating Layer | Impact & Value |
| :--- | :--- | :--- | :--- |
| **RTK** | [RTK.md](RTK.md) | Terminal / Shell Output | Compresses up to **90%** of terminal noise from test, git, and build outputs |
| **Headroom** | [HEADROOM.md](HEADROOM.md) | Context & Prompt Input | Reduces prompt tokens by **50% - 80%** prior to model ingestion |
| **Caveman** | [CAVEMAN.md](CAVEMAN.md) | Response Generation | Cuts conversational token overhead by **1.4x to 3x** |
| **Ponytail** | [PONYTAIL.md](PONYTAIL.md) | Code Generation | Reduces redundant boilerplate by **~54%**, eliminating over-engineering |
| **ECC** | [ECC.md](ECC.md) | Development Lifecycle | Standardizes TDD, Security, and Code Review workflows |

For automated setup and in-depth configuration, refer to the **[AI Agent Optimization Guide](README-AI-TOOLS.md)**.

Supplementary skills covering agent harnesses, context compaction, tool design, evaluation, debugging, and verification are detailed in [HARNESS.md](HARNESS.md), including upstream references, pinned commits, and MIT licensing.

Hai skill tự xây dựng dùng chung cho Codex và Claude Code: [API Contract Guard](.agents/skills/api-contract-guard/SKILL.md) kiểm tra thay đổi API với contract cũ và consumer; [Migration Safety Review](.agents/skills/migration-safety-review/SKILL.md) kiểm tra giữ dữ liệu, tương thích ứng dụng và rủi ro triển khai migration. Xem [cách gọi, cài đặt và tình huống đánh giá](HARNESS.md#skill-tự-xây-dựng-contract-và-migration). Bản nguồn ở `.agents/skills/`, bản Claude Code ở `.claude/skills/`; mặc định chỉ review.

### Project Kickoff

Use [`$project-kickoff`](.agents/skills/project-kickoff/SKILL.md) to inspect a new or unfamiliar project before implementation: folder responsibilities, system design, code/Git conventions, validation commands, and the first useful feature. New applications follow the bundled [Pegaxus folder baseline](.agents/skills/project-kickoff/references/pegaxus-layout.md); existing projects retain their established structure. Supporting skills load only when relevant and available.

See [usage and installation](HARNESS.md#khởi-động-dự-án) and [source attribution](.agents/skills/project-kickoff/references/sources.md). The skill folder can be copied into the user skill directory to work across repositories.

### Hallmark UI Design

[Hallmark](hallmark/README.md) provides design guidance for Claude Code, Codex, Cursor, and OpenCode. It includes 50 themes, custom design directions, redesign workflows that preserve content and wiring, and UI audits with static and browser-based checks.

- **Source snapshot**: [Nutlope/hallmark](https://github.com/Nutlope/hallmark), version `2.0.0`, pinned to commit [`04977e1`](https://github.com/Nutlope/hallmark/commit/04977e15f3dfd6ee4b74c887dac3eb52665d6c92).
- **Start here**: [Skill guide](hallmark/skills/hallmark/SKILL.md), [theme catalog](hallmark/skills/hallmark/references/themes/index.json), and [design gates](hallmark/skills/hallmark/references/gates.md).
- **Installation**: The source is stored in `hallmark/`; it is not installed in `.agents/skills/`. Follow the [upstream installation instructions](hallmark/README.md#install) to enable it in a project.
- **Codex usage after installation**: `$hallmark <prompt>`, `$hallmark redesign <path>`, or `$hallmark audit <path>`.
- **Requirements**: Node.js `>= 18`; browser checks additionally require Chrome and `puppeteer-core`. Static checks remain available without the browser setup.

### Claude SEO

[Claude SEO](seo-skills/README.md) covers technical audits, Core Web Vitals, E-E-A-T content analysis, Schema.org markup, AI search/GEO, local SEO, hreflang, e-commerce, and Google API integrations. The snapshot includes 29 skills, 20 specialist agents, and 11 optional extensions.

- **Source snapshot**: [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo), version `2.6.3`, updated on **2026-11-27**, pinned to commit [`5d7d85ef32ade08dd4265cb678af8357ca6e6098`](https://github.com/AgriciDaniel/claude-seo/tree/5d7d85ef32ade08dd4265cb678af8357ca6e6098).
- **Integrity**: All 608 upstream files (8,869,810 bytes), including hidden configuration, assets, scripts, tests, and licenses, were copied and verified against their Git blob hashes.
- **Start here**: [Skill guide](seo-skills/skills/seo/SKILL.md), [command reference](seo-skills/docs/COMMANDS.md), and [architecture](seo-skills/docs/ARCHITECTURE.md).
- **Installation**: Source is stored in `seo-skills/`; plugin activation and runtime setup remain separate. Follow the [upstream installation guide](seo-skills/docs/INSTALLATION.md). Skills are not registered in `.agents/skills/`.
- **Usage after installation**: `/seo page <url>`, `/seo audit <url>`, `/seo schema <url>`, or `/seo geo <url>`.
- **Requirements**: Claude Code `>= 1.0.33` and Python `>= 3.11`; `/seo setup` prepares the isolated runtime and Chromium. Optional API integrations require their own credentials.
- **License**: [MIT](seo-skills/LICENSE); the bundled [FLOW framework and prompts](seo-skills/skills/seo-flow/SKILL.md#attribution) retain Daniel Agrici's CC BY 4.0 attribution. Runtime behavior and live SEO audits have not been verified here.

### Superpowers

[Superpowers](superpowers/README.md) provides 15 composable development skills for clarifying requirements, writing implementation plans, TDD, debugging, review, Git worktrees, parallel execution, and authoring skills. The snapshot retains the upstream hooks, harness integrations, documentation, assets, and tests.

- **Source snapshot**: [obra/superpowers](https://github.com/obra/superpowers), version `7.0.2`, updated on **2026-11-27**, pinned to commit [`22f0b463e7a5e579904dd6211a520321035526f7`](https://github.com/obra/superpowers/tree/22f0b463e7a5e579904dd6211a520321035526f7).
- **Integrity**: All 236 upstream files (1,600,920 bytes) were copied and verified against their Git blob hashes, with executable Git modes preserved.
- **Start here**: [Skill guide](superpowers/skills/using-superpowers/SKILL.md), [skill library](superpowers/skills/), and [testing guide](superpowers/docs/testing.md).
- **Installation**: Source is stored in `superpowers/`; enable the plugin through the [installation instructions for your harness](superpowers/README.md#installation). Plugin activation and runtime tests have not been performed here.
- **Existing integration**: The older `systematic-debugging` and `verification-before-completion` copies in `.agents/skills/` remain unchanged. Their pinned source and local adaptations are documented in [HARNESS.md](HARNESS.md); this snapshot does not replace or activate additional skills there.
- **License**: [MIT](superpowers/LICENSE), copyright Jesse Vincent.

---

## Imported GitHub Projects

Đối chiếu 27 repository công khai trong [danh sách star của 161seconds](https://github.com/161seconds?tab=stars) ngày **2026-11-11**. Giữ **12 nguồn mới ở thư mục gốc**; **10 dự án đã có** được bỏ qua, kể cả trường hợp đã tích hợp skill hoặc có tài liệu cấu hình. Chính repository này không được nhập vào bản thân nó.

Không lưu bản sao bốn dự án cá nhân `161seconds/accrue-merit`, `161seconds/shuttle-connect`, `161seconds/shuttle-flux` và `161seconds/shuttle-sync` trong bộ sưu tập này.

### Dự án đã nhập

Tên dự án mở README gốc. Mỗi nguồn giữ cấu trúc upstream và commit cố định; các thư mục skills được đặt tên theo tác giả để tránh trùng tên.

| Dự án và README | Nội dung | Commit nguồn | File | Dung lượng | Giấy phép |
| --- | --- | --- | ---: | ---: | --- |
| [addyosmani/agent-skills](addyosmani-agent-skills/README.md) | Skill kỹ thuật cho quy trình đặc tả, lập kế hoạch, phát triển, kiểm thử, review và tối ưu hiệu năng web. | [`e997ac5b9a74`](https://github.com/addyosmani/agent-skills/tree/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74) | 280 | 1.43 MB | [MIT](addyosmani-agent-skills/LICENSE) |
| [anthropics/skills](anthropics-skills/README.md) | Bộ skill mẫu của Anthropic, gồm thiết kế, phát triển, xử lý tài liệu và đặc tả Agent Skills. | [`6e83444fface`](https://github.com/anthropics/skills/tree/6e83444ffacecd38b93d1be8381967de84a427f6) | 463 | 12.53 MB | [Theo từng skill; Apache-2.0](anthropics-skills/THIRD_PARTY_NOTICES.md) |
| [bentran1vn/ai-clean-handoff](ai-clean-handoff/README.md) | Quy trình Copybara/Roslyn chuẩn bị bàn giao mã C#, lọc cấu hình agent và bảo toàn file phía nhận. | [`06704e83f410`](https://github.com/bentran1vn/ai-clean-handoff/tree/06704e83f41013d83e9d64b4d5e5f3f05ca8ecbc) | 33 | 3.18 MB | [MIT](ai-clean-handoff/LICENSE) |
| [bentran1vn/vietmap-testing-4pmm](vietmap-testing-4pmm/README.md) | Dự án thử nghiệm tích hợp Vietmap; xem README và package.json trong bản nguồn. | [`99a888ed5f06`](https://github.com/bentran1vn/vietmap-testing-4pmm/tree/99a888ed5f06bfd047dbe4dec324495278b8d993) | 33 | 2.31 MB | Chưa khai báo |
| [DavidHDev/react-bits](react-bits/README.md) | Thư viện component React có animation và tương tác, kèm nhiều biến thể triển khai và website tài liệu. | [`a30a9da9b40a`](https://github.com/DavidHDev/react-bits/tree/a30a9da9b40a91c5672fc8cd77785719e8e5b1e6) | 9,749 | 480.81 MB | [MIT + Commons Clause](react-bits/LICENSE.md) |
| [jakubkrehel/skills](jakubkrehel-skills/README.md) | Các skill xây dựng giao diện, animation và trải nghiệm người dùng. | [`672ae44ace6a`](https://github.com/jakubkrehel/skills/tree/672ae44ace6aaed65b86cbb1e2fd6fbea0e79578) | 90 | 0.35 MB | [MIT](jakubkrehel-skills/LICENSE) |
| [JCodesMore/ai-website-cloner-template](ai-website-cloner-template/README.md) | Template dùng coding agent sao chép giao diện website, kèm cấu hình chạy dự án. | [`14085f8ba2a1`](https://github.com/JCodesMore/ai-website-cloner-template/tree/14085f8ba2a15b5e7f509c78dfc4017dbbfced6d) | 49 | 1.21 MB | [MIT](ai-website-cloner-template/LICENSE) |
| [mksglu/context-mode](context-mode/README.md) | Plugin giảm lượng đầu ra tool đưa vào context, hỗ trợ tìm kiếm SQLite FTS5 và duy trì phiên. | [`ab4fdc57b93e`](https://github.com/mksglu/context-mode/tree/ab4fdc57b93e93991012e2c3196102feaec3972e) | 880 | 28.63 MB | [Elastic-2.0](context-mode/LICENSE) |
| [patchy631/ai-engineering-hub](ai-engineering-hub/README.md) | Tutorial và notebook về LLM, RAG, agent AI, xử lý dữ liệu và triển khai ứng dụng AI. | [`042aeb506738`](https://github.com/patchy631/ai-engineering-hub/tree/042aeb5067384981eeba6a07fa882f436bb1660d) | 1,519 | 377.35 MB | [MIT](ai-engineering-hub/LICENSE) |
| [pbakaus/impeccable](impeccable/README.md) | Bộ skill và công cụ hướng dẫn thiết kế, đánh giá, tinh chỉnh giao diện và nhận diện mẫu thiết kế kém. | [`2fc5e1459efb`](https://github.com/pbakaus/impeccable/tree/2fc5e1459efbbf06d92c7306517c286bf12490cf) | 5,034 | 96.37 MB | [Apache-2.0](impeccable/LICENSE) |
| [public-apis/public-apis](public-apis/README.md) | Danh mục API công khai được phân loại theo chủ đề, kèm công cụ kiểm tra liên kết. | [`9fb3bdb62643`](https://github.com/public-apis/public-apis/tree/9fb3bdb62643400aaebee03a2ecce0cd1ec934eb) | 23 | 0.52 MB | [MIT](public-apis/LICENSE) |
| [viettranx/3dviz-pro-max](3dviz-pro-max/README.md) | Skill dựng cảnh 3D bằng Three.js/Blender, có recipe, dữ liệu tham chiếu, kit và ví dụ tương tác. | [`d077e0e68915`](https://github.com/viettranx/3dviz-pro-max/tree/d077e0e68915c25be8e71d74684d3144fd1c2aca) | 2,112 | 85.70 MB | [MIT](3dviz-pro-max/LICENSE) |

### Dự án đã có

| Nguồn | Nội dung hiện có |
| --- | --- |
| mattpocock/skills | [mattpocock-skills/](mattpocock-skills/README.md) |
| obra/superpowers | [superpowers/](superpowers/README.md) |
| AgriciDaniel/claude-seo | [seo-skills/](seo-skills/README.md) |
| Nutlope/hallmark | [hallmark/](hallmark/README.md) |
| cloudflare/security-audit-skill | [.agents/skills/security-audit/](.agents/skills/security-audit/README.md) |
| affaan-m/ECC | [ECC.md](ECC.md), [TDD](.agents/skills/tdd-workflow/SKILL.md), [Security Review](.agents/skills/security-review/SKILL.md), [Code Review](.agents/skills/code-review/SKILL.md) |
| JuliusBrussee/caveman | [CAVEMAN.md](CAVEMAN.md), [skill](.agents/skills/caveman/SKILL.md) |
| DietrichGebert/ponytail | [PONYTAIL.md](PONYTAIL.md) |
| rtk-ai/rtk | [RTK.md](RTK.md) |
| headroomlabs-ai/headroom | [HEADROOM.md](HEADROOM.md), [launcher](codex-headroom.ps1) |

### Nguồn gốc và kiểm tra

Phần mới gồm **20,265 file**, **1,090,375,452 byte**. [github-sources.json](github-sources.json) lưu commit đầy đủ, nhánh, SHA-256 archive, số file, dung lượng, Git blob SHA và mode từng file. Hash và byte nguồn được giữ nguyên khi chuyển thư mục; cảnh báo whitespace upstream không được sửa để tránh thay đổi nguồn.

```powershell
rtk proxy python -X utf8 -B verify-github-sources.py
```

Lệnh kiểm tra toàn bộ cây file và Git index. Trên Windows, dùng `git -c core.longpaths=true` khi checkout/stage; script kiểm tra xử lý đường dẫn dài và symlink lưu dưới dạng file đích liên kết khi `core.symlinks=false`.

### Giấy phép nguồn GitHub

Các nguồn giữ LICENSE/NOTICE riêng; ISC của kho tài liệu không thay thế các giấy phép này. Context Mode dùng Elastic-2.0, Anthropic đặt giấy phép ở từng skill. `vietmap-testing-4pmm` chưa khai báo giấy phép ở gốc.

**React Bits dùng MIT + Commons Clause**, hạn chế phân phối lại component, tool, âm thanh và export như sản phẩm riêng hoặc bộ sưu tập. Đọc [LICENSE.md](react-bits/LICENSE.md) trước khi chia sẻ bản nguồn này.

Đây là snapshot mã nguồn, không kèm lịch sử Git. Chưa cài dependency, chạy ứng dụng, đăng ký skill hoặc kích hoạt hook/plugin của các nguồn mới. Dataset, model và nội dung ngoài Git không thuộc snapshot. Các tích hợp sẵn có được giữ nguyên.
---

## Documentation Roadmap

Refer to [DOCUMENTATION-ROADMAP.md](DOCUMENTATION-ROADMAP.md) for planned topic expansions. Current development priorities include DDD/modular monoliths, API contracts, advanced PostgreSQL concurrency, integration testing patterns, and resilient payment integrations with automated retries. Each topic defines existing coverage, known gaps, and proposed labs.

---

## Contributing & License

- **Reporting Issues / Feedback**: Submit an issue via [GitHub Issues](https://github.com/161seconds/revision-document/issues).
- **Pull Request Guidelines**:
  1. Adhere to the standardized 3-tier structure for every module.
  2. Ensure all automated tests pass (`npm run test:ts:practice` and `npm run test:react:practice`).
  3. Keep code concise, idiomatic, and clearly commented.
- **License**: Original repository content is released under the [ISC License](LICENSE). Third-party sources retain their own licenses: Hallmark uses [MIT](hallmark/LICENSE), with [separate licenses for its listed photographs](hallmark/README.md#licence); Claude SEO uses [MIT](seo-skills/LICENSE), with [CC BY 4.0 attribution for its bundled FLOW framework and prompts](seo-skills/skills/seo-flow/SKILL.md#attribution); Superpowers uses [MIT](superpowers/LICENSE). Additional GitHub sources retain their [documented licenses](#giấy-phép-nguồn-github).

---

<p align="center">
  <b>Happy Coding & Engineering! May your code be bug-free and your systems always scalable.</b>
</p>
