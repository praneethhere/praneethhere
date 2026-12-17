<!--
Profile README for: github.com/praneethhere
Repo name must be exactly: praneethhere

Dynamic merged PR section:
- The table between MERGED-PRS markers is updated by .github/workflows/update-readme.yml
- Run manually from GitHub Actions, or let the scheduled workflow refresh it automatically
-->

<div align="center">

# Hey, I'm Praneeth Kodumagulla 👋

### AI-Native Full Stack Engineer · Independent Researcher · Open Source Contributor

I build production-grade systems, contribute to high-impact open source projects, and document what I learn about AI-native engineering, agents, infrastructure, and developer tooling.

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&pause=1000&center=true&vCenter=true&width=900&lines=Building+AI-era+software+with+production+discipline;Open+source+contributor+across+Python%2C+DevTools%2C+Cloud%2C+and+ML;FastAPI+%7C+LangChain+%7C+Kubernetes+%7C+AWS+%7C+Terraform+%7C+DevSecOps)](https://git.io/typing-svg)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Praneeth%20Kodumagulla-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/praneeth-k-3b9059171/)
[![GitHub](https://img.shields.io/badge/GitHub-praneethhere-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/praneethhere)
[![Email](https://img.shields.io/badge/Email-praneethhere%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:praneethhere@gmail.com)
[![Open Source](https://img.shields.io/badge/Open%20Source-Contributor-brightgreen?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](https://github.com/praneethhere?tab=pullrequests)
[![Research](https://img.shields.io/badge/Research-Sciety%20Publication-8A2BE2?style=for-the-badge&logo=readthedocs&logoColor=white)](https://sciety.org/articles/activity/10.21203/rs.3.rs-9286871/v1)
[![Research](https://img.shields.io/badge/Research-SSRN%20Publication-8A2BE2?style=for-the-badge&logo=readthedocs&logoColor=white)](https://dx.doi.org/10.2139/ssrn.6759126)
[![AI Engineering](https://img.shields.io/badge/AI%20Engineering-Agentic%20Systems-7B61FF?style=for-the-badge&logo=openai&logoColor=white)](#)

</div>

---

## Featured research & upstream contribution

### Google Cloud EvalBench — preserving agent execution evidence

[Merged upstream PR #714](https://github.com/GoogleCloudPlatform/evalbench/pull/714) · December 17, 2026

I investigated how evaluator failures can cause completed agent executions to disappear from recorded results. The upstream change preserves execution records, isolates scorer failures, and prevents misleading partial score publication when scoring is interrupted.

A controlled offline fault-injection experiment with 12 planned scenarios demonstrated the following:

| Measurement | Baseline | Corrected implementation |
| --- | ---: | ---: |
| Execution records retained | 1/12 | 12/12 |
| Valid record-backed verdicts | 1/12 | 11/12 |
| Scoring coverage across planned scenarios | 8.3% | 91.7% |
| Reported trajectory passing fraction | 100% | 100% |

The experiment highlights why passing fractions need to be interpreted alongside the coverage and integrity of the underlying evidence. These are controlled offline fixtures, not live model evaluations or production measurements. The contribution preserves evidence; it does not establish that every recorded execution succeeded or change all aggregate reporting semantics.

[Read the implementation, experimental evidence and maintainer review](https://github.com/GoogleCloudPlatform/evalbench/pull/714)

---

## 🚀 What I’m Building Toward

I’m focused on the intersection of **enterprise software engineering**, **AI-native systems**, and **independent research**.

Most AI demos work in notebooks. My interest is different: building systems that can survive real-world constraints — security, scale, observability, deployment pipelines, legacy integrations, and production failures.

Right now, I’m actively exploring and contributing around:

- 🤖 Agentic workflows, RAG pipelines, and autonomous software systems
- 🧠 AI-assisted developer tooling and infrastructure automation
- 🐍 Python ecosystem reliability, packaging, testing, and documentation
- ☁️ Cloud-native platforms across AWS, GCP, Kubernetes, Docker, and Terraform
- 🔐 DevSecOps, CI/CD security gates, compliance automation, and observability
- 📚 Research-driven engineering: turning experiments, failures, and patterns into useful frameworks
- ✍️ Weekly LinkedIn posts on AI engineering, open source, and hands-on POCs

---

## Selected upstream contributions

| Project | Contribution |
| --- | --- |
| Google Cloud EvalBench | [Preserve execution evidence across scorer failures](https://github.com/GoogleCloudPlatform/evalbench/pull/714) |
| VS Code | [Support COPILOT_HOME for Copilot CLI state](https://github.com/microsoft/vscode/pull/314917) |
| TensorFlow | [Fix XLA searchsorted behavior for NaN values](https://github.com/tensorflow/tensorflow/pull/117850) |
| pytest | [Fix strict options from addopts](https://github.com/pytest-dev/pytest/pull/14443) |
| NumPy | [Exclude pycache directories from wheels](https://github.com/numpy/numpy/pull/31397) |
| PyTorch | [Convert tensor_view documentation to MyST Markdown](https://github.com/pytorch/pytorch/pull/182620) |
| Excalidraw | [Prevent duplicate lasso toolbar item](https://github.com/excalidraw/excalidraw/pull/11286) |

---

## 🧩 Recent Merged Open Source Contributions

This section is automatically refreshed from GitHub and shows recently merged PRs authored by me.

<!-- MERGED-PRS:START -->
| Project | Merged Pull Request | Merged |
|---|---|---|
| GoogleCloudPlatform/evalbench | [fix(agent): preserve execution evidence across scorer failures](https://github.com/GoogleCloudPlatform/evalbench/pull/714) | 2026-12-17 |
| VS Code | [Support COPILOT_HOME for Copilot CLI state](https://github.com/microsoft/vscode/pull/314917) | 2026-07-31 |
| TensorFlow | [Fix XLA searchsorted side='right' for NaN values](https://github.com/tensorflow/tensorflow/pull/117850) | 2026-06-29 |
| praneethhere/vault-sts-migration-contract-poc | [Add prerequisites and dependency documentation](https://github.com/praneethhere/vault-sts-migration-contract-poc/pull/2) | 2026-05-09 |
| praneethhere/vault-sts-migration-contract-poc | [Add real OpenUnison STS end-to-end PoC](https://github.com/praneethhere/vault-sts-migration-contract-poc/pull/1) | 2026-05-09 |
| pytest | [Fix strict options from addopts](https://github.com/pytest-dev/pytest/pull/14443) | 2026-05-08 |
| NumPy | [BUG: exclude __pycache__ directories from wheels](https://github.com/numpy/numpy/pull/31397) | 2026-05-07 |
| PyTorch | [[Docathon] Convert tensor_view.rst to MyST Markdown](https://github.com/pytorch/pytorch/pull/182620) | 2026-05-07 |
<!-- MERGED-PRS:END -->

> I prefer contributions that are small, testable, review-friendly, and useful to real maintainers.

---

## Technical publications

| Publication | Article |
| --- | --- |
| Cloud Native Now | [When the Scheduler is Full but the Autoscaler Is Not](https://cloudnativenow.com/contributed-content/when-the-scheduler-is-full-but-the-autoscaler-is-not/) |
| freeCodeCamp | [How to Debug a Stuck Kubernetes Rollout with a Hands-On Lab](https://www.freecodecamp.org/news/how-to-debug-a-stuck-kubernetes-rollout-with-a-hands-on-lab/) |
| HackerNoon | [53,640 Salesforce Files, 770 HubSpot Tickets, and One Migration Lesson](https://hackernoon.com/53640-salesforce-files-770-hubspot-tickets-and-one-migration-lesson) |

---

## Speaking & technical demonstrations

**AI Tinkerers × Walmart — Dallas–Fort Worth Demo Night** · December 2, 2026

[Three Rows, One Missing Booking: When AI Agent Evals Pass the Wrong State](https://dallas-fort-worth.aitinkerers.org/talks/rsvp_UypBwB5e9Wk)

Presented StateProof CrashLab, a reliability testbed demonstrating how duplicate effects and missing business outcomes can evade simplistic state checks. The demonstration included executable SQLite experiments examining 32 index configurations and alternative verification strategies.

[Official event page](https://dallas-fort-worth.aitinkerers.org/p/ai-tinkerers-x-walmart-dallas-fort-worth-december-demo-night)

---

## 📚 Research / Publication

I’m also building research credibility around autonomous systems and AI-native engineering.

- **Instruction Strategy Design for Autonomous Machine Learning Experimentation Systems**\
  [Read on Sciety](https://sciety.org/articles/activity/10.21203/rs.3.rs-9286871/v1)

- **An Engineering Framework for Self-Correcting Autonomous AI Agents: Mitigating Hallucinations and Reasoning Loops in Autonomous Engineering Workflows**\
  [Read on SSRN](https://dx.doi.org/10.2139/ssrn.6759126)

---

## 🛠️ Tech I Work With

<div align="center">

### AI / Backend / Automation

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-111827?style=flat-square&logo=graphql&logoColor=white)

### Cloud / Platform / DevSecOps

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

### Observability / Security / Data

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Elastic Stack](https://img.shields.io/badge/ELK-005571?style=flat-square&logo=elastic&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

</div>

---

## 🧠 Engineering Philosophy

```txt
Small fixes compound.
Clear tests build trust.
Good documentation scales knowledge.
Production discipline makes AI useful.
```

I like working on issues where the solution is not just code, but a clean loop:

1. Reproduce the bug
2. Understand the maintainer’s intent
3. Keep the fix minimal
4. Add targeted tests
5. Explain the impact clearly
6. Share the learning publicly

---

## 📌 What You’ll Find Here

- Practical bug fixes in respected open source projects
- AI engineering experiments and agentic workflow POCs
- Backend and platform automation examples
- DevSecOps, CI/CD, testing, and infrastructure notes
- Weekly learning logs connected to my LinkedIn posts
- Research notes on autonomous systems and AI-native software design

---

## 📊 GitHub Snapshot

<div align="center">

[![Profile Views](https://komarev.com/ghpvc/?username=praneethhere&label=Profile%20Views&style=for-the-badge)](https://github.com/praneethhere)

<br /><br />

<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=praneethhere&theme=github_dark" alt="GitHub stats" />
<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=praneethhere&theme=github_dark" alt="Top languages" />

<br />

<img src="https://streak-stats.demolab.com?user=praneethhere&hide_border=true&theme=github-dark-blue" alt="GitHub streak" />

</div>

---

## ✍️ Weekly Open Source + AI Notes

I use LinkedIn as a public engineering journal: what I fixed, what I learned, what maintainers care about, and how AI changes the way we build software.

Recent themes:

- Picking better first issues in high-signal repositories
- Writing PR descriptions that maintainers actually want to review
- Debugging Python, ML, and developer tooling issues
- Turning small merged PRs into credible public proof of work
- Building AI-era engineering habits without losing production discipline

---

## 🤝 Let’s Connect

I’m always interested in conversations around:

- Open source contribution strategy
- AI-native engineering and agentic systems
- Platform engineering, DevSecOps, and cloud automation
- Production-grade RAG and internal AI assistants
- Building a public technical brand through real shipped work

<div align="center">

[![Connect on LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/praneeth-k-3b9059171/)
[![Follow on GitHub](https://img.shields.io/badge/Follow%20on%20GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/praneethhere)
[![Email Me](https://img.shields.io/badge/Email-praneethhere%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:praneethhere@gmail.com)
[![Read Research](https://img.shields.io/badge/Read%20Research-Sciety-8A2BE2?style=for-the-badge&logo=readthedocs&logoColor=white)](https://sciety.org/articles/activity/10.21203/rs.3.rs-9286871/v1)
[![Read Research](https://img.shields.io/badge/Read%20Research-SSRN-8A2BE2?style=for-the-badge&logo=readthedocs&logoColor=white)](https://dx.doi.org/10.2139/ssrn.6759126)

</div>

---

<div align="center">

### Building in public. Contributing with intent. Engineering for the AI era.

</div>
