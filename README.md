<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./light.svg">
    <img alt="Sena Şaylığ GitHub Profile Hero" src="./dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://sena-saylig-portfolyo.vercel.app"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  &nbsp;
  <a href="https://www.linkedin.com/in/sena-%C5%9Fayl%C4%B1%C4%9F-349459316/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  &nbsp;
  <a href="mailto:senasaylig@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  &nbsp;
  <a href="https://github.com/Senasylg"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

### 👩🏼‍💻 About Me

> **Industrial and Computer Engineer:** I work in the fields of software development, data science, artificial intelligence, optimization, and industrial digitalization.

* 🌐 **Portfolio**: [sena-saylig-portfolyo.vercel.app](https://sena-saylig-portfolyo.vercel.app)
* 📍 **Location**: Nilüfer, Bursa, Türkiye
* 🎯 **Core Focus**: Data Science, Machine Learning, Artificial Intelligence, Optimization, Quantum Computing, Industrial Digitalization & Simulation.
* 💡 **Vision**: Bridging industrial engineering methodologies with modern software architectures to build intelligent, data-driven engineering systems.

---

### 🎓 Education

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/B.S.-Industrial%20Engineering-06B6D4?style=for-the-badge&labelColor=0F172A" alt="Industrial Engineering, B.S." />
      <p><b>Balıkesir University</b> &nbsp;·&nbsp; <code>2022 – 2026</code> &nbsp;·&nbsp; <code>GPA 3.70 / 4.00</code></p>
      <p><b>Focus</b><br />Operations Research · Optimization · Supply Chain Management · Decision Analysis · Simulation</p>
    </td>
    <td width="50%" valign="top">
      <img src="https://img.shields.io/badge/Double%20Major-Computer%20Engineering-8B5CF6?style=for-the-badge&labelColor=0F172A" alt="Computer Engineering, Double Major" />
      <p><b>Balıkesir University</b> &nbsp;·&nbsp; <code>2023 – 2027</code></p>
      <p><b>Focus</b><br />Software Engineering · Data Structures &amp; Algorithms · Artificial Intelligence · Machine Learning · Database Systems · Data Science</p>
    </td>
  </tr>
</table>

---

### 🏆 Achievements & Honors

* 🥇 **SSB Quantum Algorithm Competition — 1st Place in Türkiye, Banking Category** — **Team Lead** of **Quad-State Collapse**, the four-member team that took first place in the national quantum computing competition organized by the Presidency of Defence Industries (SSB) of the Republic of Türkiye. The team advanced through the online examination and preliminary elimination to the two-day final hackathon on IBM quantum infrastructure at Teknopark İstanbul, where it solved an ATM cash flow optimization problem: a multi-ATM routing and replenishment model that maximizes total service utility under a route-time limit, formulated for quantum solution with QAOA/VQE in Qiskit on IBM hardware.
* 🎓 **Department Top Student** — Industrial Engineering, Balıkesir University (Class of 2026)
* 📜 **TÜBİTAK 2209-A Research Grant** — National research funding awarded for the undergraduate thesis project detailed below
* 🎤 **ICAME 2026 Conference Paper** — Paper No. 192 presented at the 4th International Conference on Applied Mathematics in Engineering (Cunda / Ayvalık, September 2026); presentation certificate received

---

### 💼 Professional Experience

#### 🖥️ Procux AI & Technology — *Research Industrial Engineer*

> **Period:** `Oct 2026 – Present` · **Unit:** R&D, Ege Teknopark, İzmir · **Program:** TÜBİTAK 1501

> *An Ege Teknopark company developing AI software and B2B commerce platforms — seven products on a shared technology core, among them an agent-based virtual management platform and a work-order system where critical actions stop for human approval. Procux AI & Technology Inc. is the group's international arm.*

* **Scope & Contributions:** R&D on the group's AI platform.
* **Technologies:** Python, Artificial Intelligence, Agent-Based Systems, and Operations Research.

#### 🏛️ Ziraat Technology — *Artificial Intelligence Applications Intern*

> **Period:** `Aug 2026 – Sep 2026` · **Unit:** AI Applications, Istanbul Financial Center · **Program:** Short-Term Internship Program (Software Internship-II)

* **Scope & Contributions:** Completed an eight-task applied AI program in the AI Applications Unit, spanning LLM research, prompt engineering, embedding-based classification, retrieval-augmented generation, and natural-language-to-SQL systems. Every task was delivered as a working system with its own objective test set and measured accuracy.
* **Featured Projects:**

  * 🌟 **Database Chat Assistant (Text-to-SQL):** Built an end-to-end assistant that converts natural-language questions into executable SQL, validates them, runs them read-only, and answers back in natural language. Eight modules over a six-step pipeline with error-correction retries; auto-generated data dictionary with Turkish synonyms and business rules for schema linking. **93.3% accuracy on a 75-question benchmark** (result-data comparison, not SQL text matching), 100% query executability. A two-layer defense — AST-level SQL parsing plus a read-only database connection — passed **29/29 security scenarios**, including a prompt-injection attempt the model itself fell for.
  * 🌟 **Message Classification & Unit Routing System:** Prompt-engineered pipeline that classifies customer messages and assigns sub-category, responsible unit, and urgency level through a four-step decision chain. **99.19% category accuracy and 91.57% exact-match** over a 123-message test set. Unit definitions are kept as data, so adding a new unit requires no code change. Delivered with a Gradio interface for single and batch analysis.
  * 🌟 **Embedding-Based Classification:** Implemented the same task without an LLM, using cosine similarity in a shared embedding space, then benchmarked the two approaches head-to-head on identical data — 86.75% accuracy at **3 API calls instead of 123**, quantifying the cost/accuracy trade-off between generative and vector-based methods.
  * 🌟 **RAG-Based Course Assistant:** Document-grounded question-answering system over 184 pages chunked into 874 segments. Compared three chunking strategies before selecting recursive splitting; grounded the model strictly in retrieved context and surfaced every source with its similarity score for traceability.
  * 🌟 **Autonomous Credit Allocation Analyst (AI Agents):** Decision-support system for commercial loan applications, pairing a deterministic scoring engine (LightGBM + isotonic calibration + SHAP explanations + policy rules) with a five-agent CrewAI team that interprets the score and drafts a reasoned allocation report. Agents can never produce numbers — an auditor agent checks every claim against the engine. **AUC 0.940** with a **43% improvement in Brier score** over the raw model, validated against a logistic-regression baseline with bootstrap comparison, plus fairness analysis and role-based access control.
* **Technologies:** Python, OpenAI API, Prompt Engineering, RAG, Embeddings, Chroma, CrewAI, LightGBM, SHAP, Gradio, Streamlit, FastAPI, Flask, SQL, and sqlglot.

#### 🥛 Eker Süt Ürünleri — *Software Intern*

> **Period:** `Jul 2026 – Aug 2026` · **Unit:** Information Technology, Bursa Headquarters · **Program:** Summer Internship Program (Software Internship-I)

* **Scope & Contributions:** System analysis, software development, database design, process digitalization, and decision-support solutions.
* **Featured Projects:**

  * 🌟 **Demand Automation System:** Built a digital demand management system for product demand collection, tracking, and operational workflows, combining a permission-controlled Flask API with a Spring AI decision-support service and a RAG integration.
  * 🌟 **Fleet & Route Management System:** Developed a distribution management dashboard for fleet tracking, route planning, and delivery operations across multiple distribution regions.
  * 🌟 **AI-Powered Archive System:** Built a searchable digital archive for receipts and business documents using OCR, enabling structured storage, retrieval, and AI-assisted document analysis.
* **Technologies:** Python, Flask, Spring AI, Gemini, OCR, RAG, and SQL.

#### 🥤 Coca-Cola İçecek — *Production Intern*

> **Period:** `Jul 2025 – Sep 2025` · **Unit:** Production, Bursa Plant · **Program:** Summer Internship Program

* 🌟 **Featured Project:** Digitalization of Water Recovery Systems.
* **Project Description:** Contributed to the water recovery digitalization project from field analysis through system design and project presentations. Worked on-site to understand the existing process, supported the transition to digital meters, and contributed to the design of monitoring screens and Grafana dashboards.
* **Project Activities:** Field Analysis, Process Analysis, System & Dashboard Design, Data Monitoring, Project Meetings, and Presentations.
* **Technologies:** AWS, Grafana, Digital Metering, and Data Monitoring.
* 🛡️ **Occupational Health & Safety Project:** Prepared and presented an RFID-based Emergency Assembly Point project focused on improving personnel tracking and emergency assembly processes, using UHF RFID tags for real-time headcount.

#### 🚗 Beyçelik Gestamp Automotive — *Production Intern*

> **Period:** `Jul 2024` · **Unit:** Press Production, Teknosab Plant · **Program:** Summer Internship Program

* **Scope & Contributions:** Gained hands-on experience across production, quality, logistics, R&D, and process engineering, while analyzing manufacturing workflows and shop-floor operations.
* **Manufacturing Experience:** Observed diverse manufacturing processes, material transformation methods, press operations, machining workflows, process parameters, and quality control practices.
* 🌟 **Key Achievement:** Developed an Excel VBA macro to automate the preparation of production-planning ladder diagrams, reducing repetitive manual work and improving planning efficiency and consistency.

---

### 💡 Featured Projects

#### 🌟 TÜBİTAK 2209-A University Students Research Projects Support Program

> **Project Title:** *Rich, Green & Security-Focused Vehicle Routing for ATM Cash Distribution*
> **Project Type:** Academic Research & Development Project
> **Academic Advisor:** *Prof. Dr. İbrahim Küçükkoç*

> **Project Description:** Developed a multi-objective rich vehicle routing model for ATM cash distribution in Balıkesir, considering operational costs, carbon emissions, and security risks. The project focuses on optimizing cash distribution routes while accounting for heterogeneous vehicles, ATM demand, vehicle capacity, and security constraints. An interactive decision-support program was developed to apply the model and evaluate different operational scenarios.

> **Methodologies:** Mixed-Integer Linear Programming (MILP), Multi-Objective Optimization, Epsilon-Constraint Method, Rich & Green Vehicle Routing Problem, Heterogeneous Fleet Routing, NSGA-II, MTZ Subtour Elimination, and Pareto Analysis.

> **Technologies:** Python, Gurobi, pymoo (NSGA-II), Streamlit, Folium, and ReportLab.

> **Key Output:** The program lets a planner compare alternative routing solutions and weigh the trade-offs between the three objectives, scenario by scenario.

> **Selected Results:** Formulated all three objectives in a single model without weighted aggregation. A 12-ATM instance solves in under 20 seconds and a full Pareto scan completes within a five-minute budget; nine policy scenarios (cost-, emission- and security-focused, electric fleet, traffic, carbon tax, fast service, fleet sizing) were solved and compared. Model correctness was verified against a hand-enumerated solution — identical route with a 0.5% cost gap. Key finding: route risk can be cut by **15% for only a 3.5% cost increase**, turning an operational intuition into a number a manager can decide on.

> **📢 Conference Presentation:** Presented as a paper at **ICAME 2026 — The 4th International Conference on Applied Mathematics in Engineering** (Cunda / Ayvalık, 3 September 2026) under the title *“Rich, Green and Security-Focused Route Optimization”* (Paper No. 192). Presentation certificate received. The study is being extended into a journal article.

#### 🤖 AI & Natural Language Processing (NLP)

* **Turkish Sentiment & YouTube Comment Analysis:** Sentiment detection and text mining on user comments using Python and NLP pipelines.
* **Machine Learning Benchmarking:** Comparative analysis of classification, regression, and clustering algorithms built in Python.

#### 🚛 Operations Research & Optimization

* **Cargo Distribution with Genetic Algorithms:** Metaheuristic approach to vehicle routing and logistics planning — a separate coursework study from the exact MILP model above.
* **Production & Inventory Simulation:** Process modeling and efficiency optimization using Arena Simulation and Vensim.

---

### 🔬 Research Interests

* **Operations Research & Mathematical Optimization**
* **Artificial Intelligence & Machine Learning**
* **Decision Support Systems**
* **Vehicle Routing & Sustainable Logistics**
* **Industrial Digitalization & Smart Manufacturing**
* **Simulation & Data-Driven Engineering**
* **Large Language Model Applications & Text-to-SQL**
* **Retrieval-Augmented Generation & Multi-Agent Systems**
* **Quantum Computing & Quantum Optimization**

---

### 🛠 Technical Skills & Tools

| Category                                | Tools & Technologies                                                      |
| :-------------------------------------- | :------------------------------------------------------------------------ |
| **💻 Programming & Development**        | `Python` `C#` `HTML5` `CSS3` `JavaScript` `TypeScript` `React` `SQL` `Excel VBA` |
| **🗄️ Databases & Data**                | `MS SQL Server` `MySQL` `SQLite`                                          |
| **🤖 Data Science & Machine Learning**  | `Pandas` `NumPy` `Scikit-learn` `XGBoost` `Matplotlib` `Plotly` `Seaborn` |
| **⚛️ Quantum & High-Performance Computing** | `Qiskit` `IBM Quantum` `TRUBA (National HPC)`                       |
| **🧠 AI & LLM Engineering**             | `OpenAI API` `Prompt Engineering` `RAG` `Embeddings` `Chroma` `CrewAI` `LightGBM` `SHAP` `Gradio` |
| **📐 Optimization**                     | `Gurobi Optimizer` `pymoo / NSGA-II`                                      |
| **📈 Statistical Analysis & Quality**   | `Minitab` `SPSS`                                                          |
| **🤖 Simulation & System Modeling**     | `Arena Rockwell Simulation` `FlexSim` `Vensim`                            |
| **🏭 CAD, CAM & Manufacturing**         | `CATIA` `AutoCAD` `SOLIDWORKS`                                            |
| **🔌 Electronics & Embedded Systems**   | `Arduino` `Tinkercad` `Proteus` `MATLAB Simulink`                         |
| **🌐 Networking**                       | `Cisco Packet Tracer`                                                     |
| **☁️ Cloud, Monitoring & Applications** | `AWS` `Grafana` `Streamlit` `FastAPI` `Flask` `Folium`                    |
| **🏢 Enterprise & Business Systems**    | `SAP` `QDMS`                                                              |
| **📋 Productivity & Documentation**     | `Notion` `Microsoft Office`                                               |
| **🔧 Version Control & Collaboration**  | `Git` `GitHub`                                                            |

----

<p align="center">
  <i>✨ Thanks for visiting my GitHub profile! Feel free to explore my repositories or get in touch. ✨</i>
</p>
