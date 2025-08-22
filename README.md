# Pragmatic AI: Email Categorizer Demo

A hands-on **Pragmatic AI** example that classifies incoming emails into categories such as **Billing**, **Technical Issue**, **Feedback**, and **Spam** by **combining simple keyword rules** with a **zero-shot transformer model** (`facebook/bart-large-mnli`). The notebook also **visualizes results** using Plotly.

> **Pragmatic AI ≠ a tool** — it’s an approach: use *existing, reliable AI components* and *lightweight rules* to deliver value quickly, instead of training heavy models from scratch.

---

## 🚀 Overview

This notebook demonstrates a real-world pattern:
- Start with **clear business categories** (e.g., Billing, Technical Issue, Feedback, Spam).
- Apply **keyword rules** for high-precision, easy wins.
- Fall back to an **NLP model** for the ambiguous cases using **zero-shot classification** (no training data required).
- **Visualize** category distribution to spot trends at a glance.

### Why this matters (Business Justification)
- **Faster response times**: Route emails to the right team instantly.
- **Lower support costs**: Automate triage; agents focus on solving, not sorting.
- **Better customer experience**: Urgent/negative messages can be prioritized.
- **No labeled dataset needed**: Start **today**—iterate as real data arrives.

---

## 👥 Who Benefits

- **Startups & SMBs**: Get automated support triage without a data science team.
- **Support/Operations Teams**: Auto-tag tickets and measure volumes per issue.
- **Product Managers**: Understand user pain-points through category dashboards.
- **Educators/Students**: Learn a pragmatic blueprint you can reuse in many domains.

---

## 🏗️ Architecture (Pragmatic AI Design)

```mermaid
flowchart LR
    A[Incoming Emails] --> B[Preprocess Text]
    B --> C{Keyword Rules}
    B --> D{Zero-shot Classifier<br/>facebook/bart-large-mnli}
    C --> E[Category Scores]
    D --> E
    E --> F[Final Category Decision]
    F --> G[Store/Export Tags]
    G --> H[Visualization (Plotly)]
```

**Pattern:** Prefer **rules** when they’re obvious and cheap; use **pre-trained models** for gray areas. Combine both for robust, quick value — that’s **Pragmatic AI**.

---

## 🧪 What’s Inside the Notebook

- Headings found: `Pragmatic AI Email Categorizer Demo` → Steps for install, imports, rules, categorization, testing, and visualization.
- Functions:
  - `apply_keyword_rules(text)` – returns rule-based scores/tags.
  - `categorize_email(text)` – blends rules with model to pick a final category.
- Categories used: **Billing**, **Technical Issue**, **Feedback**, **Spam**
- Model: **Zero-shot classification** via **`facebook/bart-large-mnli`**
- Charts: **Bar** and **Pie** charts (Plotly) for category distribution
- Sample emails: 8 example messages for quick testing

> These details were extracted automatically from the notebook to make this README accurate to your code.

---

## 🧭 Traditional AI vs Pragmatic (Practical) AI

| Topic | Traditional AI | Pragmatic (Practical) AI |
|---|---|---|
| Getting Started | Requires labeled dataset and model training | Uses **pre-trained models** + **simple rules** |
| Time & Cost | Weeks/months; infra & expertise needed | **Hours/days**; minimal infra |
| Flexibility | Retraining needed for new labels | Add a label to the **categories list**; zero‑shot adapts |
| Risk | High (data quality, drift, maintenance) | Lower; start small, iterate |
| Goal | Model performance metrics | **Business outcomes** (accuracy *enough* to unlock value) |

---

## 🛠️ Installation & Requirements

> Tested with Python 3.10+

```bash
# Recommended: create a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install core libraries
pip install transformers plotly

# (Optional) If you want Jupyter locally
pip install notebook ipykernel
python -m ipykernel install --user --name pragmatic-ai-email
```

The notebook will auto-download the Hugging Face model `facebook/bart-large-mnli` on first run.

> **Note:** Internet access is required the first time to fetch the model weights.

---

## ▶️ How to Run

1. **Clone** this repository:
   ```bash
   git clone https://github.com/naghmastechworld/pragmatic_ai.git
   cd pragmatic_ai
   ```
2. (Optional) Create & activate a **virtual environment** (see above).
3. **Launch Jupyter** and open the notebook:
   ```bash
   jupyter notebook email_categorizer_notebook.ipynb
   ```
4. **Run all cells** (Kernel → Run All). The notebook will:
   - Load the zero-shot model
   - Apply keyword rules
   - Categorize sample emails
   - Render bar and pie charts of results

---

## ⚙️ Configure for Your Requirements

- **Change Categories**: Edit the `categories = [...]` list to your business labels.
- **Tune Rules**: Update `apply_keyword_rules` with new keywords/phrases per category.
- **Decision Strategy**: In `categorize_email`, adjust how you blend rule scores and model confidence (e.g., thresholds, tie-breakers).
- **Integrate**: Replace the sample email list with your email/ticket source (Gmail API, Helpdesk export, CSV, or database).

### Example: Using Your Own Data (CSV)

```python
import pandas as pd
df = pd.read_csv("support_emails.csv")  # columns: id, subject, body
df["text"] = df["subject"].fillna('') + " " + df["body"].fillna('')
df["category"] = df["text"].apply(categorize_email)
df.to_csv("categorized_emails.csv", index=False)
```

---

## 📈 Interpreting the Charts

- **Bar Chart** — how many emails per category (workload/staffing signals).
- **Pie Chart** — overall distribution (share of each issue type).
- Use these to **prioritize** fixes, documentation, or staffing for high-volume categories.

---

## 🔐 Privacy, Ethics & Limitations

- Do not send PII-sensitive content to third-party APIs unless approved.
- Zero-shot models can **misclassify** domain-specific terms. Keep **rules** fresh.
- Start small, **measure accuracy**, and iterate (human-in-the-loop helps).

---

## 📦 Folder Structure (suggested)

```
pragmatic_ai/
├─ email_categorizer_notebook.ipynb
├─ data/
│  └─ sample_emails.csv (optional)
├─ src/
│  └─ email_categorizer.py (optional: move functions here)
├─ README.md
└─ requirements.txt
```

Minimal `requirements.txt`:
```
transformers
plotly
```

---

## 🙏 Acknowledgements

- **Hugging Face Transformers** – zero-shot pipeline using `facebook/bart-large-mnli`.
- **Plotly** – interactive charts for quick insights.

---

## 📣 Attribution

- Educational example by **Naghma’s Tech World** (YouTube).  

## 📣 License

- This project is open-source under the MIT License. See [LICENSE](LICENSE) for details. 


----

*Last updated: 2025-08-22*
