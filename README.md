# Hi, I'm Santhosh 👋

I'm a Technical Lead at [Digitap.ai](https://digitap.ai/) in Bengaluru, where I lead the design of the financial modules behind digital lending and credit underwriting. Outside work I build open-source Python and developer tools, and the odd galaxy of films.

<p>
  <a href="https://santhoshse7en.github.io/cv/"><img src="https://img.shields.io/badge/CV-24292F?style=flat&logo=readdotcv&logoColor=white" alt="CV" /></a>
  <a href="https://www.linkedin.com/in/m-santhosh-kumar/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat" alt="LinkedIn" /></a>
  <a href="mailto:santhoshse7en@gmail.com"><img src="https://img.shields.io/badge/Email-C5221F?style=flat&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://pypi.org/user/santhoshse7en/"><img src="https://img.shields.io/badge/PyPI-3775A9?style=flat&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://www.npmjs.com/~santhoshse7en"><img src="https://img.shields.io/badge/npm-CB3837?style=flat&logo=npm&logoColor=white" alt="npm" /></a>
</p>

## 🌌 [Cinematic Universe](https://cinematic-universe.com/)

<a href="https://cinematic-universe.com/"><img src="assets/cinematic-universe.jpg" width="100%" alt="Cinematic Universe: a dark 3D star map where each point is a film or show, in glowing clusters labelled Drama, Comedy, Action, Documentary and more" /></a>

**1.4 million films, documentaries and TV shows as a 3D galaxy you can fly through.** Titles that are alike sit close together, and every recommendation tells you why it matched. There's no backend: it's Three.js and static files, running in your browser.

[**Explore the galaxy**](https://cinematic-universe.com/) · [How it works](https://cinematic-universe.com/how-it-works.html)

## 🚀 Also live

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://santhoshse7en.github.io/pracely-pages/"><img src="assets/pracely.jpg" width="100%" alt="Pracely, an Android app: Track simply. Stay private. Every delivery in one place, across India" /></a>
      <h3>📱 Pracely</h3>
      <p>An Android app that tracks parcels from Indian couriers. Paste a tracking number, a link or the whole delivery message and it finds the courier. No account, no ads, no analytics.</p>
      <p><a href="https://play.google.com/store/apps/details?id=com.pracely.android"><b>Google Play</b></a> · <a href="https://santhoshse7en.github.io/pracely-pages/">Website</a> · <a href="https://github.com/santhoshse7en/pracely">Code</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://santhoshse7en.github.io/saci/"><img src="assets/saci.jpg" width="100%" alt="SACI, South Asian Cinema Intelligence: Every film has a story. Every number has a source" /></a>
      <h3>🎬 SACI</h3>
      <p>The numbers behind Indian cinema: box-office records, rankings of actors, directors and studios, and more than 37,000 films from 13 industries. Figures are traced to a source or marked as reported.</p>
      <p><a href="https://santhoshse7en.github.io/saci/"><b>Explore the site</b></a> · <a href="https://github.com/santhoshse7en/saci">GitHub</a></p>
    </td>
  </tr>
</table>

## 🛠️ Tools you can install today

### 📰 [news-fetch](https://github.com/santhoshse7en/news-fetch)

<a href="https://github.com/santhoshse7en/news-fetch"><img src="https://img.shields.io/github/stars/santhoshse7en/news-fetch?style=flat&logo=github&color=24292F" alt="GitHub stars" /></a>
<a href="https://pypi.org/project/news-fetch/"><img src="https://img.shields.io/pypi/v/news-fetch?color=3775A9&logo=pypi&logoColor=white" alt="PyPI version" /></a>
<a href="https://pepy.tech/project/news-fetch"><img src="https://static.pepy.tech/badge/news-fetch/month" alt="Monthly downloads" /></a>

Turns a news URL into a clean article: title, text, Markdown, authors, date and lead image. Each field comes with a **confidence score**, so your pipeline knows what to trust. A maintained alternative to newspaper3k.

```python
# pip install news-fetch
from newsfetch import fetch

article = fetch("https://www.thehindu.com/...")
print(article.title, article.published_at)
print(article.markdown)
```

### 🩻 [CodexRay](https://github.com/santhoshse7en/codexray)

One health report for your whole Python repo. It runs Ruff, Bandit, Radon, Vulture, pip-audit and BasedPyright together, removes the duplicate findings, and gives you **one score and a list of what to fix first**.

```bash
pip install py-codexray
codexray analyze .
```

### 📡 [ProxyRank](https://github.com/santhoshse7en/proxy-rank)

Benchmarks proxy providers on *your* target with real traffic, timing every phase from DNS to download. It ranks by **stability first**, so one lucky fast request can't put a flaky provider on top.

```bash
npx @santhoshse7en/proxy-rank
```

## 📦 More projects

**AI-assisted coding**
- [ai-context-standard](https://github.com/santhoshse7en/ai-context-standard): one version-controlled project memory shared by Claude, Cursor, Codex and other AI tools, plus the `aictx` CLI
- [context-engineering](https://github.com/santhoshse7en/context-engineering): a vendor-neutral playbook for getting real work out of AI coding assistants

**Python and fintech**
- [cashflow-underwriting](https://github.com/santhoshse7en/cashflow-underwriting): turns a bank statement into an explainable cash-flow credit score
- [Cryptorix](https://github.com/santhoshse7en/cryptorix): AES-GCM, Fernet, hybrid RSA, JWE, format-preserving encryption and AWS KMS in one toolkit
- [imdby](https://github.com/santhoshse7en/imdby): IMDb movie, person, chart and review data, no API key needed
- [Aadhaar Validator](https://github.com/santhoshse7en/aadhaar-validator): checks an Aadhaar number's format and checksum entirely in your browser ([try it](https://santhoshse7en.github.io/aadhaar-validator/))

**Practice and play**
- [Developer Reflex](https://github.com/santhoshse7en/developer-reflex): practise debugging incidents under time pressure
- [Code Survival](https://github.com/santhoshse7en/code-survival): keep typing or lose your code ([play](https://santhoshse7en.github.io/code-survival/))
- [Interview Questions](https://github.com/santhoshse7en/Interview-Questions): prep for developer, QA, DevOps, infra and data roles, in five difficulty tiers

**In development**
- [Story Forensics](https://github.com/santhoshse7en/story-forensics): finds films that tell a similar story, and shows the evidence

## 🤝 Say hello

Found a bug or want a feature? Open an issue on the project; pull requests are welcome. For anything else, [LinkedIn](https://www.linkedin.com/in/m-santhosh-kumar/) or [email](mailto:santhoshse7en@gmail.com) is the best way to reach me.

<sub>Python · Go · JavaScript · TypeScript · Kotlin · SQL · FastAPI · PostgreSQL · Redis · AWS · Docker</sub>
