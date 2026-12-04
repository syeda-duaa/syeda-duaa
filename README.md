# Syeda Dua Bukhari

<p>
  <a href="https://syeda-duaa.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-syeda--duaa.github.io-0f766e?style=flat-square&logo=astro&logoColor=white"></a>
  <a href="https://huggingface.co/Aimysky"><img alt="Hugging Face" src="https://img.shields.io/badge/hugging%20face-Aimysky-ffd21e?style=flat-square&logo=huggingface&logoColor=black"></a>
  <a href="https://www.linkedin.com/in/syeda-duaa-bukhari-783911352/"><img alt="LinkedIn" src="https://img.shields.io/badge/linkedin-syeda--duaa--bukhari-0a66c2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:syedaduaabukhari@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-syedaduaabukhari%40gmail.com-ea4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

**Final-year B.Sc. Artificial Intelligence student** at Gomal University, D.I. Khan, Pakistan. I build ML systems and I audit my own numbers.

Most of my work starts with a result that looks too good. The fraud model at 0.52 AUC-PR only got there after I found the leakage bugs inflating it. That habit — check the split, check the metric, check it again — is the thing I actually want to be hired for.

```text
currently   writing my first manuscript — NLP, evasive-answer detection       [in progress]
looking     ML internships and junior roles — remote or Pakistan-based
finishing   B.Sc. Artificial Intelligence, 2027
```

---

## How I work

```mermaid
flowchart LR
  Q[Question] --> B[Build the baseline]
  B --> M[Check the metric<br/>does it measure the thing]
  M --> D{Result looks<br/>too good}
  D -->|yes| L[Look for leakage]
  L --> B
  D -->|no| S[Ship it,<br/>with the limitation written down]
  S --> W[Link every number<br/>to its source file]

  style M fill:#0f766e,color:#fff
  style S fill:#0f766e,color:#fff
```

Every number on my portfolio links to the file that produced it. No orphan metrics.

---

## ML work

### [fraud-detection](https://github.com/syeda-duaa/fraud-detection)

IEEE-CIS fraud classifier. Time-based validation split, cost-based threshold selection, SHAP explainability, containerized serving API.

> AUC-PR **0.2538 → 0.5216** after tracing a metric/early-stopping mismatch that had been stopping training at round 1.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="LightGBM" src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square&logo=lightgbm&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
</p>

### [guardher-pakistan](https://github.com/syeda-duaa/guardher-pakistan)

Route-safety scoring for women commuters. Random Forest over 11 engineered safety features, three candidate routes ranked per trip, per-route risk breakdown, rule-based fallback if the model is absent.

> Ships with a disclaimer and a rule-based fallback, because a safety tool that fails closed beats one that fails silently.

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="Folium" src="https://img.shields.io/badge/Folium-77B829?style=flat-square&logo=folium&logoColor=white">
</p>

Six public models on **[Hugging Face](https://huggingface.co/Aimysky)**.

---

## Small tools

Kept public because they show the progression. Each has one thing it does properly and one limitation written down.

| Repo | What it is | What's honest about it |
|---|---|---|
| [simple-password-generator](https://github.com/syeda-duaa/simple-password-generator-using-python) | CLI password generator | Uses `secrets`, not `random` |
| [voice-assistant](https://github.com/syeda-duaa/voice-assistant-in-python) | Desktop speech assistant | Keyword matching, not intent detection |
| [chatroom](https://github.com/syeda-duaa/chatroom-using-python) | Flask + Socket.IO room | No auth, no persistence |
| [weather-app](https://github.com/syeda-duaa/weather--detection-simple) | Client-side weather | Rebuilt on Open-Meteo to drop the exposed API key |

Live tools: **[syeda-duaa.github.io/tools](https://syeda-duaa.github.io/tools/)** — weather lookup and password generator run in the browser.

---

## Toolkit

<table>
<tr>
<td><strong>ML</strong></td>
<td>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white">
  <img alt="LightGBM" src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square&logo=lightgbm&logoColor=white">
  <img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white">
  <img alt="NumPy" src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white">
  <img alt="SHAP" src="https://img.shields.io/badge/SHAP-8A2BE2?style=flat-square">
</td>
</tr>
<tr>
<td><strong>Ship</strong></td>
<td>
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img alt="Streamlit" src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
</td>
</tr>
<tr>
<td><strong>Also</strong></td>
<td>
  <img alt="CrewAI" src="https://img.shields.io/badge/CrewAI-agents-0f766e?style=flat-square">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white">
  <img alt="pytest" src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white">
</td>
</tr>
</table>

---

<sub>No analytics on my portfolio. No number there without a source behind it.</sub>
