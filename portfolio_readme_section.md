#### 🏙️ [AI Capstone: Non-Mortgage Living Expense Estimator (*ZipCost*)](https://github.com/BrandonLee-98/ITAI-2277-AI-Capstone)

**What's Inside:**
* **Production Application — *ZipCost*:** Built and deployed an end-to-end living expense estimation platform ([Final App Repository](https://github.com/BrandonLee-98/living-expense-capstone) | [Live Streamlit App](https://living-expense-capstone.streamlit.app)) covering **279 canonical ZIP codes** across Harris, Fort Bend, and Galveston counties to expose hidden non-mortgage carrying costs (groceries, utilities, HOA dues, MUD water taxes, and mandatory TWIA coastal windstorm surcharges).
* **Multi-Target Predictive Modeling & Clustering:** Engineered a reproducible ETL pipeline consolidating HUD-USPS crosswalks, USDA food tiers, BLS Houston CPI, EIA/TDU utility tariffs, FEMA NFIP flood claims, and Census growth metrics into an indexed SQLite feature store (`living_costs.db`). Segmented ZIP codes via validated $k=4$ clustering (`Silhouette = 0.6670`) and trained a multi-output `XGBoost` regressor predicting five monthly expense targets simultaneously (`$0.30/mo` CV MAE).
* **Spatial Arbitrage & Generative AI Reporting:** Developed a Haversine spatial proximity engine that identifies lower-cost neighboring ZIP codes just miles away, paired with SHAP explainability, 5-year inflation projections, and an OpenAI (`gpt-4o-mini`) + ReportLab executive PDF briefing generator.
* **Full Lifecycle Documentation:** Houses all semester deliverables—including raw/DVC-tracked datasets, exploratory Jupyter notebooks, weekly phase documentation, slide decks, and recorded video demos.

**Technical Stack:**
* **Machine Learning & XAI:** Python, XGBoost (`MultiOutputRegressor`), Scikit-Learn (`ColumnTransformer`, K-Means), SHAP, Pandas, NumPy, DVC.
* **Application, Spatial & GenAI:** Streamlit, SQLite, Altair, OpenAI API (`gpt-4o-mini`), ReportLab, Haversine Spatial Math.
---