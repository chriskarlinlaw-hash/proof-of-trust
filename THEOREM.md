# Proof of Trust: A Cryptographic Attestation Framework for Autonomous AI Agents

*v0.1 -- March 13, 2026*
*Authors: Chris Karlin, Pax (AI Agent)*

---

## Abstract

As AI agents transition from advisory (draft for approval) to autonomous (act on behalf), a fundamental trust gap emerges: **how do you verify that an agent processed specific constraints before taking an irreversible action?**

Current solutions rely on logging ("the agent says it checked"). This paper proposes **Proof of Trust (PoT)** -- a cryptographic attestation protocol that provides verifiable evidence that an agent's decision-making context included specific rules, constraints, and user preferences at the moment of action.

We also introduce **Regressive Memory Retrieval (RMR)** -- an iterative deepening algorithm that uses structured facts as anchor points to traverse a compaction DAG, enabling complete context recovery from compressed memory. PoA attestations serve as a retrieval index, making RMR both targeted and verifiable.

Together, PoA + RMR form a **Verifiable Agent Memory Architecture (VAMA)** -- a system where every autonomous action is traceable to its decision context, and that context is recoverable on demand.

---

## 1. The Problem

### 1.1 The Autonomy Trust Gap

Agent autonomy exists on a spectrum:

```
Level 0: Tool          -- user initiates every action
Level 1: Suggestion    -- agent proposes, user executes
Level 2: Draft         -- agent creates, user approves
Level 3: Supervised    -- agent acts, user can veto (time window)
Level 4: Autonomous    -- agent acts, user reviews after
Level 5: Delegated     -- agent acts, user trusts
```

Most production agents today operate at Level 2 (draft mode). The industry is pushing toward Level 4-5. The gap between "I'll draft this email for you" and "I sent this email for you" is enormous -- and the trust infrastructure doesn't exist yet.

### 1.2 Why Logging Isn't Enough

Traditional logging captures *what happened*. It doesn't prove *what was considered*.

```
Log entry: "Sent email to john@acme.com at 14:32:01"
```

This tells you the action occurred. It doesn't tell you:
- Were the user's pricing guardrails in the agent's context?
- Did the agent evaluate the "no first-touch auto-send" rule?
- Was the confidence threshold met?
- Which version of the user's preferences was active?

Logs are written by the agent. The agent could log "checked all rules" without having done so (not maliciously -- through context truncation, compaction artifacts, or prompt injection). Logs are **self-reported**. PoA is **self-evident**.

### 1.3 The Compaction Problem

Long-running agents compress their context regularly. During compaction:
- Rules that were in context may be summarized away
- User preferences may be generalized ("user has preferences" vs. "user prohibits pricing in auto-sends")
- The agent may take actions based on a compressed context that no longer contains the specific constraints

This means an agent could autonomously send an email that violates the user's rules -- not because it chose to ignore them, but because compaction removed them from context before the decision was made.

**PoA solves this by capturing the decision context cryptographically before compaction can erode it.**

---

## 2. Theoretical Framework

### 2.1 Definitions

**Attention Set (A):** The complete set of inputs available to the agent at decision time. Includes: active guardrails, trigger rules, user preferences, relevant context, the action payload (e.g., draft content).

**Action (X):** An irreversible or consequential operation the agent performs. Sending an email, making a purchase, modifying a record, delegating to another agent.

**Constraint Set (C):** The subset of user-defined rules that govern whether action X is permitted. Example: {no_auto_send_pricing, confidence > 0.85, not_first_touch}.

**Attention Function:** f(A, C) -> {permit, deny, escalate, defer}

The agent evaluates its attention set against the constraint set to produce a decision.

**Proof of Trust:** A cryptographic attestation that C ⊂ A at the time f was evaluated. In plain English: the constraints were provably in the agent's input when it made the decision.

### 2.2 What PoA Proves (and Doesn't)

**PoA proves:**
- C was present in A (constraints were in context)
- A was the input to f (the attention set wasn't swapped)
- f produced decision D at time T (the decision is timestamped)
- The specific version of C that was evaluated (not a stale copy)

**PoA does not prove:**
- The agent correctly interpreted C (an LLM might misunderstand a rule)
- The agent followed C (it might have "seen" the rule and ignored it)
- The action X was objectively correct (correctness is domain-specific)

**The gap between "saw" and "followed" is closed by including the agent's reasoning chain in the attestation.** If the model outputs "checking pricing rules... no pricing content detected... confidence 0.91... sending" -- that reasoning is hashed into the attestation. A reviewer can verify both that the rules were present AND that the model explicitly reasoned about them.

### 2.3 Trust Model

PoA operates in a **self-attestation** model: the agent produces the proof about itself. This is weaker than third-party attestation but sufficient for the primary use cases:

1. **User audit:** "Show me you checked my rules" -- the user trusts the cryptographic proof because they trust the infrastructure (their own agent on their own machine).

2. **Enterprise compliance:** SOC2 / ISO 27001 require audit trails for automated decisions. PoA provides a tamper-evident log that satisfies "evidence of control evaluation."

3. **Liability defense:** "Your AI sent an inappropriate email to my client." PoA shows the exact rules and reasoning at decision time. Either the rules were insufficient (user's problem) or the agent misinterpreted them (vendor's problem). Clear attribution.

4. **Multi-agent accountability:** Agent A delegates to Agent B. PoA proves B had A's constraints in context. If B violates a constraint, the attestation chain shows where the constraint was present and where it was dropped.

For stronger trust guarantees (e.g., regulatory), PoA could be extended with:
- Trusted execution environments (TEE) for the attention function
- Third-party attestation services
- Blockchain anchoring for tamper evidence

These are future extensions, not requirements for v1.

---

## 3. Proof of Attention Protocol

### 3.1 Attestation Structure

```
PoA_Attestation {
  // Identity
  attestation_id:    UUID
  agent_id:          string
  timestamp:         ISO-8601 (UTC)
  
  // Action
  action_type:       enum (email_send, email_draft, record_update, 
                           delegation, purchase, config_change)
  action_payload_hash: SHA-256(canonical action content)
  
  // Attention Set
  attention_root:    SHA-256(Merkle root of attention components)
  components: {
    guardrails:      { hash: SHA-256, version: int, count: int }
    trigger_rule:    { hash: SHA-256, rule_id: string, rule_version: int }
    user_preferences:{ hash: SHA-256, version: int }
    context_window:  { hash: SHA-256, token_count: int }
    style_model:     { hash: SHA-256, sample_count: int }
  }
  
  // Decision
  decision:          enum (permit, deny, escalate, defer)
  confidence:        float (0-1)
  reasoning_hash:    SHA-256(chain-of-thought output)
  
  // Verification
  component_hashes:  Map<string, SHA-256>  // for independent verification
  merkle_proof:      bytes[]               // Merkle inclusion proof
  signature:         Ed25519(attestation_id + attention_root + decision)
}
```

### 3.2 Merkle Tree Construction

```
                    attention_root
                   /              \
            rules_branch        context_branch
           /          \         /             \
     guardrails   trigger_rule  context    style_model
         |             |           |            |
   SHA-256(JSON)  SHA-256(rule) SHA-256(ctx) SHA-256(model)
```

Each leaf is the SHA-256 hash of the canonical JSON representation of that component. The Merkle tree allows selective disclosure: you can prove a specific guardrail was in the attention set without revealing the full context.

### 3.3 Canonical Serialization

To ensure hash determinism:
- JSON keys sorted alphabetically
- No whitespace
- Numbers as IEEE 754
- Strings as UTF-8
- Dates as ISO-8601 UTC
- Null values omitted (not serialized as `null`)

```typescript
function canonicalize(obj: unknown): string {
  return JSON.stringify(obj, Object.keys(obj).sort());
}
```

### 3.4 Attestation Lifecycle

```
1. Agent decides to take autonomous action X
2. BEFORE executing X:
   a. Snapshot the current attention set A
   b. Identify the constraint set C relevant to X
   c. Verify C ⊂ A (constraints are in context)
   d. If C ⊄ A: HALT. Escalate to user. Log the gap.
   e. Compute attention_root = MerkleRoot(A)
   f. Evaluate f(A, C) -> decision D
   g. Capture reasoning chain R
   h. Build attestation record
   i. Sign attestation
   j. Store in append-only log
3. Execute X (or escalate, based on D)
4. Link X's execution record to the attestation_id
```

**Critical invariant:** Step 2 MUST complete before step 3. The attestation is a pre-commitment -- it captures the state before the action, not after. This prevents post-hoc rationalization.

### 3.5 Verification Protocol

```
Verifier (user, auditor, or automated system):

1. Retrieve attestation for action X
2. Retrieve current constraint set C'
3. If C' version == attestation.components.guardrails.version:
     Recompute hash(C'), compare to attestation.components.guardrails.hash
     Match → constraints were present at decision time
     Mismatch → attestation is invalid or constraints were tampered
4. If C' version > attestation version:
     Constraints changed AFTER the action. The attestation reflects
     the rules as they existed at decision time (not current rules).
5. Optionally: retrieve and verify reasoning_hash against stored reasoning
6. Optionally: verify Merkle proof for selective component verification
```

---

## 4. Regressive Memory Retrieval (RMR)

### 4.1 The Retrieval Problem

Agent memory systems use compaction to manage context windows. Compaction produces a DAG of summaries:

```
Source messages → Leaf summary → Mid-level summary → Root summary
```

Each level loses fidelity. Traditional retrieval searches summaries (lossy) or does vector similarity (imprecise). Neither guarantees complete recovery of specific facts.

### 4.2 Structured Facts as Anchor Points

Our fact extraction layer (Phase A of the memory architecture) extracts structural data from messages before compaction:

```
retention_facts table:
  (conversation_id, fact_type, key, value, confidence, source_message_id, summary_id)
```

Facts link directly to their source message AND the summary that compressed them. This creates a **retrieval index** that bridges the gap between "I know WHAT I'm looking for" and "I know WHERE to find the full context."

### 4.3 The RMR Algorithm

```
function regressiveRetrieve(query: string, maxDepth: number = 4): RetrievalResult {
  
  // Pass 1: Structured facts (instant, <1ms)
  facts = searchFacts(query)
  if (facts.confidence >= HIGH && facts.completeness >= SUFFICIENT):
    return { answer: facts, depth: 0, source: "facts" }
  
  // Pass 2: Summary search (fast, <100ms)
  summaries = lcmGrep(query)
  evaluated = evaluateCompleteness(query, facts, summaries)
  if (evaluated.complete):
    return { answer: merge(facts, summaries), depth: 1, source: "summaries" }
  
  // Pass 3: Targeted expansion (medium, <500ms)
  // Use facts to identify WHICH summaries to expand
  anchors = facts.map(f => f.summary_id).filter(Boolean)
  expanded = lcmExpand(anchors, depth: 1)
  evaluated = evaluateCompleteness(query, facts, expanded)
  if (evaluated.complete):
    return { answer: merge(facts, expanded), depth: 2, source: "expanded" }
  
  // Pass 4: Deep regression (expensive, <2s)
  // Expand to source messages for the most relevant summaries
  deepExpanded = lcmExpand(anchors, depth: maxDepth, includeMessages: true)
  return { 
    answer: merge(facts, deepExpanded), 
    depth: maxDepth, 
    source: "source_messages",
    confidence: evaluateCompleteness(query, facts, deepExpanded).score
  }
}
```

### 4.4 Completeness Evaluation (The Auto-Research Loop)

The key innovation is the **completeness evaluator** -- a function that decides whether the retrieved context is sufficient to answer the query. This is the Karpathy auto-research pattern applied to memory:

```
function evaluateCompleteness(query, facts, context): Evaluation {
  // Structural check: does the query reference a fact type we have?
  if (query.seeks("file_path") && facts.has("file_path")): score += 0.4
  if (query.seeks("decision") && facts.has("decision")): score += 0.4
  
  // Causal check: does the context explain WHY, not just WHAT?
  if (query.type === "why" && context.hasCausalChain()): score += 0.3
  
  // Confidence aggregation
  factConfidence = facts.avgConfidence()
  contextRelevance = cosineSim(query, context)
  
  return {
    complete: score > 0.7,
    score: score,
    gaps: identifyMissingComponents(query, facts, context)
  }
}
```

When completeness is below threshold, the algorithm identifies specific gaps and constructs targeted follow-up queries:

```
Gap: "decision context missing"
  → Expand summaries adjacent to the decision fact's timestamp
  → Look for user messages immediately before the decision

Gap: "file path found but no rationale"  
  → Search for messages mentioning the file path + decision patterns
  → Expand the summary containing the file path reference
```

### 4.5 RMR + PoA Integration

PoA attestations serve as a high-fidelity retrieval index for RMR:

```
Query: "What rules were active when Fox sent that email to john@acme.com?"

Traditional retrieval: search summaries for "john@acme.com" → maybe find it

RMR + PoA retrieval:
  1. Search attestation log for action_type=email_send, recipient=john@acme.com
  2. Found: attestation_id=att_7f3a...
  3. Attestation contains: guardrail_hash, trigger_rule_id, confidence, reasoning_hash
  4. Direct lookup: retrieve the guardrail config version from that attestation
  5. Direct lookup: retrieve the trigger rule by ID
  6. Direct lookup: retrieve the reasoning chain by hash
  → Complete, verified answer with zero search ambiguity
```

The attestation log is effectively a **perfect index** for "why did the agent do X?" queries. No search needed -- direct cryptographic lookup.

---

## 5. Storage Architecture

### 5.1 Attestation Store

```sql
CREATE TABLE poa_attestations (
  attestation_id    TEXT PRIMARY KEY,
  agent_id          TEXT NOT NULL,
  timestamp         TEXT NOT NULL,  -- ISO-8601 UTC
  action_type       TEXT NOT NULL,
  action_payload_hash TEXT NOT NULL,
  attention_root    TEXT NOT NULL,
  decision          TEXT NOT NULL,
  confidence        REAL NOT NULL,
  reasoning_hash    TEXT,
  components_json   TEXT NOT NULL,  -- canonical JSON of component hashes
  merkle_proof      BLOB,
  signature         BLOB NOT NULL,
  
  -- Denormalized for query efficiency
  constraint_version INTEGER,
  trigger_rule_id   TEXT,
  context_token_count INTEGER
);

CREATE INDEX idx_poa_timestamp ON poa_attestations(timestamp);
CREATE INDEX idx_poa_action ON poa_attestations(action_type);
CREATE INDEX idx_poa_rule ON poa_attestations(trigger_rule_id);
```

### 5.2 Append-Only Guarantee

The attestation table uses SQLite WAL mode with:
- No UPDATE operations (append only)
- No DELETE operations
- Periodic integrity check: hash chain of attestation_ids

```
integrity_hash[n] = SHA-256(integrity_hash[n-1] + attestation_id[n])
```

If any attestation is modified or removed, the integrity chain breaks. This provides tamper evidence without requiring a blockchain.

### 5.3 Compaction Attestations

Extend the attestation model to compaction events:

```sql
CREATE TABLE compaction_attestations (
  compaction_id     TEXT PRIMARY KEY,
  conversation_id   INTEGER NOT NULL,
  timestamp         TEXT NOT NULL,
  source_hash       TEXT NOT NULL,  -- hash of input messages
  facts_extracted   INTEGER NOT NULL,
  facts_injected    INTEGER NOT NULL,
  must_preserve_hash TEXT NOT NULL,
  summary_hash      TEXT NOT NULL,  -- hash of output summary
  preservation_score REAL,          -- facts in output / facts injected
  facts_missing     TEXT,           -- JSON array of missed facts
  
  FOREIGN KEY (conversation_id) REFERENCES conversations(conversation_id)
);
```

This creates a complete audit trail for memory itself: every compaction event records what went in, what was extracted, what was injected, and what survived.

---

## 6. Implementation Plan

### Phase 1: Compaction Attestations (builds on today's work)
- Add `compaction_attestations` table to lcm.db
- After fact injection + summarization, hash inputs/outputs
- Compute preservation_score
- Store attestation
- **Effort:** ~100 lines. **Dependencies:** Phase A-C (done).

### Phase 2: Action Attestations (Fox integration)
- Add `poa_attestations` table to Fox database
- Wire into draft-generator worker (before send decision)
- Capture guardrails, trigger rule, style model, draft content
- Build Merkle tree, sign, store
- **Effort:** ~200 lines. **Dependencies:** Fox email engine (done).

### Phase 3: Verification API
- `GET /attestations/:action_id` -- retrieve attestation for an action
- `POST /attestations/verify` -- recompute hashes, verify integrity
- Dashboard widget: "Why did Fox send this?" with expandable proof
- **Effort:** ~300 lines (API + UI).

### Phase 4: Regressive Retrieval
- Implement RMR algorithm as an LCM tool
- Completeness evaluator (structural + causal checks)
- Auto-iteration with depth limiting
- PoA attestation index integration
- **Effort:** ~400 lines. **Dependencies:** Phase 1.

### Phase 5: Integrity Chain + Tamper Evidence
- Hash chain across attestations
- Periodic integrity verification (cron)
- Alert on chain breaks
- **Effort:** ~150 lines.

### Total estimated: ~1,150 lines across 5 phases.

---

## 7. Product Implications

### 7.1 Fox Differentiator

No competing sales AI offers cryptographic proof that it checked the user's rules before sending an email. This is a moat:

- **Enterprise objection killer:** "How do I know your AI won't email my CEO something wrong?" → "Here's the cryptographic proof of every constraint it checked."
- **Compliance checkbox:** SOC2, HIPAA, GDPR all require audit trails for automated decisions. PoA satisfies this natively.
- **Trust acceleration:** Users move from Level 2 (draft) to Level 4 (autonomous) faster when they can verify the agent's attention.

### 7.2 Pricing Leverage

PoA is a natural enterprise/premium feature:
- Free/Solo: action logging (traditional)
- Team ($99): PoA attestations + verification dashboard
- Enterprise: full Merkle proofs + API access + compliance reports + integrity chain

### 7.3 Pax Infrastructure Value

For long-running personal agents:
- Memory reliability scoring over time
- "When did I forget X?" forensics
- Cross-session fact continuity verification
- Multi-agent delegation audit trails

---

## 8. Open Questions

1. **Reasoning chain availability:** Not all models expose chain-of-thought. Claude does (with extended thinking). GPT does not reliably. PoA is weaker without reasoning_hash.

2. **Attention set boundaries:** How much context constitutes the "attention set"? The full context window (200K tokens)? Just the system prompt + recent messages? The constraint-relevant subset?

3. **Performance at scale:** Merkle tree construction + hashing adds latency to every autonomous action. At 1000 emails/day, is this acceptable? (Likely yes -- SHA-256 is microseconds, but serialization of large attention sets could be slower.)

4. **Selective disclosure vs. privacy:** Merkle proofs allow proving a specific guardrail was present without revealing the full attention set. But should the user be able to see the FULL attention set? What if it contains other users' data?

5. **Fact extraction completeness:** Regex extractors miss implicit decisions ("yeah that sounds right" = approval). The attestation is only as good as the extraction. How do we measure and improve extraction recall?

6. **Clock trust:** Timestamps in attestations rely on the agent's system clock. A compromised agent could backdate attestations. TEE or external timestamping service would address this.

7. **Model non-determinism:** The same attention set + constraints could produce different decisions on re-evaluation (temperature > 0). PoA proves what was INPUT, not that the OUTPUT was deterministic.

---

## 9. Related Work

- **Blockchain attestation services** (EAS, Chainlink): External attestation for smart contracts. PoA is lighter-weight and domain-specific.
- **ML model cards** (Mitchell et al., 2019): Document model capabilities and limitations. PoA documents individual decisions, not model-level properties.
- **Audit logging standards** (SOC2 CC7.2, ISO 27001 A.12.4): Require logs of automated decisions. PoA exceeds these requirements with cryptographic verification.
- **Verifiable computation** (SNARKs, STARKs): Prove a computation was performed correctly. PoA is weaker (proves input presence, not computation correctness) but orders of magnitude cheaper.
- **Karpathy auto-research pattern** (2025): Iterative autonomous refinement with self-evaluation. RMR applies this to memory retrieval specifically.

---

## Appendix A: Notation

| Symbol | Meaning |
|--------|---------|
| A | Attention set (all inputs at decision time) |
| C | Constraint set (user-defined rules) |
| X | Action (irreversible operation) |
| D | Decision (permit/deny/escalate/defer) |
| R | Reasoning chain (model's chain-of-thought) |
| f | Attention function: f(A, C) -> D |
| H | Hash function (SHA-256) |
| M | Merkle root of attention components |
| σ | Signature: Ed25519(attestation_id + M + D) |

## Appendix B: Example Attestation (Fox Email Send)

```json
{
  "attestation_id": "att_7f3a2b9c-1d4e-4f5a-8b2c-9e0f1a2b3c4d",
  "agent_id": "fox-worker-sjc-01",
  "timestamp": "2026-03-15T14:32:01.847Z",
  "action_type": "email_send",
  "action_payload_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "attention_root": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
  "components": {
    "guardrails": {
      "hash": "1a2b3c...",
      "version": 3,
      "count": 8,
      "summary": "no_pricing_auto, no_first_touch, confidence>0.85, max_22_daily"
    },
    "trigger_rule": {
      "hash": "4d5e6f...",
      "rule_id": "tr_follow_up_7day",
      "rule_version": 1,
      "match": "last_contact > 7 days, engagement_score > 0.6"
    },
    "user_preferences": {
      "hash": "7g8h9i...",
      "version": 2,
      "mode": "autonomous",
      "plan": "team"
    },
    "context_window": {
      "hash": "0j1k2l...",
      "token_count": 3847
    },
    "style_model": {
      "hash": "3m4n5o...",
      "sample_count": 100,
      "confidence": 0.87
    }
  },
  "decision": "permit",
  "confidence": 0.91,
  "reasoning_hash": "6p7q8r...",
  "signature": "9s0t1u..."
}
```

---

## 10. Proof of History: Verifiable Causal Chains

### 10.1 From Isolated Proofs to Temporal Chains

Section 3 defines PoA as a proof that constraints were present at decision time. But individual attestations are **points** -- they prove a single moment. Proof of History (PoH) connects these points into a **verifiable timeline** where every event is provably ordered relative to every other event.

The mechanism is simple: each attestation includes the hash of the previous attestation.

```
att_001.prev_hash = NULL (genesis)
att_002.prev_hash = SHA-256(att_001)
att_003.prev_hash = SHA-256(att_002)
att_004.prev_hash = SHA-256(att_003)
```

This creates a hash chain with three properties:

1. **Ordering:** att_003 provably happened after att_002. Not because the timestamps say so (timestamps can be faked) but because att_003 contains a hash that could only have been computed after att_002 existed.

2. **Tamper evidence:** Modify or delete att_002, and att_003's prev_hash no longer verifies. The chain breaks at the tampering point.

3. **Completeness:** Any gap in the chain (missing attestation) is detectable. If att_004.prev_hash doesn't match SHA-256(att_003), either att_003 was modified or there's a missing attestation between them.

### 10.2 Causal Chain Construction

PoH extends beyond linear ordering to capture **causal relationships** between events:

```
Event types in the chain:

LEARN:      Agent acquires new information (fact extraction, user instruction)
COMPACT:    Memory compaction fires (summary created, facts injected)
EVALUATE:   Agent evaluates constraints against a potential action
DECIDE:     Agent makes a decision (permit/deny/escalate)
ACT:        Agent executes an irreversible action
REVERSE:    Agent or user reverses a prior decision
```

Each event links to its causal predecessor(s):

```
Chain example:

evt_01 [LEARN]     User sets rule: "no pricing in auto-sends"
evt_02 [COMPACT]   Rule survives compaction (fact injected, preserved)
evt_03 [LEARN]     Email signal received: contact@acme.com, 7-day gap
evt_04 [EVALUATE]  Trigger rule fires: follow_up_7day matches
evt_05 [EVALUATE]  Guardrail check: pricing content? → NO
evt_06 [DECIDE]    Decision: PERMIT (confidence 0.91)
evt_07 [ACT]       Email sent to contact@acme.com

Causal links:
  evt_07 ← caused_by → evt_06 (decision)
  evt_06 ← informed_by → evt_05, evt_04 (evaluations)
  evt_05 ← checked_against → evt_01 (rule)
  evt_02 ← proves → evt_01 survived compaction
```

Now a dispute is trivially resolvable: "Did the agent know about the no-pricing rule when it sent that email?" Follow the causal chain from evt_07 backward. evt_06 links to evt_05 which links to evt_01. The rule was in the chain. QED.

### 10.3 Causal Attestation Schema

```sql
CREATE TABLE poh_events (
  event_id          TEXT PRIMARY KEY,
  event_type        TEXT NOT NULL,  -- LEARN, COMPACT, EVALUATE, DECIDE, ACT, REVERSE
  timestamp         TEXT NOT NULL,
  prev_event_hash   TEXT,           -- hash chain link
  
  -- Causal links (JSON array of event_ids)
  caused_by         TEXT,           -- what triggered this event
  informed_by       TEXT,           -- what context was available
  
  -- Content
  content_hash      TEXT NOT NULL,  -- SHA-256 of event payload
  payload           TEXT NOT NULL,  -- canonical JSON of event data
  
  -- Chain integrity
  event_hash        TEXT NOT NULL,  -- SHA-256(event_id + prev_event_hash + content_hash)
  
  -- Optional: link to PoA attestation
  attestation_id    TEXT,
  FOREIGN KEY (attestation_id) REFERENCES poa_attestations(attestation_id)
);

CREATE INDEX idx_poh_type ON poh_events(event_type);
CREATE INDEX idx_poh_timestamp ON poh_events(timestamp);
```

### 10.4 Chain Verification

```
function verifyChain(events: PoHEvent[]): VerificationResult {
  let expectedPrevHash = null;
  const breaks: number[] = [];
  
  for (let i = 0; i < events.length; i++) {
    const event = events[i];
    
    // Verify hash chain
    if (event.prev_event_hash !== expectedPrevHash) {
      breaks.push(i);  // Chain break: tampering or missing event
    }
    
    // Verify content integrity
    const recomputedHash = SHA256(event.event_id + event.prev_event_hash + event.content_hash);
    if (recomputedHash !== event.event_hash) {
      breaks.push(i);  // Content was modified post-attestation
    }
    
    expectedPrevHash = event.event_hash;
  }
  
  return {
    valid: breaks.length === 0,
    chainLength: events.length,
    breaks: breaks,
    firstEvent: events[0]?.timestamp,
    lastEvent: events[events.length - 1]?.timestamp
  };
}
```

### 10.5 Dispute Resolution Protocol

When a stakeholder challenges an agent's action:

```
1. Identify the action's event_id in the PoH chain
2. Traverse caused_by links backward to build the causal tree
3. For each EVALUATE event in the tree:
   a. Verify the constraint was present (PoA attestation)
   b. Verify the evaluation preceded the decision (PoH ordering)
   c. Verify the chain has no breaks between constraint and action
4. Produce a human-readable causal report:

   "Email to contact@acme.com (evt_07, 2026-03-15T14:32:01Z)
    ← Decision: PERMIT, confidence 0.91 (evt_06)
    ← Guardrail check: no pricing content detected (evt_05)
    ← Trigger: follow_up_7day matched, last contact 8 days ago (evt_04)
    ← Rule 'no_pricing_auto' was active since 2026-03-01 (evt_01)
    ← Rule survived 3 compaction events (evt_02, evt_19, evt_34)
    
    Chain integrity: ✅ No breaks. 7 events verified."
```

---

## 11. Memory Metabolism: Temporal Decay with Proof of Freshness

### 11.1 The Accumulation Problem

Fact extraction (Section 6) stores facts permanently. Over months of operation:
- Thousands of file paths accumulate (most to files since deleted or renamed)
- Hundreds of config values pile up (many superseded)
- Command history grows unbounded
- The facts table becomes a haystack, degrading retrieval precision

Human memory solves this with forgetting. Not random forgetting -- metabolic forgetting, where memories decay at rates proportional to their type and usage.

### 11.2 Metabolic Rates by Fact Type

Each fact type has an intrinsic half-life -- the time after which its relevance probability drops below 50%, absent any reinforcement:

```
Fact Type        Half-Life    Rationale
─────────────    ─────────    ──────────────────────────────────────
decision         ∞            Decisions are permanent until explicitly reversed.
                              A decision made 2 years ago is still the active
                              decision if never contradicted.

config           90 days      Configs change. A DB URL from 6 months ago is
                              likely stale. But configs referenced recently
                              are probably current.

file_path        30 days      Codebases evolve. Paths from last month may not
                              exist. But paths in active development stay fresh.

identifier       14 days      Commit hashes, PR numbers, task IDs. Relevant
                              during active work, quickly obsolete after.

url              60 days      URLs are semi-stable. Documentation links last
                              longer than API endpoints.

command          7 days       Shell commands are situational. The pattern
                              matters, not the specific invocation.

error            60 days      Error patterns recur. The specific stack trace
                              fades but the error class remains useful.
```

### 11.3 Reinforcement and Decay

Facts don't decay on a fixed schedule. They decay based on **usage** -- specifically, how often they're referenced by other facts, retrievals, or attestations.

```
Relevance(fact, t) = base_relevance * 2^(-t / half_life) * reinforcement_multiplier

Where:
  t = time since last reference (not since creation)
  half_life = type-specific metabolic rate
  reinforcement_multiplier = 1 + log2(reference_count + 1)
```

Every time a fact is:
- Retrieved by RMR → reference_count += 1, last_referenced = now
- Included in a PoA attestation → reference_count += 2 (attestations are high-signal)
- Cross-referenced by another fact → reference_count += 1
- Injected into a MUST PRESERVE block → last_referenced = now

Facts that are never referenced naturally decay toward zero relevance. Facts that keep being useful stay indefinitely.

### 11.4 Decay Protocol

```
Periodic job (daily):

1. For each fact where Relevance(fact, now) < DECAY_THRESHOLD (0.1):
   a. Mark as "decayed" (don't delete -- soft decay)
   b. Remove from active retrieval indexes
   c. Keep in cold storage (recoverable via deep RMR)

2. For each fact where Relevance(fact, now) < ARCHIVE_THRESHOLD (0.01):
   a. Mark as "archived"
   b. Remove from hot storage
   c. Compress into cold archive with PoH event:
      [DECAY] fact_id=f_123, type=file_path, age=184d, references=0

3. Never hard-delete facts. Archived facts are recoverable.
   The PoH chain proves they existed. Hard deletion would
   break the chain and destroy forensic capability.
```

### 11.5 Proof of Freshness

The inverse of decay: **can you prove a fact is current, not stale?**

```
Freshness(fact) = {
  last_referenced:    timestamp of most recent retrieval/attestation
  reference_count:    total references since creation
  age:                time since creation
  relevance_score:    computed Relevance() value
  verified:           was this fact verified against source? (bool)
  verification_date:  when was it last verified?
}
```

When an agent uses a fact in a decision (e.g., "the DB is on port 5432"), the freshness metadata tells you: this fact was extracted 47 days ago, referenced 12 times since, last verified 3 days ago. That's a fresh fact. Compare with: extracted 200 days ago, referenced once, never verified. That's a stale fact the agent should re-verify before relying on.

RMR can incorporate freshness as a retrieval signal: prefer fresh facts over stale ones, and flag stale facts for re-verification when they surface.

---

## 12. Contradiction Detection: Decision Chains and Conflict Resolution

### 12.1 The Overwrite Problem

Current fact storage uses upsert: same (conversation, type, key) → newer value wins. This silently destroys history:

```
March 1:  config:DB_PORT = 5432  ← stored
March 15: config:DB_PORT = 5433  ← overwrites silently
```

Was this an intentional change or a mistake? The system doesn't know because it only keeps the latest value. Worse: if an RMR query asks "what port was the DB on during the March 3 incident?" the answer is wrong -- it returns 5433, which wasn't the value at that time.

### 12.2 Versioned Fact Storage

Replace upsert with versioned append:

```sql
CREATE TABLE retention_facts_v2 (
  fact_id           TEXT PRIMARY KEY,
  conversation_id   INTEGER NOT NULL,
  fact_type         TEXT NOT NULL,
  key               TEXT NOT NULL,
  value             TEXT NOT NULL,
  confidence        REAL NOT NULL DEFAULT 0.5,
  source_message_id INTEGER,
  summary_id        TEXT,
  created_at        TEXT NOT NULL,
  superseded_by     TEXT,           -- fact_id of the newer version
  superseded_at     TEXT,           -- when this fact was superseded
  contradiction     BOOLEAN DEFAULT FALSE,  -- flagged if conflicting
  
  -- Unique per version, not per key
  UNIQUE(conversation_id, fact_type, key, created_at)
);
```

Now the same key can have multiple versions:

```
f_001: config:DB_PORT = 5432  (created: Mar 1, superseded_by: f_047, superseded_at: Mar 15)
f_047: config:DB_PORT = 5433  (created: Mar 15, superseded_by: NULL)
```

Query for current value: `WHERE key = 'DB_PORT' AND superseded_by IS NULL`
Query for historical value: `WHERE key = 'DB_PORT' AND created_at <= '2026-03-03'`

### 12.3 Decision Chains

Decisions are special. They're not values that change -- they're choices that may be reversed, refined, or superseded by new decisions. A decision chain captures this:

```
Decision chain: "Pipeline page"

d_001: "Kill pipeline page, replace with accounts view"
       (Mar 13, confidence: 0.95, context: "kanban unusable at 670 accounts")
       
d_002: "Pipeline page stays removed, accounts table is working well"
       (Mar 20, confidence: 0.90, type: REINFORCEMENT, reinforces: d_001)
       
d_003: "Reinstate pipeline when HubSpot integration lands"
       (Mar 28, confidence: 0.85, type: CONDITIONAL_REVERSAL, 
        reverses: d_001, condition: "HubSpot integration complete")
```

The chain tells you:
- Current state: pipeline is removed (d_001 active, d_002 reinforces)
- Future state: pipeline returns when HubSpot ships (d_003 is conditional)
- History: the full reasoning at each decision point

### 12.4 Conflict Detection Algorithm

```
function detectConflicts(newFact: Fact): ConflictResult {
  // Find existing facts with same (type, key)
  existing = getFacts(newFact.conversation_id, newFact.type, newFact.key);
  
  if (existing.length === 0) return { conflict: false };
  
  latest = existing.filter(f => f.superseded_by === null)[0];
  
  if (!latest) return { conflict: false };
  
  // Same value → reinforcement (update reference count, no conflict)
  if (latest.value === newFact.value) {
    reinforceFact(latest.fact_id);
    return { conflict: false, reinforced: latest.fact_id };
  }
  
  // Different value → potential conflict
  // Check if it's a natural evolution or a contradiction
  
  if (newFact.type === 'decision') {
    // Decisions evolve. Link as chain, don't flag as conflict.
    return {
      conflict: false,
      chain: true,
      supersedes: latest.fact_id,
      type: classifyDecisionChange(latest, newFact)
      // REINFORCEMENT, REFINEMENT, REVERSAL, CONDITIONAL_REVERSAL
    };
  }
  
  if (newFact.type === 'config' || newFact.type === 'identifier') {
    // Configs and identifiers change legitimately.
    // Supersede the old value, flag if change is large.
    const magnitude = changeDistance(latest.value, newFact.value);
    return {
      conflict: magnitude > HIGH_THRESHOLD,
      supersedes: latest.fact_id,
      changeMagnitude: magnitude,
      alert: magnitude > HIGH_THRESHOLD 
        ? `${newFact.key} changed from ${latest.value} to ${newFact.value}` 
        : null
    };
  }
  
  // All other types: flag for review
  return {
    conflict: true,
    existing: latest,
    new: newFact,
    alert: `Contradiction: ${newFact.type}:${newFact.key} = "${newFact.value}" vs existing "${latest.value}"`
  };
}
```

### 12.5 Contradiction Resolution Strategies

When a conflict is detected:

```
Strategy 1: ALERT (default for high-magnitude changes)
  → Log the contradiction
  → Add PoH event: [CONFLICT] fact_id, old_value, new_value
  → Surface to user: "DB_PORT changed from 5432 to 5433. Intentional?"
  → User confirms → supersede. User denies → keep old, discard new.

Strategy 2: AUTO-SUPERSEDE (for known-evolving types)
  → Configs, identifiers: newer value wins, old value preserved in history
  → PoH event records the change
  → No user intervention unless magnitude is extreme

Strategy 3: CHAIN (for decisions)
  → Never overwrite a decision. Always chain.
  → Classify the change: reinforcement, refinement, reversal, conditional
  → The chain IS the history. No data loss.

Strategy 4: DEFER (for low-confidence extractions)
  → If newFact.confidence < 0.5: don't supersede
  → Store as "candidate" fact, pending verification
  → RMR can flag: "I found two conflicting values for X, the newer one has low confidence"
```

---

## 13. Pattern Memory: Emergent Knowledge Extraction

### 13.1 The Implicit Knowledge Gap

Sections 3-12 handle **explicit** knowledge -- things that were stated, decided, configured, or commanded. But the most valuable knowledge about a user is often **implicit** -- patterns that emerge from hundreds of interactions but were never directly articulated.

Examples:
- "When the user says 'interesting,' they're being polite. The idea is dead."
- "The user responds to emails fastest between 7-9 AM Tuesday-Thursday."
- "Proposals with cost breakdowns get approved 3x more often than those without."
- "The user always asks about risks second. Lead with benefits, then risks."

These patterns are invisible to fact extraction (no regex matches) and invisible to RMR (no single message contains them). They exist only in the aggregate.

### 13.2 Pattern Extraction Architecture

```
Periodic job (weekly or on significant data milestones):

1. Sample messages across time windows:
   - Recent (last 7 days): 100 messages
   - Medium (last 30 days): 50 messages  
   - Historical (last 90 days): 30 messages

2. Group by interaction type:
   - Decision exchanges (proposal → response)
   - Scheduling patterns (when, how often, preferences)
   - Communication patterns (length, tone, time of day)
   - Correction patterns (what gets corrected, how)

3. LLM analysis (not regex -- this requires understanding):
   Prompt: "Analyze these interactions. Identify recurring patterns
   in the user's behavior, preferences, and decision-making.
   For each pattern:
   - State the pattern clearly
   - Cite 3+ specific examples from the messages
   - Rate confidence (how consistent is the pattern?)
   - Rate utility (how useful is this for future interactions?)"

4. Store as pattern facts:
   {
     type: "pattern",
     key: "decision_style_cost_breakdowns",
     value: "Proposals with cost breakdowns get approved 3x more often",
     confidence: 0.82,
     evidence: [msg_id_1, msg_id_2, msg_id_3, msg_id_4, msg_id_5],
     first_observed: "2026-02-15",
     last_validated: "2026-03-10",
     observation_count: 12
   }
```

### 13.3 Pattern Validation Loop

Patterns aren't permanent. They must be continuously validated:

```
function validatePattern(pattern: PatternFact): ValidationResult {
  // Get recent interactions that should exhibit this pattern
  recentExamples = getRecentInteractions(pattern.interaction_type, last_30_days);
  
  // Count confirmations vs. violations
  confirmations = 0;
  violations = 0;
  for (example of recentExamples) {
    if (exhibitsPattern(example, pattern)): confirmations++
    else: violations++
  }
  
  consistency = confirmations / (confirmations + violations);
  
  if (consistency > 0.7):
    // Pattern holds. Reinforce.
    updateConfidence(pattern, consistency);
    return { valid: true, consistency };
    
  if (consistency < 0.3):
    // Pattern broken. Decay aggressively.
    decayPattern(pattern, rate: 5x);
    addPoHEvent(PATTERN_BROKEN, pattern.key, consistency);
    return { valid: false, consistency };
    
  // Ambiguous. Keep but flag for review.
  return { valid: "uncertain", consistency };
}
```

### 13.4 Pattern Hierarchy

Patterns exist at different levels of abstraction:

```
Level 1: Behavioral (observable actions)
  "User responds within 5 minutes to messages about family scheduling"
  "User never approves spending over $500 without sleeping on it"
  
Level 2: Preferential (inferred preferences)  
  "User prefers bullet points over prose for technical content"
  "User wants bad news delivered first, then solutions"
  
Level 3: Strategic (decision-making frameworks)
  "User evaluates new projects on: revenue potential, time commitment, family impact"
  "User says yes to 80% of proposals that include a prototype"
  
Level 4: Relational (interpersonal patterns)
  "User communicates differently with [person A] vs [person B]"
  "User's urgency language escalates: 'when you can' → 'today' → 'now'"
```

Higher levels are harder to extract, require more data, and are more valuable. Level 1 patterns emerge from ~50 interactions. Level 4 patterns might require 500+.

### 13.5 Pattern Memory and RMR Integration

Patterns serve as **meta-anchors** for regressive retrieval:

```
Query: "How should I frame this proposal for the user?"

RMR without patterns:
  → Search for "proposal" → find specific proposals
  → No generalizable insight
  → Answer: "Here are some past proposals" (unhelpful)

RMR with patterns:
  → Check pattern facts: "proposals with cost breakdowns approved 3x more"
  → Check pattern facts: "user evaluates on revenue, time, family impact"
  → Check pattern facts: "user wants bad news first, then solutions"
  → Answer: "Lead with cost breakdown, address family time impact,
     present risks before the solution, include a prototype link"
  → Evidence: 12 historical interactions supporting these patterns
```

Patterns transform retrieval from "what happened before?" to "what should happen next?"

### 13.6 Privacy and Pattern Sensitivity

Pattern extraction touches on deeply personal behavioral data. Constraints:

```
1. Patterns never leave the local system (no cloud pattern storage)
2. Pattern extraction runs on-device only
3. Patterns about third parties require explicit consent
4. Users can view, edit, and delete any extracted pattern
5. Pattern facts are subject to the same PoA attestation --
   if the agent uses a pattern to make a decision, the pattern
   is in the attention set and provably cited
6. No pattern extraction on messages marked private/sensitive
```

---

## 14. Unified Architecture: VAMA

### 14.1 Verifiable Agent Memory Architecture

Sections 1-13 describe individual components. Together they form **VAMA** -- a Verifiable Agent Memory Architecture:

```
                    ┌─────────────────────────┐
                    │     Agent Actions        │
                    │  (emails, decisions,     │
                    │   delegations, etc.)     │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Proof of Attention     │
                    │  (attestation + Merkle)  │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    Proof of History      │
                    │   (hash chain + causal   │
                    │    links + ordering)     │
                    └────────────┬────────────┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
┌─────────▼──────────┐ ┌────────▼─────────┐ ┌─────────▼──────────┐
│  Structured Facts   │ │  Summary DAG     │ │  Pattern Memory    │
│  (extraction,       │ │  (compaction,    │ │  (emergent,        │
│   versioned,        │ │   LCM engine,    │ │   validated,       │
│   contradiction-    │ │   MUST PRESERVE) │ │   hierarchical)    │
│   detected)         │ │                  │ │                    │
└─────────┬──────────┘ └────────┬─────────┘ └─────────┬──────────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │  Regressive Retrieval    │
                    │  (MCTS-inspired,        │
                    │   multi-agent,          │
                    │   confidence-gated)     │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Memory Metabolism     │
                    │  (decay, reinforcement, │
                    │   freshness proofs)     │
                    └─────────────────────────┘
```

### 14.2 Information Flow

```
Message arrives
  → Fact extraction (regex, <1ms)
  → Contradiction detection (compare existing facts)
  → Store versioned fact
  
Compaction triggers  
  → Extract facts from chunk
  → Build MUST PRESERVE block
  → Create compaction attestation (PoA)
  → Append to PoH chain
  → Summarize with injection
  → Verify preservation score
  
Agent takes autonomous action
  → Snapshot attention set
  → Verify constraints present (C ⊂ A)
  → Build Merkle tree
  → Create action attestation (PoA)
  → Append to PoH chain
  → Execute action
  
Retrieval request
  → Query structured facts (instant)
  → Check pattern memory (instant)
  → Evaluate completeness
  → If incomplete: regressive retrieval through DAG
  → Use PoH attestation index for targeted expansion
  → Return with confidence score + evidence chain
  
Periodic maintenance
  → Memory metabolism: decay unreferenced facts
  → Pattern extraction: identify new patterns from recent data
  → Pattern validation: verify existing patterns still hold
  → Chain integrity check: verify PoH hash chain
  → Freshness audit: flag stale facts in active use
```

### 14.3 Theoretical Bounds

**Storage:** O(n) where n = total messages ever processed. Source messages are append-only. Facts, attestations, and patterns grow linearly with conversation volume. For a personal agent: ~1GB/year. For an enterprise agent with 100 users: ~100GB/year. Both trivially affordable.

**Retrieval (best case):** O(depth) when PoH attestation index provides a direct lookup path. No search required -- follow the chain to the source.

**Retrieval (worst case):** O(b^d) where b = branching factor of the summary DAG and d = depth. This is the MCTS case where no anchor point exists and the agent must explore the tree. Multi-agent parallelism reduces wall-clock time to O(d) with O(b^d) total compute.

**Fact extraction:** O(m * p) where m = message length and p = pattern count. With ~50 regex patterns and average message length of 500 chars, this is effectively constant time.

**Attestation:** O(k) where k = number of components in the attention set. Merkle tree construction is linear in the number of leaves. For typical agents, k < 10. Effectively constant time.

**Memory metabolism:** O(f) where f = total facts in the store. Daily decay scan touches each fact once. At 10,000 facts (2+ years of conversation), this completes in milliseconds.

### 14.4 Completeness Theorem (Informal)

**Claim:** Given VAMA, any piece of information that was ever present in the agent's message history is recoverable in bounded time, with cryptographic proof that it was (or was not) available to the agent at any specified decision point.

**Argument:**
1. Source messages are never deleted (append-only storage). Therefore all information exists in the store.
2. Structured fact extraction creates anchors into the source messages. For any query matching a fact type, retrieval is O(1) via the facts index.
3. For queries not matching any fact type, RMR traverses the summary DAG to source messages. The DAG is complete (every source message is a leaf of some summary). Therefore all information is reachable.
4. PoH attestations create a second index, mapping every autonomous action and compaction event to its decision context. This index is complete for all attested events.
5. Multi-agent parallel search ensures retrieval completes in bounded wall-clock time even for worst-case DAG exploration.
6. Proof of freshness via metabolism metadata distinguishes current facts from stale facts, preventing the "right answer from the wrong time" problem.

**Caveats:**
- Implicit knowledge (patterns) may not be recoverable if the pattern extraction job hasn't run or the pattern has decayed. Patterns are probabilistic, not guaranteed.
- Information present only in images, audio, or non-text attachments is not captured by regex extraction. Multi-modal extractors would be needed.
- The "bounded time" claim depends on available compute. Deep regression on years of history with no anchor points could take minutes, not milliseconds.

### 14.5 Revised Implementation Plan

```
Phase 1: Compaction Attestations              ~100 lines   (builds on existing A-C)
Phase 2: Versioned Fact Storage               ~150 lines   (schema migration + conflict detection)
Phase 3: Proof of History Chain               ~200 lines   (hash chain + causal links)
Phase 4: Memory Metabolism                    ~200 lines   (decay, reinforcement, freshness)
Phase 5: Action Attestations (Fox)            ~200 lines   (draft-generator integration)
Phase 6: Regressive Retrieval                 ~400 lines   (MCTS algorithm + completeness evaluator)
Phase 7: Verification API + Dashboard         ~300 lines   (API + UI widget)
Phase 8: Pattern Memory                       ~500 lines   (extraction, validation, hierarchy)
Phase 9: Chain Integrity + Monitoring         ~150 lines   (cron verification + alerting)

Total: ~2,200 lines across 9 phases
```

---

*This document is a living spec. Version 0.2 adds Proof of History, Memory Metabolism, Contradiction Detection, Pattern Memory, and the unified VAMA architecture. Implementation details will be refined during build phases.*
