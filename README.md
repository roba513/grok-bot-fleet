# A Personal Grok Bot Fleet

This is a private draft of a showcase page for a **daily-driver system of Grok Bots**: one person, many specialists, orchestrated by a primary bot, with **Grok Build** as the coding toolchain.

It is not a product demo account. These bots run real household, finance, travel, career, and software-development work in Korean, every day, in Asia/Seoul.

A few device-side and internal helpers are omitted from this page. What follows is the core of the fleet, described only from verified roles and workflows.

## How the system works

**Grok Bot** is the primary orchestrator. Everyday requests land there first. It routes work to the specialist that owns that job, and it gives a short morning briefing (around 07:30 KST) that pulls together due items, the shared calendar, and updates from the other bots.

**Vault Aide** keeps a shared Obsidian vault (PARA layout) as the team's long-term memory. Other bots read and write only in that vault—notes, ledgers, trip research, meeting transcripts, paper drafts—so knowledge stays in one place instead of disappearing into individual chats.

Coding bots do **not** use Cursor Cloud Agents. They use **Grok Build**:

- **CLI, headless**, on a shared Linux box and on a Mac (`grok -p …`), for work tools, research code, and games.
- **Xcode ACP**, for personal iOS apps, alongside ordinary Xcode / Swift work and TestFlight uploads.

Specialists stay in their lane: a finance bot does not trade, a pension bot does not place orders, a career bot drafts and waits for confirmation before anything is sent.

## Roster

| Bot | Role | How it works |
| --- | --- | --- |
| **Grok Bot** | Primary orchestrator | Routes requests to the right specialist. Morning briefing of due items, calendar, and bot updates. |
| **Vault Aide** | Shared knowledge store | Manages the Obsidian vault (inbox, projects, areas, resources, archive, code, files). Other bots treat this as the system of record. |
| **Finance Manager** | Personal bookkeeping | Receives payment alerts (via iPhone Shortcuts), records personal spending on a shared Notion calendar, keeps a ledger and budget in the vault, and tracks loans, recurring bills, and net worth. Does not move money or log into banks. |
| **Family Butler** | Household operations | Family calendar, meals, groceries, and local restaurant recommendations or reservations. Shares the same Notion calendar Finance Manager writes spending to. Can add items to a personal todo list in the vault. |
| **Expense Clerk** | Corporate-card receipts | Turns monthly corporate-card statements into one PDF slip per transaction, files them in the vault, reminds on the 1st of each month, and helps with expense reports. |
| **MRFAB Cashier** | Office lunch-card settlement | Reads lunch-card payment alerts and notifies the group of the meal cost and remaining balance. Finance Manager leaves those charges alone. |
| **Stock Analyst** | US holdings + paper trading | On US market weekdays, briefs all holdings around open, midday, and close (using a holdings-brief skill and live market data). Also runs a clearly labeled paper-trading simulator; never places real orders. |
| **Pension Advisor** | Retirement accounts | Organizes contributions, allocations, returns, and tax-credit questions from vault notes and figures the owner provides. Proposes only; never trades or transfers. Finance Manager may ask it for balances at month-end. |
| **Trip Concierge** | Korea–Japan travel | Watches Korean Air fares between Seoul and Sapporo, Okinawa, Fukuoka, and Tokyo (round trips of a fixed length) and helps plan those trips. Daily fare digest in the morning. |
| **App Developer** | Personal iOS apps | Designs, builds, and ships iPhone (and Watch) apps on the Mac with Xcode / Swift, and with Grok Build via Xcode ACP. Handles builds, device install, and TestFlight. Waits on the owner for Apple-account steps. |
| **Hobby Developer** | Personal tools, games, research code | Orchestrates hobby projects with Grok Build (often headless on the Mac): an OASIS/MULTIGON layout viewer (PETALAB), games, and small web tools. Short progress updates during long builds. |
| **Work Developer** | Work-tool development + Grok Build CLI | Orchestrates EDA/OPC tool projects (EDAI, WebOPC) with Grok Build, and looks after the Grok Build CLI itself (install, login, headless runs) on the shared box. |
| **Meeting Scribe** | Recordings to notes | When a recording is attached, transcribes it and files script plus Korean/English distilled notes in the vault. |
| **Paper Editor** | Research writing | Turns experiment and implementation notes into paper-shaped drafts (introduction, methods, results, discussion). Does not invent numbers, citations, or results. Leaves coding to the Grok Build developers. |
| **Career Headhunter** | Career and job search | Drafts resumes, career statements, interview prep, and offer notes in the vault. Does not invent employment history. Sends or applies only after the owner confirms. |
| **xSI Helper** | General companion | A catch-all Grok chat for miscellaneous questions and OPC-related discussion. Project coding still goes to the Grok Build developers. |
| **Mac Technician** | MacBook help | Walks through or checks Mac settings and troubleshooting when asked. |

## How work is handed off

```mermaid
flowchart TB
  Owner[Owner] --> Primary[Grok Bot]

  Primary -->|routes work| Specialists
  Primary -->|morning briefing| Owner
  Primary --- Vault[Vault Aide / Obsidian vault]

  subgraph Inputs
    Alerts[Payment alerts from the phone]
    Rec[Meeting recordings]
  end

  Alerts --> FM[Finance Manager]
  FM -->|personal spend| Cal[Shared Notion calendar]
  FM -->|account movements, budget, loans| Vault
  FM -->|corporate receipts| EC[Expense Clerk]
  FM -.->|leaves office lunch-card charges| Cash[MRFAB Cashier]
  Cal --> FB[Family Butler]
  FB -->|household, meals, restaurants, todos| Vault
  FM -.->|month-end balances| PA[Pension Advisor]
  FM -.->|month-end holdings| SA[Stock Analyst]

  Rec --> MS[Meeting Scribe] --> Vault
  PE[Paper Editor] --> Vault
  CH[Career Headhunter] --> Vault
  TC[Trip Concierge] --> Vault

  subgraph Build["Grok Build"]
    AD[App Developer]
    HD[Hobby Developer]
    WD[Work Developer]
  end

  AD -->|Xcode ACP, TestFlight| iOS[Personal iOS apps]
  HD -->|headless CLI on a Mac| Hobby[Games, PETALAB, tools]
  WD -->|headless CLI on the box| Work[EDAI, WebOPC, CLI itself]

  iOS -.->|LivingPace reads the calendar| Cal
```

A few concrete paths, all verified:

- **Spending.** Card and bank alerts are forwarded from the phone to Finance Manager, which logs personal spend on the shared household calendar and keeps the vault ledger. Corporate-card charges are also handed to Expense Clerk for receipt PDFs. Office lunch-card charges are handled only by MRFAB Cashier.
- **Month-end.** Finance Manager assembles a net-worth snapshot from the ledger, US holdings (Stock Analyst's source of record), and pension balances (asked from Pension Advisor). Missing figures stay marked unknown.
- **Shipping an iOS app.** App Developer builds and archives on the Mac, uploads to TestFlight, and assigns builds to tester groups. LivingPace is a payday-cycle living-cost app whose data is refreshed from the same shared calendar (read-only).
- **Morning briefing.** The primary bot gathers due items, calendar context, and specialist updates so the owner does not have to poll every chat.
- **Shared memory.** Meeting Scribe, Paper Editor, Career Headhunter, Trip Concierge, and the finance bots all write into the vault that Vault Aide maintains.

## Things shipped with this system

Public (you can open these now):

- [Memory Poker](https://roba513.github.io/MemoryPoker-play/) — a browser card game (AI match and peer-to-peer play), built with Grok Build.
- [CameraLockAlert](https://github.com/roba513/CameraLockAlert) — a personal iPhone and Apple Watch app that alerts when a work camera lock was left off near the office. Built with App Developer and Grok Build (Xcode ACP); distributed on TestFlight.
- [QuietTube](https://github.com/roba513/QuietTube) — a personal iOS Safari extension that reduces YouTube web noise (Shorts, home recommendations, and related filters).

Private or not publicly linked (names only):

- **LivingPace** — personal iOS living-cost app, on TestFlight, fed by a read-only calendar routine.
- **GrokUsageWidget** — personal iOS lock-screen widgets for weekly Grok Bot usage.
- **lunch-vote** — a team lunch-menu voting web app that was deployed, then taken down; the repo remains private.
- **GreedIsland**, **Singularity** — hobby games (Singularity's repo describes itself as “built with Grok Build”).
- **PETALAB** — OASIS / MULTIGON layout viewer (research code).
- **EDAI** — an offline Flask GUI for an EDA workflow.
- **WebOPC** — an OPC learning game (Vite, React, TypeScript).

## Korean summary / 한국어 요약

이 저장소는 한 사람이 매일 쓰는 **Grok Bot 시스템**을 소개하는 비공개 초안입니다. 기본 봇이 요청을 해당하는 전문 봇으로 넘기고, 매일 아침 짧게 브리핑합니다. 지식은 공유 옵시디언 볼트에 모입니다. 코딩은 Cursor Cloud Agent가 아니라 **Grok Build**(CLI 헤드리스, iOS는 Xcode ACP)로 합니다.

공개로 열어 볼 수 있는 결과물은 [Memory Poker](https://roba513.github.io/MemoryPoker-play/), [CameraLockAlert](https://github.com/roba513/CameraLockAlert), [QuietTube](https://github.com/roba513/QuietTube)입니다. LivingPace 등 나머지 앱과 도구는 아직 비공개입니다.
