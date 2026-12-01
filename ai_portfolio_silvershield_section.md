#### 🛡️ [Data Science for AI: Interactive Scam Detection Companion (*SilverShield*)](https://github.com/BrandonLee-98/ITAI-2377-Data-Science)

**What's Inside:**
- **Final Project — *SilverShield*:** Built a Retrieval-Augmented Generation (RAG) and feature-engineered interactive safety companion in Google Colab designed to help older adults recognize and avoid modern financial fraud, spoofed alerts, and phishing scams.
- **Data Preprocessing & Feature Engineering Pipeline:** Built a 150-record labeled dataset and 4-stage preprocessing pipeline (missing-value imputation raising completeness from 95.17% to 100.0%, BeautifulSoup HTML sanitization, typo normalization, inline Regex PII scrubbing at 100% compliance, categorical encoding, and numerical scaling), alongside 6 domain-specific features achieving a **1.00 5-fold cross-validated F1 score**.
- **Grounded FAISS RAG & Two-Way Adaptive Training:** Indexed verified FTC Scam Alerts and AARP Fraud Watch registries into an in-memory `FAISS` (`IndexFlatIP`) vector store using `all-MiniLM-L6-v2` embeddings (**100.0% top-1 retrieval accuracy** vs. **74.0%** keyword-only baseline), paired with an interactive `ipywidgets` simulator that dynamically scales difficulty both upward and downward based on user pass/fail streaks.
- **Safety & Ethical Guardrails:** Implemented an upstream emergency escalation override (immediately halting chat on active-loss phrases to display FTC, AARP, bank, and 911 hotlines), `google-genai` (`gemini-2.5-flash`) synthesis with deterministic offline fallback, and a Yes/No user feedback logger.

**Technical Stack:**
- **Data Science & Vector Search:** Python 3.10+, Pandas, NumPy, Scikit-learn (`RandomForestClassifier`, `StandardScaler`, `MinMaxScaler`), FAISS (`faiss-cpu`), SentenceTransformers (`all-MiniLM-L6-v2`), BeautifulSoup4, Regex, Matplotlib, Seaborn.
- **GenAI, Interface & Runtime:** Google Gemini API (`google-genai` / `gemini-2.5-flash`), Deterministic Offline Fallback, Google Colab, `ipywidgets`.
---
