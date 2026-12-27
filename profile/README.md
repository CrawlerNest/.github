<div align="center">

<img src="https://raw.githubusercontent.com/CrawlerNest/.github/main/profile/assets/header.svg" alt="CrawlerNest" width="100%" />

**One warehouse for global university rankings from QS, THE and ARWU, with the limits of the data stated.**

<p>
  <img src="https://raw.githubusercontent.com/CrawlerNest/.github/main/profile/assets/badge-sources.svg" alt="Sources: QS, THE, ARWU" />
  <img src="https://raw.githubusercontent.com/CrawlerNest/.github/main/profile/assets/badge-data.svg" alt="Data: traceable" />
  <img src="https://raw.githubusercontent.com/CrawlerNest/.github/main/profile/assets/badge-crawling.svg" alt="Crawling: polite" />
</p>

</div>

---

### About

CrawlerNest builds data infrastructure for university rankings: crawling the major ranking sources, resolving them to canonical institutions, and serving the result with its **sources, coverage and confidence made explicit** rather than hidden.

### How data flows

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#f5f1eb", "primaryTextColor": "#0f0d0b", "primaryBorderColor": "#0f0d0b", "lineColor": "#b14420"}}}%%
flowchart LR
    A["Ranking sources<br/>QS · THE · ARWU"] --> B["Crawl<br/>rate-limited ingestion"]
    B --> C["Resolve<br/>canonical institutions"]
    C --> D["Warehouse<br/>staging → PostgreSQL"]
    D --> E["Serve<br/>REST API · web platform"]
```

### What we work on

| Area | Focus |
|---|---|
| **Data pipelines** | Multi-source ranking ingestion, entity resolution, staging to warehouse |
| **Analytics** | Cross-source comparison, rank movement, data quality diagnostics |
| **Modelling** | Explainable models over published ranking indicators |
| **Web platform** | Browsing, comparing and saving universities |

### Principles

| Principle | What it means |
|---|---|
| **Honest data** | A missing rank is reported as our gap, not hidden. Estimates are labelled as estimates. |
| **Reproducible** | Every number can be traced back to the source and edition it came from. |
| **Polite crawling** | We respect each source's terms and rate limits. Ranking data belongs to its publishers. |

### Built with

<p align="left">
  <img src="https://raw.githubusercontent.com/CrawlerNest/.github/main/profile/assets/tech-stack.svg" alt="Python, PostgreSQL, Linux, Git" />
</p>

---

<div align="center">

Maintained by **Kao, En-Tsai** · [@heinricitorgau](https://github.com/heinricitorgau)

<img src="https://raw.githubusercontent.com/CrawlerNest/.github/main/profile/assets/footer.svg" alt="" width="100%" />

</div>
