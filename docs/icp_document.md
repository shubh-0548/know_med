# ICP Document — KnowMed
*Version: v0.2 | July 2026 | Revised after critical analysis and strategy pivot*

---

## What Changed From v0.1

v0.1 defined three actors around a knowledge graph extraction project. v0.2 redefines them around a **Health Protocol Intelligence Layer** — a system that answers multi-protocol interaction questions with cited evidence. The actors shift meaningfully:

- Actor 2 (Validator) now reviews synthesized answers, not raw data triples
- Actor 3 (End User) is now specifically the "Protocol Stacker" — a person combining multiple interventions
- Actor 4 is new — B2B integrators who use KnowMed as an API

---

## Actor 1 — "The Builder" (Max)
**Priority: System serves this person first. Everything else is downstream.**

### Who They Are
| Attribute | Details |
|---|---|
| **Role** | Solo developer, product architect |
| **Experience** | Intermediate Python, learning-while-building |
| **Time available** | 5–10 hours per week |
| **Current tools** | Python, Claude API, FastAPI, PostgreSQL |
| **Working style** | Validate before expanding. One phase at a time. No over-engineering. |
| **North star** | B + C — a monetizable product AND infrastructure for other projects |

### The Core Pain
> *"I have a POC, a critical analysis of why it will fail, and no clear revised path. I need a system that is architecturally correct from day one, doesn't require constant rebuilding, and has a realistic path to becoming both a product and an API layer."*

### What They Need
1. **A schema locked before data enters** — extended from day one with dose, conditions, evidence_strength, interaction edges. No migration debt.
2. **One database, not two** — PostgreSQL + pgvector. No Neo4j/ChromaDB sync overhead.
3. **Programmatic data import as the primary source strategy** — DrugBank + structured supplement databases first. LLM extraction only for the interaction layer that doesn't exist in structured form.
4. **A clear B2B integration path** — KnowMed feeds DocuSense and BridgeAI as a health knowledge API. The infrastructure investment has compound value.
5. **Validator flexibility** — doctor friend as first choice; paid medical researcher as fallback. Pipeline never frozen waiting on one person.

### What They Do NOT Need Right Now
- Graph visualization UI (Phase 6)
- Mobile app
- Auth/multi-tenant systems
- Neo4j (before 20,000+ nodes)
- Consumer-facing features (before Phase 6)

---

## Actor 2 — "The Validator" (Medical Reviewer)
**Priority: Phase 3 depends entirely on making their job efficient and trustworthy.**

### Who They Are (Updated)
| Attribute | Details |
|---|---|
| **Primary option** | Doctor friend — committed but time-constrained |
| **Fallback option** | Paid medical researcher/pharmacologist on Upwork ($50–100/week) |
| **Commitment** | Non-negotiable: pipeline never waits more than 1 week for validation |
| **Technical comfort** | Non-developer. Reviews via web interface only. |

### The Core Pain
> *"I need to validate health claims without spending hours on it. Show me the question someone asked, show me the answer the system gave, tell me which parts need medical judgment, and let me approve or correct it quickly."*

### What Changed From v0.1
In v0.1, the validator reviewed raw extracted triples from a textbook. This was slow, decontextualized, and prone to burnout.

In v0.2, the validator reviews **synthesized interaction answers** in context:
- They see: "User asked: Does creatine work during intermittent fasting?"
- They see: The structured answer the system generated
- They see: The sources cited
- They judge: Is this medically accurate? Is the interaction claim supported?

This is 3x faster per session, more engaging (they see the real use case), and more valuable (they're validating answers, not raw data).

### What They Need
1. **One card at a time** — show the question, the synthesized answer, the sources
2. **Clear marking of uncertain claims** — the system flags which claims are high-confidence vs. inferred
3. **Three actions only** — ✅ Correct | ✏️ Edit this claim | ❌ This is wrong, don't publish
4. **Batch size ≤ 15 per session** — never overwhelming
5. **Progress visibility** — "12 / 50 validated this week"

### What They Should NEVER Have to Do
- Read raw JSON
- Validate individual triples without context
- Wait for the builder to fix the interface before they can work
- Go more than 1 week without a replacement if unavailable

---

## Actor 3 — "The Protocol Stacker" (End User)
**Priority: Phase 6 consumer experience. Design the graph for this person from day one.**

### Who They Are
| Attribute | Details |
|---|---|
| **Age** | 25–45 |
| **Profile** | Actively combines health interventions — supplements, training protocols, dietary approaches, sleep optimization |
| **Current behavior** | Googles each intervention individually, cross-references Reddit threads, makes stacking decisions based on bro-science |
| **Primary frustration** | "I know what each thing does individually. I have no idea if combining them makes sense." |
| **Secondary frustration** | "Every AI tool gives me a confident answer that I can't verify." |

### The Core Pain (In Their Own Words)
> *"I'm doing 16:8 intermittent fasting, taking creatine pre-workout, and using ashwagandha for cortisol. Someone on Reddit said creatine doesn't work when fasted. Someone else said ashwagandha interferes with cortisol-based performance. I can't find a single source that addresses all three together. I just want to know what the actual evidence says."*

> *"I tried asking ChatGPT and it gave me a confident answer. I have no idea if it's true. There's no source. There's no 'I don't know.' I don't trust it."*

### What Makes This Person Different From Existing Users of Examine.com / Huberman Lab
- They are not asking "what does creatine do?" — Examine answers that
- They are asking "what does creatine do WHEN COMBINED WITH what I'm already doing?" — nobody answers this
- They want the interaction-aware answer, not the isolated-protocol answer

### What They Need From KnowMed
1. **A plain-language query box** — not a structured form, just a question
2. **A structured answer with interaction clarity** — not just "creatine works," but "creatine + fasting = conditional, here's why and what to do about it"
3. **Evidence strength labelled** — strong / moderate / weak / conflicting, visible at a glance
4. **Source links** — every claim links to the paper or database entry
5. **Honest uncertainty** — if the graph doesn't have it, the system says "insufficient evidence for this combination" — never a hallucinated confident answer

### What They Will Pay
- Free tier: 3–5 interaction queries per day (enough to see the value)
- Paid tier: Unlimited queries, saved protocol stacks, email digests
- Willingness to pay: ₹199–499/month (India), $4–9/month (global)
- Comparable: Examine+ is $9/month. KnowMed offers something Examine doesn't — interaction modeling.

### What They Do NOT Want
- A meal plan or workout tracker — not a fitness app
- Generic advice — "consult a doctor" is not an answer
- A chatbot that makes things up — they've already been burned

---

## Actor 4 — "The B2B Integrator" (Product Teams)
**Priority: Phase 5 — API layer. Designed from the start, built in Phase 5.**

### Who They Are
| Attribute | Details |
|---|---|
| **Type A** | Internal integration — DocuSense or BridgeAI powered by KnowMed knowledge API |
| **Type B** | External — health app, fitness platform, or supplement brand that needs evidence-grounded health knowledge retrieval |
| **Decision maker** | CTO or Lead Engineer of a health-adjacent product |

### The Core Pain
> *"We need a reliable source of structured health knowledge for our product. We don't want to build a knowledge graph ourselves. We want an API that returns cited, validated health protocol data for a given query."*

### What They Need
1. **A clean REST API** — `POST /query` with structured JSON response
2. **Evidence-graded outputs** — they need to know how confident the answer is before surfacing to their users
3. **Source citations in every response** — for compliance and trust
4. **SLA clarity** — uptime, latency guarantees
5. **Reasonable pricing** — pay-per-use or monthly API subscription

### Why This Path Opens Naturally
KnowMed is being built with a FastAPI backend from day one. Adding a REST API endpoint with authentication is a Phase 5 task, not a rebuild. The internal integrations (DocuSense uses KnowMed for health-topic document queries, BridgeAI uses it for health-context normalization) prove the API pattern before external sales begin.

---

## Anti-Actor — Who We Are NOT Building For

| Persona | Why Not Yet |
|---|---|
| **Clinical decision support** | Medical advice liability, FDA regulation, clinical workflow integration — a completely different product requiring a different team |
| **Bioinformaticians / researchers** | They already have PrimeKG, SPOKE, Hetionet. KnowMed is consumer-facing, not researcher-facing. |
| **Competitive athletes seeking elite optimization** | Requires sport-science specificity and individual testing that a textbook-sourced graph cannot support |
| **General public with acute health symptoms** | "I have chest pain, what should I do?" — not this product. Not ever, without clinical-grade validation. |
| **Pharmaceutical companies** | Drug-development graph use cases require regulatory-grade evidence structures, not our schema |

---

## Competitive Positioning

| Competitor | Their Strength | KnowMed's Differentiator |
|---|---|---|
| **Examine.com** | Deep single-supplement coverage, PhD-reviewed | Multi-protocol interaction modeling; graph-queryable |
| **Huberman Lab** | Trusted voice, protocol explanations | Source-cited database not dependent on one person's interpretation |
| **ChatGPT/Gemini** | Fluent synthesis of any question | Grounded in validated structured knowledge; no hallucination |
| **PrimeKG/SPOKE** | Massive scale, research-grade | Consumer-facing query language; interaction-aware answers |
| **WebMD/Healthline** | Brand recognition, SEO | Not SEO-dependent; queryable graph, not static pages |

**KnowMed's defensible position:** The intersection of graph-queryable + interaction-aware + consumer-facing + validator-reviewed. No single competitor occupies all four.

---

## Why the B+C North Star Works Together

**B (monetizable product):**
- Subscription revenue from Protocol Stackers ($5–10/month, globally addressable)
- API revenue from B2B integrators
- The content moat (validated interaction relationships) compounds — every new validated relationship is permanent value

**C (infrastructure for other products):**
- DocuSense: Health-related document queries get grounded answers from KnowMed's knowledge layer
- BridgeAI: Health sector business documents get context enrichment from the protocol graph
- Future products: Any health-adjacent application can plug in KnowMed's REST API

The two goals reinforce each other: the more validated relationships in the graph, the better the product AND the more valuable the API. Infrastructure investment has compound returns.

---

*v0.1 → v0.2: Pivoted Actor 3 from generic "Curious Health Seeker" to specifically "Protocol Stacker" — person combining multiple interventions. Added Actor 4 (B2B Integrator). Revised Actor 2 role from triple reviewer to answer reviewer. Added competitive positioning table.*
*Review before Phase 3 begins (validator interface). Review again before Phase 6 (consumer UI).*
