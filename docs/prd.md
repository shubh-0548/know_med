# Product Requirements Document — KnowMed
### Working Name: **KnowMed**
*Version: v0.3 | August 2026 | Strategic Pivot: High-Impact Micro-Domains → Biomedical AI Research Infrastructure*

---

## 📌 Version Changelog: v0.2 → v0.3

> **What was in v0.2:**
> v0.2 positioned KnowMed as a broad multi-protocol interaction search engine for general health-conscious consumers (e.g. asking about creatine + intermittent fasting + sleep supplements), relying on generic B2C subscriptions and broad API integrations.
>
> **What Changed in v0.3:**
> v0.3 executes a deliberate **Niche-First Beachhead Strategy**. Instead of boiling the ocean of general wellness, KnowMed targets specific, high-urgency, low-competition micro-domains where user pain is immediate, willingness-to-pay is proven, and existing LLMs fail:
> 1. **Beachhead Micro-Domain 1: GLP-1 & Clinical Weight Loss Retention Layer** (Solving the 50% 6-month patient churn caused by unmitigated nausea, sarcopenic muscle loss, and fatigue).
> 2. **Beachhead Micro-Domain 2: Elite Sports & Endurance Protocol Stacking** (Optimizing recovery, electrolyte kinetics, and anti-catabolic signaling under extreme physical stress).
> 3. **The Long-Term Expansion:** Once the graph schema, extraction pipeline, deterministic GraphRAG, and validator loops are proven and monetized in these beachheads, KnowMed scales outward to become the **Universal Grounded Knowledge & Protocol Infrastructure Layer for Upcoming AI Research Models & Next-Gen Biomedical LLMs**.

---

## 📝 Description: What is it?

KnowMed is a **Clinical Protocol Intelligence & Deterministic GraphRAG Platform**.

It translates complex scientific literature, clinical trials, and structured pharmacological databases into an interconnected, cited knowledge graph that models **what happens when health interventions, medications, and lifestyle protocols interact**.

### The Strategic Two-Horizon Model

```
┌────────────────────────────────────────────────────────────────────────┐
│                        HORIZON 1: THE BEACHHEADS                       │
│    High-Pain, Low-Competition Micro-Domains with Immediate Revenue     │
│  - GLP-1 Adherence & Side-Effect Protocols (Semaglutide, Tirzepatide)  │
│  - Sports Performance & Recovery Protocols (Combat, Endurance)         │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │  Proven Graph Engine,
                                    │  Validated Subgraphs,
                                    │  API Data Pipelines
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                   HORIZON 2: AI RESEARCH INFRASTRUCTURE                │
│    The Grounded Knowledge Layer for Next-Gen Biomedical & Health AI    │
│  - Plug-and-play Deterministic GraphRAG for Clinical AI Models         │
│  - Auditable, Zero-Hallucination Medical Knowledge Graph for Research  │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 🔧 Problem: What problem is this solving?

### 1. The Micro-Domain Crisis (GLP-1 Telehealth & Sports Performance)
* **The GLP-1 Retention Cliff:** Telehealth platforms (Noom, Ro, Hims, Calibrate) prescribe GLP-1s at record volume, but lose **50% of patients within 6 months**. Patients suffer from severe nausea, lethargy, and up to **38% lean muscle loss**.
* **The App Bottleneck:** Companion apps rely on generic LLM chatbots that default to *"I am an AI, consult your doctor."* Patients feel abandoned and cancel ($3,500+ LTV lost per user).
* **The Sports Performance Void:** Athletes stack supplements, training regimens, and hydration protocols based on hearsay because no system models compound biochemical interactions under fatigue and caloric deficits.

### 2. The Macro Problem in Biomedical AI Research
* **The Hallucination Barrier:** Foundation LLMs hallucinate biomedical pathways, drug-supplement interactions, and molecular consequences.
* **Lack of Grounded Knowledge Infrastructure:** Next-generation health AI models require structured, relationship-mapped, citation-grounded subgraphs to perform safe multi-step reasoning.

---

## 🎯 Target Micro-Domains (Phase 1 & 2 Focus)

| Domain | Target Buyer / User | Core Interventions Modeled | Primary Value Metric |
|---|---|---|---|
| **1. GLP-1 Weight-Loss Companion Apps** | Product Managers at Telehealth & Weight Loss Platforms (Noom, Ro, Hims, Calibrate, Lifesum) | Semaglutide, Tirzepatide, Protein Pacing, 5-HT3 Gut Modulation, Micronutrient Electrolytes | Churn reduction (+25% to +35% 6-month retention) |
| **2. Sports & Athletic Performance** | Performance Coaches, Combat/Endurance Athletes, Sports Nutrition Apps | Creatine, Electrolyte Kinetics, Hypoxic Stress, Amino Acid Stacking, Anti-Catabolic Signaling | Recovery velocity, lean mass preservation |
| **3. Biomedical AI Research Models (Horizon 2)** | AI Health Tech Startups, Medical Foundation Model Labs | Multi-protocol interaction subgraphs, verified clinical trials, primary PubMed/DrugBank nodes | Zero-hallucination factual grounding |

---

## 🏆 Success Metrics

### Horizon 1 Metrics (Beachhead Validation)
1. **API Latency:** Deterministic graph traversal in `<100ms`.
2. **Clinical Citation Accuracy:** 100% of returned protocols link to verified primary literature (PMCID, PubMed, ClinicalTrials.gov, DrugBank).
3. **PM Validation Signal:** 5+ Product Managers in digital health / companion apps validating the API schema.
4. **Adherence Lift:** In pilot testing, protocol interventions show a measurable reduction in patient symptom-driven churn.

### Horizon 2 Metrics (Infrastructure Scale)
1. **Graph Scale:** 50,000+ validated interaction edges across pharmacology, endocrinology, sports physiology, and nutrition.
2. **Model Grounding Benchmarks:** Substantially outperform raw LLM baselines on multi-step clinical reasoning benchmarks (MedQA, interaction safety).
3. **API Integration:** Adopted by external clinical AI models as their primary GraphRAG knowledge store.

---

## 🔬 Core Product Architecture (The Knowledge Graph Layer)

### 1. Schema Hierarchy
* **Nodes:**
  * `Protocol` (Drug, Supplement, Lifestyle, Exercise Intervention, Dosage, Timing)
  * `BiologicalMechanism` (Target receptor, Enzyme, Pathway, e.g. *mTOR, AMPK, 5-HT3 vagal receptor, Gastric Motility*)
  * `Outcome` (Symptom mitigation, Hypertrophy, Lean mass retention, Adherence)
  * `EvidenceSource` (PMCID, DOI, Clinical Trial ID, Evidence Grade Level 1A–4)
* **Typed Edges:**
  * `SingleProtocolEdge`: `[Protocol] --(activates / modulates)--> [Mechanism] --(results in)--> [Outcome]`
  * `InteractionEdge`: `[Protocol A] + [Protocol B] --(synergizes_with / mitigates / antagonizes)--> [Combined Mechanism] --> [Combined Outcome]`

### 2. Why GraphRAG Beats Standard RAG
* Standard RAG retrieves fragmented text chunks that fail when answering multi-hop compound questions.
* KnowMed's **GraphRAG traverses the pre-validated subgraph first**, assembling complete mechanistic pathways and citations before generating deterministic, clinically safe output.

---

## 🗺️ Product Roadmap

* **Phase 1: Beachhead Problem Validation & Web Interface** *(Complete)* — PM-focused landing page, interactive sandbox, and non-accusatory value framing.
* **Phase 2: Micro-Domain Graph Bounding & Structured DB Import** — Ingestion of DrugBank, PubChem, and GLP-1/Sports clinical datasets into PostgreSQL + pgvector.
* **Phase 3: Multi-Protocol Interaction Engine & Validator Pipeline** — LLM-assisted extraction of compound interactions reviewed by medical validators.
* **Phase 4: API Release & Digital Health Integration** — FastAPI endpoints deployed for companion app and sports tech beta partners.
* **Phase 5: Scaling to Universal Biomedical AI Infrastructure** — Expanding graph coverage to serve as the grounding layer for next-generation medical research models.
