# Hi, I'm Tim Kmecl 👋
MSc student in Computer Science & Mathematics (University of Ljubljana), focusing on **applied LLMs, NLP projects, and quantitative data analysis and auditing**.

---

### Selected Work

* **Developer AI Tooling — [`chatgpt-vscode`](https://github.com/timkmecl/chatgpt-vscode),  [`codeGPT3`](https://github.com/timkmecl/codegpt) & [`chatgpt-api-wrapper`](https://github.com/timkmecl/chatgpt-api-wrapper) (2022-2023)**
  Built one of the earliest ChatGPT VS Code extensions (7 days after ChatGPT's launch), scaling to **400,000+ installs** (340★). Featured in [*Visual Studio Magazine*](https://visualstudiomagazine.com/articles/2023/06/30/vs-code-copilots.aspx) (alongside GitHub Copilot) and in standalone articles by [*FreeCodeCamp*](https://www.freecodecamp.org/news/install-chatgpt-in-vscode/), and [*GeeksforGeeks*](https://www.geeksforgeeks.org/installation-guide/how-to-install-chatgpt-in-vscode/); **approached for acquisition by a YC-backed startup**; cited as a baseline in [**ACM/IEEE ASE '23**](https://dl.acm.org/doi/abs/10.1109/ASE56229.2023.00076) and pharma R&D [innovation reports](https://phuse.s3.eu-central-1.amazonaws.com/Archive/2024/Connect/US/Bethesda/PAP_ET08.pdf) by researchers from Genentech & Roche.

* **Statistical Election Auditing — [`referendumi-2026-analiza`](https://github.com/timkmecl/referendumi-2026-analiza/blob/main/report_short.pdf) (Oct 2026)**
  Built an anomaly-detection pipeline (Huber-IRLS logit regression, invariant error scaling, and finite-mixture likelihood tests against Monte Carlo nulls) to catch data-entry errors from published polling-station results. Published 26 suspected YES/NO swaps across Slovenia's 2026 referendums before any official changes; the State Election Commission (DVK) formally confirmed it initiated verification checks in part on the basis of this analysis and **corrected 25 of 26** (96% precision—9 independently before contact, and 0 single swaps missed outside the list). Covered in major national media ([*Delo*](https://www.delo.si/novice/slovenija/po-popravkih-dvk-nova-opozorila-se-17-volisc-z-moznimi-napakami), [*Siol.net*](https://siol.net/novice/slovenija/se-vec-napak-dvk-domnevno-glasove-zamenjali-na-se-17-voliscih-704274), [*Demokracija*](https://demokracija.si/prejeli-smo/prejeli-smo-dvk-v-petek-popravila-zamenjave-glasov-na-devetih-voliscih-17-domnevnih-zamenjav-se-caka-na-preverjanje/), [*Monitor*](https://www.monitor.si/novica/kako-je-matematicna-analiza-odkrila-pomote-na-voliscih/251972/)), and cited by [Wikipedia](https://sl.wikipedia.org/wiki/Referendumi_11._oktobra_2026).

* **Spatial Vote-Shift & LLM Document Auditing — *Mladina* Data Journalism & Supreme Court Case `Uv 1/2025-20` (2025–2026)**
  Following initial spatial vote-shift reporting in [*Mladina*](https://www.mladina.si/245445/referenduma-ni-odlocila-sprememba-volje-ljudstva/), invited by the petitioners to author the statistical report submitted in a landmark Slovenian Supreme Court referendum case (`Uv 1/2025-20`) measuring geographic turnout and swing patterns across electoral districts (covered by [*Dnevnik*](https://www.dnevnik.si/novice/slovenija/bo-referendum-o-pomoci-pri-prostovoljnem-koncanju-zivljenja-razveljavljen-2776074/) and [*Mladina*](https://www.mladina.si/245845/bo-referendum-razveljavljen/)). Also built an automated archival and LLM extraction pipeline across hundreds of unstructured local bulletins to document unregistered campaigning ([*Mladina* article](https://www.mladina.si/246496/kako-je-cerkev-ugrabila-referendum/), mentioned in [*Delo*](https://www.delo.si/novice/slovenija/katoliski-cerkvi-bi-zaprli-vrata-politike-vlada-zavita-v-molk)); the Court declined to annul the tally while ruling that unregistered campaign activities documented in the case were unlawful.

* **Peer-Reviewed NLP Research — [Natural Language Inference for Slovene](https://doi.org/10.4312/slo2.0.2024.1.1-53) (*Slovenščina 2.0*, 2024)**
  Comprehensive study co-authored with Marko Robnik-Šikonja within the CJVT UL / UL FRI national NLP research program (53 pp., Scopus-indexed). Fine-tuned and benchmarked `SloBERTa`, `SloT5`, and zero/few-shot `GPT-3.5-turbo` on classification, explanation generation and cross-dataset generalization; analyzed heuristic shortcuts vs. semantic reasoning. Released the ESNLIsi dataset (~56k examples), evaluation scripts ([`nli-slovene`](https://github.com/timkmecl/nli-slovene)), and model weights ([`timkmecl/sloberta-esnli`](https://huggingface.co/timkmecl/sloberta-esnli)).

---

### Open-Source Tools & Older Projects

* **[`groupunit`](https://github.com/timkmecl/groupunit)** ([docs](https://timkmecl.github.io/groupunit/)) — Lightweight Python (`NumPy`/`SciPy`) package for statistical inference, variance-component weighting, effective sample sizes, and leave-one-group-out validation when individual measurements (e.g., text embeddings) are paired with group-level variables.
* **[`wayback-bulk-downloader`](https://github.com/timkmecl/wayback-bulk-downloader)** — Multi-threaded Python CLI and library for bulk archiving from the Internet Archive.
* **[`studentska-prehrana-scraper`](https://github.com/timkmecl/studentska-prehrana-scraper)** — Scraper and public web tracker (*Boni23*) analyzing 2022–2023 student-meal subsidy price increases across Slovenia (+€1.08 average co-pay; +30% provider revenue per meal; covered by [*Mladina*](https://www.mladina.si/222334/se-vracajo-studentske-menze/) and [*Metropolitan.si*](https://www.metropolitan.si/novice/slovenija/katera-restavracija-ob-podrazitvi-studentskih-bonov-najbolj-profitira-na-racun-studentov/)).
* **[`testi.online`](https://testi.online)** — Self-hosted crowdsourced high-school study and past-exam archive built in React (2017–present), still serving ~100 weekly users 9 years on.

---

### Technical Stack

* **LLMs & ML:** PyTorch, HuggingFace Transformers, Fine-Tuning, Structured Extraction, RAG, Prompting & Evals, OpenAI / Gemini APIs
* **Math & Data:** Python (`NumPy`, `SciPy`, `Pandas`, `Statsmodels`, `scikit-learn`), Regression & Hypothesis Testing, Monte Carlo Simulation, Anomaly Detection
* **Engineering:** Python, TypeScript / JavaScript, Node.js, React, Express, Web Scraping & Archival Pipelines, Git
* **Strategic Agility**: Rapid Prototyping, Product-Market Fit, Technical Due Diligence, Mathematical Rigor.

---

Open to **Applied AI / LLM Engineering or Research** and **ML / Data Science** projects.
