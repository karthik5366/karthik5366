# Karthik Polisetti

**B.Tech CSE (Cyber Security & Digital Forensics), VIT Bhopal University (Expected Oct 2027)**  
Cybersecurity & backend engineering · Open-source contributor · Go, Python, Java, C#

[![GitHub](https://img.shields.io/badge/GitHub-karthik5366-181717?logo=github&logoColor=white)](https://github.com/karthik5366)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-karthikpolisetti5366-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/karthikpolisetti5366)
[![Email](https://img.shields.io/badge/Email-karthikpolisetti5366%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:karthikpolisetti5366@gmail.com)

---

## Featured Projects

| Project | Stack | Highlights |
| --- | --- | --- |
| **[ZetaShield — Zero-Trust Firewall Proxy](https://github.com/karthik5366/Zero-Trust-Micro-Proxy)** | Go · Python · Docker · AWS EC2 | mTLS workload authentication with single-use enrollment tokens and an isolated CA issuing 24-hour SPIFFE X.509 certificates. Verified without modifying NGINX, Prometheus, or Docker Registry, including EC2 IP-refresh recovery. Benchmarked at **2,721 rps** / **4.23 ms p95** (8 clients, 2,000 requests). |
| **[Cerebro.NET — AI Study Companion](https://github.com/karthik5366/Cerebro)** | C# · ASP.NET Core 10 · EF Core · SQLite/SQL Server | Multi-modal Q&A and quizzes from PDF, DOCX, TXT, and image uploads (up to 10 MB) via OpenRouter with vision fallback. Hardened uploads (magic bytes, DOCX zip-bomb & XML limits), IDOR isolation, rate limiting, atomic saves, strict zero-`'unsafe-inline'` CSP with verified SHA-384 SRIs. **87/87** xUnit & mock-AI E2E tests passing in CI (**90.92%** app line coverage, excl. migrations). |
| **[HelpDeskManagement](https://github.com/karthik5366/HelpDeskManagement)** | C# · ASP.NET Core 10 · EF Core · Docker Compose | Decoupled 4-project architecture (`HelpDesk.Contracts`), relational `Tickets 1–* TicketEvents` cascade audit trail and comments, SQL search/filter/sort/paging, CWE-1236 formula-safe CSV export, strict CSP, optional constant-time `X-Api-Key`, and Docker Compose (non-root SQLite). **99.71%** smaller summary payload (100-ticket benchmark); **81/81** tests passing in CI. |
| **[Behavioral Intrusion Detection System](https://github.com/karthik5366/Intrusion-Detection-System)** | Python · scikit-learn · Tkinter · Matplotlib | Privacy-first, local-only anomaly detection combining Isolation Forest and rules on cursor straightness and Shannon entropy (no typed content or network IDs). Bounded buffers, formula-safe atomic Excel/CSV logs, explainable `±σ` alerts, alias-aware AST safety gate, and compiled fast-path scoring (**97–120×** faster on controlled benchmarks, parity verified). **125/125** pytest tests, `ruff`, and `mypy` passing in CI. |

*(Cerebro.NET, HelpDeskManagement, and Behavioral IDS all include December 2026 post-internship/post-project hardening releases merged cleanly into `main` with green GitHub Actions CI — **293 passing tests** across the three repositories.)*

---

## Experience & Open Source

- **MPOnline Limited** — *Intern, Advanced Software Engineering & AI Foundation* (`May – Aug 2026`, Bhopal, India) · [Certificate](https://internship.mponline.gov.in/portal/certificateverification.aspx?appno=2cd3679f6e17248e9f1ec4105387cde0)
  - Built the HelpDeskManagement ASP.NET Core MVC app with 6 REST API endpoints, EF Core SQL Server migrations, and 6 xUnit/Moq tests (later expanded post-internship to 81 tests).
  - Evaluated a RAG assistant on help desk documentation (**10/10** in-scope answered, **5/5** out-of-scope declined) and developed Cerebro.NET as the internship capstone.
- **Checkstyle** — *Open Source Contributor* (`Dec 2026 – Present`) · [Pull Requests](https://github.com/checkstyle/checkstyle/pulls?q=is:pr+author:karthik5366)
  - Submitted **4 pull requests**, including merged test cleanup `#23644`; bug findings incorporated into PRs `#23660` and `#23734`.
  - Used `javac 21` to identify three additional checks affected by `#23572`, and tested CommonMark parsing across 2,115 files from Google's Error Prone project.

---

## Technical Skills

- **Languages:** Go, Python, Java, C#, C++, SQL, JavaScript, Bash, PowerShell
- **Frameworks & Libraries:** ASP.NET Core, Entity Framework Core, scikit-learn, pandas
- **Security:** mTLS, TLS 1.3, X.509 PKI, SPIFFE, HMAC-SHA256, RBAC, iptables, OpenSSL
- **Platforms & Tools:** Docker, AWS EC2, Linux, SQL Server, SQLite, Git, GitHub Actions, Maven
- **Testing & Analysis:** xUnit, Moq, JUnit, pytest, PIT, SpotBugs, PMD

## Certificates

- [Google IT Support Certificate](https://www.credly.com/go/xFuU5k4N) — Mar 2026
- [Programming in Java](https://vityarthi.com/certificate/8uPEqNmvWJ3a) — VITyarthi, VIT Bhopal (Sep 2025)
- [Blockchain and its Applications](https://nptel.ac.in/noc/E_Certificate/NPTEL25CS08S55540016104213448) — NPTEL, IIT Kharagpur (Elite, Apr 2025)
- [Fundamentals of AI & ML](https://vityarthi.com/certificate/b07339d677) — VITyarthi, VIT Bhopal (Sep 2024)
