<div align="center">

<img src="assets/banner.png" alt="Hourly Payments Pipeline" width="100%">

<br>

<img src="https://img.shields.io/badge/Microsoft%20Fabric-0F6CBD" alt="Microsoft Fabric"> <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Delta%20Lake-00ADD4?logo=delta&logoColor=white" alt="Delta Lake"> <img src="https://img.shields.io/badge/Azure%20Key%20Vault-0078D4" alt="Azure Key Vault"> <img src="https://img.shields.io/badge/Teams%20alerts-6264A7" alt="Teams alerts">

<sub>Case study 03 of 06 · Built by me · by <a href="https://github.com/Data2Subhash">Subhash B</a></sub>

</div>

---

## The problem

> A person whose payment failed still wants the course. A daily report reached sales too late to call them back.

## What I built

1. Every hour it pulls new payment attempts from the payment gateway API.
2. Keeps one row per order with the best outcome so far.
3. Sales sees who tried to pay and failed.
4. The learner table borrows the payer phone number from here.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="Architecture sketch of Hourly Payments Pipeline" width="100%"></p>

<details>
<summary><b>Text version of the flow</b></summary>

```mermaid
flowchart LR
  API[Payment gateway API] -->|every hour| R[(Raw attempts)] --> O[(1 row per order, best outcome)]
  O --> SALES[Sales call-back list]
  O --> L[(Learner table: payer phone)]
  R -.fail or skip.-> T[Teams alert]
```

</details>

## Key decisions

| Decision | Why |
|:---|:---|
| **Ranked outcomes** | A late 'started' event can never overwrite 'paid'. |
| **Batch log as bookmark** | Written after the data, so a crash is fixed by the next run. |
| **Alert on failure** | A Teams message fires if a run fails or is skipped. |
| **Batch, not streaming** | For a call-back an hour is fast enough, and batch costs less. |

## What I learned

> 💡 Choosing hourly batch over streaming was a cost decision. The business need was a fast call-back, not real time.

## Read the full case study

📄 [Two-page case study (PDF)](case-study.pdf)

---

### About this repo

This pipeline runs in production at work, so **the code and data stay private**. This repo shares the design: the problem, the architecture, the decisions and what I learned. Details are simplified and no company data is shown.

**More pipelines:** [Checkout Recovery Pipeline](https://github.com/Data2Subhash/checkout-recovery-pipeline) · [Learner Lakehouse](https://github.com/Data2Subhash/learner-lakehouse) · [Ad Spend: Meta + Google](https://github.com/Data2Subhash/ad-spend-meta-google) · [Website Visits to Email Queue](https://github.com/Data2Subhash/ga4-email-queue) · [Sales Calls to Call-back List](https://github.com/Data2Subhash/sales-call-insights)

<div align="center">

<br>

<a href="https://www.linkedin.com/in/subhash-bala/"><img src="https://img.shields.io/badge/LinkedIn-Subhash%20B-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/Data2Subhash"><img src="https://img.shields.io/badge/GitHub-Data2Subhash-181717?logo=github&logoColor=white" alt="GitHub"></a>

<sub>Write-up and diagrams © 2026 Subhash B</sub>

</div>
