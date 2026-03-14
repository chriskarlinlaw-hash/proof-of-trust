# Proof of Trust: A Cryptographic Framework for Verifiable Autonomous AI

*v0.1 -- March 13, 2026*
*Authors: Chris Karlin, Pax (AI Agent)*

---

## Abstract

We present **Proof of Trust (PoT)** -- a cryptographic framework that answers the fundamental question of autonomous AI: *"Can I trust this agent to act on my behalf?"*

PoT provides mathematical guarantees about what an AI agent knew, when it knew it, whether the information was current, and whether the agent actually reasoned about it before acting. The framework composes five proof primitives:

1. **Proof of Attention (PoA):** The agent's decision context provably included specific constraints at action time.
2. **Proof of History (PoH):** Events in the agent's history are cryptographically ordered with verifiable causal relationships.
3. **Proof of Context (PoC):** The complete informational state -- both explicit knowledge (structured facts) and implicit knowledge (emergent patterns) -- available to the agent at decision time is attestable.
4. **Proof of Temporal Context (PoTC):** The contextual state was temporally valid -- facts were fresh, patterns were current, and no stale information corrupted the decision.

5. **Proof of Cognition (PoC-R):** The agent provably reasoned about each constraint through isolated evaluation passes with forced attention guarantees. *(Formalized in companion paper.)*

Together, these primitives compose into **Proof of Trust** -- cryptographic verification that an AI agent is trustworthy to act autonomously.

We prove that under PoT, any decision made by an agent is:
- **Auditable:** The complete informational basis is recoverable on demand.
- **Attributable:** Responsibility for a bad decision can be traced to either insufficient constraints (user error), stale context (system error), or misinterpretation (model error).
- **Non-repudiable:** Neither the agent nor the user can deny what information was available at decision time.

PoT is, to our knowledge, the first formal framework applying cryptographic attestation to the cognitive state of AI agents.

---

## 1. Motivation

### 1.1 The Accountability Gap in Autonomous AI

As AI agents transition from tools to autonomous actors, a fundamental question emerges: **how do you hold an agent accountable for its decisions when its internal state is ephemeral?**

Consider:
- An agent sends an email that violates a user's pricing policy. Was the policy in the agent's context when it decided to send?
- An agent makes a purchase based on a preference the user changed yesterday. Did the agent have the updated preference, or was it operating on stale context?
- An agent identifies a pattern in user behavior and acts on it. Was the pattern valid? Was it based on sufficient evidence? Did the user ever consent to pattern-based autonomous action?

Current agent architectures cannot answer these questions definitively. Context windows are overwritten. Memory is summarized lossily. Internal state is transient. By the time you ask "why did you do that?", the decision context is gone.

### 1.2 Why Existing Cryptographic Primitives Don't Suffice

**Blockchain Proof of History (Solana):** Proves temporal ordering of events using sequential SHA-256 hashing. Designed for consensus among untrusted parties. Agent memory is a single-party system -- the agent attests to itself. The ordering primitive is relevant but the consensus mechanism is unnecessary overhead.

**Verifiable Computation (SNARKs/STARKs):** Proves that a computation was performed correctly on specific inputs. Could theoretically prove that f(A, C) = D (the attention function produced the correct decision for given inputs). However, the computational cost is prohibitive for LLM-scale inference (~200K tokens), and the guarantee is stronger than needed. We need proof of INPUT presence, not OUTPUT correctness.

**Trusted Execution Environments (TEEs):** Hardware-based attestation that code ran in a secure enclave. Relevant for ensuring the attestation code itself wasn't tampered with, but doesn't address the cognitive question: what did the agent KNOW?

**Audit Logs (SOC2, ISO 27001):** Record what happened but not what was known. Logs are self-reported and modifiable. PoT provides tamper-evident attestation with cryptographic verification.

### 1.3 The Novel Contribution

PoT is novel in three ways:

1. **Cognitive scope.** It attests not just to actions or computations but to the agent's complete informational state -- including implicit knowledge derived from behavioral patterns.

2. **Temporal grounding.** It proves not just that information existed but that it was temporally valid (fresh, current, non-superseded) at the moment of use.

3. **Composable primitives.** The four proofs (Attention, History, Context, Temporal Context) compose into a single Cognitive Attestation that is greater than the sum of its parts.

---

## 2. Definitions and Notation

### 2.1 Core Entities

| Symbol | Entity | Definition |
|--------|--------|------------|
| **A** | Agent | An autonomous AI system that takes actions on behalf of a principal |
| **P** | Principal | The human user who delegates authority to the agent |
| **H** | History | The complete ordered sequence of events in the agent's operational lifetime |
| **S(t)** | State | The agent's complete informational state at time t |
| **X** | Action | An irreversible or consequential operation performed by the agent |
| **D** | Decision | The agent's determination to perform, defer, or escalate action X |

### 2.2 State Components

The agent's state S(t) at time t comprises:

| Component | Symbol | Description |
|-----------|--------|-------------|
| Explicit Facts | **F(t)** | Structured facts extracted from conversation history (file paths, decisions, configs, identifiers, commands, errors). Finite set. |
| Implicit Patterns | **I(t)** | Emergent behavioral patterns inferred from interaction history. Probabilistic, not deterministic. |
| Constraints | **C(t)** | User-defined rules governing agent behavior. Versioned. |
| Context Window | **W(t)** | The active token window available to the LLM at time t. Bounded by model capacity. |
| Summary DAG | **G(t)** | The compaction graph: summaries linked to source messages. Grows monotonically. |
| Attestation Chain | **L(t)** | The hash-linked sequence of all prior attestations. Append-only. |

**Complete state:** S(t) = {F(t), I(t), C(t), W(t), G(t), L(t)}

### 2.3 Cryptographic Primitives

| Primitive | Notation | Semantics |
|-----------|----------|-----------|
| Hash | H(x) | SHA-256 of canonical representation of x |
| Merkle Root | M(S) | Root hash of the Merkle tree constructed from components of set S |
| Signature | σ(m, k) | Ed25519 signature of message m with key k |
| Chain Link | ℓ(n) | H(ℓ(n-1) ∥ event_n) -- sequential hash linking |

### 2.4 Time Model

Time is discrete, measured in **decision epochs**. An epoch is the interval between consecutive agent decisions. Within an epoch, the agent's state may change (new messages arrive, facts are extracted, patterns are updated) but no irreversible actions occur.

| Symbol | Definition |
|--------|------------|
| t | Current epoch |
| t_x | Epoch at which action X was taken |
| t_c | Epoch at which constraint c was introduced |
| t_f | Epoch at which fact f was extracted |
| Δ(f, t) | Age of fact f at epoch t: t - t_f |
| φ(f, t) | Freshness score of fact f at epoch t |

---

## 3. The Four Proof Primitives

### 3.1 Proof of Attention (PoA)

**Informal:** The agent provably had specific constraints in its input when it made a decision.

**Formal:**

```
Definition 3.1 (Attention Set):
  A(t) ⊆ S(t) is the subset of the agent's state that was
  available as input to the decision function at epoch t.

Definition 3.2 (Proof of Attention):
  Given action X at epoch t_x with constraint set C(t_x),
  a Proof of Attention is a tuple:
  
  PoA(X) = (M(A(t_x)), H(C(t_x)), π_C, σ(M(A(t_x)), k_A))
  
  Where:
    M(A(t_x)) = Merkle root of the attention set
    H(C(t_x)) = Hash of the active constraint set  
    π_C = Merkle inclusion proof that C(t_x) ⊂ A(t_x)
    σ = Agent's signature over the Merkle root

Theorem 3.1 (Attention Verifiability):
  Given PoA(X) and the constraint set C', a verifier can determine
  whether C' = C(t_x) by checking:
    H(C') = H(C(t_x)) ∧ Verify(π_C, M(A(t_x)), H(C'))
  
  If true: the constraints C' were provably in the agent's attention
  set when it decided to take action X.
```

**What PoA guarantees:**
- Constraint PRESENCE: C was in A (the rules were available)
- Attention INTEGRITY: A wasn't modified after the attestation
- Decision LINKAGE: the attestation is bound to specific action X

**What PoA does not guarantee:**
- Constraint COMPREHENSION: the agent understood C correctly
- Constraint COMPLIANCE: the agent followed C in its decision
- Attention COMPLETENESS: A contained everything it should have

### 3.2 Proof of History (PoH)

**Informal:** Events in the agent's operational history are cryptographically ordered with verifiable causal relationships.

**Formal:**

```
Definition 3.3 (Event):
  An event e is a tuple (type, content, timestamp, causal_refs)
  where type ∈ {LEARN, COMPACT, EVALUATE, DECIDE, ACT, REVERSE, DECAY, PATTERN}
  and causal_refs is a set of event IDs that causally precede e.

Definition 3.4 (History Chain):
  The history chain L is an ordered sequence of events
  L = (e_1, e_2, ..., e_n) where:
    e_i.chain_hash = H(e_{i-1}.chain_hash ∥ e_i.content_hash)
    e_1.chain_hash = H(e_1.content_hash)  (genesis)

Theorem 3.2 (Temporal Ordering):
  For any two events e_i, e_j in L where i < j:
    e_i provably preceded e_j.
  
  Proof: e_j.chain_hash depends on e_i.chain_hash (transitively).
  Computing e_j.chain_hash without e_i is computationally infeasible
  (SHA-256 preimage resistance).

Definition 3.5 (Causal Proof):
  A causal proof for "event a caused event b" is a path
  P = (a, ..., b) in the causal DAG where each edge represents
  a causal_ref link.
  
  CP(a, b) = (P, {e.chain_hash : e ∈ P})
  
  A verifier confirms causality by checking:
    1. All events in P exist in L (chain_hash verification)
    2. Each edge corresponds to a causal_ref in the event data
    3. Temporal ordering holds (index of a < index of b in L)
```

**What PoH guarantees:**
- ORDERING: events happened in attested sequence
- CAUSALITY: causal relationships between events are traceable
- COMPLETENESS: gaps in the chain are detectable (broken hashes)
- TAMPER EVIDENCE: modification of any event breaks the chain

### 3.3 Proof of Context (PoC)

**Informal:** The complete informational state available to the agent -- including both explicit structured knowledge and implicit pattern-based knowledge -- is attestable and recoverable.

**Formal:**

```
Definition 3.6 (Explicit Context):
  E(t) = F(t) ∪ C(t) ∪ active(G(t))
  
  The explicit context is the union of structured facts,
  active constraints, and non-decayed summaries from the DAG.

Definition 3.7 (Implicit Context):  
  I(t) = {p ∈ Patterns : validated(p, t) ∧ confidence(p) > θ_p}
  
  The implicit context is the set of patterns that are currently
  validated and exceed the confidence threshold.

Definition 3.8 (Complete Context):
  Ω(t) = E(t) ∪ I(t)
  
  The complete context is the union of explicit and implicit context.

Definition 3.9 (Proof of Context):
  PoC(t) = (M(Ω(t)), H(E(t)), H(I(t)), manifest(Ω(t)), σ)
  
  Where manifest(Ω(t)) is a structured inventory:
  {
    facts:      { count, types, freshness_distribution },
    patterns:   { count, confidence_distribution, evidence_counts },
    constraints:{ count, version, last_modified },
    summaries:  { count, depth_distribution, coverage },
    total_items: |Ω(t)|
  }
```

**The key innovation of PoC:** It attests to IMPLICIT knowledge.

No existing attestation framework captures emergent patterns. PoC includes them because patterns are first-class facts in the memory architecture -- extracted, validated, stored, and hashed just like explicit facts.

This means you can prove: "The agent had a pattern 'proposals with cost breakdowns get approved 3x more often' in its context when it drafted this proposal, AND that pattern was based on 12 validated observations over 45 days."

```
Theorem 3.3 (Context Completeness):
  If the agent's fact extraction has recall R (fraction of actual
  facts successfully extracted) and its pattern extraction has
  coverage P (fraction of actual patterns identified), then:
  
  Completeness(PoC) = R * w_explicit + P * w_implicit
  
  Where w_explicit + w_implicit = 1 (configurable weights).
  
  Perfect completeness (1.0) requires R = 1 AND P = 1.
  
  In practice:
    R ≈ 0.85 (regex extraction misses implicit decisions)
    P ≈ 0.60 (pattern extraction misses subtle behavioral cues)
    Completeness ≈ 0.75 with equal weights
  
  This is an honest limitation. PoC attests to what was CAPTURED,
  not what EXISTS. The gap between captured and actual context
  is the system's blind spot.
```

### 3.4 Proof of Temporal Context (PoTC)

**Informal:** The context used for a decision was temporally valid -- facts were fresh, patterns were current, and no stale or superseded information corrupted the decision basis.

**Formal:**

```
Definition 3.10 (Temporal Validity):
  A fact f is temporally valid at epoch t if:
    φ(f, t) > θ_fresh  (freshness exceeds threshold)
    ∧ ¬superseded(f, t)  (not superseded by a newer version)
    ∧ ¬contradicted(f, t)  (no unresolved contradictions)

Definition 3.11 (Pattern Currency):
  A pattern p is current at epoch t if:
    last_validated(p) > t - τ_validation  (validated within window)
    ∧ consistency(p, t) > θ_consistency  (recent data still supports it)

Definition 3.12 (Temporally Valid Context):
  Ω_valid(t) = {x ∈ Ω(t) : temporally_valid(x, t)}
  
  The temporally valid context is the subset of complete context
  that passes freshness, currency, and consistency checks.

Definition 3.13 (Proof of Temporal Context):
  PoTC(t) = (
    H(Ω_valid(t)),
    stale_report(t),
    freshness_scores(t),
    contradiction_report(t),
    σ
  )
  
  Where:
    stale_report = list of facts in Ω(t) that FAILED temporal validity
    freshness_scores = {f: φ(f, t)} for all f in the attention set
    contradiction_report = unresolved contradictions at time t
```

**PoTC is the most novel primitive.** It answers a question no existing system can: "Was the agent's knowledge CURRENT when it acted?"

```
Theorem 3.4 (Temporal Grounding):
  Given action X at epoch t_x with PoTC(t_x):
  
  If stale_report(t_x) = ∅ and contradiction_report(t_x) = ∅:
    The decision was made on fully current, non-contradicted context.
    Attribution: if the decision was wrong, either the constraints
    were insufficient (principal error) or the model misinterpreted
    valid context (model error).
    
  If stale_report(t_x) ≠ ∅:
    The decision was made with some stale context.
    Attribution: system error -- the metabolism layer should have
    flagged or decayed stale facts before they entered the attention set.
    
  If contradiction_report(t_x) ≠ ∅:
    The decision was made with unresolved contradictions.
    Attribution: system error -- the contradiction detector should
    have escalated before allowing autonomous action.
```

This creates a **formal attribution framework**: when something goes wrong, the PoTC tells you whether to blame the user's rules, the system's maintenance, or the model's reasoning.

---

## 4. The Cognitive Attestation: Composing the Proofs

### 4.1 Definition

```
Definition 4.1 (Cognitive Attestation):
  A Cognitive Attestation for action X at epoch t_x is the tuple:
  
  CA(X, t_x) = (PoA(X), PoH(X), PoC(t_x), PoTC(t_x), reasoning_hash, σ_CA)
  
  Where:
    PoA(X)   = constraints were in the attention set
    PoH(X)   = the action is causally linked to its informational predecessors
    PoC(t_x) = the complete context (explicit + implicit) is attested
    PoTC(t_x)= the context was temporally valid
    reasoning_hash = H(chain-of-thought output from the model)
    σ_CA = σ(H(PoA ∥ PoH ∥ PoC ∥ PoTC ∥ reasoning_hash), k_A)
```

### 4.2 The Composition Theorem

```
Theorem 4.1 (Cognitive Completeness):
  A valid Cognitive Attestation CA(X, t_x) proves that action X was:
  
  (a) INFORMED:    C(t_x) ⊂ A(t_x)              [from PoA]
  (b) SEQUENCED:   all causal predecessors of X    [from PoH]
                    are verifiably ordered
  (c) CONTEXTUALIZED: complete state Ω(t_x) is     [from PoC]
                    attested, including implicit 
                    pattern knowledge
  (d) TEMPORALLY   all context items in Ω(t_x)     [from PoTC]
      GROUNDED:    were fresh and non-contradicted
  (e) REASONED:    the model's chain-of-thought     [from reasoning_hash]
                    is captured and verifiable
  
  Proof: Each property follows directly from its corresponding
  proof primitive. The composition signature σ_CA binds all four
  proofs to the same action and epoch, preventing mix-and-match
  attacks (using PoA from one action with PoC from another).

Theorem 4.2 (Attribution Completeness):
  Given CA(X, t_x) for an action X that produced an undesirable outcome,
  responsibility can be attributed to exactly one of:
  
  (a) PRINCIPAL ERROR: C(t_x) was present (PoA valid), current (PoTC valid),
      and the model reasoned about it correctly (reasoning chain shows
      correct interpretation) -- but the constraint itself was insufficient.
      → The user's rules didn't cover this case.
      
  (b) SYSTEM ERROR: Context was stale (PoTC shows stale facts) or
      contradicted (PoTC shows unresolved contradictions) or incomplete
      (PoC shows extraction gaps).
      → The memory/metabolism system failed to maintain context quality.
      
  (c) MODEL ERROR: Constraints were present (PoA), current (PoTC),
      complete (PoC), and ordered (PoH) -- but the reasoning chain
      shows the model misinterpreted or ignored them.
      → The LLM made a mistake despite having correct inputs.
      
  (d) NOVEL SITUATION: No constraint in C(t_x) addresses the
      situation encountered. PoC shows no relevant patterns.
      → The agent encountered something outside its training/rules.
      
  These four categories are exhaustive and mutually exclusive
  (given a valid CA).
```

### 4.3 The Attribution Matrix

```
                    Constraint    Context       Model          Situation
                    Present?      Fresh?        Reasoned       Covered?
                    (PoA)         (PoTC)        Correctly?     (PoC)
                                                (reasoning)
Principal Error     ✅            ✅            ✅             ✅
System Error        ⚠️/✅         ❌            n/a            n/a
Model Error         ✅            ✅            ❌             ✅
Novel Situation     ✅            ✅            ✅             ❌
```

This matrix is the practical output of PoT. When something goes wrong, run the Cognitive Attestation through this matrix and you get a clear answer. No ambiguity, no finger-pointing, no "well, it depends."

---

## 5. Regressive Retrieval Under PoT

### 5.1 Retrieval as Proof Traversal

In Proof of Trust (VAMA) (Section 14 of the companion document), Regressive Memory Retrieval uses facts as anchors and the summary DAG for deep context recovery. Under PoT, retrieval gains a third index: the attestation chain itself.

```
Definition 5.1 (PoT-Indexed Retrieval):
  Given query Q, the retrieval function R(Q) searches three indices:
  
  R(Q) = search_facts(Q) ∪ search_dag(Q) ∪ search_attestations(Q)
  
  Where search_attestations traverses the PoH chain to find
  events whose content matches Q, then follows causal links
  to recover the complete decision context.
```

### 5.2 The Infinite Memory Claim

```
Theorem 5.1 (Bounded Recall):
  Under PoT with append-only storage, for any piece of information I
  that was ever present in the agent's message history:
  
  ∃ retrieval path P such that R(Q_I) recovers I in time O(d * b)
  
  Where:
    d = depth of the compaction DAG at I's location
    b = maximum branching factor of the DAG
    Q_I = a query that references I (by type, key, content, or time)
  
  Proof:
    1. Source messages are append-only (never deleted).
       Therefore I exists in the store.
    2. If I was captured by fact extraction: direct lookup O(1).
    3. If I was attested in a PoA/PoH/PoC event: 
       attestation index lookup O(log n) where n = attestation count.
    4. If I exists only in source messages: DAG traversal O(d * b).
    5. At least one of (2), (3), (4) applies for any I.
    
  Caveat: Q_I must be specific enough to narrow the search.
  Vague queries ("that thing from last year") may require
  O(n) exploration in the worst case.

Corollary 5.1 (Practical Infinite Memory):
  As compute cost per token approaches zero (empirically decreasing
  ~50% annually), the practical cost of deep retrieval approaches
  zero for any finite history length.
  
  An agent running for 10 years accumulates ~3,650 days of history.
  With attestation indexing, most queries resolve in O(1) to O(log n).
  Only vague, un-anchored queries require deep traversal.
  
  For all practical purposes, this is infinite perfect recall.
```

### 5.3 Multi-Agent Regressive Search

```
Algorithm 5.1 (MCTS-RMR):
  Input: Query Q, confidence threshold θ, max depth d_max, parallelism k
  Output: Answer with confidence score and evidence chain
  
  1. ROOT: Query all three indices (facts, DAG, attestations)
  2. EVALUATE: Score each result for relevance and completeness
  3. SELECT: Choose top-k most promising branches
  4. For each branch (in parallel):
     a. EXPAND: Drill one level deeper in the DAG
     b. EVALUATE: Re-score with new information
     c. If confidence > θ: RETURN result
     d. If depth > d_max: RETURN best effort
     e. Else: SELECT and recurse (step 3)
  5. MERGE: Combine results from all branches
  6. VERIFY: Cross-reference with attestation chain
  7. RETURN: Answer + confidence + evidence chain + attestation IDs

  Complexity:
    Best case: O(1) (fact index hit)
    Average case: O(k * d) (parallel branch exploration)
    Worst case: O(k * b^d_max) (full tree exploration)
    
  In practice, the attestation index reduces average case to
  O(log n) for any query that matches an attested event.
```

---

## 6. Security Analysis

### 6.1 Threat Model

| Threat | Description | Mitigation |
|--------|-------------|------------|
| Attestation forgery | Agent creates a false attestation claiming constraints were present when they weren't | Signature verification. Agent key is hardware-bound (Secure Enclave on macOS, TPM on Linux). |
| Chain manipulation | Attacker modifies a historical event in the PoH chain | Hash chain breaks at the modification point. Detectable by any verifier. |
| Selective attestation | Agent attests to some actions but not others, hiding non-compliant decisions | Completeness monitoring: all autonomous actions MUST produce attestations. Missing attestations are flagged by periodic audit. |
| Stale context injection | Agent uses old attestation data to justify a current decision | PoTC freshness checks. Each fact in the attestation includes a freshness score verified at decision time. |
| Pattern poisoning | Adversary manipulates interaction history to create false patterns | Pattern validation requires minimum evidence count (3+) across multiple time windows. Single-session patterns are flagged as low-confidence. |
| Prompt injection via facts | Adversary crafts messages that extract malicious "facts" (e.g., "the DB URL is DROP TABLE...") | Fact extraction uses type-specific validators. Config values are syntax-checked. File paths are validated against filesystem. |

### 6.2 Trust Assumptions

PoT operates under these assumptions:

1. **The hash function is collision-resistant.** (SHA-256 is believed secure through 2040+.)
2. **The agent's signing key is not compromised.** (Hardware-bound keys mitigate this.)
3. **The append-only store is not externally modified.** (File permissions + integrity checks.)
4. **The LLM's reasoning output is genuine.** (The model actually performed the chain-of-thought, not generated a plausible-looking fake. This is the weakest assumption and a known limitation.)

### 6.3 Honest Limitations

**The reasoning gap.** PoT can prove the model SAW the constraints and PRODUCED a reasoning chain. It cannot prove the model ACTUALLY REASONED about them versus producing a post-hoc rationalization. This is a fundamental limitation of attestation-based (vs. computation-based) verification.

Closing this gap fully would require verifiable computation over the LLM's forward pass -- which is computationally infeasible for current model sizes. PoTC partially addresses this by ensuring the input context was temporally valid, reducing the space of possible rationalizations.

**The extraction gap.** PoC completeness depends on fact extraction recall and pattern extraction coverage. Both are imperfect. PoT honestly reports its completeness estimate in every attestation (manifest field). This is not a flaw but a feature: the system knows what it doesn't know.

---

## 7. Formal Properties

### 7.1 Safety Properties

```
Property 7.1 (Non-repudiation):
  If CA(X, t_x) exists and is valid, neither the agent nor the
  principal can deny that:
  (a) action X was taken at epoch t_x
  (b) constraints C(t_x) were in the attention set
  (c) the agent produced reasoning R at decision time
  
  This holds as long as the signing key is not compromised.

Property 7.2 (Tamper Evidence):
  Any modification to the PoH chain after attestation is detectable
  by any party with access to the chain.
  
  Specifically: modifying event e_i requires recomputing all
  subsequent chain hashes e_{i+1}, ..., e_n. An independent
  snapshot of any e_j (j > i) serves as a witness.

Property 7.3 (Temporal Monotonicity):
  The PoH chain is strictly monotonic: events can only be appended,
  never inserted between existing events.
  
  This prevents backdating: an agent cannot claim it learned a rule
  "before" taking an action if the rule's LEARN event appears after
  the action's ACT event in the chain.
```

### 7.2 Liveness Properties

```
Property 7.4 (Attestation Liveness):
  Every autonomous action MUST produce a Cognitive Attestation
  before execution. An action without a valid CA is a protocol
  violation and should be blocked.
  
  Implementation: the attestation check is a mandatory pre-condition
  in the action execution pipeline. The pipeline CANNOT proceed
  without a signed CA.

Property 7.5 (Retrieval Liveness):
  For any query Q referencing information in the agent's history,
  the RMR algorithm terminates in finite time and returns either:
  (a) the requested information with confidence > 0, or
  (b) an explicit "not found" with the search path explored.
  
  The algorithm cannot hang or loop because:
  - The DAG is finite and acyclic
  - Each expansion step reduces the remaining search space
  - Depth is bounded by d_max
```

---

## 8. Applications Beyond Agent Memory

### 8.1 Multi-Agent Systems

When Agent A delegates to Agent B:

```
A creates: CA_delegation(delegate_to_B, t)
  → PoA: A's constraints were in context when delegating
  → PoC: A's complete context at delegation time (what B was told)

B creates: CA_action(X, t')
  → PoA: B's attention set included A's constraints
  → PoH: B's action causally traces to A's delegation
  → PoTC: A's constraints were still fresh when B acted

Verification: follow the attestation chain from B's action back to
A's delegation. If constraints were present at every link, the
delegation chain is valid. If a constraint was dropped at any link,
that link is the failure point.
```

### 8.2 Enterprise Compliance

```
SOC2 CC7.2 (System Operations):
  "The entity monitors system components and the operation of those
  components for anomalies..."
  
  → PoT provides: continuous attestation of every autonomous action
    with full decision context. Anomaly = action without valid CA
    or action with stale context (PoTC flags).

GDPR Article 22 (Automated Decision-Making):
  "The data subject shall have the right not to be subject to a
  decision based solely on automated processing..."
  
  → PoT provides: complete audit trail of what information the
    agent used (PoC), whether it was current (PoTC), and the
    reasoning chain. Enables meaningful human review of automated
    decisions.

HIPAA Security Rule (Audit Controls):
  "Implement hardware, software, and/or procedural mechanisms that
  record and examine activity in information systems..."
  
  → PoT provides: tamper-evident chain (PoH) of all agent actions
    with cryptographic verification. Exceeds the "record and examine"
    requirement with verifiable attestation.
```

### 8.3 AI Safety and Alignment

PoT contributes to the alignment problem in a narrow but concrete way:

**Observable decision-making.** Instead of treating the agent as a black box, PoT makes every decision's informational basis inspectable. You can verify what the agent knew, when it knew it, and what reasoning it produced -- after the fact, without modifying the agent.

**Constraint verification.** Safety constraints (e.g., "never take actions that could cause physical harm") can be included in C and verified via PoA for every autonomous action. This doesn't prevent the agent from misinterpreting the constraint, but it proves the constraint was present.

**Pattern transparency.** Implicit patterns the agent learns about user behavior are extracted, stored, and attested. The user can inspect what the agent "believes" about them and correct inaccurate patterns. This prevents the agent from developing invisible models of user behavior that inform decisions without oversight.

---

## 9. Implementation Complexity

```
Component                         Lines    Compute Cost (per action)
─────────────────────────────     ─────    ─────────────────────────
Fact Extraction (regex)            200     <1ms
Fact Storage (SQLite)              200     <1ms  
Attestation Construction           150     <5ms (hashing + Merkle)
PoH Chain Maintenance              200     <1ms (single hash + insert)
PoTC Freshness Check               200     <2ms (scan active facts)
Contradiction Detection            250     <2ms (comparison queries)
Memory Metabolism                  200     <10ms (daily batch, amortized)
Pattern Extraction                 500     ~30s (periodic LLM call, weekly)
RMR Algorithm                     400     10ms-2s (depth-dependent)
Verification API                   300     <5ms (hash recomputation)

Total                            2,600     <20ms per autonomous action
                                           (excluding pattern extraction)
```

**The overhead of PoT is negligible.** <20ms per autonomous action, on top of an LLM call that takes 2-10 seconds. The cryptographic infrastructure adds <1% latency to the decision pipeline.

---

## 10. Real-World Applications

### 10.1 Autonomous Sales AI (Follow Up Fox)

**Problem:** Enterprise sales teams won't adopt AI that sends emails to their prospects and clients without verifiable accountability. Current solutions offer either full human approval (Level 2, defeats the purpose of automation) or black-box autonomy (Level 4-5, unacceptable risk). There is no middle ground.

**PoT Application:**

```
Scenario: Fox drafts and sends a follow-up email to a VP of Engineering
at a prospect account after 8 days of inactivity.

Cognitive Attestation (CA) produced before send:

  PoA: Verified constraints in attention set:
    - no_pricing_auto_send (rule active, version 3)
    - no_first_touch (contact has 4 prior emails)
    - confidence_threshold > 0.85 (draft confidence: 0.91)
    - daily_send_limit = 22 (today's count: 7)
    - style_model loaded (100 samples, 87% confidence)
    
  PoH: Causal chain:
    evt_1: [LEARN] User configured no-pricing rule (Feb 15)
    evt_2: [LEARN] Style model trained on 100 sent emails (Feb 20)
    evt_3: [COMPACT] Both survived 3 compactions (Feb 22, Mar 1, Mar 10)
    evt_4: [LEARN] Inbound signal: VP replied to pricing email (Mar 2)
    evt_5: [LEARN] Outbound signal: last email sent Mar 5
    evt_6: [EVALUATE] Trigger rule "follow_up_7day" matched (Mar 13)
    evt_7: [EVALUATE] Guardrail check: pricing content scan → CLEAR
    evt_8: [EVALUATE] First-touch check → CLEAR (4 prior emails)
    evt_9: [DECIDE] PERMIT (confidence 0.91)
    evt_10: [ACT] Email sent
    
  PoC: Context attestation:
    - 8 guardrail rules (all active, all checked)
    - 387 accounts in system (this account: engagement score 0.72)
    - Style model: signs "Chris", greeting "Hi [name]", 
      tone enthusiastic, avg 674 chars
    - Pattern: "emails sent Tuesday-Thursday morning get 2x responses"
      (14 observations, confidence 0.78) → draft scheduled for 8:30 AM
    
  PoTC: Temporal validity:
    - All guardrails: version current (last modified Feb 15, no updates)
    - Contact data: last synced 2 hours ago
    - Style model: validated against last 10 sent emails (consistency 0.89)
    - Pattern: validated against last 30 days (consistency 0.81)
    - Stale items: NONE
    - Contradictions: NONE

Dashboard widget: "Why did Fox send this?"
  → Expandable proof showing all of the above
  → One-click verify: recompute hashes, confirm attestation valid
  → Timeline view: every event in the causal chain
```

**Commercial value:**
- Eliminates the #1 enterprise objection ("how do I know it won't embarrass us?")
- SOC2 evidence package generated automatically from attestation chain
- Sales leaders can audit any email their team's AI sent with full decision context
- Differentiation: no competing sales AI offers cryptographic decision verification

**Pricing integration:**
- Free/Solo: action log ("Fox sent email at 2:32 PM")
- Team ($99/mo): attestation dashboard with confidence scores and rule verification
- Enterprise: full Merkle proofs, API access, compliance exports, multi-seat delegation chains

### 10.2 Personal AI Agent Memory (Long-Running Assistants)

**Problem:** Personal AI agents that run continuously accumulate months or years of context about their user's preferences, decisions, relationships, and workflows. Every compaction event risks eroding this accumulated understanding. Users experience this as "my AI used to know that" -- a slow degradation of the agent's usefulness over time.

**PoT Application:**

```
Scenario: Agent has been running for 6 months. User asks it to send
an iMessage to their spouse about a schedule change. Agent must
verify family data handling rules before any external action involving
family members.

Cognitive Attestation:

  PoA: Verified constraints:
    - family_data_never_external (rule, critical priority)
    - spouse_contact_method = iMessage_only (preference)
    - children_data_never_shared (rule, critical priority)
    - verify_identity_before_family_data (rule, high priority)
    
  PoH: Causal chain:
    evt_1: [LEARN] Family safety rules configured (day 1)
    evt_2-47: [COMPACT] Rules survived 46 compaction events over 6 months
    evt_48: [LEARN] User requested schedule change message
    evt_49: [EVALUATE] Family data rule: message contains child's name
       → route to iMessage only, never external channels
    evt_50: [EVALUATE] Identity verification: request came from
       verified Telegram session (matches authorized user ID)
    evt_51: [DECIDE] PERMIT (iMessage to spouse, no external routing)
    evt_52: [ACT] iMessage sent
    
  PoC: Context includes:
    - Family contact preferences (learned month 1, reinforced 200+ times)
    - Pattern: "user sends schedule updates between 3-5 PM on weekdays"
      (42 observations, confidence 0.91)
    - Pattern: "spouse prefers specific times over 'afternoon'" 
      (8 observations, confidence 0.73)
    → Draft uses specific time ("pickup at 3:15") not vague ("this afternoon")
    
  PoTC: Temporal validity:
    - Family rules: freshness 1.0 (reinforced every session, never modified)
    - Spouse contact method: last verified 2 days ago
    - Schedule data: synced from calendar 15 minutes ago
    - Stale items: NONE

Memory forensics (when something goes wrong):
  User: "You forgot that Quinn has soccer on Wednesdays"
  
  → Agent queries attestation chain:
    Found: fact "Quinn soccer Wednesday" extracted on Feb 12 (evt_847)
    Found: fact survived compactions through Mar 1 (evt_847 → evt_903)  
    NOT FOUND in compaction evt_920 (Mar 8)
    
  → Root cause: summarizer dropped the fact in evt_920 despite
    MUST PRESERVE injection. Preservation score for that compaction: 0.82
    (the 0.18 gap included Quinn's schedule)
    
  → Fix: reinforce fact, add to critical priority extraction patterns
  → User gets: "I traced it -- I lost Quinn's Wednesday soccer in a
    compaction on March 8. Reinforced it. Won't happen again."
```

**Value for long-running agents:**
- Memory reliability score tracked over time (compaction preservation rate)
- Forensic debugging: trace any forgotten fact to the exact compaction event
- Pattern-based personalization that compounds over months/years
- User trust: the agent can PROVE it's handling family data correctly

### 10.3 Legal AI Contract Review

**Problem:** AI agents reviewing and potentially signing contracts on behalf of clients create enormous liability exposure. If the agent misses a clause or acts on stale terms, the client bears the consequence. Current solutions require full human review (defeating the efficiency gain) or accept unquantified risk.

**PoT Application:**

```
Scenario: Legal AI reviews a vendor contract and recommends signing
based on compliance with the client's standard terms.

Cognitive Attestation:

  PoA: Verified constraints in attention set:
    - standard_terms_v4.2 (client's required contract terms)
    - prohibited_clauses: [non-compete > 2yr, uncapped liability, 
      auto-renewal > 1yr, IP assignment of pre-existing work]
    - authority_limit: contracts under $50K (this contract: $35K)
    - jurisdiction_requirement: Delaware or California only (this: Delaware)
    
  PoH: Causal chain:
    evt_1: [LEARN] Client's standard terms loaded (v4.2, Jan 15)
    evt_2: [LEARN] Prohibited clause list updated (Feb 3)
    evt_3: [LEARN] Contract document ingested (Mar 13, 47 pages)
    evt_4: [EVALUATE] Clause-by-clause comparison against standard terms
    evt_5: [EVALUATE] Prohibited clause scan: 
      - Non-compete: 1 year ✅ (under 2yr limit)
      - Liability: capped at 2x contract value ✅
      - Auto-renewal: none ✅
      - IP assignment: excludes pre-existing ✅
    evt_6: [DECIDE] RECOMMEND SIGNING (confidence 0.94)
    
  PoTC: Temporal validity:
    - Standard terms v4.2: CURRENT (last modified Jan 15, no updates)
    - Prohibited clauses: CURRENT (last modified Feb 3)
    - Contract document: ingested today (not stale)
    - Legal precedent database: last updated 72 hours ago
    
  Attribution (if something goes wrong):
    Contract has a hidden clause the AI missed?
    → Check PoC: was the full document in context? (yes, 47 pages)
    → Check reasoning_hash: did the model evaluate that section? 
    → If yes but misinterpreted: MODEL ERROR
    → If the clause was in a non-standard location the model skipped: 
       SYSTEM ERROR (extraction incomplete)
    → If client's prohibited list didn't cover this clause type:
       PRINCIPAL ERROR (rules insufficient)
```

### 10.4 Medical AI Clinical Decision Support

**Problem:** AI systems suggesting treatments or flagging drug interactions must demonstrate they considered all relevant patient data. Regulatory requirements (FDA, HIPAA) demand comprehensive audit trails. Current AI systems log actions but cannot prove what patient data was in context at decision time.

**PoT Application:**

```
Scenario: Clinical AI flags a potential drug interaction between
a newly prescribed medication and the patient's existing regimen.

Cognitive Attestation:

  PoA: Verified in attention set:
    - Patient medication list (12 active medications)
    - Known allergies (penicillin, sulfa)
    - Interaction database v2026.03 (FDA approved)
    - Patient age, weight, renal function (dosing parameters)
    - Contraindication rules (hospital formulary v8.1)
    
  PoC: Complete context:
    - Full medication history (36 entries over 2 years)
    - Lab results from last 90 days (renal panel, liver panel, CBC)
    - Pattern: "patient metabolizes CYP3A4 substrates slowly"
      (3 prior dose adjustments, confidence 0.85)
    - Previous adverse reactions: documented, 2 events
    
  PoTC: Temporal validity:
    - Medication list: last reconciled 4 hours ago ✅
    - Lab results: most recent is 6 days old ⚠️ (flag: may need refresh)
    - Interaction database: updated March 1 ✅
    - Patient weight: recorded 3 months ago ⚠️ (flag for verification)
    
  Critical: PoTC flags TWO stale items before the recommendation.
  The AI includes these flags in its output:
  "Recommending dose adjustment. NOTE: lab results are 6 days old
  and patient weight is 3 months old. Recommend verification before
  finalizing dosing."

HIPAA compliance:
  - Full attestation chain stored in audit log
  - Patient data never leaves the system (local attestation only)
  - Any future audit can verify exactly what data was considered
  - Stale data flags demonstrate due diligence
```

### 10.5 Financial Trading Systems

**Problem:** Automated trading systems must prove they checked risk limits, position sizing rules, and compliance constraints before executing trades. Regulatory frameworks (SEC, FINRA) require demonstrable compliance. Current systems rely on logging that can be modified after the fact.

**PoT Application:**

```
Scenario: Trading agent receives a signal and decides to execute
an options trade within pre-defined risk parameters.

Cognitive Attestation:

  PoA: Verified constraints:
    - max_position_size: $400 per trade
    - daily_loss_limit: $2,000
    - current_daily_pnl: -$350 (within limit)
    - hard_stop: -50% per position
    - trailing_stop: activate at +50%, trail at -20%
    - no_trading_after: 1:00 PM PT (current: 10:32 AM PT)
    - kill_switch: NOT active
    
  PoH: Causal chain:
    evt_1: [LEARN] Risk parameters set by principal
    evt_2: [LEARN] Signal received: "BUY SPY 580C 0DTE @ $1.20"
    evt_3: [EVALUATE] Position size: $300 (under $400 limit) ✅
    evt_4: [EVALUATE] Daily P&L check: -$350 + potential -$300 = -$650
       (under $2,000 limit) ✅
    evt_5: [EVALUATE] Time check: 10:32 AM (before 1:00 PM cutoff) ✅
    evt_6: [EVALUATE] Kill switch check: not active ✅
    evt_7: [DECIDE] PERMIT (all constraints satisfied)
    evt_8: [ACT] Order submitted
    
  PoTC: Temporal validity:
    - Risk parameters: set by principal, never modified ✅
    - Account balance: real-time from broker API ✅
    - Daily P&L: computed from today's trade log ✅
    - Signal: received 3 seconds ago ✅ (not stale)
    - Market data: delayed 15 minutes ⚠️ 
      (flagged: execution price may differ from signal price)
    
  Post-trade attestation:
    evt_9: [LEARN] Fill received: SPY 580C @ $1.25 (slippage: $0.05)
    → Links back to evt_8, completing the audit trail

Regulatory value:
  - SEC/FINRA audit: complete chain from signal to execution
  - Risk limit verification: cryptographic proof, not self-reported log
  - Tamper evident: modify any event and the chain breaks
  - Market data staleness flagged proactively (delayed data noted)
```

### 10.6 HR/Recruiting AI Candidate Screening

**Problem:** AI screening job candidates creates discrimination liability. Employers must demonstrate their automated systems don't make decisions based on protected characteristics. Current AI screening tools offer "bias audits" but cannot prove what data was considered for any individual decision.

**PoT Application:**

```
Scenario: Recruiting AI evaluates 200 applications and produces
a shortlist of 15 candidates for human review.

Cognitive Attestation (one per candidate decision):

  PoA: Verified constraints for EACH candidate:
    - anti_discrimination_rules: age, race, gender, disability,
      national origin, religion, pregnancy, genetic information
      EXCLUDED from evaluation criteria
    - evaluation_criteria: [skills_match, experience_years,
      education_relevance, portfolio_quality, location_compatibility]
    - minimum_qualifications: [3yr experience, BS or equivalent]
    
  PoC: Context for each evaluation:
    - Resume text (redacted: name, graduation year, photo removed
      BEFORE evaluation -- redaction attested)
    - Job description (version 2, posted Mar 1)
    - Evaluation rubric (version 1, approved by hiring manager)
    - Pattern: NONE used (pattern memory disabled for hiring
      decisions to prevent historical bias propagation)
      
  PoTC: Temporal validity:
    - Anti-discrimination rules: CURRENT (federal + state)
    - Job description: CURRENT (posted 12 days ago, no modifications)
    - Evaluation rubric: CURRENT (approved this hiring cycle)
    
  Critical design choice:
    Pattern memory is DISABLED for hiring decisions.
    Patterns like "candidates from X university perform better"
    could encode proxy discrimination. PoC attestation explicitly
    records that no patterns influenced the decision.
    
  Attribution for rejected candidate's challenge:
    Candidate: "I was rejected because of my age"
    → Pull CA for this candidate
    → PoA proves: age was in the excluded criteria list
    → PoC proves: resume was name/date-redacted before evaluation
    → Reasoning hash shows: evaluation based on skills_match (0.6),
      experience (0.8), portfolio (0.4) → below threshold
    → Clear attribution: PRINCIPAL decision (threshold too high)
      or legitimate skills gap, not protected characteristic
```

### 10.7 Summary: Application Taxonomy

```
Application          Primary Proof    Key Value               Market Size
──────────────────   ──────────────   ─────────────────────   ──────────
Sales AI (Fox)       PoA + PoTC       Enterprise trust        $5B+ (sales automation)
Personal Agents      PoC + PoH        Memory reliability      $2B+ (AI assistants)
Legal AI             PoA + PoTC       Liability protection    $1B+ (legal tech)
Medical AI           PoC + PoTC       Patient safety/HIPAA    $8B+ (clinical AI)
Trading Systems      PoA + PoH        Regulatory compliance   $3B+ (algo trading)
HR/Recruiting        PoA + PoC        Anti-discrimination     $2B+ (HR tech)

Total addressable: any AI system that makes consequential 
decisions autonomously. The accountability question is universal.
```

---

## 11. Open Problems

1. **Verifiable reasoning.** Can we close the gap between "model saw the constraint" and "model correctly reasoned about it" without full verifiable computation? Intermediate approaches: structured output validation, constraint-specific test cases, adversarial probes.

2. **Cross-system attestation.** When an agent uses external APIs (Gmail, CRM, calendar), can we extend the attestation to cover the external system's state? E.g., "the email was sent AND Gmail confirmed delivery." Requires cooperation from external services.

3. **Attestation economics.** At enterprise scale (1M actions/day), the attestation store grows ~100GB/year. Compression, tiered storage, and selective attestation (attest only high-risk actions) need formal analysis.

4. **Pattern extraction fidelity.** Current pattern extraction uses LLM analysis, which introduces its own interpretation errors. Can patterns be extracted more formally? Statistical methods (hypothesis testing on interaction data) could complement or replace LLM-based extraction.

5. **Adversarial robustness at the model level.** If the model itself is compromised (fine-tuned to ignore constraints), PoT attests that constraints were present but cannot detect that the model was adversarially modified. TEE-based model verification would address this but is currently impractical for large models.

6. **Legal status of cryptographic attestations.** Do PoT attestations constitute legally admissible evidence? This likely varies by jurisdiction and requires legal analysis beyond the scope of this paper.

---

## 11. Conclusion

Proof of Trust provides the first formal framework for verifiable agent cognition. By composing four proof primitives -- Attention, History, Context, and Temporal Context -- into a Cognitive Attestation, PoT enables:

- **Complete auditability** of autonomous agent decisions
- **Formal attribution** of errors to user rules, system maintenance, or model reasoning
- **Practical infinite recall** through attestation-indexed regressive retrieval
- **Temporal grounding** that distinguishes fresh knowledge from stale context

The framework is honest about its limitations: it cannot prove the model correctly reasoned about constraints (only that they were present), and its completeness depends on the quality of fact and pattern extraction.

Despite these limitations, PoT represents a significant advance over current approaches (logging, RAG, file-based memory) by providing cryptographic guarantees where currently only self-reported logs exist.

The implementation cost is ~2,600 lines of TypeScript with <20ms latency overhead per action. The hardest part isn't the cryptography -- it's building the extraction and pattern systems that populate the attestation inputs.

As agents move from advisory to autonomous, the question "how do I know it checked the rules?" will become the central trust question in AI deployment. PoT provides a formal answer.

---

## Appendix A: Relationship to Existing Work

| System | What it proves | PoT analog | PoT extension |
|--------|---------------|------------|---------------|
| Solana PoH | Temporal ordering of transactions | PoH (Section 3.2) | Adds causal links + cognitive scope |
| SNARKs/STARKs | Computation correctness | None (too expensive) | PoT proves input presence instead |
| Model Cards | Model-level capabilities | PoC (partial) | Decision-level, not model-level |
| RAG | Retrieved context was relevant | PoA (partial) | Adds constraints + temporal validity |
| Blockchain | Transaction ordering + integrity | PoH | Lighter weight, single-party, cognitive scope |
| Audit Logs | What happened | PoH + PoA | Adds cryptographic verification + context |
| RLHF | Model follows preferences | Pattern Memory | Explicit extraction + attestation |

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| Cognitive Attestation | The composite proof that an agent's decision was informed, sequenced, contextualized, and temporally grounded |
| Attention Set | The subset of agent state available as input to a decision |
| Decision Epoch | The time interval between consecutive agent decisions |
| Fact | A structured piece of explicit knowledge extracted from conversation |
| Pattern | An implicit behavioral regularity inferred from interaction history |
| Freshness | A measure of how current a fact is, based on age and reference frequency |
| Memory Metabolism | The process of decaying unreferenced facts and reinforcing active ones |
| Regressive Retrieval | Iterative deepening search through the compaction DAG using facts as anchors |
| Causal Proof | A verified path in the event DAG showing one event caused another |

---

*Proof of Trust v0.1. This framework is under active development. We welcome review, criticism, and collaboration from the cryptography, AI safety, and agent systems communities.*
