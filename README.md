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
        self.stack     = ["Python", "PyTorch", "LangChain", "RAG", "SQL"]
        self.learning  = "self-study"
        self.building  = "agentic systems that survive rate-limits and bad days"

    def philosophy(self):
        return "ship it, document it, then make it better"
```

---

### 🧭 how I got here

I didn't come into this through a CS degree — I came in through building things, breaking them, writing ~900 pages of notes about why they broke, and building them again. That's still how I learn.

---

### 🛠️ what I actually use

<div align="center">

| Area | Tools | Comfort |
|:---:|:---:|:---:|
| Core | Python, SQL (SQLite, SQL Server), Git, pytest | ▰▰▰▰▰ |
| ML / DL | PyTorch, TensorFlow, Scikit-learn | ▰▰▰▰▱ |
| LLM / RAG | LangChain, prompt & context engineering | ▰▰▰▱▱ |
| Infra (learning now) | Linux (Ubuntu), Docker, CI/CD | ▰▰▱▱▱ |
| Interfaces | Flet (desktop GUI), FastAPI | ▰▰▰▰▱ |

</div>

---

### 📦 projects (the honest version)

**Public code**

<details open>
<summary><strong>production-tracker</strong> — shop-floor tracking for machine parts, from order to completion</summary>
<br>

A desktop app with a Persian (RTL) interface. Every part has a tree-shaped process plan; an order creates one job per step, each operator records quantities and times at their workstation, and finishing a step unlocks the next one. Three layers (UI → services → SQL), 280+ pytest tests on a real in-memory SQLite database, bilingual docs and a changelog.

`Python` `Flet` `SQLite` `Pytest` `uv`

&nbsp;&nbsp;[repo →](https://github.com/AliAminiCode/production-tracker)
</details>

<details>
<summary><strong>flet-persian-datepicker</strong> — open source, on PyPI</summary>
<br>

Flet's built-in date picker is Gregorian-only, so I built a Jalali (Persian) one with Persian numerals, RTL layout, typed input and keyboard shortcuts, and published it as `persian-datepicker`. It is used in production-tracker.

`Python` `Flet` `Jalali Calendar`

&nbsp;&nbsp;[repo →](https://github.com/AliAminiCode/flet-persian-datepicker)
</details>

<details>
<summary><strong>Spam-Detector</strong> — NLP spam classifier with a real UI</summary>
<br>

Compared 6 classical ML models; SVM won with F1 0.94. Shipped as a desktop app with a standalone offline executable, not just a notebook.

`Python` `Scikit-learn` `NLTK` `Flet` `Pytest`

&nbsp;&nbsp;[repo →](https://github.com/AliAminiCode/Spam-Detector)
</details>

**Private or unfinished** (no public code)

<details>
<summary><strong>Structured RAG & LLM Financial Reporting System</strong> — client project, code proprietary</summary>
<br>

Built for a company to automate financial report generation from SQL Server using structured data retrieval and LLMs — eliminated human error and manual reviews by enriching context windows with clean, deterministic data pipeline instead of vector search. Code and data belong to the client, so it's not public.

`Python` `SQL Server` `LangChain` `LLM` `Context Engineering`
</details>

<details>
<summary><strong>DocForge</strong> — smart Word document generation platform, closed-source (for now)</summary>
<br>

A tool for generating and managing Word document templates without programming — dynamic forms, input validation, and centralized template management. Haven't open-sourced it yet, might change later.

`Python` `Flet` `SQLite` `python-docx`
</details>

<details>
<summary><strong>XAUUSD Algo-Trading Research & Backtesting</strong> — didn't work out, but taught me more than most tutorials would</summary>
<br>

Explored and benchmarked various forecasting approaches for gold price trends (XAUUSD) — ranging from classical statistical models (GARCH, ARIMA) to deep learning architectures (LSTM, CNN1D, Transformers) and tree-based methods (XGBoost, SHAP). Ultimately proved that noisy market dynamics require more than standard architectures — but debugging why it failed taught me more about risk, data quality, and time-series limits than any course could have.

`Python` `Pandas` `Scikit-learn` `TensorFlow` `Time-Series Analysis` `Backtesting`
</details>

---

### 🔭 right now

Leveling up my infra skills — Linux (Ubuntu), Docker, CI/CD (starting with GitHub Actions for my own repos).

---

<div align="center">

[![Telegram](https://img.shields.io/badge/-Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/User_Ali_Amini)
[![Gmail](https://img.shields.io/badge/-Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:aliamini9728@gmail.com)
[![GitHub](https://img.shields.io/badge/-GitHub-201C24?style=flat-square&logo=github&logoColor=white)](https://github.com/AliAminiCode)

</div>
