# A CHA

I'm a developer working in education administration in Nantou County, Taiwan. My day job is surveying what schools need and turning stacks of forms and reports into decisions — so I build the tools I wish existed: small, practical systems that make school and department work faster and less error-prone.

Most of what I build is for real users, not demos: subsidy result lookups, disaster damage reporting, budget review registration, and conference sign-ups — tools that schools and colleagues actually open and use. I also build AI tools, like a multi-model agent that routes, chains, and compares LLMs, and a workbench for working with the DeepSeek API. I like shipping things that work, keeping them simple, and open-sourcing what I can. Right now I'm exploring multi-model agent workflows and bringing AI into everyday public-sector work, where the hardest part is often the mindset, not the technology.

## What I'm building

### Nantou Power Survey (built Dec 2026)
[nantou-power-survey](https://github.com/ntuc1167/nantou-power-survey) — a county-wide survey system for schools to report electricity-management adoption (tariff plans, contract capacity, power factor), with an admin backend, correction workflow, and export that matches the audit office's original survey tables. FastAPI + SQLite. Live: https://nantou-power-survey.plvs8899.workers.dev

### multi-llm-agent (built Dec 2026)
[multi-llm-agent](https://github.com/ntuc1167/multi-llm-agent) — a lightweight multi-model AI agent in pure Python (stdlib only). Routes tasks to the right model by difficulty, chains models (draft → critique → revise), and compares the same prompt across models side by side. Built-in DeepSeek Flash and Pro; any OpenAI-compatible endpoint works via config.

### DeepSeek Workbench (built Nov 2026)
[deepseek-workbench](https://github.com/ntuc1167/deepseek-workbench) — a web workbench for working with the DeepSeek API: three modes — writing, coding, and research — plus a task queue. It fetches the model list live from the API, supports HTML webpage output with preview and download, file upload (DOCX / PDF / MD / XLSX / PPTX / JPG, up to 30 MB) as model context, thinking-mode controls, and result export to DOCX / MD / TXT / XLSX / HTML.

### Nantou 115 Subsidy Query (built Dec 2026)
[nantou-115-subsidy-query](https://github.com/ntuc1167/nantou-115-subsidy-query) — a single-file tool for Nantou County schools to check their subsidy approval results for toilet-area security cameras and anti-pinhole detection devices. Each school's data is encrypted per-school (PBKDF2 + AES-GCM); the source contains no school names, codes, or amounts in plaintext. Live: https://nantou-115-subsidy-query-59299.web.app/

### Nantou Disaster Damage Reporting (built Dec 2026)
[edu119](https://github.com/ntuc1167/edu119) — a reporting system for Nantou County elementary and junior high schools to file natural-disaster damage and funding requests after a disaster, so the education department can arrange emergency repairs. The repo now includes EDU119 2.0, a single-file rebuild (HTML + CSS + JavaScript, IndexedDB) deployable to GitHub Pages. Live: https://edu119.lovable.app

### Budget Review Registration (built Dec 2026)
[budget-review-registration](https://github.com/ntuc1167/budget-review-registration) — a registration system for school construction project budget reviews (first review / re-review), shared in real time across department sections with a single Google Sheet and 80 slots, auto-syncing every 10 seconds. Live: https://script.google.com/macros/s/AKfycby8Clby6AXkRhpGojJSy7Y1gB2BKkCc2chngY-9U8MV_QpaPk5qCMEJEAzA1lG5ohQ/exec

### Principals' Conference Registration (built Dec 2026)
[nantou-principals-registration](https://github.com/ntuc1167/nantou-principals-registration) — registration system for the Nantou County principals' conference day-2 group activities: front-desk registration with a four-level identity picker, activity quotas and license plates, lookup/modify/cancel, and an admin panel with Excel export. Full-stack (TanStack Start + React + Supabase, migrations included).

### Typhoon Activity Report (built Jul 2026)
[nantou-typhoon-activity-report](https://github.com/ntuc1167/nantou-typhoon-activity-report) — schools report outdoor activities during Typhoon Bavi so the education department can track affected activities, schools, and headcounts, with a public summary dashboard and admin page.

### Typhoon Overnight-Stay Report (built Jul 2026)
[nantou-typhoon-stay-report](https://github.com/ntuc1167/nantou-typhoon-stay-report) — schools report students and staff staying overnight on campus during typhoons for safety monitoring.

### Disaster Drill Workshop (built Aug 2026)
[disaster-drill-workshop-115](https://github.com/ntuc1167/disaster-drill-workshop-115) — online workshop guiding schools through writing matrix-style disaster response drill scripts for National Disaster Prevention Day.

### Campus Security Survey (built Sep 2026)
[campus-security-survey-115](https://github.com/ntuc1167/campus-security-survey-115) — survey system for campus security personnel and budgets at public elementary and junior high schools, with department review, correction, and aggregation.

### Budget Review Guide
[budget-review-guide](https://github.com/ntuc1167/budget-review-guide) — guidance site for reviewing school construction budget documents, combining AI prompt templates, professional-association re-review, and official filing procedures.

### AstrBot on LINE (in progress)
Deploying the open-source AstrBot chatbot framework to a LINE official account, with the DeepSeek API as the model backend, hosted on an Oracle Cloud Always Free VM.

## Stack
TypeScript · React · Python · Bun · Drizzle

## Elsewhere
- X: [@ntuc1167](https://x.com/ntuc1167)
