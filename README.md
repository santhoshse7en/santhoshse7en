<p align="center">
  <img src="assets/banner.png" width="100%" alt="M Santhosh Kumar — Backend Engineer" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/m-santhosh-kumar"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:santhoshse7en@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://pypi.org/user/santhoshse7en/"><img src="https://img.shields.io/badge/PyPI-3775A9?style=flat&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://www.npmjs.com/~santhoshse7en"><img src="https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white" alt="npm" /></a>
</p>

Backend engineer building fintech APIs by day and **open-source Python and developer tools** the rest of the time. The three tools below are on PyPI and npm, so each one installs with a single command.

---

## 🛠️ Tools you can use today

### 📰 [news-fetch](https://github.com/santhoshse7en/news-fetch): pull clean articles out of any news URL

A maintained alternative to newspaper3k. Give it a URL and get back the title, text, Markdown, authors, date and lead image. Each field comes with a **confidence score**, so your pipeline knows what to trust. It also handles bulk scraping through proxies and finds articles from RSS feeds and sitemaps.

```bash
pip install news-fetch
```

```python
from newsfetch import fetch

article = fetch("https://www.thehindu.com/...")
print(article.title, article.published_at)
print(article.markdown)
```

<a href="https://pypi.org/project/news-fetch/"><img src="https://img.shields.io/pypi/v/news-fetch?color=3775A9&logo=pypi&logoColor=white" alt="PyPI version" /></a>
<a href="https://pepy.tech/project/news-fetch"><img src="https://static.pepy.tech/badge/news-fetch/month" alt="Monthly downloads" /></a>

### 🩻 [CodexRay](https://github.com/santhoshse7en/codexray): one health report for your whole Python repo

Ruff, Bandit, Radon, Vulture, pip-audit and BasedPyright each check one thing. CodexRay runs them together, removes the duplicate findings, adds its own architecture and documentation checks, and gives you **one health score and a list of what to fix first**. Reports come out as terminal, HTML, Markdown, JSON or SARIF.

```bash
pip install py-codexray
codexray analyze .
```

### 📡 [ProxyRank](https://github.com/santhoshse7en/proxy-rank): benchmark proxy providers on *your* target

Sends real traffic through each proxy and breaks every request down by phase: DNS, TCP, TLS, time to first byte and download. Providers are ranked by stability first (success rate and P95/P99 latency), so one lucky fast request can't put a flaky provider on top. You can also export a report to send to your provider.

```bash
npx @santhoshse7en/proxy-rank
```

---

## 🚀 Apps and sites

### 📱 [Pracely](https://github.com/santhoshse7en/pracely): every delivery in one place, for India

An Android app that tracks packages from Indian couriers. Paste a tracking number, a link or a whole delivery message and it finds the courier for you. No account, no ads, no analytics, and your delivery history stays on your phone.

[Google Play](https://play.google.com/store/apps/details?id=com.pracely.android) · [Website](https://santhoshse7en.github.io/pracely-pages/)

### 🎬 [SACI](https://github.com/santhoshse7en/saci): the numbers behind Indian cinema

South Asian Cinema Intelligence covers box-office records, rankings of actors, directors and studios, and a film catalogue reaching back to the 1910s. Every figure is either traced to a source or marked as reported.

[Explore the site](https://santhoshse7en.github.io/saci/)

### 🌌 [Cinematic Universe](https://cinematic-universe.com/): 1.4M+ films and TV shows as a 3D universe

Fly through films and TV shows arranged by how alike they are. AI-powered similarity and clustering put related titles near each other, so you can discover connections you wouldn't find in a list.

[Explore the universe](https://cinematic-universe.com/)

---

## 📦 More projects

| Project | What it does |
|---|---|
| [ai-context-standard](https://github.com/santhoshse7en/ai-context-standard) | One version-controlled "project memory" that Claude, Cursor, Codex and other AI tools all share, plus the `aictx` CLI |
| [context-engineering](https://github.com/santhoshse7en/context-engineering) | A vendor-neutral playbook for getting real work out of AI coding assistants |
| [Cryptorix](https://github.com/santhoshse7en/cryptorix) | Python crypto toolkit: AES-GCM, Fernet, hybrid RSA, JWE, format-preserving encryption, AWS KMS |
| [imdby](https://github.com/santhoshse7en/imdby) | Get IMDb movie, person, chart and review data in Python, no API key needed |
| [Story Forensics](https://github.com/santhoshse7en/story-forensics) | Find films that tell a similar story, and see the evidence (in development) |
| [cashflow-underwriting](https://github.com/santhoshse7en/cashflow-underwriting) | Turn a bank statement into an explainable cash-flow credit score |
| [Developer Reflex](https://github.com/santhoshse7en/developer-reflex) | Practise incident debugging: investigate, form a hypothesis, commit under time pressure |
| [Code Survival](https://github.com/santhoshse7en/code-survival) | A browser coding game: keep typing or lose your code ([play](https://santhoshse7en.github.io/code-survival/)) |
| [Aadhaar Validator](https://github.com/santhoshse7en/aadhaar-validator) | Check an Aadhaar number's format and Verhoeff checksum, entirely in your browser ([try it](https://santhoshse7en.github.io/aadhaar-validator/)) |
| [Interview Questions](https://github.com/santhoshse7en/Interview-Questions) | Interview prep for developer, QA, DevOps, infra, data science and analytics roles, in five difficulty tiers |

---

## 🤝 Get involved

- Found a bug or want a feature? Open an issue on the project.
- Pull requests are welcome.
- If one of these tools saves you time, a ⭐ helps other people find it.

<sub>Python · FastAPI · TypeScript · Kotlin · PostgreSQL · Redis · AWS · Docker</sub>
