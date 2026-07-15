# Product Requirements Document — KnowMed
### Working Name: **KnowMed**
*Template: Lenny Rachitsky's Product 1-Pager | Version: v0.2 | July 2026 — Revised after critical analysis*

---

## 📝 Description: What is it?

KnowMed is a **Health Protocol Intelligence Layer** — a queryable, evidence-linked system that answers two classes of questions no existing product answers well:

1. **Single-protocol:** "What does creatine do, how does it work biologically, and what is the evidence?"
2. **Multi-protocol interaction:** "What happens when I combine creatine + resistance training + sleep deprivation — do they conflict, synergize, or cancel?"

The second question is the actual product. Every other health information source (Examine.com, Huberman Lab, WebMD, ChatGPT) covers individual protocols. No system today models what happens when you stack interventions — which is what every real person actually does.

The system is built on validated scientific relationships structured as:
> **Protocol → Mechanism → Outcome → Source**

And extended with:
> **Protocol A + Protocol B → Interaction Effect → Combined Outcome → Source**

The core experience for the builder is:
> Import structured data → Extend with extracted interactions → Doctor/researcher validates → Queryable as a graph → Pluggable into other products via API.

The core experience for the end user is:
> Ask a real question → Get a structured answer → See the mechanism → See the interaction effects → Trace every claim to a source.

---

## 🔧 Problem: What problem is this solving?

**No system models what happens when health interventions are combined.**

The single-protocol problem is largely solved:
- Examine.com covers 3,000+ supplements with cited evidence
- Huberman Lab covers protocols with mechanism explanations
- PubMed has primary research for any single intervention

The multi-protocol problem is completely unsolved:
- "I'm doing intermittent fasting + resistance training + taking creatine. Does the fasting negate the creatine? Do I time them differently?"
- "I take magnesium glycinate for sleep and do cold exposure in the morning. Are these synergistic or do they interfere?"
- "I'm 47, doing endurance training, and taking vitamin D. What does the evidence say about this combination for my demographic?"

These are the questions real people ask. No single source answers them. The answer requires cross-domain knowledge, interaction modeling, and synthesis — exactly what a knowledge graph enables and what an LLM alone cannot reliably do without grounding.

**The secondary problem:** Every existing AI health tool (ChatGPT, Gemini, Perplexity) will generate a fluent answer to the above questions — with no guarantee it is correct, and no verifiable source. KnowMed's answer is grounded in validated structured knowledge. Every claim traces to a source.

---

## 🔎 Why: How do we know this is real and worth solving?

1. **The multi-protocol gap is confirmed by competitive analysis.** Examine.com (the closest competitor) covers single supplements. Huberman Lab covers single protocols. PrimeKG/SPOKE/Hetionet cover molecular pathways for researchers. Nobody at the consumer level models protocol combinations with cited evidence.

2. **People already combine interventions — they just have no guidance.** The average health-conscious person takes 3–5 supplements and follows 2–4 lifestyle protocols simultaneously. They make these stacking decisions based on Reddit posts and podcast clips. The demand is massive and currently underserved.

3. **Programmatic import from structured databases validates the approach before manual extraction.** DrugBank has 14,000+ drug-mechanism-effect relationships available for import. This is free, structured, and validated. We can have 5,000+ relationships in the graph before touching the manual extraction pipeline — proving the architecture works before committing to the slow path.

4. **Both B2C and B2B revenue paths are real.**
   - B2C: Subscription for the query interface — same model as Examine+ ($9–19/month)
   - B2B: API layer pluggable into health apps, DocuSense, and similar tools that need verified health knowledge retrieval

5. **Doctor/researcher validation as quality moat is still valid.** Every interaction-layer relationship validated by a medical professional is defensible in a way no automated system can replicate.

---

## 🏆 Success: How do we know if we've solved this problem?

**Primary Metric (North Star):** Number of multi-protocol interaction questions answered correctly, with citations, that a user confirms as useful.

**Phase-by-phase thresholds:**

| Phase | Metric | Threshold |
|---|---|---|
| **Phase 1 — Data import** | Structured DB relationships in graph | 5,000+ from DrugBank/supplement DBs, queryable |
| **Phase 2 — Schema + extraction** | Extended schema live, extraction pipeline running | Interaction edges modeled; first 50 interaction relationships extracted |
| **Phase 3 — Validation** | Researcher validates interaction layer | ≥ 80% of extracted interaction relationships accepted without edits |
| **Phase 4 — Query engine** | Multi-protocol query working end-to-end | 9/10 test multi-protocol questions return correct cited answer |
| **Phase 5 — API layer** | First external integration | At least one other product (DocuSense or external) using KnowMed as a knowledge source |
| **Phase 6 — Monetization** | First paying users | ≥ 10 paying subscribers OR 1 B2B API contract |

**The single metric that triggers a stop:** If more than 30% of interaction-layer answers are rated "wrong or unsupported" by the validator, halt and fix extraction before adding more content.

---

## 🌍 Audience: Who are we building for?

*(See full ICP Document — `docs/icp_document.md` v0.2)*

Priority order:
1. **The Builder (Max)** — needs working infrastructure that doesn't need to be rebuilt, clear schema, reliable pipeline, and a path to monetization
2. **The Validator (Medical researcher)** — needs a fast, frictionless review interface; their job is now reviewing synthesized interaction answers, not raw triples
3. **The Protocol Stacker** — the end user; a health-conscious person who combines multiple interventions and needs evidence-based guidance on interactions
4. **B2B Integrators** — other products (DocuSense, health apps) that use KnowMed as a knowledge API

---

## 🔬 What: What does this system look like at each layer?

### 1. Knowledge Schema (Extended — Non-negotiable from day one)

**Single-protocol relationship:**
```json
{
  "id": "uuid",
  "protocol": "Creatine supplementation",
  "dose": "3–5g/day",
  "conditions": ["resistance training", "healthy adults"],
  "mechanism": "Increases phosphocreatine availability in skeletal muscle",
  "outcome": "Increased short-burst power output",
  "outcome_magnitude": "moderate",
  "evidence_strength": "strong",
  "source": "DrugBank DB00148 / Examine.com",
  "source_type": "structured_db",
  "status": "validated",
  "validated_by": "structured_db_import",
  "validated_at": "2026-07-14",
  "contradicted_by": []
}
```

**Multi-protocol interaction relationship (the unique layer):**
```json
{
  "id": "uuid",
  "protocols": ["Creatine supplementation", "Resistance training"],
  "interaction_type": "synergistic",
  "combined_mechanism": "Resistance training upregulates GLUT4 expression; creatine increases ATP availability — both mechanisms compound to improve power output beyond either alone",
  "combined_outcome": "Greater hypertrophy and strength gain than either intervention alone",
  "evidence_strength": "moderate",
  "conditions": ["well-rested", "adequate protein intake"],
  "source": "PubMed PMC3143906",
  "status": "validated",
  "validated_by": "dr_reviewer",
  "validated_at": "2026-07-14"
}
```

**Interaction types:** `synergistic` | `additive` | `antagonistic` | `conditional` | `unknown`

### 2. Data Pipeline (Revised)

```
LAYER 1: Structured database import (programmatic, no LLM, no doctor)
   DrugBank → drug-mechanism-effect relationships
   Examine.com structured data → supplement protocol-outcome relationships
   USDA FoodData Central → nutrition-effect relationships
   Reactome → biological pathway connections
        ↓
LAYER 2: LLM extraction (Claude API) — ONLY for interaction layer
   Identify papers/textbook sections describing combined protocols
   Extract interaction relationships in extended schema
        ↓
LAYER 3: Validator review (doctor/paid researcher)
   Reviews synthesized interaction answers, not raw triples
   Approves / corrects / rejects
        ↓
LAYER 4: PostgreSQL + pgvector (single database, no sync overhead)
   Relational storage + vector embeddings in one system
        ↓
LAYER 5: Query engine
   Natural language → semantic search → graph traversal → LLM synthesis → cited answer
   Single-protocol queries: "What does creatine do?"
   Multi-protocol queries: "What happens when I combine creatine + fasting?"
        ↓
LAYER 6: API layer (B2B integration point)
   REST API with authentication
   Pluggable into DocuSense, BridgeAI, external health apps
```

### 3. Database: PostgreSQL + pgvector (single database)

**Why not Neo4j (yet):**
- For ≤5,000 nodes: Postgres JSON + recursive CTEs handle graph traversal efficiently
- pgvector gives vector similarity search inside the same database — zero sync overhead
- Migrate to Neo4j when validated relationships exceed 20,000 and query performance degrades
- That is 12–18 months away at realistic build velocity

**Tables:**
- `protocols` — name, category, dose, conditions, source_type
- `mechanisms` — description, biological_level
- `outcomes` — description, valence, magnitude
- `sources` — citation, type, url, evidence_grade
- `single_relationships` — protocol→mechanism→outcome with full extended schema
- `interaction_relationships` — multi-protocol interaction layer
- `embeddings` — pgvector column on protocols, mechanisms, outcomes for semantic search

### 4. Query Experience (the product)

**Input:** Plain-language question — "Does combining intermittent fasting with creatine supplementation reduce the effectiveness of creatine?"

**Output:**
```
Based on 3 validated sources:

↳ Creatine supplementation [3-5g/day]
   Mechanism: Increases phosphocreatine in skeletal muscle
   Outcome: Greater short-burst power output
   Evidence: Strong (multiple RCTs)

↳ Intermittent fasting (16:8)
   Mechanism: Suppresses mTOR during fasted window
   Outcome: Reduced acute muscle protein synthesis during fast
   Evidence: Moderate

↳ INTERACTION: Conditional — timing dependent
   Combined mechanism: mTOR suppression from fasting may blunt creatine-driven ATP gains
   if training occurs in fasted state. Timing creatine intake to the fed window removes conflict.
   Evidence: Weak (limited direct combination studies)
   Source: PMC XXXXXXX, Examine.com creatine + fasting entry

Recommendation: Take creatine post-workout in your eating window. Evidence for conflict
when properly timed: none. Evidence for conflict when fasted: weak but plausible.
```

Every claim links to its source. Every interaction is labelled by evidence strength. The answer is not a chatbot guess — it is a structured synthesis of validated graph data.

### 5. Validator Interface (Phase 3)

The validator no longer reviews raw triples. They review the synthesized answer above and say:
- ✅ This is correct and well-supported
- ✏️ This claim is wrong — correction: [text]
- ❌ This interaction is not supported by the cited source

This is faster (10 interactions reviewed per hour vs. 30 triples), more engaging (they see the context), and higher value (they're validating answers, not raw data).

### 6. API Layer (Phase 5 — B2B integration path)

```bash
POST /api/v1/query
{
  "question": "What happens when I combine magnesium glycinate and cold exposure for sleep?",
  "protocols": ["magnesium glycinate", "cold exposure"],
  "output_format": "structured"
}
```

This endpoint becomes the intelligence layer plugged into DocuSense, BridgeAI, or any external health product.

---

## 🧪 How: The Experiment Plan

**Phase 0 — Done**
- 12 relationships extracted from OpenStax A&P 2e Ch. 10.6
- NetworkX POC in Google Colab
- Limitation: no persistence, no vector search, schema too simple

**Phase 1 — Database import + schema (Weeks 1–3)**
- Set up PostgreSQL + pgvector
- Define extended schema (all fields including dose, conditions, evidence_strength, interactions)
- Import DrugBank supplement data + Examine.com structured supplement outcomes programmatically
- Target: 3,000–5,000 single-protocol relationships in graph without touching LLM
- Gate: 5,000 relationships importable, schema stable, basic Cypher-equivalent queries working

**Phase 2 — Interaction extraction (Weeks 4–7)**
- Build Claude API pipeline targeting interaction-describing research papers (not textbooks)
- Sources: PubMed review papers on supplement combinations, protocol combination studies
- Output: 100+ candidate interaction relationships in extended schema
- Gate: 80%+ accepted by validator without edits

**Phase 3 — Validation interface (Weeks 8–10)**
- FastAPI + minimal HTML interface
- Validator sees synthesized answer, not raw triple
- Approve / correct / reject flow
- Gate: Validator completes 20 interaction reviews in under 30 minutes, unassisted

**Phase 4 — Query engine (Weeks 11–14)**
- Semantic search → graph traversal → LLM synthesis → cited structured answer
- Handles single-protocol and multi-protocol questions
- Gate: 9/10 test questions return correct, cited, useful answer (tested against known-answer set)

**Phase 5 — API + integration (Month 4–5)**
- REST API with auth and rate limiting
- First integration: KnowMed as knowledge retrieval layer inside DocuSense or BridgeAI
- Gate: At least one working B2B integration producing correct answers

**Phase 6 — Consumer query UI + monetization (Month 5–6)**
- Clean query interface for end users
- Subscription or freemium model
- Gate: 10+ paying subscribers OR 1 B2B API contract signed

---

## ⏳ When: Milestones

| Milestone | Target | What Ships |
|---|---|---|
| **Schema locked** | Week 1 | Extended schema defined and documented. Nothing enters the graph until this is done. |
| **Import pipeline live** | Week 3 | 3,000–5,000 relationships imported from DrugBank/structured sources |
| **Interaction extraction running** | Week 7 | 100+ candidate interaction relationships extracted from research papers |
| **Validator interface live** | Week 10 | Validator using interface independently |
| **Query engine working** | Week 14 | End-to-end: question → cited structured answer |
| **First API integration** | Month 5 | KnowMed powering at least one other product |
| **First paying user** | Month 6 | Subscription or B2B contract |

---

## 🛠️ Technical Decisions — Final

| Decision | Choice | Rationale |
|---|---|---|
| **Primary database** | PostgreSQL + pgvector | One database, vector search built in, no sync overhead, proven at scale |
| **Graph traversal** | Recursive CTEs in Postgres | Sufficient for ≤20,000 nodes. Migrate to Neo4j when it isn't. |
| **LLM** | Claude claude-3-5-sonnet | Best structured JSON extraction, already integrated, ~$0.003/paper |
| **Backend** | FastAPI | Consistent with BridgeAI/DocuSense, REST API layer for B2B |
| **Validator UI** | Vanilla HTML/JS | Minimal, no build overhead, single reviewer |
| **Consumer UI** | React (Phase 6) | Only when public-facing query interface is needed |
| **Primary data source** | Structured databases first (DrugBank, supplements) | Free, validated, no extraction needed |
| **Secondary data source** | Research papers via Claude extraction | Interaction layer only — where no structured DB exists |

---

## ⚠️ Risks (Updated)

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Validator unavailable | Low (now) | High | Paid researcher ($50–100/week) as fallback, never waiting more than 1 week |
| Interaction layer evidence is too thin | Medium | High | Start with well-studied combinations (creatine + training, caffeine + endurance). Accept "evidence weak" as a valid answer. |
| Schema needs changes after Phase 1 | Low | High | Schema locked in Week 1 before any data enters. No exceptions. |
| Query synthesis requires too much LLM reasoning | Medium | Medium | Limit synthesis to graph-grounded answers only. If the graph doesn't have it, the system says "insufficient evidence." |
| B2B integrations take longer than planned | Medium | Medium | Phase 5 begins with internal integration (DocuSense) which is fully in our control |

---

*Version 0.1 → 0.2: Revised after critical analysis. Primary change: multi-protocol interaction queries as the core value prop. Architecture moved to PostgreSQL + pgvector. Source strategy inverted (structured databases first). Validator role changed from triple review to answer review.*
