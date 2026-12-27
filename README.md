<div align="center">

# Ali Amini

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=1200&color=9453E3&center=true&vCenter=true&repeat=true&width=760&height=40&lines=building+things+that+automate+the+boring+parts" alt="Typing Animation" />

<p>
<img src="https://img.shields.io/badge/Public%20Projects-3-9453E3?style=flat-square" alt="Public Projects" />
<img src="https://img.shields.io/badge/Open%20Source%20Libraries-1-9453E3?style=flat-square" alt="Open Source Libraries" />
</p>

</div>

<br>

```python
class AliAmini:
    def __init__(self):
        self.role      = "AI & Automation Developer"
        self.based_in  = "Isfahan, Iran"
        self.stack     = ["Python", "PyTorch", "LangChain", "RAG", "FastAPI", "SQL"]
        self.learning  = "self-study"
        self.building  = "agentic systems that survive rate-limits and bad days"

    def philosophy(self):
        return "ship it, document it, then make it better"
```

---

### 🛠️ what I actually use

<div align="center">

| Area | Tools | Comfort |
|:---:|:---:|:---:|
| Core | Python, SQL (SQLite, SQL Server), Git, pytest | ▰▰▰▰▰ |
| ML / DL | PyTorch, TensorFlow, Scikit-learn | ▰▰▰▰▱ |
| LLM / RAG | LangChain, prompt & context engineering | ▰▰▰▱▱ |
| DevOps | GitHub Actions, PyPI publishing, uv, Ruff, Linux, Docker (learning) | ▰▰▰▱▱ |
| Apps & Architecture | FastAPI, Flet, layered architecture, data modeling, System Design | ▰▰▰▰▱ |

</div>

---

### 📦 projects

**Public code**

<details open>
<summary><strong>production-tracker</strong> — shop-floor tracking for machine parts, from order to completion</summary>
<br>

A desktop app with a Persian (RTL) interface. Every part has a tree-shaped process plan; finishing a step unlocks its child steps inside one database transaction. The same core is also served through a FastAPI HTTP API with login and role-based access (the desktop app calls the core directly for now). 700+ passing tests, CI on Windows, bilingual docs and a changelog.

`Python` `Flet` `FastAPI` `SQLite` `Pytest` `GitHub Actions` `uv`

&nbsp;&nbsp;[repo →](https://github.com/AliAminiCode/production-tracker)
</details>

<details>
<summary><strong>flet-persian-datepicker</strong> — open source, on PyPI</summary>
<br>

Flet's built-in date picker is Gregorian-only, so I built a Jalali (Persian) one with Persian numerals, RTL layout, typed input and keyboard shortcuts, and published it as [`persian-datepicker`](https://pypi.org/project/persian-datepicker/). Version 2.x supports Flet 1.x. CI tests Python 3.10–3.13, and it powers the date picking in production-tracker.

`Python` `Flet` `Pytest` `GitHub Actions` `PyPI`

&nbsp;&nbsp;[repo →](https://github.com/AliAminiCode/flet-persian-datepicker)
</details>

<details>
<summary><strong>Spam-Detector</strong> — NLP spam classifier with a real UI</summary>
<br>

Compared 6 classical ML models; SVM won with **F1 0.956** (mean of 10-fold grouped cross-validation on the SMS Spam Collection, English). Ships with a desktop GUI, a CLI, a standalone offline executable and CI.

`Python` `Scikit-learn` `NLTK` `Flet` `Pytest` `GitHub Actions`

&nbsp;&nbsp;[repo →](https://github.com/AliAminiCode/Spam-Detector)
</details>

**Private and research work** (no public code)

<details>
<summary><strong>Structured RAG & LLM Financial Reporting System</strong> — client project, code proprietary</summary>
<br>

Built for a company to automate financial report generation from SQL Server. It replaced a manual daily review: figures come straight from a deterministic data pipeline (structured retrieval instead of vector search), and the LLM turns them into reports. Code and data belong to the client, so it's not public.

`Python` `SQL Server` `LangChain` `LLM` `Context Engineering`
</details>

<details>
<summary><strong>DocForge</strong> — smart Word document generation platform, closed-source (for now)</summary>
<br>

A tool for generating and managing Word document templates without programming — dynamic forms, input validation, and centralized template management. Haven't open-sourced it yet, might change later.

`Python` `Flet` `SQLite` `python-docx`
</details>

<details>
<summary><strong>XAUUSD Algo-Trading Research & Backtesting</strong> — a research project with an honest result</summary>
<br>

Explored and benchmarked various forecasting approaches for gold price trends (XAUUSD) — ranging from classical statistical models (GARCH, ARIMA) to deep learning architectures (LSTM, CNN1D, Transformers) and tree-based methods (XGBoost, SHAP). The tested architectures were not enough for such a noisy market. Finding out why taught me a lot about risk, data quality and the limits of time-series modelling.

`Python` `Pandas` `Scikit-learn` `TensorFlow` `Time-Series Analysis` `Backtesting`
</details>

---

### 🔭 right now

Deepening my Linux (Ubuntu) and Docker skills, building on the GitHub Actions pipelines already running in my public repos.

---

<div align="center">

[![Telegram](https://img.shields.io/badge/-Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/User_Ali_Amini)
[![Gmail](https://img.shields.io/badge/-Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:aliamini9728@gmail.com)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square)](https://ir.linkedin.com/in/aliaminicode)
[![GitHub](https://img.shields.io/badge/-GitHub-201C24?style=flat-square&logo=github&logoColor=white)](https://github.com/AliAminiCode)

</div>
