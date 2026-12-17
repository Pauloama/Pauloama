<p align="right">
  <strong>English</strong> &nbsp;·&nbsp; <a href="./README.pt-BR.md">Português (PT-BR)</a>
</p>

<p align="center">
  <a href="https://pauloama.github.io/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Paulo Amarim — Software & AI Engineer" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://pauloama.github.io/">
    <img src="https://img.shields.io/badge/Portfolio-pauloama.github.io-0B1324?style=flat-square&logo=googlechrome&logoColor=00E5FF&labelColor=050914" alt="Portfolio" />
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/paulo-amarim-dev/">
    <img src="https://img.shields.io/badge/LinkedIn-paulo--amarim--dev-0B1324?style=flat-square&logo=linkedin&logoColor=00E5FF&labelColor=050914" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:omegapaulo70@gmail.com">
    <img src="https://img.shields.io/badge/Email-omegapaulo70%40gmail.com-0B1324?style=flat-square&logo=gmail&logoColor=10B981&labelColor=050914" alt="Email" />
  </a>
</p>

---

### Overview

Research, Development & Innovation (RD&I) Intern at **SIT — SENAI Innovation & Technology (FIEMG)** and Computer Science undergraduate (expected 2028), with prior experience in QA, deployment, and technical support.

My work focuses on **moving AI models out of notebooks and into production software** — from INT8-quantized PyTorch vision models running 100% offline on mobile devices to Clean Architecture `.NET 10` APIs, deterministic NLP pipelines, and full-stack web/mobile systems.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg" />
    <img alt="Core Engineering Pillars" src="./assets/pillars-dark.svg" width="100%" />
  </picture>
</p>

---

### Selected Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>01 · Metal Surface Defect Detection</strong><br/>
      <sub><code>SIT SENAI · Institutional R&amp;D</code> &nbsp;·&nbsp; <a href="https://pauloama.github.io/">Interactive Lab ↗</a></sub>
      <br/><br/>
      End-to-end Computer Vision &amp; Edge AI pipeline for automated metallic surface inspection (dents, corrosion, scratches). Combines <strong>SAM 2</strong> &amp; <strong>OpenCV</strong> isolation, <strong>PyTorch</strong> classification, and <strong>ExecuTorch INT8 quantization</strong> running <strong>100% offline</strong> inside a React Native (Expo) mobile app with real-time camera, SQLite persistence, and PDF/CSV reports.
      <br/><br/>
      <code>Python</code> <code>PyTorch</code> <code>SAM 2</code> <code>ExecuTorch</code> <code>React Native</code> <code>SQLite</code>
    </td>
    <td width="50%" valign="top">
      <strong>02 · <a href="https://github.com/Pauloama/YourFood.AI">YourFood.AI</a></strong><br/>
      <sub><code>Open Source · Full-Stack &amp; NLP</code> &nbsp;·&nbsp; <a href="https://github.com/Pauloama/YourFood.AI">Repository ↗</a></sub>
      <br/><br/>
      Distributed delivery &amp; fintech platform pairing a <strong>.NET 10 Clean Architecture</strong> API (Domain, Application, Infrastructure, Ledger) with a 2-stage deterministic <strong>BERTimbau ABSA</strong> pipeline (12 PT-BR aspects, 37 pytest tests). Includes React web apps, React Native mobile client, and an MLOps Pipeline Console orchestrated via Docker Compose.
      <br/><br/>
      <code>C# / .NET 10</code> <code>Python</code> <code>BERTimbau</code> <code>React</code> <code>React Native</code> <code>Docker</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>03 · <a href="https://github.com/Pauloama/SAM-Training">SAM-Training</a></strong><br/>
      <sub><code>Open Source · AI Fine-Tuning Platform</code> &nbsp;·&nbsp; <a href="https://github.com/Pauloama/SAM-Training">Repository ↗</a></sub>
      <br/><br/>
      Distributed ecosystem for managing image datasets, fine-tuning a prompt-guided <strong>SAM 3</strong> segmentation/classification model in PyTorch, and serving inference asynchronously. Built with a <strong>.NET 10</strong> REST API (Clean Architecture, Repository, Unit of Work), Python worker, React web UI, React Native mobile client, and Docker Compose.
      <br/><br/>
      <code>C# / .NET 10</code> <code>PyTorch</code> <code>SAM 3</code> <code>React</code> <code>React Native</code> <code>Docker</code>
    </td>
    <td width="50%" valign="top">
      <strong>04 · <a href="https://github.com/Pauloama/conflito-agendas">Absence &amp; Schedule Conflict Engine</a></strong><br/>
      <sub><code>SIT SENAI · Production API &amp; Web</code> &nbsp;·&nbsp; <a href="https://github.com/Pauloama/conflito-agendas">Repository ↗</a></sub>
      <br/><br/>
      Full-stack absence management platform preventing scheduling conflicts across critical project staff. Engineered with <strong>ASP.NET Core (.NET 10)</strong>, EF Core, and PostgreSQL featuring an automated Brazilian CLT vacation rules engine, Zero-PII LGPD design, 6 Architecture Decision Records (ADRs), <strong>xUnit</strong> tests, and a React/TypeScript/MUI dashboard.
      <br/><br/>
      <code>.NET 10</code> <code>PostgreSQL</code> <code>React</code> <code>TypeScript</code> <code>xUnit</code> <code>AWS EC2</code>
    </td>
  </tr>
</table>

---

### Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Back-end & Architecture** | `C#` · `.NET 8/10` · `ASP.NET Core Web API` · `Entity Framework Core` · `Clean Architecture` · `SOLID` · `Repository / Unit of Work` · `xUnit` · `JWT Bearer` · `ADRs` |
| **AI, Vision & NLP** | `Python` · `PyTorch` · `ExecuTorch (Edge AI)` · `SAM 2 / 3` · `OpenCV` · `TensorFlow / Keras` · `Hugging Face` · `BERTimbau (ABSA)` · `CNN & Vision Transformers` |
| **Frontend & Mobile** | `React` · `React Native` · `Expo` · `TypeScript` · `Vite` · `Material UI (MUI)` · `Figma` |
| **Data, Cloud & DevOps** | `PostgreSQL` · `SQL Server` · `SQLite` · `Docker Compose` · `AWS` · `Oracle Cloud (OCI)` · `Microsoft Azure` · `Power Automate (RPA)` · `Git / GitHub` · `Jenkins` |

---

### Certifications & Credentials (2026)

- **AI & Data:** Google AI Professional Certificate · Databricks Accredited *Generative AI Fundamentals*, *AI Agent Fundamentals* & *Databricks Fundamentals*
- **Cloud & Governance:** Oracle Cloud Infrastructure (OCI) *Certified AI Foundations Associate* & *Certified Foundations Associate* · AWS *AI Practitioner* & *Cloud Practitioner* Tracks · Magalu Cloud Fundamentos · Certified GRC Professional

---

<p align="center">
  <sub>Explore interactive system demos and full case studies at <a href="https://pauloama.github.io/">pauloama.github.io</a></sub>
</p>
