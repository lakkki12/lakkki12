<div align="center">

<img src="assets/profile-banner.svg" alt="Lakshya Agarwal" width="760" />

### Hey, I'm Lakshya 👋

**Full-Stack Engineering · Applied AI · Systems Architecture**

*Building practical software for real-world problems.*

[Projects](#featured-projects) · [LinkedIn](https://www.linkedin.com/in/lakshyaagarwal12/) · [Email](mailto:lakshyaagarwalbly16@gmail.com)

</div>

## A little about me

I'm a final-year B.Tech student in Electronics and Computer Engineering at VIT Chennai, with a **9.20 CGPA**.

I enjoy understanding how systems work and how software can solve practical problems. My interests span full-stack development, applied AI, system architecture and performance engineering.

I've worked on a paid client project that translates business requirements into a deployed workforce management platform. I've also worked on AI research through Samsung PRISM and VIT, received the Best Worklet Award at Samsung PRISM, and co-authored a published machine learning research paper.

I'm interested in taking software beyond prototypes and making it useful in everyday operations, while continuing to strengthen my engineering fundamentals.

## Featured projects

[<img src="assets/project-beatpulse-card.svg" alt="BeatPulse project card" width="640" />](projects/beatpulse.md)

### [BeatPulse — Workforce Management Platform](projects/beatpulse.md)

**Paid client project · Business workflow automation · AI-assisted software delivery**

A deployed platform for attendance, payroll and field-work management in a real distribution business. It combines an administrative website and a native Android application with a shared authenticated backend.

**My contribution:** Product conception, business requirements, workflow design, architecture direction and key technical decisions. OpenAI Codex generated the implementation code under my direction.

**Engineering focus:** Role-based access control, authenticated APIs, transactional business rules, private real-time updates, offline reconciliation and deployment reliability.

**Status:** Deployed and used in a real business. Source code and customer data remain private.

`Java` `Android` `JavaScript` `Node.js` `PostgreSQL` `Supabase` `Vercel` `OpenAI Codex`

[Project case study and architecture →](projects/beatpulse.md)

[<img src="assets/project-lexagent-card.svg" alt="LexAgent project card" width="640" />](https://github.com/lakkki12/MultiAgent-Debate-Framework-for-Hallucination-Reduction-in-Legal-Al)

### [LexAgent — Multi-Agent Legal AI Framework](https://github.com/lakkki12/MultiAgent-Debate-Framework-for-Hallucination-Reduction-in-Legal-Al)

**Applied AI · Agent orchestration · Reliability and evaluation**

A legal AI framework combining hybrid dense/BM25 retrieval, structured multi-agent debate and citation verification to improve grounding in source material.

- Ingestion pipeline covering **528,283 passages across 593 legal volumes**.
- Investigated cache collisions, citation parsing and workflow-state defects; the repaired workflow reduced mean debate latency from **116 to 43 seconds**.
- Evaluated on **96 legal questions**; target-decision citation rate increased from **34.4% to 62.5%** relative to the initial debate system.

**Discussion points:** Retrieval architecture, agent orchestration, root-cause analysis, citation verification and performance evaluation.

`Python` `LangGraph` `RAG` `LLMs` `Hybrid Retrieval`

[Code and experiments →](https://github.com/lakkki12/MultiAgent-Debate-Framework-for-Hallucination-Reduction-in-Legal-Al)

[<img src="assets/project-huffman-card.svg" alt="CUDA Huffman project card" width="640" />](https://github.com/lakkki12/huffman-cpu-vs-gpu)

### [CUDA Huffman Compression](https://github.com/lakkki12/huffman-cpu-vs-gpu)

**Systems programming · Parallel computing**

CPU and CUDA pipelines for canonical Huffman compression and decompression, including GPU frequency counting, block offsets, encoding and decoding. The project examines performance alongside end-to-end correctness.

**Why I built it:** My Computer Architecture course sparked my curiosity about GPUs and parallel execution.

`C++` `CUDA` `Algorithms`

[Code and architecture →](https://github.com/lakkki12/huffman-cpu-vs-gpu)

[<img src="assets/project-stock-card.svg" alt="Stock Trading project card" width="640" />](https://github.com/lakkki12/STOCK_TRADER)

### [Stock Trading Simulator](https://github.com/lakkki12/STOCK_TRADER)

**Frontend engineering · API integration**

A React proof of concept for market charts, simulated orders, portfolio tracking and historical backtesting using Alpha Vantage market data. Built to explore financial data, REST APIs and simulated trading without risking real money.

`React` `JavaScript` `REST APIs` `Recharts`

[Explore application →](https://github.com/lakkki12/STOCK_TRADER)

## Professional experience

### Samsung PRISM — AI Intern

June 2025 – November 2025

- Appliance detection pipeline using Python, PyTorch, YOLOv8 and OpenCV; 8,000+ images across eight categories.
- Achieved 91.8% mAP@0.5 and approximately 56 FPS (17.6 ms inference).
- Received the **Best Worklet Award**; the PRISM team submitted the associated paper to a journal.

### VIT Chennai — Machine Learning Intern

May 2025 – July 2025

- EEG classification framework using 8,100 segments from 27 subjects.
- Achieved 95.6% subject-independent accuracy and 97.1% ROC-AUC.
- Co-authored a publication in *Brain Informatics*, Springer Nature (2026).

## Architecture at a glance

These diagrams summarize documented project architectures. Research and proof-of-concept diagrams are conceptual; BeatPulse represents a deployed application.

**BeatPulse — web, Android, serverless API and PostgreSQL**

[<img src="assets/architecture-beatpulse.svg" alt="BeatPulse architecture" width="760" />](projects/beatpulse.md)

**LexAgent — retrieval, debate and citation grounding**

<img src="assets/architecture-lexagent.svg" alt="LexAgent architecture" width="760" />

**CUDA Huffman — CPU/GPU compression and decoding**

<img src="assets/architecture-huffman.svg" alt="CUDA Huffman architecture" width="760" />

**Stock Trading Simulator — market data and simulated portfolio**

<img src="assets/architecture-stock.svg" alt="Stock simulator architecture" width="760" />

## Technical toolkit

Technologies used across my projects and learning; depth of experience varies by tool.

| Area                    | Technologies                                        |
| ----------------------- | --------------------------------------------------- |
| Programming             | Python, JavaScript, Java, C++, SQL                  |
| Application development | Node.js, React, HTML, CSS, Android Views, REST APIs |
| Data and deployment     | PostgreSQL, Supabase, SQLite, Vercel                |
| Applied AI              | PyTorch, LangGraph, RAG, OpenCV, YOLOv8             |
| Engineering tools       | Git, GitHub Actions, ESLint, automated testing      |
| AI-assisted development | OpenAI Codex, ChatGPT                               |
| Systems and performance | CUDA, parallel computing, benchmarking              |

## How I work with AI

I use AI extensively in software development, especially OpenAI Codex and ChatGPT. In BeatPulse, Codex generated the implementation code while I directed product requirements, workflows, architecture and technical decisions.

I distinguish generating code from understanding it. Generated software needs testing and verification, especially when it handles business-critical operations or sensitive data. I'm continuing to strengthen my ability to read, debug and maintain the systems I build with AI.

## Research & innovation

**Published research**

[<img src="assets/research-eeg-card.svg" alt="EEG research publication" width="640" />](https://doi.org/10.1186/s40708-026-00302-4)

**A deep hybrid CNN-BiLSTM-BiGRU architecture with explainability for mild cognitive impairment detection using EEG**  
Aishik Tokdar, **Lakshya Agarwal**, Shataghnee Chatterjee, and Sukriti · *Brain Informatics*, Springer Nature (2026)

[Read the paper](https://doi.org/10.1186/s40708-026-00302-4) · [PubMed record](https://pubmed.ncbi.nlm.nih.gov/42108320/)

**Published Indian patent applications**

These are published applications, not granted patents. Both list Vellore Institute of Technology, Chennai as applicant. Publication metadata is supplied by the applicant; legal status may change.

[<img src="assets/patent-infrastructure-card.svg" alt="Physical infrastructure patent application" width="640" />](patents/physical-infrastructure-control.md)

**System for Orchestrated Control of Physical Infrastructure**  
Application `202641106171` · Filed 03 Sep 2026 · Published 11 Sep 2026 · Publication 37/2026  
[Technical overview](patents/physical-infrastructure-control.md)

[<img src="assets/patent-aquatic-card.svg" alt="Aquatic clean-up patent application" width="640" />](patents/aquatic-cleanup.md)

**System and Method for Autonomous Aquatic Environmental Clean-Up and Waste Management**  
Application `202541076812` · Filed 12 Aug 2025 · Published 05 Sep 2025 · Publication 36/2025  
[Technical overview](patents/aquatic-cleanup.md)

## Beyond the code

I enjoy football, badminton and story-driven games, particularly Dishonored and Tomb Raider. I also somehow manage to work without coffee, tea or energy drinks.

## Let's connect

Happy to talk about software engineering, applied AI, systems architecture or interesting real-world problems.

[Email](mailto:lakshyaagarwalbly16@gmail.com) · [LinkedIn](https://www.linkedin.com/in/lakshyaagarwal12/) · [Repositories](https://github.com/lakkki12?tab=repositories)
