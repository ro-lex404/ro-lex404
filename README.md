## Hi, I'm Rohan

CS undergrad in Bengaluru (DSCE, class of 2027). I mostly build AI systems, backends, and data pipelines, and I'm still figuring out what holds up outside of a demo.

<p>
  <a href="https://rohan-alex-bimal-portfolio.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.kaggle.com/rohanalexbimal"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <a href="https://www.linkedin.com/in/rohan-alex-bimal/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  <a href="https://mail.google.com/mail/?view=cm&to=rohanalex135%40gmail.com&su=Hello%20Rohan&body=Hi%20Rohan%2C%0A"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

### A few things about how I work

- I try to handle simple tasks in plain code before calling a model. In [`support-agent`](https://github.com/ro-lex404/support-agent), things like calendar checks, resume parsing, and scraping run directly in Python without LangChain. The local `Qwen-0.8B` model is only used when reasoning is actually needed, running at 10–15 tok/s on a 2 GB Lenovo Tab M10 HD.
- I like having an evaluation set before tuning anything. [`Hiver-Assignment`](https://github.com/ro-lex404/Hiver-Assignment) has a 200-sample golden set that compares baselines directly (24.0% → 67.0% → 76.5% intent accuracy, 1.9 ms average latency).
- I leave rough drafts and failed runs up instead of cleaning everything out. [`gemma-swe`](https://github.com/ro-lex404/gemma-swe) keeps the LoRA notes, windowed scripts, and adapter registry from working under a 1-submission-per-day cap.
- On backend projects I like mixing simple tools where they fit. [`reconciler`](https://github.com/ro-lex404/reconciler) pairs `pgvector` RAG with `DuckDB` SQL via LangGraph, with concurrency stress tests and Docker deployment.

---

### What I've been working on lately

Not everything here is on my resume yet.

<table>
  <thead>
    <tr>
      <th align="left">Repo</th>
      <th align="left">What it is</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><a href="https://github.com/ro-lex404/FogMode-AWSWinterHacks"><code>FogMode-AWSWinterHacks</code></a></td>
      <td>Checks if winter fog will break Indian Railways connections, with IRCTC SMS parsing and Open-Meteo visibility data. <a href="https://main.d2ewjrwre20kc6.amplifyapp.com/">Live app</a> · <a href="https://www.youtube.com/watch?v=ox_i6DzNzsM">Demo video</a></td>
    </tr>
    <tr>
      <td><a href="https://github.com/ro-lex404/enveda-casmi-2026-kaggle"><code>enveda-casmi-2026-kaggle</code></a></td>
      <td>Kaggle notebooks for molecule identification from mass spectra, from the CV harness through <code>v1</code>–<code>v4a</code> and training logs.</td>
    </tr>
    <tr>
      <td><a href="https://github.com/ro-lex404/FriggaCloud-challenge"><code>FriggaCloud-challenge</code></a></td>
      <td>PulseOps — a MERN incident tracker with <code>SEV1</code>–<code>SEV4</code> status transitions, root-cause timelines, runbooks, and MTTR tracking.</td>
    </tr>
  </tbody>
</table>

---

### Other repos worth a look

- **Cloud & full-stack:** [`AWS-BharatBuilds-JanStream`](https://github.com/ro-lex404/AWS-BharatBuilds-JanStream) (serverless S3 → SQS → Lambda → Bedrock pipeline), [`genomex-synaptix`](https://github.com/ro-lex404/genomex-synaptix) (genomic variant classifier with PyTorch, FastAPI, and Next.js), [`ReflectAI-Journal-App`](https://github.com/ro-lex404/ReflectAI-Journal-App) (TypeScript journal app), [`FloatChat`](https://github.com/ro-lex404/FloatChat) (ARGO ocean data explorer)
- **Vision & mobile:** [`TFLite-Object-Detection-Codelab`](https://github.com/ro-lex404/TFLite-Object-Detection-Codelab) (offline Kotlin Android app for Indian currency detection), [`ToothNumbering`](https://github.com/ro-lex404/ToothNumbering) (YOLOv11 dental tooth numbering)
- **Smaller stuff:** [`link-or-lie`](https://github.com/ro-lex404/link-or-lie) (phishing checker and spot-the-phish game), [`tracert-tool`](https://github.com/ro-lex404/tracert-tool) (JS traceroute visualizer), [`CalculatorJS`](https://github.com/ro-lex404/CalculatorJS) (one of my early HTML/CSS/JS projects — still keeping it up)

---

### Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![vLLM](https://img.shields.io/badge/vLLM-1F2937?style=flat-square&logo=vllm&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![YOLOv11](https://img.shields.io/badge/YOLOv11-111F68?style=flat-square&logo=ultralytics&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

<p align="center">
  <em>"If you want to go fast, go alone. If you want to go far, go together."</em>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=ro-lex404&style=flat-square&color=7C3AED&label=Profile+Views" alt="Profile Views" />
</p>
