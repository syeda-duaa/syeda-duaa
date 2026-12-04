# Syeda Dua Bukhari

Final-year B.Sc. Artificial Intelligence student at Gomal University, D.I. Khan, Pakistan. I build ML systems and I audit my own numbers.

Most of my work starts with a result that looks too good. The fraud model at 0.52 AUC-PR only got there after I found the leakage bugs inflating it. That habit — check the split, check the metric, check it again — is the thing I actually want to be hired for.

**[Portfolio](https://syeda-duaa.github.io)** · **[Hugging Face](https://huggingface.co/Aimysky)** · **[LinkedIn](https://www.linkedin.com/in/syeda-duaa-bukhari-783911352/)** · syedaduaabukhari@gmail.com

---

### ML work

**[fraud-detection](https://github.com/syeda-duaa/fraud-detection)** — IEEE-CIS fraud classifier. Time-based validation split, cost-based threshold selection, SHAP explainability, containerized serving API.
`LightGBM` `Docker` `FastAPI` `SHAP`
> AUC-PR **0.2538 → 0.5216** after tracing a metric/early-stopping mismatch that had been stopping training at round 1.

**[guardher-pakistan](https://github.com/syeda-duaa/guardher-pakistan)** — Route-safety scoring for women commuters. Random Forest over 11 engineered safety features, three candidate routes ranked per trip, per-route risk breakdown, rule-based fallback if the model is absent.
`Streamlit` `scikit-learn` `Folium`
> Ships with a disclaimer and a rule-based fallback, because a safety tool that fails closed beats one that fails silently.

Six public models on **[Hugging Face](https://huggingface.co/Aimysky)**.

### Small tools

Quick utilities, kept public because they show the progression.

| Repo | What it is |
|---|---|
| [simple-password-generator](https://github.com/syeda-duaa/simple-password-generator-using-python) | CLI password generator. Uses `secrets`, not `random`. Entropy report included. |
| [voice-assistant](https://github.com/syeda-duaa/voice-assistant-in-python) | Desktop voice assistant — speech recognition, TTS, keyword dispatch |
| [chatroom](https://github.com/syeda-duaa/chatroom-using-python) | Flask + Socket.IO chat room. Broadcast, join/leave events, input limits |
| [weather-app](https://github.com/syeda-duaa/weather--detection-simple) | Client-side city weather, no build step |

### Toolkit

`Python` · `pandas` · `scikit-learn` · `LightGBM` · `SHAP` · `FastAPI` · `Flask` · `Docker` · `pytest` · `Git` · `Streamlit` · `CrewAI` · `REST APIs`

---

### Now

- Writing my first manuscript — NLP, evasive-answer detection in Reddit Q&A threads. **In progress.**
- Looking for **ML internships and junior roles** — remote or Pakistan-based.
- Graduating 2027.

<sub>Everything on my portfolio links to its source. No number appears there without a file behind it.</sub>
