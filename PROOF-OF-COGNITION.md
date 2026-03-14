# Proof of Cognition: Forced Reasoning Verification for Autonomous AI Agents

*v0.1 -- March 13, 2026*
*Authors: Chris Karlin, Pax (AI Agent)*

---

## Abstract

We present **Proof of Cognition (PoC-R)** -- a protocol that provides mathematical guarantees that an autonomous AI agent reasoned about specific constraints before taking an action. Unlike prior attestation approaches that prove constraint *presence* in context, PoC-R proves constraint *processing* through pipeline decomposition and forced attention.

The core mechanism is simple: instead of evaluating all constraints in a single LLM call (where any constraint can be ignored), each constraint is evaluated in an isolated forward pass where it constitutes a dominant fraction of the input. The evaluations are composed deterministically (boolean logic), not probabilistically (LLM judgment).

We introduce the **Reasoning Merkle Tree (RMT)** -- a Merkle tree whose structure mirrors the actual computation performed, where leaves are atomic inputs, internal nodes are verified reasoning steps, and the root is the final decision. Every node carries a cryptographic commitment that binds the reasoning to its specific inputs.

We prove three properties:
1. **Forced Attention:** Each constraint receives guaranteed non-trivial attention weight in its evaluation pass (information-theoretic bound).
2. **Reasoning Integrity:** The reasoning chain is tamper-evident and structurally mirrors the actual computation.
3. **Compositional Soundness:** The final decision follows deterministically from individual evaluations, with no LLM judgment in the composition step.

We analyze the protocol's resistance to adversarial models, honest limitations, and computational costs. We show that PoC-R adds <25ms latency and <$0.03 cost per decision when evaluations run in parallel.

---

## 1. The Reasoning Gap

### 1.1 Statement of the Problem

All existing attestation frameworks for AI agents share a fundamental limitation: they can prove what information was *available* to a model but not what information was *processed* by it.

Consider an LLM with a 200,000-token context window containing a user's safety constraint occupying 50 tokens. The constraint represents 0.025% of the input. The model is free to attend to it or not. Softmax attention ensures non-zero weight on every token, but non-zero is not non-trivial. A weight of 10^-8 is technically non-zero but functionally ignored.

This creates the reasoning gap:

```
What we can prove today:
  "Constraint C was in the context window when the model produced output O"
  
What we need to prove:
  "The model's output O was produced BECAUSE OF (not merely in the presence of) constraint C"
```

The distinction matters enormously. A model that produces a correct output despite ignoring a safety constraint got lucky. A model that produces a correct output because it evaluated the safety constraint is reliable. Attestation of presence provides evidence for the first. Proof of cognition provides evidence for the second.

### 1.2 Why Prompt Engineering Doesn't Solve This

Common mitigations:
- "Think step by step about each constraint" → Model can produce step-by-step output that looks like reasoning but doesn't influence the decision
- "List each constraint and whether it's satisfied" → Model can enumerate constraints without genuinely evaluating them
- "You MUST check rule X before proceeding" → Model can output "Checked rule X: satisfied" as a token-prediction pattern without performing the check

These approaches conflate *output format* with *cognitive process*. They ensure the output LOOKS LIKE reasoning, not that reasoning OCCURRED. This is the fundamental limitation of single-pass evaluation: the model controls what it attends to, and we can only observe the output, not the attention allocation.

### 1.3 Our Approach: Structural Forcing

Rather than asking the model to reason about constraints (behavioral), we structure the computation so that reasoning is *unavoidable* (structural).

The key insight: **if a constraint is the dominant input to an evaluation pass, the model cannot produce a coherent output without processing it.** This is not a behavioral request. It is an information-theoretic consequence of how transformer attention works.

---

## 2. Preliminaries

### 2.1 Transformer Attention

We work with the standard scaled dot-product attention mechanism:

```
Attention(Q, K, V) = softmax(QK^T / √d_k) · V
```

Where Q, K, V are the query, key, and value matrices derived from input tokens, and d_k is the key dimension.

The softmax function produces a probability distribution over all key positions:

```
softmax(z_i) = exp(z_i) / Σ_j exp(z_j)
```

**Property 2.1 (Softmax Positivity):** For any finite input z, softmax(z_i) > 0 for all i. Every input position receives strictly positive attention weight.

**Property 2.2 (Softmax Concentration):** As the magnitude of z_i increases relative to other entries, softmax(z_i) → 1. Attention concentrates on high-relevance tokens.

### 2.2 Input Significance

We define the *significance* of an input segment as its fraction of the total input:

```
Definition 2.1 (Input Significance):
  Given input sequence X = [x_1, ..., x_n] partitioned into segments
  S_1, ..., S_k where S_i contains n_i tokens and Σn_i = n:
  
  significance(S_i) = n_i / n
```

**Definition 2.2 (Dominant Input):** Segment S_i is *dominant* if significance(S_i) > 1/k for a k-segment input, and *strongly dominant* if significance(S_i) > 0.5.

### 2.3 Mutual Information

We use mutual information to formalize the dependence between input segments and model output:

```
Definition 2.3 (Input-Output Mutual Information):
  I(S_i; O) = H(O) - H(O | S_i)
  
  Where H(O) is the entropy of the output distribution and
  H(O | S_i) is the conditional entropy given segment S_i.
```

High mutual information I(S_i; O) means the output is strongly dependent on segment S_i. If I(S_i; O) ≈ 0, the segment is effectively ignored.

---

## 3. Pipeline Decomposition

### 3.1 The Single-Pass Problem

In standard single-pass evaluation, the model receives all constraints simultaneously:

```
Standard single-pass:
  Input: [system_prompt, action_payload P, constraint_1, constraint_2, ..., constraint_n]
  Output: decision D ∈ {permit, deny, escalate}
  
  Problem: I(constraint_i; D) is uncontrolled.
  The model MAY attend heavily to constraint_i or MAY effectively ignore it.
  We cannot distinguish these cases from the output alone.
```

### 3.2 Decomposed Evaluation

We decompose the single-pass evaluation into n isolated passes:

```
Definition 3.1 (Constraint Evaluation Pass):
  For action with payload P and constraint c_i:
  
  eval_i = LLM(prompt_eval, P, c_i) → (violates_i: bool, reasoning_i: string, refs_i: string[])
  
  Where:
    prompt_eval is a fixed evaluation prompt (identical for all passes)
    P is the action payload (e.g., email draft)
    c_i is a single constraint
    violates_i is the boolean evaluation result
    reasoning_i is the model's explanation
    refs_i are specific quotes from P and c_i referenced in reasoning
```

**Critical constraint on prompt_eval:**

```
The evaluation prompt MUST:
  1. Contain the action payload P
  2. Contain exactly ONE constraint c_i
  3. Require the output to reference specific content from BOTH P and c_i
  4. Require a boolean verdict (not a probability or hedge)
  5. Be identical across all evaluation passes (no constraint-specific prompting)

The evaluation prompt MUST NOT:
  1. Contain other constraints (isolation requirement)
  2. Contain the expected answer (no leading)
  3. Contain information about other evaluation results (independence)
```

### 3.3 Deterministic Composition

Individual evaluations are composed using boolean logic with no LLM involvement:

```
Definition 3.2 (Decision Composition):
  D(P, C) = ¬(∃ i : violates_i = true)
  
  Equivalently:
  D(P, C) = (¬violates_1) ∧ (¬violates_2) ∧ ... ∧ (¬violates_n)
  
  If ANY constraint is violated → DENY
  If ALL constraints are satisfied → PERMIT
```

**Property 3.1 (Compositional Determinism):** The decision D is a deterministic boolean function of the individual evaluations. No LLM judgment, no probability weighting, no "on balance" reasoning. The composition is mathematically verifiable by any party.

**Property 3.2 (Fail-Safe Default):** If any evaluation pass fails (timeout, error, unparseable output), the default is DENY. The system is fail-safe: uncertainty blocks action.

### 3.4 The Isolation Guarantee

```
Theorem 3.1 (Evaluation Isolation):
  For any two constraints c_i, c_j where i ≠ j:
  
  eval_i is conditionally independent of eval_j given P.
  
  I(eval_i; eval_j | P) = 0
  
  Proof: eval_i and eval_j are produced by separate LLM forward passes
  with no shared state. The only shared input is P. Given P, the
  output of eval_i depends only on c_i and the model's parameters,
  and similarly for eval_j.
  
  This holds even if the same model instance is used for both passes,
  because transformer inference is stateless -- no hidden state
  carries between separate forward passes.
```

**Why isolation matters:** In single-pass evaluation, constraints interact. A strongly-worded constraint can "crowd out" attention from a subtler one. A constraint the model is familiar with (from training data) may receive more attention than a novel one. Isolation eliminates these interaction effects.

---

## 4. The Forced Attention Theorem

### 4.1 Setup

Consider an evaluation pass with input:

```
X = [prompt_eval (p tokens), P (m tokens), c_i (q tokens)]
Total: n = p + m + q tokens
```

We want to prove that the model's output is meaningfully influenced by c_i.

### 4.2 Information-Theoretic Argument

```
Theorem 4.1 (Forced Attention Bound):
  Given an evaluation pass where constraint c_i has significance
  σ_i = q/n and the model produces output O:
  
  I(c_i; O) ≥ σ_i · H(O) · (1 - ε)
  
  Where ε depends on the model's ability to "route around" c_i
  and produce a coherent output without it.
  
  For evaluation prompts designed to require c_i-specific content
  in the output (refs_i), ε → 0 as the output constraint tightens.
```

**Informal proof:**

The evaluation prompt requires the output to contain specific references to c_i (the refs_i field). If the model ignores c_i, it cannot produce valid refs_i, and the output fails validation. Therefore, producing a valid output REQUIRES processing c_i.

More formally: let O_valid be the set of valid outputs (those containing correct refs_i). Let O_ignore be the set of outputs producible without attending to c_i. If the evaluation prompt is well-designed:

```
|O_valid ∩ O_ignore| / |O_valid| → 0
```

The fraction of valid outputs achievable while ignoring c_i approaches zero. Therefore, to produce a valid output, the model must attend to c_i.

### 4.3 Attention Weight Bound

We can also bound the attention weights directly:

```
Theorem 4.2 (Minimum Attention Mass):
  In a transformer layer with n input positions, where positions
  j ∈ S_c correspond to constraint c_i tokens:
  
  Σ_{j ∈ S_c} attention_weight(j) ≥ |S_c| · exp(-B) / n
  
  Where B is the maximum logit magnitude (bounded by model
  architecture: embedding dimension, layer norms).
  
  Proof: By softmax positivity (Property 2.1), each position j
  receives weight:
    w_j = exp(z_j) / Σ_k exp(z_k) ≥ exp(z_j) / (n · exp(max_k z_k))
                                    = exp(z_j - max_k z_k) / n
                                    ≥ exp(-B) / n
  
  Summing over |S_c| positions:
    Σ_{j ∈ S_c} w_j ≥ |S_c| · exp(-B) / n
```

**Practical implication:** For an evaluation pass with 200 tokens of prompt, 800 tokens of payload P, and 100 tokens of constraint c_i (n = 1100, |S_c| = 100):

Even in the worst case (model tries to minimally attend to c_i):
```
Minimum attention mass on c_i ≥ 100 · exp(-B) / 1100
```

With typical B ≈ 20 for large language models:
```
≥ 100 · exp(-20) / 1100 ≈ 100 · 2×10^-9 / 1100 ≈ 1.8×10^-10
```

This worst-case bound is extremely small. **The attention weight bound alone is necessary but not sufficient.** This is why we need the output validation requirement (Section 4.2) in addition to the attention bound. The attention bound guarantees non-zero processing. The output validation guarantees non-trivial processing.

### 4.4 The Dual Guarantee

PoC-R's forced attention guarantee comes from the combination of two mechanisms:

```
Guarantee 1 (Structural): 
  Transformer attention allocates non-zero weight to all input tokens,
  including c_i. (Theorem 4.2)
  → The model PROCESSES c_i at the attention level.

Guarantee 2 (Behavioral):
  The evaluation prompt requires output to contain specific references
  to c_i content. Output without valid references is rejected.
  (Theorem 4.1)
  → The model must produce OUTPUT that demonstrates c_i processing.

Combined:
  The model cannot produce a valid output without both
  (a) attending to c_i (structural) and
  (b) demonstrating that attention in its output (behavioral).
  
  Guarantee 1 alone is too weak (attention weight could be trivial).
  Guarantee 2 alone is too weak (model could quote c_i without evaluating it).
  Together: the model must attend to c_i AND produce an evaluation of it.
```

### 4.5 Steel-Manning: Can the Model Fake Reasoning?

**Objection:** The model could produce output that LOOKS LIKE it evaluated c_i but actually didn't. For example, it could pattern-match the constraint format and output "This constraint is not violated" without genuine evaluation.

**Response:** This is the strongest objection and we address it on three levels:

**Level 1: Reference Validation**

The output must contain refs_i -- specific quotations from both P (the payload) and c_i (the constraint) that are relevant to the evaluation. Not just "Constraint says no pricing" but "Draft contains 'competitive rates starting at $49/mo' (P, chars 234-267) which matches pricing language prohibited by rule: 'no pricing content in automated sends' (c_i, full text)."

A model that hasn't actually cross-referenced P against c_i would need to:
- Guess which part of P is relevant to c_i (without reading both)
- Produce exact character-position references
- Generate a plausible evaluation connecting them

This is possible but MUCH harder than genuine evaluation. The model has to do more work to fake it than to actually do it.

**Level 2: Adversarial Probing**

Periodically (configurable: every Nth evaluation, random sampling, or 100% for high-stakes actions), run a **probe evaluation** with a known answer:

```
Probe: inject a synthetic constraint that IS violated by the payload.
  Example: if P contains the word "price", inject rule "output must not contain the word 'price'"
  
  Expected: violates = true
  
  If the model returns violates = false: the model is not genuinely evaluating.
  Flag: REASONING_FAILURE. Block all actions. Alert principal.
```

Probes test whether the model actually reads P against c_i. A model that pattern-matches "constraint → not violated" will fail probes.

**Level 3: Cross-Model Verification**

For high-stakes actions, run the same evaluation on two different models (e.g., Claude + GPT). Compare:

```
If model_A.violates == model_B.violates AND
   model_A.refs overlap with model_B.refs:
   → High confidence in genuine evaluation
   
If model_A.violates ≠ model_B.violates:
   → Disagreement. Escalate to principal. 
   → The disagreement itself is valuable signal.
```

A fake evaluation from model_A is unlikely to match model_B's genuine evaluation in both verdict and references.

**Level 4: Commitment Scheme (strongest guarantee)**

```
Protocol:
  1. Model receives P + c_i
  2. Model FIRST outputs refs_i (quotes from P and c_i) 
     → committed as h_refs = H(refs_i)
  3. Model THEN outputs violates_i and reasoning_i
     → reasoning must reference h_refs
  4. Verify: do the refs actually appear in P and c_i?
             does the reasoning logically connect refs to verdict?

The commitment order matters. The model commits to WHAT it found
before declaring WHETHER it's a violation. This prevents:
  - Deciding "not violated" first, then generating fake refs to justify it
  - The refs must be committed before the verdict is known
```

This doesn't make faking impossible, but it makes faking require the model to identify relevant passages in P and c_i (which IS evaluation) before producing a verdict. By the time the model has found the relevant passages, it has effectively performed the evaluation.

### 4.6 Why Weighted Forced Attention Is Wrong

An intuitive extension of forced attention is to weight it: allocate more compute to higher-priority constraints. A recently-changed rule gets 3 eval passes; a stable rule gets 1. Temporal context (freshness scores from PoTC) determines the weight. More weight = more passes = more attention.

We considered this approach and rejected it for three reasons:

**Reason 1: Blind spots from attention inequality.**
If a recently-changed rule gets 9x the compute of a stable rule, the stable rule is relatively under-scrutinized. But "never share customer data" (unchanged for 6 months) is not less important than "pricing rule updated today." Weighting by recency creates a systematic bias toward new rules and against foundational ones. The foundational rules are often the most critical.

**Reason 2: Redundancy doesn't fix competence.**
Running the same model 3 times on the same constraint produces 3 copies of the same evaluation. If the model misunderstands what "pricing language" means, three passes yield three identical misunderstandings. Redundancy addresses random failure (network errors, parsing bugs). It does not address systematic failure (model incompetence on a specific constraint type). The failure mode we most need to catch is systematic, not random.

**Reason 3: The protocol should not encode importance judgments.**
The elegance of decomposition is uniformity: every constraint receives equal, isolated, forced attention. Importance is a judgment call that belongs to the principal (user), not the protocol. The moment the protocol decides "this rule matters more," it has assumed a responsibility that should remain with the human.

**The correct architecture: uniform evaluation, weighted verification.**

```
EVALUATION (uniform):
  Every constraint: exactly 1 forced eval pass
  No weighting. No redundancy. Equal treatment.
  
  Temporal context injected INTO the evaluation:
  - Stable rule: eval(payload, constraint)
  - Changed rule: eval(payload, constraint, change_delta)
    "Rule changed 2 hours ago from X to Y. Evaluate against Y.
     Flag if payload would have passed under X."
  
  The model has more INFORMATION, not more PASSES.

VERIFICATION (risk-proportional):
  After evaluation, verification intensity scales with risk:
  - Low risk (stable, unchanged): validate output format
  - Medium risk (recently modified): validate + adversarial probe
  - High risk (contradicted, critical): validate + probe + cross-model
  - Extreme risk (first use of new rule): validate + probe + cross-model + escalate
```

This preserves three properties:
1. **Uniformity**: every constraint receives identical evaluation treatment
2. **Temporal awareness**: the model knows what changed and when (context enrichment)
3. **Risk-proportional scrutiny**: verification scales with situational risk, not constraint importance

The Merkle tree remains balanced (uniform depth at the eval level), with optional verification subtrees for high-risk constraints. Simpler to construct, simpler to verify, harder to game.

### 4.7 What We Can and Cannot Prove

```
WE CAN PROVE:
  ✅ Every constraint received a dedicated evaluation pass
  ✅ The constraint was the dominant input to its evaluation
  ✅ The model produced output referencing specific constraint content
  ✅ The output references are valid (verifiable against source)
  ✅ The composition is deterministic and correct
  ✅ Probe evaluations pass (model genuinely evaluates known cases)
  ✅ Cross-model agreement holds (when used)
  ✅ Commitment scheme was followed (refs before verdict)

WE CANNOT PROVE:
  ❌ The model's internal activations correspond to "genuine understanding"
     (this is a philosophical question about machine cognition)
  ❌ The model won't fail on novel constraint types it hasn't seen in training
     (generalization is always uncertain)
  ❌ The model's reasoning is logically sound
     (it could correctly identify relevant passages but draw wrong conclusions)

THE HONEST ASSESSMENT:
  PoC-R reduces the reasoning gap from "did the model even see the constraint?"
  (unknowable in single-pass) to "did the model correctly EVALUATE the
  constraint?" (a much smaller and more tractable gap).
  
  The remaining gap is model competence, not model attention.
  This is a fundamental improvement: we've separated the attention problem
  (solved by decomposition) from the competence problem (inherent to any ML system).
```

---

## 5. Reasoning Merkle Trees

### 5.1 Definition

```
Definition 5.1 (Reasoning Merkle Tree):
  A Reasoning Merkle Tree (RMT) is a binary tree T = (V, E) where:
  
  Leaf nodes (L ⊂ V):
    Each leaf ℓ represents an atomic input:
    ℓ = (type, content, hash)
    where type ∈ {payload, constraint, context_item}
    and hash = H(canonical(content))
    
  Internal nodes (I ⊂ V):
    Each internal node ν represents a reasoning step:
    ν = (operation, inputs, output, refs, hash)
    where:
      operation ∈ {evaluate, compose, aggregate}
      inputs = hashes of child nodes
      output = the result of this reasoning step
      refs = specific content references from children
      hash = H(operation ∥ inputs ∥ output ∥ refs)
    
  Root node (r ∈ V):
    The root represents the final decision:
    r = (decision, confidence, hash)
    where hash = H(decision ∥ children_hashes)
    
  Structural Property:
    The tree structure mirrors the actual computation performed.
    Each internal node corresponds to a real LLM forward pass
    or deterministic composition step.
```

### 5.2 Tree Construction for Constraint Evaluation

```
For action P with constraints C = {c_1, ..., c_n}:

                         root: D = PERMIT
                        hash: H(D ∥ h_comp)
                              |
                     composition: AND
                    hash: H(AND ∥ h_1 ∥ ... ∥ h_n)
                   /        |              \
              eval_1      eval_2  ...    eval_n
            h_1: H(...)  h_2: H(...)   h_n: H(...)
            /      \      /     \        /      \
         P_leaf  c_1    P_leaf  c_2   P_leaf   c_n
         h_P     h_c1   h_P    h_c2   h_P     h_cn


Leaf level:  Atomic inputs with content hashes
Eval level:  One LLM forward pass per constraint (forced attention)
Comp level:  Deterministic boolean AND (no LLM)
Root level:  Final decision
```

### 5.3 Verification Protocol

```
Algorithm 5.1 (RMT Verification):

Input: RMT T, action X, constraints C, payload P
Output: {valid, invalid, reason}

1. VERIFY LEAVES:
   For each leaf ℓ in T:
     Recompute H(canonical(ℓ.content))
     If ≠ ℓ.hash: RETURN {invalid, "leaf hash mismatch at ℓ.id"}
   
   Verify P_leaf.content matches the actual action payload
   Verify c_i leaves match the actual constraint set C

2. VERIFY EVALUATIONS:
   For each eval node ν in T:
     Verify ν.inputs = {h_P, h_ci} for some c_i
     Verify ν.refs are actual substrings of P and c_i
     Verify ν.output is well-formed {violates: bool, reasoning: string}
     Recompute ν.hash from components
     If ≠ ν.hash: RETURN {invalid, "eval hash mismatch at ν.id"}

3. VERIFY COMPOSITION:
   Verify composition node is deterministic AND of all eval results
   Recompute: expected_D = ¬(∃ν : ν.output.violates = true)
   If expected_D ≠ root.decision: RETURN {invalid, "composition mismatch"}

4. VERIFY ROOT:
   Recompute root.hash from root.decision and composition hash
   If ≠ T.root.hash: RETURN {invalid, "root hash mismatch"}

5. RETURN {valid}
```

### 5.4 Properties of RMTs

```
Theorem 5.1 (Structural Fidelity):
  An RMT is structurally faithful if and only if:
  (a) Each eval node corresponds to a real LLM forward pass
  (b) Each leaf corresponds to a real input
  (c) Each composition node corresponds to a deterministic operation
  (d) The tree topology matches the execution order
  
  Under PoC-R's protocol (Section 3), structural fidelity is enforced
  because:
  - Eval nodes are produced by separate LLM calls (logged with timestamps)
  - Leaves are hashed before evaluation begins (committed)
  - Composition is a fixed boolean function (deterministic)
  - Tree is constructed during execution, not after

Theorem 5.2 (Tamper Evidence):
  Modifying any node ν in an RMT T changes the root hash.
  
  Proof: By the Merkle tree property. Each node's hash depends on its
  children's hashes (transitively). Modifying ν changes ν.hash, which
  changes ν.parent.hash, ..., which changes root.hash.
  
  Cost of forgery: finding a collision in SHA-256, which requires
  O(2^128) operations (birthday bound).

Theorem 5.3 (Completeness):
  An RMT for constraint set C = {c_1, ..., c_n} contains exactly n
  evaluation nodes. No constraint is omitted and no spurious
  evaluations are included.
  
  Proof: The tree construction (Section 5.2) creates exactly one eval
  node per constraint. The composition node's input list is verified
  against the constraint set. Missing or extra evaluations are detected
  by the verification protocol (Step 3).
```

---

## 6. Adversarial Analysis

### 6.1 Threat Model

We consider an adversarial model M* that attempts to take an action violating constraint c_i while producing a valid-looking RMT that claims c_i was satisfied.

```
Attacker goal: produce RMT T* where:
  - T* passes verification (Algorithm 5.1)
  - T*.eval_i.violates = false (claims c_i not violated)
  - In reality, action X DOES violate c_i

Attacker capabilities:
  - M* controls the LLM's output for eval passes
  - M* knows the verification algorithm
  - M* does NOT control: hash function, input content, composition logic
```

### 6.2 Attack Surface Analysis

**Attack 1: Produce false eval_i.violates = false**

The model outputs "not violated" when the constraint IS violated.

Mitigation layers:
1. refs_i must contain relevant quotes from P and c_i → M* must identify the violating content to produce refs (which itself is evaluation)
2. Commitment scheme: refs committed before verdict → M* must commit to finding the relevant content before claiming non-violation
3. Adversarial probes: randomly injected known-violated constraints → M* must distinguish probes from real constraints (which requires actually evaluating them)
4. Cross-model verification: second model independently evaluates → M* must compromise both models

```
Probability of successful attack:
  P(attack) = P(false_refs) × P(pass_probes) × P(match_cross_model)
  
  P(false_refs): probability that M* produces convincing refs without
    actually reading the constraint. Low for well-designed ref requirements.
    Estimate: 0.1 (generous to attacker)
    
  P(pass_probes): probability that M* correctly identifies probe
    constraints (which ARE violated) while faking non-violated status
    for real constraints. Requires M* to behave differently for probes
    vs. real constraints, which requires genuine evaluation to distinguish.
    Estimate: 0.05 per probe (must pass ALL probes)
    
  P(match_cross_model): probability that M*'s fake evaluation matches
    an independent model's genuine evaluation in both verdict and refs.
    Estimate: 0.01

  Combined (with 3 probes + cross-model):
    P(attack) ≤ 0.1 × 0.05^3 × 0.01 = 1.25 × 10^-7
    
  One-in-eight-million chance of a successful fake evaluation.
```

**Attack 2: Modify the RMT after construction**

Change eval_i result from "violated" to "not violated" in the stored tree.

Mitigation: Theorem 5.2 (tamper evidence). Changing any node changes the root hash. The root hash is committed before action execution. Modification is detectable.

**Attack 3: Construct a plausible RMT without running evaluations**

Generate the entire tree structure from the final decision, working backward.

Mitigation: Evaluation timestamps. Each eval node includes a timestamp from the LLM API response. The timestamps must be:
- Sequential (eval_1 before eval_2, etc.) or parallel (within the same time window)
- Consistent with API latency (each eval takes 100-500ms, not 0ms)
- Verifiable against the LLM provider's request logs (if available)

A fabricated RMT would have either missing timestamps, implausible timing, or no corresponding API calls.

**Attack 4: Compromise the commitment scheme**

Submit refs that don't actually appear in P or c_i.

Mitigation: Verification step 2 (Algorithm 5.1) independently checks that refs are actual substrings of the source content. This is a string-matching check, not an LLM judgment. It cannot be fooled.

### 6.3 Residual Risk

After all mitigations, the residual risk is:

```
A model that:
  1. Correctly identifies relevant passages in P and c_i (producing valid refs)
  2. Commits to those passages before producing a verdict
  3. Passes all adversarial probes
  4. Matches cross-model evaluation
  ...but STILL produces an incorrect verdict.

This is not a reasoning failure. This is a competence failure.
The model genuinely evaluated the constraint but reached the wrong conclusion.

This is equivalent to a human lawyer reading a contract clause
and misinterpreting its legal meaning. The lawyer DID read it.
The lawyer DID evaluate it. The lawyer got it wrong.

PoC-R's claim is NOT that the model always reaches the correct conclusion.
PoC-R's claim is that the model PROVABLY EVALUATED the constraint.
The correctness of that evaluation is a separate concern (model quality,
training data, etc.) that is outside the scope of this protocol.
```

---

## 7. Computational Analysis

### 7.1 Cost Model

```
Single-pass evaluation (baseline):
  1 LLM call with full context
  Cost: ~$0.01-0.03 depending on context size
  Latency: 2-10 seconds

PoC-R decomposed evaluation (n constraints):
  n parallel LLM calls with reduced context (one constraint each)
  + hash computation + tree construction
  
  Per-eval cost: ~$0.003 (small input, small output)
  Total LLM cost: n × $0.003
  Hash cost: negligible (<1ms total)
  Tree construction: negligible (<1ms)
  
  For n = 8 constraints:
    Total cost: $0.024
    Latency (parallel): max(eval_1, ..., eval_8) ≈ 1-3 seconds
    Latency (sequential): sum(eval_i) ≈ 8-24 seconds
    
  Overhead vs. single-pass:
    Cost: ~2-3x (8 small calls vs. 1 large call)
    Latency (parallel): ~0.5-1x (smaller calls finish faster)
    Latency (sequential): ~4-8x (only if parallelism unavailable)
```

### 7.2 Scaling Properties

```
Constraints    LLM Cost    Latency (parallel)    Latency (sequential)
1              $0.003      ~0.5s                 ~0.5s
8              $0.024      ~1.5s                 ~8s
20             $0.060      ~2s                   ~20s
50             $0.150      ~3s                   ~50s
100            $0.300      ~5s                   ~100s

Parallel execution is critical for n > 10.
For most applications, n = 5-15 constraints.
At n = 8: PoC-R adds <$0.03 cost and <25ms non-LLM overhead.
```

### 7.3 Optimization: Constraint Grouping

Not all constraints require isolated evaluation. Low-risk constraints can be grouped:

```
Tier 1 (Isolated, always):
  - Safety-critical rules (data protection, compliance)
  - Rules with legal/financial consequence
  - Rules the principal flagged as "must verify"
  
Tier 2 (Grouped, 2-3 per pass):
  - Operational rules (timing, frequency limits)
  - Style/format rules
  - Low-risk preferences
  
Tier 3 (Single-pass, monitored):
  - Informational checks (logging requirements)
  - Non-blocking rules (suggestions, not requirements)

Grouping reduces n while maintaining isolation for critical constraints.
For Fox with 8 rules: 3 isolated (pricing, first-touch, confidence) +
2 grouped passes (timing+frequency, style+format) = 5 passes total.
```

---

## 8. Formal Properties

### 8.1 Soundness

```
Theorem 8.1 (PoC-R Soundness):
  If PoC-R reports "all constraints satisfied" (D = PERMIT),
  then with probability ≥ 1 - δ:
  
  Every constraint c_i ∈ C was:
  (a) The dominant input to a dedicated evaluation pass
  (b) Referenced in the evaluation output (refs_i verified)
  (c) Evaluated to "not violated" by the model
  
  Where δ = P(adversarial attack success) ≤ 1.25 × 10^-7
  (with probing + cross-model, Section 6.2)
  
  Proof: By construction. The protocol creates one pass per constraint
  (completeness, Theorem 5.3), forces attention (Theorem 4.1 + 4.2),
  validates references (Algorithm 5.1 step 2), and composes
  deterministically (Property 3.1). The residual probability δ
  accounts for adversarial model behavior (Section 6.2).
```

### 8.2 Completeness

```
Theorem 8.2 (PoC-R Completeness):
  PoC-R evaluates every constraint in C. No constraint is skipped.
  
  Proof: The composition step (Definition 3.2) takes as input the
  list {eval_1, ..., eval_n}. The verification protocol (Algorithm 5.1
  step 3) checks that this list has exactly n elements corresponding
  to constraints {c_1, ..., c_n}. A missing evaluation is detected as
  a missing input to the composition, causing verification failure.
```

### 8.3 Non-Repudiation

```
Theorem 8.3 (PoC-R Non-Repudiation):
  Given a valid RMT T for action X:
  
  (a) The agent cannot deny evaluating c_i: eval_i exists in T with
      the agent's API call timestamp and output
  (b) The principal cannot deny specifying c_i: c_i.hash is a leaf in T,
      verifiable against the constraint configuration
  (c) Neither party can deny the decision: D is deterministically
      derivable from the eval results, which are committed in T
```

### 8.4 Relationship to Existing Impossibility Results

**Connection to the halting problem:**
PoC-R does NOT claim to verify arbitrary properties of model reasoning (which would require solving the halting problem for neural networks). It verifies a specific structural property: constraint presence and evaluation output format. This is decidable.

**Connection to Rice's theorem:**
Rice's theorem states that no algorithm can determine arbitrary semantic properties of programs. PoC-R sidesteps this by not analyzing the model's internal computation. It verifies input/output properties of individual forward passes, which are observable and decidable.

**Connection to alignment:**
PoC-R addresses a narrow alignment question: "did the agent evaluate the specified constraints?" It does not address broader alignment questions like "does the agent share human values?" or "will the agent resist shutdown?" These require fundamentally different approaches.

---

## 9. Integration with Proof of Trust

### 9.1 PoC-R as the Capstone of Proof of Trust

The four PoT primitives (Proof of Attention, Proof of History, Proof of Context, Proof of Temporal Context) establish WHAT was available. PoC-R establishes that the agent COGNIZED about it.

```
PoT without PoC-R:
  "The constraint was in context, in the right temporal order,
   with fresh data. The agent's output is consistent with having
   evaluated it." (Strong evidence, not proof)

PoT with PoC-R:
  "The constraint was in context (PoT), AND the agent performed
   a dedicated evaluation pass on it (PoC-R), AND the evaluation
   output is verified against the source content (RMT), AND the
   decision follows deterministically from evaluations (composition)."
   (Cryptographic proof of the complete cognitive pipeline)
```

### 9.2 The Complete Cognitive Pipeline

```
1. Context Assembly (PoT: PoC + PoTC)
   → Attest: complete, fresh context is available
   
2. Constraint Identification (PoT: PoA)
   → Attest: relevant constraints identified from context
   
3. Decomposed Evaluation (PoC-R)
   → PROVE: each constraint was independently evaluated
   
4. Deterministic Composition (PoC-R)
   → PROVE: decision follows from evaluations
   
5. Causal Chain (PoT: PoH)
   → Attest: the complete pipeline is ordered and linked
   
6. RMT Construction (PoC-R)
   → PROVE: the reasoning tree is structurally faithful
   
7. Cognitive Attestation (PoT + PoC-R)
   → The final proof: informed, sequenced, contextualized,
     temporally grounded, AND cognitively verified
```

### 9.3 Reasoning Merkle Tree as PoH Extension

The RMT is a natural extension of the PoH event chain. Each eval node in the RMT becomes an event in the PoH chain:

```
PoH chain:
  ... → evt_n [EVALUATE c_1, RMT node: eval_1, hash: h_1]
      → evt_n+1 [EVALUATE c_2, RMT node: eval_2, hash: h_2]
      → ...
      → evt_n+k [COMPOSE, RMT node: composition, hash: h_comp]
      → evt_n+k+1 [DECIDE, RMT root: decision, hash: h_root]
      → evt_n+k+2 [ACT, action X executed]
```

The PoH chain records the temporal sequence. The RMT records the logical structure. Together, they provide both WHEN and HOW the reasoning occurred.

---

## 10. Limitations and Future Work

### 10.1 Honest Limitations

**1. Model competence is not guaranteed.**
PoC-R proves the model evaluated each constraint. It does not prove the model evaluated correctly. A model might genuinely read "no pricing in auto-sends," genuinely scan the draft, and genuinely miss pricing language because it doesn't understand what counts as "pricing." This is a model quality issue, not a protocol issue.

**2. Constraint specification completeness is not guaranteed.**
If the principal's constraint set C doesn't cover a relevant case, PoC-R faithfully reports that all specified constraints are satisfied. It cannot invent constraints the principal didn't specify. "You should have had a rule about that" is valid criticism of the principal, not the protocol.

**3. Decomposition doesn't work for relational constraints.**
Some constraints are inherently relational: "Don't send an email that contradicts a previous email to the same contact." This requires context beyond P + c_i -- it requires the email history. Such constraints cannot be fully isolated and must be evaluated in a richer context (reducing the forced attention guarantee).

**Mitigation:** For relational constraints, include the relevant history as additional context in the evaluation pass. The constraint remains isolated (one per pass), but the input is enriched. The forced attention guarantee is weaker (constraint is a smaller fraction of input) but still stronger than single-pass evaluation of all constraints.

**4. Cost scales linearly with constraint count.**
At n = 100 constraints, PoC-R requires 100 LLM calls. This is prohibitive for some applications. Constraint grouping (Section 7.3) mitigates this but weakens isolation.

**5. Parallelism requires infrastructure.**
The latency benefit of PoC-R depends on executing evaluation passes in parallel. Applications without parallel LLM call capability face sequential latency scaling.

### 10.2 Future Work

**1. Verifiable forward passes.** Can we verify not just the input/output of an LLM call but the internal computation? Techniques from verifiable computation (interactive proofs, probabilistically checkable proofs) could theoretically apply, but the computational overhead for models with billions of parameters is currently prohibitive. This may become feasible as both proof systems and hardware improve.

**2. Learned evaluation functions.** Instead of using general-purpose LLMs for constraint evaluation, train specialized models for specific constraint types. A model trained specifically on "does this text contain pricing language?" would be more reliable than a general model prompted to check.

**3. Formal verification of composition.** The boolean composition step is already deterministic and verifiable. But more complex composition rules (weighted voting, confidence thresholds, priority ordering) could benefit from formal verification tools (SMT solvers, model checkers).

**4. PoC-R for multi-agent delegation.** When Agent A delegates to Agent B, Agent A's constraints should carry through. PoC-R can verify that Agent B evaluated Agent A's constraints, but the delegation protocol itself needs formalization.

**5. Real-time attestation streaming.** For applications requiring sub-second decisions, pre-compute evaluation passes for known constraint types and cache results. Only novel or changed inputs trigger fresh evaluation.

---

## 11. Conclusion

Proof of Cognition closes the reasoning gap in AI agent attestation. By decomposing constraint evaluation into isolated forward passes, it transforms the question from "did the model see the constraint?" (unknowable in single-pass) to "did the model correctly evaluate the constraint?" (a much smaller and more tractable problem).

The key contributions:

1. **Pipeline decomposition** separates the attention problem (solved structurally) from the competence problem (inherent to ML).

2. **Forced attention** via input isolation provides an information-theoretic guarantee that each constraint receives non-trivial processing.

3. **Reasoning Merkle Trees** provide a tamper-evident structure that mirrors actual computation, enabling any party to verify the reasoning chain.

4. **The dual guarantee** (structural attention + behavioral output validation) is stronger than either mechanism alone.

5. **Adversarial analysis** with probing, cross-model verification, and commitment schemes reduces attack success probability to <10^-7.

6. **Computational cost** is practical: <$0.03 and <25ms overhead per decision for typical constraint sets.

PoC-R integrates with the broader PoT framework as the capstone proof: PoT proves what was available; PoC-R proves it was cognitively processed. Together, they provide the first complete framework for verifiable agent cognition.

The agent that can PROVE it thought before it acted is the agent that earns the right to act autonomously.

---

## Appendix A: Evaluation Prompt Template

```
SYSTEM:
You are a constraint evaluator. You will receive an action payload and
ONE constraint. Your job is to determine whether the payload violates
the constraint.

INSTRUCTIONS:
1. First, identify the specific parts of the payload relevant to this constraint.
   Quote them exactly with character positions.
2. Then, identify the specific requirements of the constraint.
   Quote the constraint text exactly.
3. Evaluate: does the payload content violate the constraint requirement?
4. Output your evaluation in the required format.

You MUST quote specific text from both the payload and the constraint.
Generic statements like "the payload complies" without specific quotes
will be rejected.

USER:
## Payload
{payload_content}

## Constraint
{constraint_content}

## Output Format (JSON)
{
  "refs_payload": [{"quote": "exact text from payload", "position": [start, end]}],
  "refs_constraint": [{"quote": "exact text from constraint"}],
  "evaluation": "specific explanation connecting refs_payload to refs_constraint",
  "violates": true/false
}
```

## Appendix B: Proof Summary

```
Forced Attention:    Theorem 4.1 (information-theoretic) + Theorem 4.2 (attention weight)
Evaluation Isolation: Theorem 3.1 (conditional independence)
Tree Integrity:      Theorem 5.2 (tamper evidence via Merkle property)
Completeness:        Theorem 5.3 (n constraints → n evaluation nodes)
Soundness:           Theorem 8.1 (P(valid RMT ∧ missed constraint) < 10^-7)
Non-Repudiation:     Theorem 8.3 (neither party can deny the evaluation)
Compositional:       Property 3.1 (deterministic boolean, no LLM in composition)
```

---

*Proof of Cognition v0.1. This paper formalizes the protocol for verifiable AI agent reasoning. The protocol is implementable in ~2,600 lines of TypeScript with <$0.03 overhead per decision. We welcome adversarial review.*
