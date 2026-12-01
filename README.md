# 🤖 Brandon Matias | Aspiring AI Developer

**Student at Houston City College**

I am an aspiring developer currently studying **Artificial Intelligence and Robotics**. My focus is on building practical, end-to-end intelligent systems—ranging from deep learning architectures, agentic RAG assistants, and predictive analytics platforms to autonomous robots that can see, listen, and navigate the physical world.

I enjoy taking what I learn in the classroom and turning it into real-world applications, whether that's training diffusion and CNN models, deploying full-stack Streamlit tools with explainable machine learning, engineering fraud-detection companions for seniors, or programming a 12-DOF robot dog on a Raspberry Pi 5. I believe in steady, logical progress and am always looking for new ways to sharpen my engineering skills.

-----

### 🛠️ Technical Focus & Tools

| Category | Areas of Interest & Tools |
| :--- | :--- |
| **Languages** | Python (3.10+), SQL (SQLite), Unix/Linux CLI & SSH |
| **Current Studies** | Deep Learning & Generative AI (U-Net Diffusion Models, CNNs), Agentic AI & RAG Systems, Robot Operating Systems & Embedded Robotics, Predictive Modeling & Explainable AI (XAI), Natural Language Processing (NLP), Computer Vision |
| **AI, ML & Data Stack** | PyTorch, Torchvision, Einops, XGBoost, Scikit-Learn, SHAP, Pandas, NumPy, FAISS, OpenCV, Google Teachable Machine |
| **Agentic & LLM Frameworks** | LangChain (`AgentExecutor`, ReAct), OpenAI API (`gpt-4o-mini`), Google Gemini API, Ollama (`Gemma 3`), Tavily Search API, BeautifulSoup, Regex |
| **Robotics & Hardware** | Raspberry Pi 5, SunFounder PiDog V2 (`pidog`, `robot-hat`, `vilib`), 12-DOF Servo Kinematics, SH3001 IMU, Ultrasonic & Dual-Touch Sensors, Speech Recognition & TTS (`edge-tts`) |
| **Development & Deployment** | GitHub (Version Control), Streamlit & Streamlit Community Cloud, DVC (Data Version Control), SQLite, ReportLab, Altair, Matplotlib, Replit |
| **Project Areas** | AI Automation, Agentic & RAG Systems, Applied Robotics & Edge AI, Predictive Modeling & Spatial Analytics, Computer Vision & Generative Staging, Data Extraction & Fraud Detection |

-----

### 📂 My AI Course Portfolio

*This repository serves as a central hub for my academic projects at HCC. Each link below leads to a specific repository where I share my code and what I learned during the process.*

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

#### 🧠 [Deep Learning: Neural Architectures & Generative AI](https://github.com/BrandonLee-98/ITAI-2376-Deep-Learning)

**What's Inside:**
* **Conditional Diffusion Image Generator (Midterm):** Built a PyTorch U-Net diffusion model (`1.6M` trainable parameters) trained on Fashion-MNIST (`28x28` grayscale, 10 clothing classes) with sinusoidal timestep embeddings and class conditioning to synthesize images from Gaussian noise over 100 reverse denoising steps. Implemented the forward noise schedule, reverse denoising loop, and bicubic-interpolated noise progression visualizations.
* **CNN Image Classifier — *The CNN Eagle*:** Trained and deployed an interactive binary image classification model ([Live Teachable Machine Demo](https://teachablemachine.withgoogle.com/models/-4NXx_mH6/)) to distinguish *Eagle* vs. *Non-Eagle* imagery (`50` epochs, batch size `16`, learning rate `0.001`), demonstrating convolutional feature extraction, pooling, backpropagation, and real-world applications in medical imaging and autonomous driving.
* **Capstone Application — *ScamGuard AI*:** Engineered an accessible Streamlit and LangChain tool-calling agent (`gpt-4o-mini`) for senior fraud protection, integrating regex PII guardrails, intent routing, a 4-tier weighted risk scoring engine, live FTC/AARP threat search (Tavily API with offline JSON fallback), and adaptive practice simulations.

**Technical Stack:**
* **Deep Learning & Modeling:** PyTorch, Torchvision, Einops, U-Net Diffusion Architectures, Convolutional Neural Networks (CNNs), Google Teachable Machine.
* **Agentic & App Frameworks:** LangChain (`AgentExecutor`), OpenAI API (`gpt-4o-mini`), Tavily Search API, Streamlit, Matplotlib.
---
#### 🤖 [Robot Operating Systems & Platform (*SunFounder PiDog V2*)](https://github.com/BrandonLee-98/ITAI-2374-Robot-Operating-Systems)

**What's Inside:**
* **Autonomous Hallway Navigation — *WatchDog Patrol*:** Engineered a priority-ordered sensor-fusion patrol system (`pidog_patrol.py`) for a 12-DOF SunFounder PiDog V2 on Raspberry Pi 5, combining OpenCV `5×5` ArUco marker navigation, ultrasonic wall-centering (`75°` head scans), dynamic obstacle bypass (`48 cm` stopping threshold), face-aimed photo alerts, and structured CSV telemetry (`events.csv`) validated across **30 logged hallway runs**.
* **Interactive Vision & Game AI — *PiDog Cup Game*:** Built an interactive shell-game system where PiDog visually tracks a target ball beneath shuffled cups using `vilib` and OpenCV computer vision, coordinates smooth pan/tilt head tracking, and announces its final guess through choreographed servo gestures, RGB light cues, and audio feedback.
* **12 Hands-On Robotics Labs:** Completed end-to-end robotics engineering from Raspberry Pi 5 hardware/Robot HAT configuration and $60^{\circ}$ servo calibration through gait/balance refinement, OpenCV face tracking, multi-sensor fusion, speech processing, and local/cloud LLM agent behavior (`Ollama` + `Gemma 3`).

**Technical Stack:**
* **Robotics & Hardware Control:** Python, SunFounder `pidog`, `robot-hat`, `vilib`, 12-DOF Servo Kinematics, SH3001 IMU, Ultrasonic & Dual-Touch Sensors.
* **Computer Vision, Edge AI & Telemetry:** OpenCV (ArUco Markers, Haar Cascades, Color/Object Tracking), `Ollama` (`Gemma 3`), Speech Recognition / TTS, CSV Telemetry Analytics.
---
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

#### 📰 [Natural Language Processing Collection](https://github.com/BrandonLee-98/Brandon-Matias-NLP-ITAI2373)

**What's Inside:**

* **Capstone Project:** *NewsBot Intelligence System 2.0* — A production-ready intelligence platform featuring zero-shot classification, abstractive summarization, multilingual translation pipelines, and an interactive QA chatbot. 
* **Core Labs:** Practical implementations of advanced NLP concepts, including Latent Dirichlet Allocation (LDA) for topic discovery, Named Entity Recognition (NER), and Sentiment Evolution tracking.
* **Techniques:** Hands-on experience with transformer-based models (Hugging Face), cross-lingual analysis workflows, statistical topic clustering, and designing modular, service-oriented system architectures.
* **Project Goal:** Demonstrating the evolution from foundational text processing scripts to engineering scalable, automated AI applications deployed through interactive web dashboards.
---

#### 🌐 [AI Applications: Industry Orchestration](https://github.com/BrandonLee-98/Brandon-Matias-AI-Applications-ITAI2372)

**What's Inside:**
* **Strategic Proposals:** Includes original frameworks like the *"Digital Moses"* protocol for V2X traffic orchestration and *"The Civic Mind,"* an AGI-based approach to equitable municipal resource management.
* **Predictive Maintenance:** A deep dive into Industrial IoT (IIoT) featuring the *Acoustic-Neural Quality Guard (ANQG)*, a system designed to "listen" for micro-cracks in manufacturing welds.
* **Ethics & Governance:** Extensive analysis of algorithmic bias in healthcare datasets, the "Black Box" problem in diagnostic CNNs, and the implementation of Explainable AI (XAI).
* **Cross-Industry Research:** Case studies covering Deep Reinforcement Learning in autonomous vehicles, fraud detection in fintech, and computer vision for cashierless retail.

**Technical Stack:**
* **Core:** Python (TensorFlow, Pandas), SQL, Deep Reinforcement Learning (DRL).
* **Architecture:** IoT/IIoT, 5G V2X Communication, Blockchain Integrity, and Edge Computing.
---
#### 👁️ [Computer Vision: Visual Systems](https://github.com/BrandonLee-98/Brandon-Matias-ComputerVision-ITAI1378)

Intelligent Virtual Staging through Dual-Pass Computer Vision and Generative AI Synthesis

The CV Virtual Staging project is an automated, high-fidelity pipeline designed to bridge the "Vacancy Gap" in real estate. It preserves architectural integrity while synthesizing professional furniture to help buyers visualize spatial layouts.

GitHub: [Final Project Repository](https://github.com/BrandonLee-98/CV-Project-Virtual-Staging)

**Key Achievement:** Achieved 92.5% classification accuracy and a 9.6/10 structural integrity score.
**Technical Stack:**
* **Computer Vision:** YOLO-World (Zero-Shot) for identifying architectural "anchors" like windows and doors.
* **Generative Engine:** SeeDream 4.5 diffusion transformer architecture optimized for interior design.
* **Inference Speed:** Delivers high-resolution photorealistic staging in under 15 seconds.
* **Reliability:** Features a 100% uptime architecture with automated fallback to OpenAI's image API.


-----

### 🚀 Other Learning Projects

  * **Real Estate AI Tools:** Exploring how to use AI to help with property descriptions and data.
  * **Budgeting App:** A project focused on using code to simplify grocery planning and meal costs.
  * **Daily Affirmations:** Building a digital version of my affirmation book to learn more about mobile widgets.

-----

### 📫 Let's Connect!
I am always looking to learn from others in the AI community. Feel free to reach out if you have questions about my projects or just want to talk shop about robotics and automation.

* **Email:** [bmatias98@outlook.com](mailto:bmatias98@outlook.com)
* **LinkedIn:** [linkedin.com/in/brandonmatias](https://www.linkedin.com/in/brandonmatias)
