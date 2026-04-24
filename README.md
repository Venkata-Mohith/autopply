# 🤖 Autopply

> An AI agent that applies to jobs the way a human does — by actually *seeing* the form.

Most job automation tools break when a website changes its layout. Autopply doesn't hardcode selectors. It takes a screenshot of whatever page it's on, uses a vision model to understand the form fields, and fills them in — on any site, any layout, any form it has never encountered before.

**Built in public. Every commit documented. Every failure logged.**

---

## The Problem

You're a developer. You've applied to 80 companies. You've gotten 3 responses.  
The issue isn't your resume — it's reach. You physically can't apply to 200 jobs manually without burning out.  
Existing tools like LazyApply hardcode CSS selectors. One UI update and they break.  

Autopply solves this differently.

---

## How It Works

```
You give it → your resume + target role + preferences
It does    → reads job listing → decides if it's a fit → opens the page
           → screenshots the form → vision model understands it
           → fills every field intelligently → handles multi-step forms
           → logs the application → pauses for CAPTCHA if needed
You get    → a dashboard of every application, answer given, and status
```

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Next.js Frontend                      │
│         Dashboard · Job Queue · Application Tracker     │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│                   Python Backend                         │
│                                                          │
│  ┌─────────────┐   ┌──────────────┐   ┌──────────────┐  │
│  │  Planner    │   │ Vision Agent │   │ Form Filler  │  │
│  │  Agent      │──▶│ (Ollama LLaVA│──▶│ (Playwright) │  │
│  │             │   │  / moondream)│   │              │  │
│  └─────────────┘   └──────────────┘   └──────────────┘  │
│                                                          │
│  ┌─────────────┐   ┌──────────────┐                      │
│  │  Answer     │   │  Tracker DB  │                      │
│  │  Generator  │   │  (SQLite)    │                      │
│  │  (Ollama)   │   │              │                      │
│  └─────────────┘   └──────────────┘                      │
└─────────────────────────────────────────────────────────┘
```

**Layer 1 — Planner Agent:** Reads the job listing, matches it against your resume and preferences, decides whether to apply.

**Layer 2 — Vision Agent:** Screenshots the application page. Sends it to a local vision model (LLaVA or moondream via Ollama). Gets back a structured understanding of every field on the form — no CSS selectors, no DOM scraping.

**Layer 3 — Answer Generator:** For custom questions like "Why do you want to work here?", it reads the company's about page and generates a genuine answer using your resume context.

**Layer 4 — Form Filler:** Playwright fills each field, handles dropdowns, file uploads, multi-step flows. Pauses and notifies you for CAPTCHA — you solve it, it continues.

**Layer 5 — Tracker:** Every application logged with the job title, company, date, answers given, and response status.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 15, Tailwind CSS |
| Backend | Python, FastAPI |
| Browser Automation | Playwright |
| Vision Model | Ollama (LLaVA / moondream) — runs locally |
| Language Model | Ollama (Qwen2.5 / Llama 3.2) — runs locally |
| Database | SQLite (local) / Supabase (optional cloud) |
| Hosting | Vercel (frontend) + local Python backend |

**100% free to run. No API keys required. Your resume never leaves your machine.**

---

## Roadmap

- [ ] **Phase 1 — Core Vision Pipeline**
  - [ ] Screenshot → vision model → structured form understanding
  - [ ] Basic Playwright form filling (text inputs, dropdowns, file upload)
  - [ ] CAPTCHA detection + human-in-the-loop pause

- [ ] **Phase 2 — Intelligence Layer**
  - [ ] Resume parser (PDF → structured context)
  - [ ] Planner agent (job listing relevance scoring)
  - [ ] Custom question answering with company context

- [ ] **Phase 3 — Dashboard**
  - [ ] Next.js application tracker UI
  - [ ] Job queue management
  - [ ] Response tracking + status updates

- [ ] **Phase 4 — Polish**
  - [ ] Multi-site testing (LinkedIn, Naukri, Freshersworld, company portals)
  - [ ] Rate limiting + human-like delay patterns
  - [ ] Export report of all applications

---

## Why Vision-Based?

Every existing job automation tool works by targeting specific HTML elements — `div.apply-button`, `input#resume-upload`. When a site updates its UI, the tool breaks. You're back to applying manually.

Autopply uses a vision model the same way a human uses their eyes. It doesn't care what the form is built with. It sees it, understands it, and fills it. A form it has never encountered works the same as one it has seen a hundred times.

This is the architectural difference that makes it actually robust.

---

## Build Log

This project is being built entirely in public. Every decision, every failure, every fix is documented here and on [YouTube →](https://youtube.com/@mohithbuilds)

| Week | What got built |
|---|---|
| — | Project starts. Architecture designed. This README written. |

---

## Running Locally

> Setup instructions coming in Phase 1. The project is in active development.

**Prerequisites (planned):**
- Python 3.11+
- Node.js 18+
- Ollama installed with `llava` and `qwen2.5:3b` pulled
- Playwright browsers installed

---

## About

Built by [Mohith](https://github.com/Venkata-Mohith) — a final year CS student who got tired of sending resumes into the void and decided to build the thing that fixes it.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mohithpuppala-blue?style=flat&logo=linkedin)](https://linkedin.com/in/mohithpuppala)
[![YouTube](https://img.shields.io/badge/YouTube-MohithBuilds-red?style=flat&logo=youtube)](https://youtube.com/@mohithbuilds)

---

*Star the repo if you've ever stared at a job application form and wanted to throw your laptop.*
