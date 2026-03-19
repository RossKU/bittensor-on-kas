# Bittensor on Kaspa: Decentralized AI Inference Marketplace via vProgs

**Author**: RossKU
**Status**: Draft
**Created**: 2026-03-19
**Updated**: 2026-03-20
**Requires**: vProgs, Silverscript Covenants

---

## Abstract

We propose a decentralized AI inference marketplace built on Kaspa's vProgs layer. The protocol imports Bittensor's subnet architecture—specialized markets for different AI models—and rebuilds it on Kaspa with a fundamentally different trust model: **no validators, no custom tokens, no inflation, no staking**.

Bittensor uses validators (staked human evaluators) + Yuma Consensus (stake-weighted median aggregation) to evaluate AI output quality and allocate inflationary TAO emissions. This is necessary because Bittensor has emissions to distribute—someone must decide who gets paid.

This protocol eliminates emissions entirely. Clients pay KAS directly to compute nodes. Since there are no emissions to allocate, there is no need for validators, Yuma Consensus, staking, or custom tokens. Computational integrity is enforced through a 3-layer cryptographic verification stack (signatures, commitments, selective ZK proofs). Quality is judged by the market—clients who are satisfied return; those who aren't, don't.

The result: Bittensor's subnet concept, stripped of five layers of complexity, running natively on Kaspa L1.

---

## 1. Motivation

### 1.1 The Problem with Validator-Based AI Networks

Bittensor (as of early 2026, post-dTAO, post-Taoflow, post-first-halving) faces structural issues rooted in its validator dependency:

1. **Subjectivity**: Validators run evaluation functions and assign subjective scores. Commit-reveal (v7.3.0) mitigates weight-copying but not subjectivity itself.
2. **Collusion**: Yuma Consensus resists collusion up to 50% of validator stake—an economic guarantee, not a mathematical one.
3. **Centralization**: Up to 64 validators per subnet, weighted by stake. Over 62% of TAO is held by insiders and early participants.
4. **Rent-seeking**: Validators absorb ~33% of subnet emissions (~150,000 TAO) for a purely evaluative role.
5. **Token complexity**: TAO + 128 per-subnet Alpha tokens, creating liquidity fragmentation.
6. **Yuma overhead**: Stake-weighted median + consensus clipping + EMA bonds—protocol complexity that exists solely to aggregate subjective opinions.

### 1.2 The Core Insight: Validators Exist for Emission Allocation, Not Quality

Bittensor's validators are often described as "quality evaluators." But their primary function is **resource allocation**: distributing inflationary TAO emissions across miners and subnets.

```
Bittensor:
  Every block → 0.5 TAO emitted → must be distributed
  → Who decides? → Validators (via Yuma Consensus)
  → Validators are paid ~33% for this decision-making role
```

If there are no emissions, there is nothing to allocate, and no need for allocators:

```
This protocol:
  No emission → no allocation needed
  → Client pays KAS → goes to chosen node
  → "Who gets paid?" is answered by the client's choice
  → Validators have no role
```

**The validator is not a quality mechanism. It is an economic mechanism.** Remove inflation, and the validator's raison d'être disappears.

### 1.3 What About Quality?

If validators don't evaluate quality, who does? **The market.**

```
Good model  → client satisfied → repeat business → node earns more
Bad model   → client unsatisfied → no repeat → node earns nothing
```

This is how every non-crypto marketplace works: Amazon, Uber, Fiverr. Quality is judged by the customer, not by a committee. The protocol's job is not to evaluate quality—it is to ensure **integrity** (the node actually ran the model it claimed to run, and the data wasn't tampered with).

### 1.4 Why Kaspa

- **vProgs**: Cairo-native execution = inherently STARK-provable. ZK is the execution model, not a bolt-on.
- **10 BPS**: Fast escrow settlement, low-latency payment finality.
- **UTXO + Covenants (Silverscript)**: Trustless escrow without account-based complexity.
- **Stwo prover**: Circle STARKs over M31 field—same stack as LuminAIR (Giza's zkML framework).

---

## 2. Design Philosophy

### 2.1 Separate Integrity from Quality

The protocol enforces **integrity** (cryptographic). It does not enforce **quality** (subjective).

| Concern | Mechanism | Cryptographic? |
|---------|-----------|---------------|
| Data wasn't tampered | Signatures | Yes |
| Node used the correct model | Model commitment + ZK audit | Yes |
| Computation was executed correctly | Activation commitments + CCP audit | Yes |
| Model output is high quality | Market (reputation + client choice) | No |
| Model output is factually correct | Nothing (unsolvable by any system) | No |

A ZK proof that `M(X) = Y` is an irrefutable statement that model M produced output Y for input X. It says nothing about whether Y is useful, correct, or high-quality. Hallucinations are "correctly computed." A garbage model produces garbage correctly [11].

**This is not a limitation of our protocol—it is a limitation of computation itself.** Bittensor's validators cannot solve this either; they can only provide subjective opinions.

### 2.2 The 3-Layer Verification Stack

Every query passes through three cryptographic layers, plus market-based quality judgment:

```
Layer 0: SIGNATURE (every query, cost ~0%)
  → Node signs (input_hash, output_hash) with node_key
  → Proves: data integrity, non-repudiation
  → Prevents: data tampering, denial of service claims

Layer 1: COMMITMENT (every query, cost ~1%)
  → Node hashes intermediate activations at each layer boundary
  → Posts activation_hash[] on-chain
  → Proves: nothing yet, but creates an audit trail
  → Enables: CCP random audit (Layer 2)

Layer 2: SELECTIVE ZK PROOF (configurable)
  → CCP mode: VRF randomly selects layers to prove (~1% overhead)
  → DPS mode: Full proof in background (100% guarantee, cost in query fee)
  → Proves: computational correctness (the model was actually run)
  → Prevents: model substitution, computation fraud

MARKET: REPUTATION (continuous, cost 0%)
  → On-chain: successful_queries, failed_queries, total_earned
  → Client selects nodes based on track record
  → Natural selection: bad nodes earn nothing and exit
```

### 2.3 Why Not Prove Everything?

Full ZK proof of every inference is the strongest guarantee. It is also impractical for large models:

| Model | Raw Inference | ZK Proof Generation | Overhead |
|-------|-------------|-------------------|----------|
| Linear regression | 0.1 ms | 0.1 s | 1,000x |
| Small CNN | 5 ms | 2-5 s | 500x |
| ResNet-50 | 50 ms | 2-10 s | 100x |
| LLM 8B (per token) | 50 ms | 150 s | 3,000x |
| Claude-scale 1M window | minutes | months | >100,000x |

For small models, full ZK proof is feasible. For LLMs, it is physically impossible at current technology levels. The 3-layer stack with CCP/DPS provides a practical path that scales to any model size.

---

## 3. Architecture

```
                    CLIENT LAYER
  ┌──────────────────────────────────────────────────┐
  │  Client                                          │
  │  • Submits AI inference queries                  │
  │  • Pays KAS (escrow)                             │
  │  • Selects verification mode (CCP/DPS/none)      │
  │  • Judges quality, decides whether to repeat      │
  └──────────────────┬───────────────────────────────┘
                     │ Query + KAS escrow
                     ▼
              vPROG LAYER (On-chain)
  ┌──────────────────────────────────────────────────┐
  │  ┌──────────────────┐   ┌────────────────────┐  │
  │  │ REGISTRY vProg   │   │ ESCROW vProg       │  │
  │  │ • Subnet registry│   │ • KAS escrow       │  │
  │  │ • Node registry  │   │ • Verification mode │  │
  │  │ • Model commits  │   │ • Payment/refund   │  │
  │  │ • Reputation     │   │ • CCP VRF audit    │  │
  │  └──────────────────┘   └────────────────────┘  │
  └──────────────────────────────────────────────────┘
                     │
                     ▼
              KASPA L1 (BlockDAG, 10 BPS)
  ╔══════════════════════════════════════════════════╗
  ║  UTXO: KAS balances, escrow, payments            ║
  ║  vProg State: registries, reputation, commitments ║
  ║  GHOSTDAG consensus (unmodified)                  ║
  ╚══════════════════════════════════════════════════╝
                     ▲
                     │ P2P: query + response + signature
                     │
              COMPUTE NODES (GPU-equipped)
  ┌──────────────────────────────────────────────────┐
  │  vProgs Compute Node (≠ Kaspa Miner)             │
  │  • Hosts AI model (GPU inference)                │
  │  • Signs responses (Layer 0)                     │
  │  • Commits activation hashes (Layer 1)           │
  │  • Generates ZK proofs when audited (Layer 2)    │
  └──────────────────────────────────────────────────┘
```

**Role separation**: Kaspa miners produce blocks (PoW). Compute nodes run AI inference (GPU). Clients consume AI services (any device). No overlap.

---

## 4. Component Design

### 4.1 Subnets

One subnet = one AI model + its verification configuration.

```
Subnet = {
    subnet_id:           Hash,
    model_commitment:    Hash,      // FRI-based polynomial commitment to quantized weights
    circuit_id:          Hash,      // ZK circuit for single-layer proof (CCP audit)
    quantization_scheme: u8,        // INT8, INT4, etc. (mandatory for zkML)
    eval_attestation:    Hash,      // ZK proof of benchmark performance
    price_per_query:     u64,       // Minimum price (sompi)
    owner:               Address,
    owner_fee_pct:       u8,        // e.g., 5%
    max_nodes:           u16,
    created_at:          u64,       // DAA score
}
```

**Model commitment**: Binds to **quantized** weights (not FP32 originals). ZK circuits operate over finite fields—floating-point is not representable. FRI-based commitment (native to Stwo) provides the algebraic structure needed for proof composition. Model weights are encoded as polynomial evaluations over the M31 field; commitment = Merkle root of FRI layers.

**Quantization**: Architecturally mandatory. Accuracy impact: < 0.01% for CNNs, < 0.1 perplexity for LLMs [3][4]. The committed model IS the quantized model—there is no distinction.

**Evaluation attestation**: At registration, the subnet owner publishes a ZK proof of model performance on a public benchmark (e.g., "accuracy ≥ 95% on dataset with hash H(D)"). The dataset hash is a public input—**benchmark gaming is impossible** because anyone can verify that H(D) matches the known benchmark. The proof proves aggregate accuracy; the dataset commitment prevents substitution.

### 4.2 Compute Node Registration

PoW-based, no staking:

```
Registration PoW:
    input  = subnet_id ‖ node_pubkey ‖ recent_block_hash ‖ nonce
    hash   = Poseidon2(input)
    valid  iff hash < registration_target
```

Poseidon2 is ZK-friendly (efficient in arithmetic circuits). Target difficulty is set by the subnet owner. Slot management: at `max_nodes`, a new node replaces the lowest-performing existing node.

### 4.3 Escrow Covenant

```
Escrow UTXO:
    amount: price_per_query KAS
    verification_mode: CCP | DPS | Unverified
    lock_conditions:
        CCP mode:
            (1) Node posts commitments + passes VRF audit → payment
            (2) Node fails audit → refund + node penalized
            (3) Timeout → refund
        DPS mode:
            (1) Node submits full ZK proof within deadline → payment
            (2) Deadline passes without proof → refund
            (3) Proof invalid → refund + node penalized
        Unverified mode:
            (1) Node posts signed response → payment (immediate)
            (2) Timeout → refund
```

Fee distribution (on success): compute node ~90%, subnet owner ~5%, protocol fund ~5%. Configurable per subnet.

### 4.4 Verification Modes

Clients choose their verification level per query:

#### CCP (Commitment-Challenge-Prove) — Default

```
1. Node executes inference at full speed
2. Node hashes activations at each layer boundary       ← ~1% overhead
3. Node posts (output, signature, activation_hashes[]) on-chain
4. On-chain VRF determines: is this query audited?
   → VRF seed = next_block_hash (unpredictable at commit time)
   → Audit probability: configurable (e.g., every Nth query)
5. If audited: VRF also selects which layer(s) to prove
   → Node generates ZK proof of selected layer(s) only
   → Proof: "activation[k] → Layer_k computation → activation[k+1]"
   → One layer proof: seconds, not hours
6. If proof valid → payment. If invalid → refund + node banned.
7. If not audited → payment released after short confirmation window.
```

**Security**: The node commits activation hashes BEFORE learning which layers will be audited. To cheat at any layer, the node must gamble that it won't be selected. Over many queries, detection is near-certain:

```
k = layers audited per query, L = total layers

Detection probability after N queries:
  1 - (1 - k/L)^N

  k=1, L=80:   100 queries → 71%,  500 → 99.8%,  1000 → 99.997%
  k=3, L=80:   100 queries → 97%,  200 → 99.9%
```

**New node probation**: First N queries (e.g., N=50) use DPS (full ZK proof) to establish trust. After probation, CCP kicks in.

#### DPS (Deferred Proof Settlement) — Premium

```
1. Node executes inference at full speed
2. Node hashes activations, returns result to client immediately  ← ~1% latency
3. Payment enters HOLDING POOL (not yet released to node)
4. Node generates full ZK proof in background (hours to days for LLMs)
5. Node submits proof before deadline → payment released
6. Deadline passes → client refunded, node penalized
```

**100% cryptographic guarantee**. The client experiences ~1% latency overhead. The proving cost is borne by the node and priced into the query fee:

| Model | Query Fee (estimated) | Proof Deadline |
|-------|---------------------|---------------|
| Linear regression | $0.005 | Minutes |
| Small CNN | $0.05 | Minutes |
| ResNet-50 | $0.10 | 1 hour |
| LLM 8B, 100 tokens | $15 | 24 hours |
| LLM 100B+, 1M tokens | $15,000-70,000 | 1 week |

DPS is a **cryptographic insurance policy**. Expensive for large models, but valuable where proof matters (medical, legal, financial AI).

#### Unverified — Cheapest

```
1. Node executes inference, signs response
2. Payment released immediately on signed delivery
3. No commitments, no ZK proof
4. Trust is reputation-only
```

Cheapest option. Appropriate for low-stakes queries where speed matters more than guarantees.

### 4.5 Reputation (Automatic, On-Chain)

```
NodeReputation = {
    node_pubkey:          PublicKey,
    subnet_id:            Hash,
    successful_queries:   u64,    // Delivered + passed audit (if audited)
    failed_queries:       u64,    // Timeout, invalid proof, or failed audit
    total_earned_sompi:   u64,
    avg_response_daa:     u32,
    ccp_audits_passed:    u64,    // CCP audits specifically passed
    ccp_audits_failed:    u64,    // CCP audits specifically failed
    last_active_daa:      u64,
}
```

Reputation is purely objective: on-chain data, automatically aggregated. No subjective scoring. `ccp_audits_passed / (ccp_audits_passed + ccp_audits_failed)` is the node's verifiable honesty rate.

### 4.6 Non-Deterministic Inference

LLMs use sampling (temperature > 0). Current zkML proves only deterministic (greedy) forward passes [3][12].

For non-deterministic output, two approaches:

1. **Committed randomness**: Node commits to random seed `r` before generation, then the proof covers `M(X, r) = Y`. Theoretically straightforward, no production implementation yet.
2. **Logit-level proof**: ZK proof covers the forward pass (logit computation). Client verifies each sampled token falls within top-k/top-p of the proven distribution. Simpler, but requires client-side verification logic.

For Phase 1 (classification, regression), irrelevant—these models are deterministic. For LLMs, committed randomness is the planned approach.

---

## 5. Economic Model

### 5.1 Fee-Only, Zero Inflation

```
Client pays 100 KAS per query:
    Compute node:     90 KAS  (90%)
    Subnet owner:      5 KAS  (5%)
    Protocol fund:     5 KAS  (5%)
```

No TAO. No Alpha tokens. No emission. No staking. No AMM. One token: KAS.

### 5.2 Why No Inflation

Bittensor uses inflation to bootstrap: miners earn TAO even without client demand. This solves the cold start problem but creates permanent validator rent-seeking (~33% of emissions) and token complexity (128+ Alpha tokens).

This protocol accepts a harder cold start in exchange for:
- Zero rent-seeking
- Zero token complexity
- Revenue = real demand (not speculative emissions)

**Cold start mitigation**: Subnet owners subsidize early queries (they set the price and can fund escrows themselves to attract initial compute nodes). Once demand materializes, subsidies are unnecessary.

### 5.3 Comparison with Bittensor Economics

| Aspect | Bittensor (2026) | This Protocol |
|--------|-----------------|---------------|
| Revenue | Inflation (0.5 TAO/block, ~3,600 TAO/day) | Client payments only |
| Tokens | TAO + 128 Alpha tokens | KAS only |
| Emission allocation | Taoflow (net TAO inflow, EMA) | N/A |
| Validator cut | ~33% (~150,000 TAO) | 0% |
| Node revenue | After validator + owner cut | 90%+ of client payment |
| Cold start | Solved (emission) | Owner subsidizes |
| Speculation surface | Alpha token AMMs | None |

---

## 6. Security Analysis

### 6.1 Attack Surface — Comprehensive

| Attacker | Attack | Possible? | Why |
|----------|--------|-----------|-----|
| **Node** | Return fabricated output | No | CCP audit detects (commitment mismatch) |
| **Node** | Substitute cheaper model | No | Model commitment + CCP audit |
| **Node** | Selective quality degradation (90% honest, 10% cheat) | No | Cannot predict which queries are audited (VRF) |
| **Node** | DoS (accept query, never respond) | Self-harm | Timeout → refund, reputation damage |
| **Client** | Claim proof invalid when it's valid | No | Verification is on-chain, not client-asserted |
| **Client** | Get result then cancel escrow | No | UTXO atomicity (proof TX consumes escrow) |
| **Client** | Use service without paying | No | Escrow must be funded before query |
| **Client** | Griefing (mass queries to waste node compute) | Self-harm | Client pays KAS for every query |
| **Owner** | Register garbage model | Transparent | Eval attestation + benchmark hash is public |
| **Owner** | Game benchmark with fake dataset | No | Dataset hash is public input in ZK proof |
| **Third party** | Steal ZK proof to claim payment | No | Requires node's signature (node_sig) |
| **Third party** | Collusion (validator + miner) | Impossible | No validators exist |
| **Third party** | Reputation inflation (self-querying) | Costly | Must pay KAS per query (net loss after fees) |

### 6.2 What the Protocol Cannot Prevent

- **Low-quality models**: A model can be correctly executed and still produce bad output. This is a market problem, not a cryptographic problem. Eval attestation + reputation are the mitigation.
- **Hallucinations**: ZK proves correct computation. A hallucination is a "correctly computed" wrong answer. No system—including Bittensor's validators—can prevent this cryptographically.
- **Input privacy**: The compute node must see the input to run inference. FHE could solve this at prohibitive cost (research frontier).

### 6.3 CCP vs Bittensor's Yuma: Security Properties

| Property | Yuma Consensus | CCP |
|----------|---------------|-----|
| Detection mechanism | Human evaluation (subjective) | VRF + ZK proof (mathematical) |
| Bribable? | Yes (bribe validators) | No (VRF is on-chain randomness) |
| Collusion threshold | 50% of stake | N/A (no validators to collude) |
| Detection certainty | Depends on validator honesty | Mathematical (exponential over queries) |
| Overhead | ~33% of emissions | ~1% compute |

---

## 7. Comparison with Bittensor

### 7.1 What Is Yuma Consensus

Yuma Consensus is Bittensor's on-chain algorithm for aggregating validator opinions:

1. Each validator submits a weight vector scoring all miners
2. Weights are scaled by validator stake (stake-weighted)
3. **Consensus clipping**: The lower-stake 50% set a ceiling; weights above this ceiling are clipped
4. **EMA bonds**: Validators who stay near consensus build stronger bonds and earn more dividends
5. Output: per-miner emission allocation + per-validator dividend

It is a **stake-weighted median with outlier clipping and momentum**. Its purpose: distribute inflationary rewards across miners in a collusion-resistant way.

### 7.2 Full Comparison Table

| Component | Bittensor (2026) | This Protocol |
|-----------|-----------------|---------------|
| L1 | Substrate (custom chain) | Kaspa (existing PoW BlockDAG) |
| Token | TAO + 128 Alpha tokens | **KAS only** |
| Validators | Up to 64/subnet | **None** |
| Quality evaluation | Yuma Consensus (subjective) | **Market** (reputation + repeat) |
| Integrity verification | Subnet 2 zkML (opt-in, app-layer) | **CCP/DPS** (protocol-native) |
| Emission | 0.5 TAO/block (Taoflow) | **None** |
| Staking | Required (TAO → Alpha) | **None** (PoW registration) |
| Reward | Inflation | **Fee-only** |
| Trust model | Economic (≤50% stake) | **Mathematical** (ZK) + Market |
| Collusion | Possible (bribe validators) | **Structurally impossible** |
| Economic overhead | ~33% validators | **< 10%** |

### 7.3 What Bittensor Does Better

Honest assessment of what we lose:

1. **Cold start**: Bittensor's emission bootstraps supply before demand exists. We require owner subsidies.
2. **Quality ranking**: Yuma produces explicit miner rankings. We have only availability metrics (success rate, response time). No comparative quality signal.
3. **Exploration incentive**: Bittensor's emissions fund non-commercial AI research. Our fee-only model only rewards commercially viable models.
4. **Large model support (today)**: Bittensor serves LLMs without proof overhead. Our CCP/DPS modes scale to any model but at non-trivial cost for LLMs.
5. **Network effect**: 128 subnets, $2B+ market cap, thousands of participants. We start from zero.

### 7.4 What We Do Better

1. **No rent-seeking**: 0% validator tax (vs ~33%).
2. **No collusion**: Structural, not economic.
3. **Cryptographic integrity**: CCP/DPS prove computation. Yuma proves nothing—it aggregates opinions.
4. **Simplicity**: 1 token, 0 validators, 0 staking, 0 custom consensus.
5. **Kaspa integration**: Native KAS, UTXO escrow, vProgs Cairo execution.

### 7.5 The Fundamental Tradeoff

```
Bittensor: Curation model ("experts decide what's good")
  → Strength: quality signal before market exists
  → Weakness: experts can be bribed, wrong, or rent-seeking

This protocol: Natural selection model ("market decides what survives")
  → Strength: no rent-seeking, no collusion, mathematical integrity
  → Weakness: no quality signal until market forms
```

Neither is strictly superior. They serve different needs.

### 7.6 Why Not Keep Yuma with Revenue Instead of Inflation?

A natural question: keep Yuma Consensus, but replace inflationary TAO with pooled client revenue. Every block, distribute the revenue pool via Yuma instead of distributing emissions. This preserves Yuma's quality ranking while eliminating inflation.

This is a bad idea for three reasons:

**1. Pooling destroys information.**

In a direct payment model, the causal link is unambiguous: client chose node, node delivered, node gets paid. Revenue pooling discards this information and asks validators to reconstruct it.

```
Direct payment:  Client → Node that did the work     (causality preserved)
Revenue pool:    Client → Pool → Yuma → All nodes     (causality discarded, reconstructed by committee)
```

**2. Incentives misalign.**

With pooled distribution, a node's revenue depends not on satisfying clients but on impressing validators. This is Bittensor's current structural problem: miners optimize for validator scores, not client satisfaction. Replacing inflation with revenue does not fix this—it changes the funding source while preserving the misaligned incentive.

**3. Validators come back—and everything with them.**

Yuma requires validators to submit weight vectors. Validators require compensation (pool dividends). Compensation requires Sybil resistance (staking). The full chain:

```
Revenue pool → Yuma needed → Validators needed → Validator rewards needed
→ Staking needed (Sybil) → Result: Bittensor without a custom token
```

The only difference from Bittensor would be KAS instead of TAO. Every structural problem (collusion up to 50% stake, rent-seeking, subjectivity) remains intact.

**The Kaspa value proposition is the opposite**: same computational integrity guarantees (CCP/DPS), lower cost (no validator tax), and immediate per-query settlement (no tempo waiting period). Revenue goes directly to the node that earned it, in the same transaction that delivers the result.

---

## 8. vProgs Integration

### 8.1 Cairo-Native Alignment

vProgs uses `CairoProgram` as its sole program type. Every vProg execution produces a STARK-verifiable execution trace (Stwo prover, Circle STARKs, M31 field). This means:

- Registry and Escrow vProgs are Cairo programs—inherently provable
- ZK verification is the execution model, not an add-on
- LuminAIR (Giza's zkML framework) shares the same proving stack

### 8.2 Transaction Model

vProgs transactions declare accessed objects upfront:

```
Transaction {
    accessed_objects: [
        ObjectAccess(escrow_id, Write),
        ObjectAccess(registry_id, Read),
        ObjectAccess(reputation_id, Write),
    ],
    instructions: [
        CallProgram {
            program_id: ESCROW_VPROG,
            args: [
                Scalar(activation_hashes),
                Scalar(node_signature),
                StoredData(escrow_address),
            ],
        },
    ],
}
```

Upfront declaration enables the vProgs scheduler to execute non-conflicting queries in parallel—critical at 10 BPS.

### 8.3 Proof Size

STARK proofs (Circle STARKs via Stwo): ~80-200 KB depending on circuit size. Kaspa L1 block size will accommodate proof-carrying transactions. This is a known requirement for vProgs-based ZK applications.

---

## 9. What This Protocol Is (and Is Not)

### 9.1 It Is

- A **decentralized AI inference marketplace**: Multiple independent GPU nodes serve AI models, paid in KAS
- A **trustless compute verification layer**: Cryptographic signatures + commitments + selective ZK proofs ensure integrity
- A **Bittensor subnet concept on Kaspa**: Same market structure, fundamentally different trust and economic model

### 9.2 It Is Not

- **"Decentralized AI"**: The AI models are created by centralized entities (subnet owners train models). The protocol decentralizes the SERVING layer, not the AI itself.
- **A Bittensor fork**: No shared code, no shared chain, no shared token. Only the subnet concept is borrowed.
- **A replacement for all of Bittensor**: Bittensor's exploration incentive (emission-funded research) has no equivalent here. This protocol only serves commercially viable models.

The protocol decentralizes AI inference the way CDNs decentralize web hosting: the content (model) is centrally created, but the delivery is distributed, competitive, and censorship-resistant.

---

## 10. Phased Deployment

### Phase 1: Small Models (aligned with vProgs launch)

| Model Type | Example | CCP Overhead | DPS Proof Time |
|------------|---------|-------------|---------------|
| Linear regression | Price prediction | ~1% | < 1 second |
| SVM / Random Forest | Spam detection | ~1% | 1-6 seconds |
| Small CNN | MNIST/CIFAR | ~1% | 2-5 seconds |
| Embedding model | Sentence embeddings | ~1% | 5-30 seconds |

All models provable today. Validates protocol design and economics.

### Phase 2: Medium Models (1-2 years post-launch)

| Model Type | Example | CCP Overhead | DPS Proof Time |
|------------|---------|-------------|---------------|
| ResNet-50 | Image classification | ~1% | 2-10 seconds |
| VGG-16 | Feature extraction | ~1% | ~2 seconds |
| DistilBERT | Text classification | ~1% | 10-60 seconds |

### Phase 3: Large Models (contingent on zkML progress)

| Model Type | Example | CCP Overhead | DPS Proof Time | DPS Cost |
|------------|---------|-------------|---------------|----------|
| GPT-2 (124M) | Text generation | ~1% | Minutes | $0.50 |
| Llama-3 (8B) | General LLM | ~1% | Hours | $15 |
| 100B+ LLM | Specialized tasks | ~1% | Days | $15,000+ |

CCP overhead is always ~1% regardless of model size. DPS cost scales with computation, priced into the query fee. Clients choose the appropriate verification mode.

---

## 11. Open Questions

1. **CCP audit frequency**: What is the optimal audit rate? Higher = more security, more ZK cost. Lower = cheaper, weaker deterrent.
2. **New node probation length**: How many DPS queries before CCP trust is established?
3. **Off-chain query routing**: P2P protocol for client-node communication is unspecified.
4. **Model update mechanism**: How to handle in-flight queries when model commitment changes.
5. **Cold start economics**: What subsidization models work for new subnets?
6. **Protocol fee governance**: Fixed? DAO-adjustable? Hardcoded in vProg?
7. **Verifiable fine-tuning**: Can the protocol support provable model adaptation, not just inference?
8. **FHE + zkML**: Private-input inference with verified correctness (research frontier).

---

## 12. Related Work

### 12.1 Bittensor (TAO)
128 subnets, validators + Yuma Consensus. Post-dTAO/Taoflow (2025), emissions are flow-based. Subnet 2 (DSperse/Omron): 300M+ zkML proofs generated. Primary comparison target. See §7.

### 12.2 Ritual
Modular verification: zkML (EZKL) + opML + TEE + probabilistic. Ritual Chain on private testnet (no mainnet/token). Infernet (~8,000 off-chain nodes) live on EVM chains.

### 12.3 Gensyn
Decentralized ML training ($43M, a16z). Probabilistic Proof-of-Learning (~99.9% confidence). Complementary: Gensyn trains models, this protocol serves them.

### 12.4 ORA Protocol
Verifiable AI oracle on Ethereum mainnet. opML (fraud proofs). Economic security (challenge period), not cryptographic.

### 12.5 Sentient
Model ownership/monetization ($85M). Model fingerprinting for identity verification. Orthogonal to inference verification.

---

## 13. Conclusion

This protocol answers a simple question: **what happens if you take Bittensor's subnet architecture and rebuild it without inflation?**

Without inflation, there are no emissions to allocate. Without emissions, validators have no role. Without validators, Yuma Consensus has no purpose. Without Yuma, staking has no purpose. Without staking, custom tokens have no purpose.

What remains: a marketplace where clients pay for AI inference, compute nodes compete to provide it, and cryptographic verification (signatures, commitments, selective ZK proofs) ensures that the computation was actually performed. Quality is judged by the market, not by a committee.

The cost of this simplicity is a harder cold start and no exploration incentive. Bittensor solves these with inflation—a legitimate design choice. This protocol makes a different choice: accept the cold start problem, avoid the permanent overhead of validator rent-seeking, and bet that real client demand is a more honest signal than emission allocation.

---

## Appendix A: zkML Framework Comparison

| Framework | Proof System | Strengths | vProgs Alignment |
|-----------|-------------|-----------|------------------|
| **LuminAIR** | Stwo (Circle STARK) | Same M31/STARK stack as vProgs | **Highest** |
| **EZKL** | Halo2 (Plonkish) | Most mature, wide ONNX support | Low (not STARK) |
| **DeepProve** | Sumcheck + Basefold | Fastest for GPT-2/Gemma3 | Medium |
| **zkPyTorch** | Expander (Polyhedra) | VGG-16 in 2.2s | Medium |
| **zkLLM** | Custom (tlookup) | 13B params in < 15 min | Low (custom) |

LuminAIR is recommended for direct Stwo/vProgs integration. EZKL for Phase 1 bridge (most mature).

## Appendix B: Escrow Covenant Pseudocode

See `escrow-covenant-design.md`.

## Appendix C: Yuma Consensus Detail

Yuma Consensus operates at each tempo (360 blocks ≈ 72 minutes):

1. **Input**: N×M weight matrix (N validators, M miners). Each validator submits a weight vector.
2. **Stake weighting**: Each row scaled by validator's TAO stake.
3. **Consensus clipping**: For each miner j, compute the median weight (by stake). Validators giving weights above the median are clipped to the median.
4. **Bond update (EMA)**: `bond_new = α × consensus_weight + (1-α) × bond_old`. Validators near consensus strengthen their bonds.
5. **Output**: Incentive vector (per-miner emission) + Dividend vector (per-validator emission).

Effect: stake-weighted median with momentum. Resists collusion below 50% of stake. Rewards consistency over time.

This mechanism is necessary solely because Bittensor has emissions to distribute. Without emissions, the entire algorithm is unnecessary.

---

## References

[1] Bittensor Foundation. "Bittensor Whitepaper." 2023.

[2] Y. Sompolinsky, A. Zohar. "PHANTOM GHOSTDAG." 2018.

[3] J. Sun et al. "zkLLM: Zero Knowledge Proofs for Large Language Models." ACM CCS 2024.

[4] D. Kang et al. "ZKML: An Optimizing System for ML Inference in Zero-Knowledge Proofs." EuroSys 2024.

[5] Polyhedra Network. "zkPyTorch." ePrint 2025/535.

[6] StarkWare. "Stwo: Circle STARKs Prover." 2025.

[7] Giza. "LuminAIR: Powering Verifiable ML with Circle STARKs." 2025.

[8] Lagrange Labs. "DeepProve-1: Verifiable LLM Inference." 2025.

[9] Kaspa Contributors. "vProgs: Based Computation on Kaspa." GitHub, 2025.

[10] ORA Protocol. "opML." arXiv:2401.17555, 2024.

[11] A. South et al. "Verifiable evaluations of ML models using zkSNARKs." arXiv:2402.02675, 2024.

[12] S. Qu et al. "zkGPT." USENIX Security 2025.

[13] Inference Labs. "DSperse (Omron) — Bittensor Subnet 2." 2025.

[14] N. Garg et al. "Experimenting with Zero-Knowledge Proofs of Training." ePrint 2023/1345.
