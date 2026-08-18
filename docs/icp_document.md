# Ideal Customer Profile (ICP) & Stakeholder Document — KnowMed
*Version: v0.3 | August 2026 | Strategic Pivot: High-Impact Micro-Domains → Biomedical AI Research Infrastructure*

---

## 📌 Version Changelog: v0.2 → v0.3

> **What was in v0.2:**
> v0.2 defined broad consumer "Protocol Stackers" (gym-goers and bio-hackers stacking supplements) alongside generic B2B health integrators, which diluted go-to-market focus across too many low-urgency use cases.
>
> **What Changed in v0.3:**
> v0.3 anchors the ICP around specific, high-urgency **Micro-Domain Product Decision Makers** where customer churn represents direct six-to-seven-figure revenue loss:
> 1. **Primary B2B ICP:** Product Managers & Clinical Experience Leads at GLP-1 Telehealth & Companion Apps (facing 50% 6-month patient drop-off).
> 2. **Secondary B2B ICP:** Product Leads at Performance Sports & Athletic Nutrition Apps (where high-intent athletes demand precise multi-protocol stacking guidance).
> 3. **Horizon 2 ICP:** AI Researchers & Engineering Teams building Medical Foundation Models who need auditable, hallucination-free GraphRAG knowledge infrastructure.

---

## 🎯 Primary ICP 1: The Telehealth & GLP-1 Companion App Product Manager

### Who They Are
* **Job Titles:** Lead Product Manager (Retention & Engagement), VP of Clinical Product, Head of AI Experience.
* **Target Companies:** Telehealth prescription platforms, companion apps, and digital weight-loss programs (e.g., Noom, Ro, Hims & Hers, Calibrate, WeightWatchers Clinic, Lifesum, GLP AI).
* **Their Metrics / OKRs:** 6-Month Retention Rate, 30-Day Churn, Subscriber Lifetime Value (LTV), Dose Titration Adherence.

### The Pain Point
* Their platform prescribes GLP-1 medications at massive scale ($200–$300/month subscriptions).
* Within weeks 3–6, patients experience debilitating side effects: acute post-meal nausea, extreme fatigue, and sarcopenic muscle loss (up to 38% of total weight lost).
* When patients log symptoms in the app, standard AI chatbots default to *"I am an AI, please consult your doctor"*, leaving patients feeling stranded.
* **The Business Impact:** 50% of patients quit within 6 months, losing $3,500+ in annual LTV per churned user.

### What KnowMed Gives Them
* A single API call (`/v1/protocols/resolve`) that returns clinically validated, cited rescue protocols in `<100ms`.
* Pre-built protocols for GLP-1 muscle preservation (mTOR activation + protein pacing), nausea mitigation (portion timing + 5-HT3 antagonism), and fatigue recovery (hydration + sublingual B12).
* 100% primary research citations that satisfy internal clinical compliance and FDA non-device Clinical Decision Support guidelines.

---

## 🎯 Secondary ICP 2: The Sports Performance & Fitness Tech Product Lead

### Who They Are
* **Job Titles:** Head of Product, Sports Nutrition Lead, Performance Experience Director.
* **Target Companies:** Athletic tracking apps, combat sports platforms, endurance coaching software, smart wearable ecosystems (e.g., Whoop, Oura, TrainingPeaks, MyFitnessPal, specialized athletic coaching apps).
* **Their Metrics / OKRs:** Daily Active Engagement, Pro Tier Conversion, User Performance Outcomes.

### The Pain Point
* Serious athletes and endurance performers combine 4–8 protocols simultaneously (creatine, electrolyte sodium loading, cold plunges, caloric deficits, sleep restriction).
* Users constantly ask: *"Will cold exposure blunt my hypertrophy after lifting? Does fasting negate my creatine timing? How do I prevent muscle breakdown during a fight weight-cut?"*
* No fitness app can answer compound interaction questions without guessing or hallucinating.

### What KnowMed Gives Them
* Deterministic interaction graphs modeling synergistic and antagonistic exercise-nutrition-supplement combinations.
* Instant evidence grades (Level 1A clinical trials vs. observational data) delivered straight into their coaching UI.

---

## 🔬 Horizon 2 ICP: The Biomedical AI Researcher & Health AI Engineer

### Who They Are
* **Job Titles:** AI Research Scientist, ML Engineer (Healthcare & Life Sciences), Applied AI Lead.
* **Target Companies:** Healthtech AI labs, biomedical research institutions, next-generation clinical LLM developers.
* **Their Metrics / OKRs:** Factuality Benchmarks, Hallucination Reduction, Clinical Safety Compliance.

### The Pain Point
* Foundation LLMs struggle with multi-hop biological reasoning and invent non-existent drug/nutrient mechanisms.
* Building a structured, curated, multi-relational medical knowledge graph in-house takes 2+ years of clinical content engineering.

### What KnowMed Gives Them
* A production-ready, vector-indexed GraphRAG infrastructure layer.
* Plug-and-play access to pre-validated biological subgraphs (nodes, typed edges, and source citations) that ground foundation models at inference time.

---

## 🛠️ Internal Stakeholder: The Builder (Max)

### Profile & Operating Constraints
* **Role:** Solo Product Architect & Engineer.
* **Execution Strategy:** Micro-domain focus first $\rightarrow$ Validate demand with PMs $\rightarrow$ Lock schema $\rightarrow$ Automate structured import $\rightarrow$ Expand into universal research infrastructure.
* **North Star:** Build an indispensable, monetizable protocol intelligence API with compound value as AI research infrastructure.

---

## 🩺 Internal Stakeholder: The Validator (Medical Reviewer)

### Role & Workflow
* **Profile:** Medical researcher, clinical pharmacologist, or sports physiologist.
* **Workflow:** Reviews synthesized multi-protocol interactions via a streamlined web dashboard, approving or flagging evidence citations in seconds rather than hand-crafting raw data.
