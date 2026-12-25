<!-- Header -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <img alt="Haoran Tu (Willa1m) — Data Science @ Boston University '26" src="./assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3200&pause=1400&color=F5C26B&center=true&vCenter=true&width=640&height=40&lines=Data+Scientist+%C2%B7+ML+Engineer;Building+reproducible+on-chain+data+pipelines;Turning+messy+data+into+decisions;From+dexterous-hand+debugging+to+3D+web+viewers">
    <img alt="Data Scientist · ML Engineer — Building reproducible on-chain data pipelines — Turning messy data into decisions — From dexterous-hand debugging to 3D web viewers" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3200&pause=1400&color=B45309&center=true&vCenter=true&width=640&height=40&lines=Data+Scientist+%C2%B7+ML+Engineer;Building+reproducible+on-chain+data+pipelines;Turning+messy+data+into+decisions;From+dexterous-hand+debugging+to+3D+web+viewers">
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/haoran-tu-22501432a"><img alt="LinkedIn: Haoran Tu" src="https://img.shields.io/badge/LinkedIn-Haoran%20Tu-12324A?style=for-the-badge&logo=linkedin&logoColor=F5C26B&labelColor=0B1F33"></a>
  <a href="mailto:haorantu@bu.edu"><img alt="Email: haorantu@bu.edu" src="https://img.shields.io/badge/Email-haorantu%40bu.edu-12324A?style=for-the-badge&labelColor=0B1F33"></a>
  <img alt="Location: Boston, MA" src="https://img.shields.io/badge/Location-Boston%2C%20MA-12324A?style=for-the-badge&logo=googlemaps&logoColor=F5C26B&labelColor=0B1F33">
  <img alt="Status: Open to Work" src="https://img.shields.io/badge/Status-Open%20to%20Work-F5C26B?style=for-the-badge&labelColor=0B1F33">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/divider-dark.svg">
  <img alt="Section divider" src="./assets/divider-light.svg" width="100%">
</picture>

## 01 · About

I'm Haoran, a Data Science graduate from Boston University (B.S., minor in Business Administration & Management, finished in three years).
I build things end to end — data pipelines, ML models, and the interfaces people use to read the results — and I prefer work that can be reproduced and checked.

- **Looking for** — Applied AI / ML Engineering · Embodied AI & Robotics · Data / Analytics Engineering · entry-level Software Engineering
- **Working on** — [PoolAtlas](https://poolatlas.live/), a bilingual dashboard for reviewing daily V3 liquidity decisions against holding the same assets
- **Based in** — Boston, MA
- **Off hours** — Trumpet, Grade 10 (Shanghai Conservatory of Music) · HiMCM Second Prize

<details>
<summary>🇨🇳 中文简介</summary>
<br>

你好，我是涂皓然。波士顿大学数据科学理学学士，辅修工商管理，用三年读完了学位。

我习惯把一件事从数据一路做到界面：数据管道、模型，以及让人看懂结果的前端。我也更偏爱能复现、能校验的做法，数字要经得起回查。

最近做过的事：在 BU Spark! 为借款人权益组织分析马萨诸塞州法院的医疗信贷催收记录；为一个 3D 建筑重建平台开发前端；在达闼机器人协助灵巧手团队做动作调试和硬件验证。

- 求职方向：AI 应用与机器学习工程、具身智能与机器人、数据分析与分析工程、初级软件工程
- 正在做：[PoolAtlas](https://poolatlas.live/)，每天筛选 V3 流动性池，分别追踪历史回放与上线后发布的判断，并与原样持币比较
- 现居：波士顿
- 课余：上海音乐学院小号十级；HiMCM 数学建模竞赛二等奖

</details>

## Featured project · PoolAtlas

**Would providing liquidity have beaten holding the same assets?** I built [PoolAtlas](https://poolatlas.live/) to answer that question pool by pool. The daily ranking shows where recent fees covered volatility losses, where the rule would stay out and where data is missing.

[![PoolAtlas daily leaderboard with the decision date, data coverage and replay label](./assets/entries/ranking.png)](https://poolatlas.live/#/rank)

*Historical replay · 24 December 2026. The rule signaled “open” for 12 pools and “stay out” for 56. One pool had insufficient data. The default remains “stay out” until live outcomes meet the validation criteria.*

[Explore the ranking](https://poolatlas.live/#/rank) · [Review outcomes](https://poolatlas.live/#/back) · [Compare four ranges](https://poolatlas.live/#/calc) · [Check data freshness](https://poolatlas.live/#/overview)

**How I separate replay from live decisions**

I built a Python and PostgreSQL pipeline that checks on-chain observations, archives daily decisions and serves a verified release to a bilingual React dashboard. A reconstructed decision stays in the replay history. Only a decision published on time can enter the live record.

[![Four steps from pool observations to a published decision, separating historical replay from live results](./assets/entries/daily.png)](./assets/entries/daily.png)

[Download the interactive guide](https://github.com/Willa1m/Willa1m/raw/refs/heads/main/assets/entries/daily.html) and open it in a browser to explore each step.

<details>
<summary>Product walkthrough · 产品演示</summary>

先看每天哪些池子的手续费覆盖了波动损失，再打开计算器比较四档区间。历史回放和上线后按时发布的判断分开统计。仓位跟踪会拆分手续费、币价变化、无常损失与 Gas，方便核对和原样持币相比差了多少。

[![PoolAtlas walkthrough introducing pools, ranges and trading fees](./assets/entries/poolatlas-intro.gif)](https://poolatlas.live/)

</details>

**Earlier model study.** Across 503 pool-days in a four-week holdout, my earlier model beat a fixed-width strategy by 0.55 percentage points but trailed holding the assets. That finding led me to keep the holding comparison visible. I also checked settlement calculations against a manual ledger for two real positions. The daily rule has its own separate record.

## 02 · Toolkit

<table>
<tr>
<td width="130"><b>Languages</b></td>
<td>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Crust%2Cjs%2Cbash%2Cr&theme=dark">
  <img alt="Python, Rust, JavaScript, Bash, R" src="https://skillicons.dev/icons?i=py,rust,js,bash,r&theme=light">
</picture>
<br>
<img alt="SQL" src="https://img.shields.io/badge/SQL-0B1F33?style=flat-square">
</td>
</tr>
<tr>
<td><b>ML &amp; Data</b></td>
<td>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=pytorch%2Csklearn&theme=dark">
  <img alt="PyTorch, scikit-learn" src="https://skillicons.dev/icons?i=pytorch,sklearn&theme=light">
</picture>
<br>
<img alt="Hugging Face Diffusers" src="https://img.shields.io/badge/HF%20Diffusers-0B1F33?style=flat-square&logo=huggingface&logoColor=F5C26B">
<img alt="Pandas" src="https://img.shields.io/badge/Pandas-0B1F33?style=flat-square&logo=pandas&logoColor=F5C26B">
<img alt="NumPy" src="https://img.shields.io/badge/NumPy-0B1F33?style=flat-square&logo=numpy&logoColor=F5C26B">
<img alt="EfficientNet" src="https://img.shields.io/badge/EfficientNet-0B1F33?style=flat-square">
<img alt="Nerfstudio" src="https://img.shields.io/badge/Nerfstudio-0B1F33?style=flat-square">
<img alt="COLMAP" src="https://img.shields.io/badge/COLMAP-0B1F33?style=flat-square">
</td>
</tr>
<tr>
<td><b>Web</b></td>
<td>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=react%2Cthreejs%2Cflask%2Cfastapi&theme=dark">
  <img alt="React, Three.js, Flask, FastAPI" src="https://skillicons.dev/icons?i=react,threejs,flask,fastapi&theme=light">
</picture>
<br>
<img alt="REST APIs" src="https://img.shields.io/badge/REST%20APIs-0B1F33?style=flat-square">
<img alt="WebSockets" src="https://img.shields.io/badge/WebSockets-0B1F33?style=flat-square">
</td>
</tr>
<tr>
<td><b>Infra</b></td>
<td>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=docker%2Cnginx%2Credis%2Cmysql%2Cmongodb%2Cgit%2Clinux&theme=dark">
  <img alt="Docker, Nginx, Redis, MySQL, MongoDB, Git, Linux" src="https://skillicons.dev/icons?i=docker,nginx,redis,mysql,mongodb,git,linux&theme=light">
</picture>
<br>
<img alt="Docker Compose" src="https://img.shields.io/badge/Docker%20Compose-0B1F33?style=flat-square&logo=docker&logoColor=F5C26B">
<img alt="HPC and SGE batch scheduling" src="https://img.shields.io/badge/HPC%20%2F%20SGE-0B1F33?style=flat-square">
<img alt="CAN bus debugging" src="https://img.shields.io/badge/CAN%20bus-0B1F33?style=flat-square">
</td>
</tr>
</table>

## 03 · Lab Entries

<sub>Each entry: the question I started from, and what the repository can actually show.</sub>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Willa1m/3d-reconstruction-showcase"><img src="./assets/entries/3d-orbit.gif" width="100%" alt="Orbiting a reconstructed heritage-building point cloud in the platform's browser viewer"></a>
<sub><b>ENTRY 01</b> · frontend · 3D · DS 549 × BU Spark!</sub>
<h4><a href="https://github.com/Willa1m/3d-reconstruction-showcase">AI-Driven 3D Architectural Reconstruction</a></h4>
<b>Question</b> — Can someone with no 3D skills turn photos of a ruined building into a model in the browser?<br>
<b>Evidence</b> — front-end walkthrough GIFs · grade A · I built the front end; a teammate built the back end
<br><br>
<code>React</code> <code>Three.js</code> <code>WebSockets</code> <code>Nerfstudio</code>
<br>
<sub>从照片重建历史建筑 3D 模型的网页平台：我负责全部前端</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/Willa1m/ds542-deep-learning"><img src="./assets/entries/ds542-ddpm.png" width="100%" alt="Ten 64×64 cartoon animals generated by my DDPM from fixed random seeds"></a>
<sub><b>ENTRY 02</b> · deep learning · DS 542</sub>
<h4><a href="https://github.com/Willa1m/ds542-deep-learning">Deep Learning: Transformer · CNN · Diffusion</a></h4>
<b>Question</b> — Can I train a Transformer, a CNN and a diffusion model end to end on a shared GPU cluster?<br>
<b>Evidence</b> — 99.2–100% exact match · 90.88% val. accuracy · fixed-seed DDPM samples (results only)
<br><br>
<code>PyTorch</code> <code>Transformer</code> <code>EfficientNet-B0</code> <code>DDPM</code>
<br>
<sub>从零训练 Transformer、迁移学习 EfficientNet、DDPM 扩散模型（只展示结果）</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub><b>ENTRY 03</b> · data engineering · on-chain</sub>
<h4><a href="https://github.com/Willa1m/BSC_PancakeSwap_monitoring_Demo">PancakeSwap V3 LP Monitor</a></h4>
<b>Question</b> — How do you collect LP data that survives restarts and can be checked against the chain?<br>
<b>Evidence</b> — 9/9 tests · backfill and chain-vs-DB verify endpoints · <i>work in progress</i>
<br><br>
<code>FastAPI</code> <code>web3.py</code> <code>SQLAlchemy</code> <code>Decimal math</code>
<br>
<sub>BSC 链上流动性仓位监控：断点续采、唯一约束去重、手续费核算（开发中）</sub>
</td>
<td width="50%" valign="top">
<sub><b>ENTRY 04</b> · backend · infra · internship</sub>
<h4><a href="https://github.com/Willa1m/crypto-monitoring-plus">Crypto Monitoring Plus</a></h4>
<b>Question</b> — How should a price dashboard behave when its cache goes down?<br>
<b>Evidence</b> — fallback path in <code>crypto_web_app.py</code> · Compose health checks
<br><br>
<code>Flask</code> <code>Redis → MySQL</code> <code>Nginx</code> <code>Compose</code>
<br>
<sub>实习期间的行情监控原型：多粒度存储、缓存回退、容器化编排</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<sub><b>ENTRY 05</b> · machine learning · DS 340</sub>
<h4><a href="https://github.com/Willa1m/DS340_Finalproject">EUR/USD Forecasting with News Sentiment</a></h4>
<b>Question</b> — Does daily news sentiment help an LSTM forecast EUR/USD?<br>
<b>Evidence</b> — not shown: no price-only baseline and one week of data; the README has a written retrospective
<br><br>
<code>PyTorch</code> <code>LSTM</code> <code>VADER</code> <code>3-source scraper</code>
<br>
<sub>双人课程项目：LSTM 结合新闻情感预测汇率，并如实复盘结论的局限</sub>
</td>
<td width="50%" valign="top">
<sub><b>ENTRY 06</b> · full stack · documents</sub>
<h4><a href="https://github.com/Willa1m/What_Format">What Format</a></h4>
<b>Question</b> — How far can plain rules go in parsing resume sections?<br>
<b>Evidence</b> — rule set in <code>smart_classifier.py</code> · accuracy not measured yet
<br><br>
<code>FastAPI</code> <code>PDF/DOCX</code> <code>Three.js</code> <code>i18n</code>
<br>
<sub>简历与求职信格式整理工具：规则式分段识别，中英双语前端</sub>
</td>
</tr>
</table>

**More entries** — [Game Platform Graph Analysis](https://github.com/Willa1m/Game-Platform-Graph-Analysis-Rust-) (Rust · petgraph · DS 210) · [AutoBattle Engine](https://github.com/Willa1m/AutoBattle_Game) (Python · 63 tests)

## 04 · Field Log

| Role | What I did |
|---|---|
| **Data Analyst (team)**<br>BU Spark! × MassMutual × Protect Borrowers<br><sub>2026 Spring · Boston</sub> | Filtered ~3.7M Massachusetts court records to ~31K Synchrony-related and ~1K CareCredit / medical-credit candidates with SQL and regex; visualized judgment amounts and court-level concentration. |
| **Software Development Intern**<br>PowSell Technology<br><sub>2025 Summer · Shenzhen</sub> | Built a BTC/ETH price-monitoring prototype with AI-assisted development under a project lead: Flask REST API, Redis cache with DB fallback, Docker Compose. |
| **Intern, Robots & Devices HW**<br>CloudMinds Robotics<br><sub>2024 Summer · Shenzhen</sub> | Motion debugging and hardware validation for a 6-DoF dexterous hand over CAN bus; traced a power fault from the current readings returned by the protocol. |

## 05 · Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-glaze-dark.svg">
  <img alt="3D isometric contribution calendar with language and activity breakdown" src="./profile-3d-contrib/profile-glaze-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Willa1m/Willa1m/output/github-snake-dark.svg">
  <img alt="Contribution graph animated as a snake eating the contribution cells" src="https://raw.githubusercontent.com/Willa1m/Willa1m/output/github-snake.svg" width="100%">
</picture>

<p align="center"><sub>End of notebook · Thanks for reading. Reliable systems, honest numbers.</sub></p>
<p align="center"><sub><i>Profile layout and workflows built with AI assistance (Claude Code).</i></sub></p>

<!-- Footer -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
  <img alt="Footer wave" src="./assets/footer-light.svg" width="100%">
</picture>
