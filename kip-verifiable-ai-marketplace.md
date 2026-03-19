# KIP-XX: Verifiable AI Marketplace on Kaspa

**Title**: Verifiable AI Inference Marketplace via vProgs and Zero-Knowledge Proofs
**Author**: RossKU
**Status**: Draft
**Created**: 2026-03-19
**Requires**: vProgs (KIP-XX), ZK Verify Opcode (KIP-16)

---

## Abstract

We propose a **validator-free, token-free** protocol for verifiable AI inference built on Kaspa's vProgs layer. Instead of relying on subjective human evaluators (validators) to assess AI output quality—as in Bittensor and similar decentralized AI networks—this protocol uses **zero-knowledge proofs** (zkML) to mathematically verify that inference was computed correctly. A valid ZK proof constitutes consensus: no voting, staking, or custom token is required.

Clients pay KAS into an on-chain escrow covenant. Compute nodes execute AI inference, generate a ZK proof of correct computation, and submit the proof to unlock payment. If the proof is invalid or times out, the client is automatically refunded. The entire protocol settles on Kaspa L1 using native KAS, with no additional consensus mechanism beyond GHOSTDAG.

This design eliminates five layers of complexity present in Bittensor: validators, Yuma Consensus, staking, custom tokens (TAO/Alpha), and AMM-based token markets. The result is a system where **trust is mathematical, not social**.

---

## 1. Motivation

### 1.1 The Problem with Validator-Based AI Networks

Decentralized AI networks like Bittensor face a fundamental problem: **how do you verify that AI inference was performed correctly?** Bittensor's answer is to have validators—staked network participants—evaluate the quality of responses from miners (compute providers). Despite significant protocol evolution (Dynamic TAO in Feb 2025, Taoflow emissions in Nov 2025, first halving in Dec 2025), the fundamental validator dependency remains. This introduces several issues:

1. **Subjectivity**: Validators run evaluation functions (Python code) and assign subjective scores. Different validators may assess the same output differently. Commit-reveal mechanisms (added in v7.3.0) mitigate weight-copying but do not eliminate subjectivity.
2. **Collusion**: Validators can coordinate to inflate scores for favored miners, or miners and validators can collude to extract rewards. Yuma Consensus resists collusion up to 50% of validator stake, but this is an economic guarantee, not a mathematical one.
3. **Centralization pressure**: Each subnet supports up to 64 validators (configurable). With staking requirements, validation concentrates among wealthy participants. Over 62% of TAO is held by insiders and early participants.
4. **Rent-seeking**: Validators extract fees for a role that is purely evaluative—they perform no useful computation. Validators absorb approximately **33% of subnet emissions** (~150,000 TAO), while subnet projects receive no direct protocol revenue.
5. **Yuma Consensus overhead**: A custom consensus mechanism (Yuma Consensus) is needed to aggregate validator weights, handle disagreements, and distribute rewards. This adds protocol complexity and attack surface.
6. **Token complexity**: Post-dTAO, each subnet has its own Alpha token (128+ tokens across the network), creating liquidity fragmentation and speculative dynamics that distract from the core AI compute mission.

### 1.2 The ZK Alternative

The core insight of this proposal: **if the evaluation function can be expressed as an algorithm, it can be expressed as a ZK circuit**. Once the evaluation is a ZK circuit, the compute node itself can prove it executed the evaluation correctly. No third-party validator is needed.

```
Bittensor:  Miner → Validator evaluates → Yuma aggregates → Reward
This protocol: Compute node → ZK proof of correctness → Escrow releases → Payment
```

This is not merely an optimization of the validator model—it is the **elimination of the need for consensus on output quality**. A valid ZK proof is an irrefutable mathematical statement that the computation was performed correctly. There is nothing to vote on.

### 1.3 Why Kaspa

Kaspa is uniquely suited for this protocol:

- **vProgs**: Kaspa's upcoming programmable layer uses Cairo as its execution target, meaning all vProg execution is inherently STARK-provable. ZK verification is not bolted on—it is the execution model.
- **10 BPS throughput**: Kaspa's BlockDAG produces 10 blocks per second, enabling fast escrow settlement and low-latency payment finality.
- **No smart contract lock-in**: Unlike Ethereum's EVM or Solana's BPF, vProgs' Cairo-native design means the ZK proving infrastructure is built into the platform from the ground up.
- **UTXO model**: Kaspa's UTXO model with covenants (Silverscript) enables expressive escrow conditions without the complexity of account-based state.

---

## 2. Protocol Overview

### 2.1 Roles

The protocol defines three distinct roles with no overlap:

| Role | Hardware | Function | Consensus participation |
|------|----------|----------|------------------------|
| **Kaspa Miner** | ASIC (kHeavyHash) | PoW block production | Yes (GHOSTDAG) |
| **Compute Node** | GPU-equipped machine | AI inference + ZK proof generation | No |
| **Client** | Any device | Submits queries, pays KAS | No |

Kaspa miners are uninvolved in AI computation. Compute nodes are uninvolved in block production. This separation is clean and intentional—the protocol does not compete with or modify Kaspa's PoW consensus.

### 2.2 High-Level Flow

```
1. Subnet owner registers a model on-chain
   → Model commitment (hash of weights), ZK circuit ID, pricing

2. Compute node joins subnet
   → PoW-based registration (Sybil resistance), downloads model

3. Client submits query
   → Selects node, locks KAS in escrow covenant

4. Compute node executes inference
   → Input X → Model M → Output Y
   → Generates ZK proof: π = Prove("M(X) = Y" | commit(M))

5. Payment resolution
   → π valid   → Escrow KAS released to compute node
   → π invalid → KAS refunded to client
   → Timeout   → KAS refunded to client
```

### 2.3 Why Validators Are Unnecessary

The common objection is: "Surely some outputs need subjective evaluation?" We address this systematically:

**Deterministic models**: For a deterministic model M with committed weights, the same input X always produces the same output Y. If the ZK proof verifies that M(X) = Y given commit(M), correctness is established. There is nothing for a validator to evaluate.

**"Subjective" quality metrics**: Metrics like CLIP score, BLEU score, perplexity, or classification accuracy are **algorithmic**—they are computable functions with deterministic outputs. Once expressed as a ZK circuit, they are objectively verifiable. The claim "CLIP score > 0.25 for this image-text pair" is a mathematical proposition, not a subjective judgment.

**Multiple competing outputs**: In Bittensor, validators compare outputs from multiple miners. This is unnecessary when correctness is provable. The client selects a single node, receives a provably correct result, and pays. If the client wants multiple outputs, they submit multiple queries.

**Conclusion**: For any evaluation criterion that can be expressed as code, a ZK circuit can replace a validator.

**Note on Bittensor's ZK efforts**: Bittensor's Subnet 2 (DSperse/Omron) operates a zkML proving network with 300M+ proofs generated, and has introduced "Proof-of-Weights" requiring validators to submit ZK proofs alongside weight submissions. However, these are application-layer services running on top of the validator model—they do not replace validators or Yuma Consensus. The fundamental architecture remains validator-dependent.

### 2.4 What ZK Proofs Do Not Prove

A critical distinction: **a ZK proof of inference proves computational correctness, not model quality**. The proof that `M(X) = Y` given `commit(M)` is an irrefutable statement that model M produced output Y for input X. It says nothing about whether:

- M is a well-trained model (it could be garbage)
- Y is factually correct (hallucinations are "correctly computed")
- M is the right model for the task

This is a fundamental limitation recognized in the zkML literature [11]. The protocol addresses it through **layered verification**:

1. **Computational integrity** (ZK proof): The inference was executed correctly on the committed model. This is the protocol's core guarantee.
2. **Evaluation attestation** (at subnet registration): The subnet owner publishes ZK proofs of model performance on agreed-upon benchmarks (e.g., "This model achieves 95% accuracy on ImageNet-1K"). These are verifiable claims about model quality, aggregated from many inference proofs across a benchmark dataset.
3. **Reputation** (on-chain, automatic): Clients observe success rates, response times, and total earnings. Market forces eliminate low-quality subnets.

No single cryptographic mechanism can close the gap between "correctly computed" and "useful." This parallels the distinction in formal verification between "the program matches the specification" and "the specification is correct." The protocol's contribution is making layer (1) trustless; layers (2) and (3) provide practical quality assurance.

---

## 3. Architecture

```
                    CLIENT LAYER
  ┌──────────────────────────────────────────────────┐
  │  Client                                          │
  │  • Submits AI inference queries                  │
  │  • Pays KAS (escrow)                             │
  │  • Verifies ZK proof, accepts result             │
  └──────────────────┬───────────────────────────────┘
                     │ Query + KAS escrow
                     ▼
              vPROG LAYER (On-chain + ZK)
  ┌──────────────────────────────────────────────────┐
  │                                                  │
  │  ┌──────────────────┐   ┌────────────────────┐  │
  │  │ REGISTRY vProg   │   │ ESCROW vProg       │  │
  │  │ • Subnet registry│   │ • KAS escrow       │  │
  │  │ • Node registry  │   │ • ZK proof verify  │  │
  │  │ • Model commits  │   │ • Payment release  │  │
  │  │ • Pricing config │   │ • Timeout refund   │  │
  │  └──────────────────┘   └────────────────────┘  │
  │                                                  │
  └──────────────────────────────────────────────────┘
                     │ ZK proofs + state commitments
                     ▼
              KASPA L1 (BlockDAG, 10 BPS)
  ╔══════════════════════════════════════════════════╗
  ║  UTXO: KAS balances, escrow, rewards            ║
  ║  vProg State: state roots, program storage       ║
  ║  ZK Verify: STARK proof verification (Cairo)     ║
  ║  Kaspa Miners: PoW block production (unrelated)  ║
  ╚══════════════════════════════════════════════════╝
                     ▲
                     │ P2P: query response + ZK proof
                     │
              COMPUTE NODES (GPU-equipped)
  ┌──────────────────────────────────────────────────┐
  │  vProgs Compute Node (≠ Kaspa Miner)             │
  │  • Hosts AI model (GPU inference)                │
  │  • Receives queries via P2P                      │
  │  • Executes inference, generates ZK proof        │
  │  • Returns (result, proof) to client             │
  └──────────────────────────────────────────────────┘
```

---

## 4. Component Design

### 4.1 Subnets

A subnet encapsulates one AI model and its associated verification circuit. The subnet is the unit of economic activity.

```
Subnet = {
    subnet_id:           Hash,      // Unique identifier
    model_commitment:    Hash,      // Polynomial commitment to quantized weights (see below)
    circuit_id:          Hash,      // ZK circuit for inference + evaluation
    quantization_scheme: u8,        // 0=INT8, 1=INT4, 2=FP16-to-fixed, ...
    eval_attestation:    Hash,      // ZK proof of model performance on benchmark (§2.4)
    price_per_query:     u64,       // Minimum price in sompi (1 KAS = 10^8 sompi)
    owner:               Address,   // Subnet owner's Kaspa address
    owner_fee_pct:       u8,        // Owner fee percentage (e.g., 5%)
    max_nodes:           u16,       // Maximum registered compute nodes
    created_at:          u64,       // Registration DAA score
}
```

**Model commitment**: The commitment binds to the **quantized** model weights, not the original floating-point weights. This is architecturally mandatory: ZK circuits operate over finite fields (integers modulo a prime), and cannot represent IEEE-754 floating-point values. The quantization scheme (INT8, INT4, etc.) is recorded in the subnet metadata so all parties agree on the representation.

The commitment scheme must be efficient for multi-gigabyte models. Simple hashing (`H(weights)`) is insufficient—it provides binding but not the algebraic structure needed for proof composition. The protocol uses a **polynomial commitment** compatible with Stwo's Circle STARK architecture:

| Scheme | Trusted Setup | Verification Cost | Compatibility |
|--------|--------------|-------------------|---------------|
| **FRI-based** (native to Stwo) | No | O(log²n) | **Direct** — same prover stack |
| Hyrax (Pedersen) | No | O(√n) | Requires adapter |
| KZG | Yes | O(1) | Pairing-based, not STARK-native |

**Recommendation**: FRI-based commitment, native to the Stwo prover. Model weights are encoded as evaluations of a polynomial over the M31 field; the commitment is the Merkle root of the FRI layers. This integrates directly with the inference proof without requiring a separate commitment verification circuit.

**Evaluation attestation**: At subnet registration, the owner publishes a ZK proof demonstrating aggregate model performance on a public benchmark dataset (e.g., "accuracy ≥ 95% on CIFAR-10 test set"). This attestation is itself a bundle of inference proofs across the benchmark, aggregated into a single STARK proof. It does not guarantee real-world quality but provides a verifiable baseline (see §2.4).

**Circuit ID**: Points to a published ZK circuit that encodes: (1) the inference computation itself, and (2) any quality evaluation criteria. The circuit is public and auditable.

### 4.2 Compute Node Registration

Registration uses PoW to prevent Sybil attacks without requiring staking or token ownership:

```
Registration PoW:
    input  = subnet_id ‖ node_pubkey ‖ recent_block_hash ‖ nonce
    hash   = Poseidon2(input)
    valid  iff hash < registration_target
```

**Why Poseidon2**: Poseidon2 is ZK-friendly (efficient in arithmetic circuits), aligning with the protocol's ZK-native design. The registration PoW target is set by the subnet owner to control the difficulty of joining.

**Slot management**: When a subnet reaches `max_nodes`, a new node can replace the lowest-performing existing node (measured by on-chain reputation—see §4.5). This creates natural competitive pressure.

```
NodeRegistration = {
    subnet_id:     Hash,
    node_pubkey:   PublicKey,
    pow_proof:     (nonce, hash),
    endpoint:      String,       // P2P address for receiving queries
    registered_at: u64,          // DAA score
}
```

### 4.3 Escrow Covenant

The escrow is the economic core of the protocol. Implemented as a Kaspa UTXO with covenant (Silverscript) lock conditions:

```
Escrow UTXO:
    amount: price_per_query KAS
    lock_conditions:
        (1) Compute node submits valid ZK proof π
            → Verify(circuit_id, public_inputs, π) == true
            → Release: node receives (amount - fees)
        (2) Timeout: current_daa_score > escrow_daa_score + timeout_blocks
            → Release: client receives full refund
        (3) Client cancels (before response received)
            → Release: client receives full refund
```

**Fee distribution** (on successful proof):
```
    Compute node:     amount × (100 - owner_fee_pct - protocol_fee_pct) / 100
    Subnet owner:     amount × owner_fee_pct / 100
    Protocol fund:    amount × protocol_fee_pct / 100
```

The escrow covenant is trustless and atomic: no intermediary can steal funds, and the payment/refund logic is enforced by the Kaspa consensus itself.

### 4.4 ZK-Verifiable Inference (zkML)

The ZK proof must demonstrate:

```
Public inputs:  (model_commitment, input_hash, output_hash, circuit_id)
Private witness: (model_weights, input_data, intermediate_states)

Statement: "There exist model weights W such that:
    (1) H(W) = model_commitment
    (2) Inference(W, input) = output
    (3) EvalFunction(output) passes quality threshold"
```

**Proof system selection**: Since vProgs is Cairo-native and inherently STARK-provable, the natural choice is **Circle STARKs** via the **Stwo prover** (StarkWare's next-generation proving backend). This provides:

- No trusted setup (transparent)
- Post-quantum security
- Native M31 field arithmetic (efficient for quantized ML operations)
- Direct integration with vProgs' Cairo execution model

**Compatibility with LuminAIR**: Giza's LuminAIR framework—built on Stwo—converts ML computation graphs into polynomial constraints (AIR). This provides a direct path from ONNX model → Cairo program → STARK proof, with the entire pipeline operating over the same M31 field and Stwo prover that vProgs already targets.

**Quantization requirement**: All zkML frameworks operate on fixed-point (integer) arithmetic over finite fields. Floating-point models must be quantized before commitment and proving. The quantization process:

1. Model owner quantizes the trained FP32/FP16 model to INT8 or INT4 using calibration data
2. Quantized weights are committed on-chain (see §4.1)
3. Compute nodes download and verify the quantized weights against the commitment
4. All inference and proof generation operates on the quantized model

Accuracy impact is negligible for most architectures: < 0.01% for CNNs, < 0.1 perplexity increase for LLMs [3][4]. The ZK proof proves correct execution of the **quantized** model—not the original floating-point model. This is the model that clients are paying for.

**Non-deterministic inference**: LLMs typically use sampling (temperature, top-p, top-k) for text generation, making output non-deterministic. Current zkML systems handle this as follows:

- **Greedy decoding (temperature=0)**: Fully deterministic. The ZK proof covers the entire forward pass including argmax token selection. This is the only mode supported by all current zkML systems [3][12].
- **Sampling-based generation**: The forward pass (logit computation) is deterministic and provable. The sampling step is stochastic. Two approaches exist:
  - **Committed randomness**: The node commits to a random seed `r` before generation, then proves `M(X, r) = Y`. This makes sampling deterministic given the committed seed. No production implementation exists yet, but it is theoretically straightforward.
  - **Logit proof + off-circuit sampling**: The ZK proof covers only the forward pass (proving the logit distribution). The client verifies that each output token falls within the top-k/top-p set implied by the proven logits. This is a simpler check that can be done outside the ZK circuit.

For Phase 1 (classification, regression, embeddings), non-determinism is irrelevant—these models are inherently deterministic. For Phase 3 (LLMs), committed randomness or logit-level proofs will be required.

### 4.5 Reputation (Automatic, On-Chain)

No validators are needed for reputation. The vProg automatically aggregates data from on-chain transactions:

```
NodeReputation = {
    node_pubkey:          PublicKey,
    subnet_id:            Hash,
    successful_queries:   u64,    // ZK proofs that verified
    failed_queries:       u64,    // Timeouts or invalid proofs
    total_earned_sompi:   u64,    // Cumulative earnings
    avg_response_daa:     u32,    // Average response time in DAA scores
    last_active_daa:      u64,    // Last successful query DAA score
}
```

**Success rate** = `successful_queries / (successful_queries + failed_queries)`

Clients can use reputation to select nodes. The vProg can expose a `get_top_nodes(subnet_id, k)` query. No subjective scoring—only objective, verifiable on-chain metrics.

---

## 5. Economic Model

### 5.1 Fee Structure

```
Example: Client pays 100 KAS per query

    Compute node:     90 KAS  (90%)
    Subnet owner:      5 KAS  (5%)
    Protocol fund:     5 KAS  (5%)
```

Fee percentages are configurable per subnet (owner_fee_pct is set at subnet registration; protocol_fee_pct is a protocol-wide parameter).

### 5.2 Properties

| Property | Description |
|----------|-------------|
| **Zero inflation** | No token issuance. All revenue comes from client payments. |
| **No custom token** | Uses native KAS exclusively. No TAO, no Alpha tokens, no AMM. |
| **No staking** | Sybil resistance via registration PoW, not capital lockup. |
| **Market-driven pricing** | Subnet owners set minimum prices. Compute nodes can compete on quality and speed. |
| **Natural selection** | Subnets with no demand generate zero revenue. Unprofitable nodes exit. |

### 5.3 Comparison with Bittensor Economics

| Aspect | Bittensor (post-halving, 2026) | This Protocol |
|--------|-------------------------------|---------------|
| Revenue source | TAO inflation (0.5 TAO/block, ~3,600 TAO/day) | Client payments only |
| Token complexity | TAO + 128 per-subnet Alpha tokens | KAS only |
| Emission allocation | Taoflow (net TAO inflow per subnet, EMA-smoothed) | N/A (no emissions) |
| Validator revenue | ~33% of subnet emissions (~150,000 TAO) | 0% (no validators) |
| Compute node revenue | Remainder after validator + owner cut | 90%+ of client payment |
| Economic attack surface | Alpha token manipulation, weight gaming, liquidity fragmentation | Limited to Sybil (mitigated by PoW) |

---

## 6. Phased Deployment

### Phase 1: Small Models (Near-term, aligned with vProgs launch)

**Target**: Classification, regression, embedding generation, small NLP models.

| Model Type | Example | Proof Time (estimated) | Framework |
|------------|---------|----------------------|-----------|
| Linear regression | Price prediction | < 1 second | EZKL / LuminAIR |
| SVM / Random Forest | Spam detection | 1–6 seconds | EZKL |
| Small CNN | MNIST/CIFAR | 2–5 seconds | LuminAIR |
| Embedding model | Sentence embeddings | 5–30 seconds | LuminAIR |

These models are **provable today** with existing zkML frameworks. Phase 1 validates the protocol design and economic model without waiting for zkML breakthroughs.

**Use cases**: On-chain oracle feeds (provably correct price predictions), verifiable spam/fraud detection, verifiable image classification for NFT metadata.

### Phase 2: Medium Models (1–2 years post-launch)

**Target**: Vision models (ResNet, ViT), medium NLP (DistilBERT), speech-to-text.

| Model Type | Example | Proof Time (estimated) | Framework |
|------------|---------|----------------------|-----------|
| ResNet-50 | Image classification | 2–10 seconds | LuminAIR / DeepProve |
| VGG-16 | Feature extraction | ~2 seconds | zkPyTorch / LuminAIR |
| DistilBERT | Text classification | 10–60 seconds | DeepProve |

Phase 2 relies on continued hardware improvements (GPU proving) and framework maturation.

### Phase 3: Large Models (2028+, contingent on zkML progress)

**Target**: Full LLMs, large vision models, multi-modal models.

| Model Type | Example | Proof Time (current) | Outlook |
|------------|---------|---------------------|---------|
| GPT-2 (124M) | Text generation | Minutes | Provable now, but latency limits interactivity |
| Llama-3 (8B) | General LLM | ~150s/token | Impractical for interactive use; batch OK |
| 13B LLM | Specialized tasks | < 15 min | Batch/async use cases |

Phase 3 depends on: (1) order-of-magnitude prover speedups (GPU acceleration, better algorithms), (2) incremental proving techniques, (3) hardware-accelerated provers.

---

## 7. Security Analysis

### 7.1 Model Integrity

**Threat**: Compute node substitutes a cheaper/lower-quality model.

**Mitigation**: The model commitment `H(weights)` is on-chain. The ZK proof binds the inference to this specific commitment. A node cannot produce a valid proof for a different model—the proof would fail verification.

### 7.2 Input/Output Integrity

**Threat**: Node returns fabricated output without performing real inference.

**Mitigation**: The ZK proof covers the entire computation path: `Prove(M(X) = Y | commit(M))`. The node cannot produce Y' ≠ M(X) with a valid proof.

### 7.3 Sybil Attacks

**Threat**: Attacker registers many nodes to dominate a subnet.

**Mitigation**: Registration PoW makes Sybil attacks expensive. Combined with reputation (reputation starts at zero for new nodes), Sybil nodes have no advantage over honest nodes—they still must perform correct inference and generate valid proofs to earn revenue.

### 7.4 Denial of Service

**Threat**: Node accepts queries but never responds.

**Mitigation**: Escrow timeout automatically refunds the client. The node gains nothing from DoS attacks and accumulates failed_queries, damaging its reputation.

### 7.5 Collusion

**Threat**: In Bittensor, validators and miners can collude to extract rewards.

**Mitigation**: Collusion is **structurally impossible** because there are no validators. The only way to earn KAS is to provide correct inference with a valid ZK proof. There is no subjective scoring to manipulate.

### 7.6 Model Privacy

**Open question**: Can a node prove correct inference without revealing the model weights?

**Current state**: The ZK proof can keep the model weights in the private witness. The public input is only the model commitment hash. This means the weights are never revealed on-chain, but the node must have access to them. If the model is proprietary, the subnet owner must trust registered compute nodes not to leak the weights—this is an off-chain trust assumption, not a protocol issue.

### 7.7 Query Privacy

**Open question**: Can a client's input remain private from the compute node?

**Current state**: Standard zkML requires the compute node to see the input to perform inference. Fully homomorphic encryption (FHE) or secure multi-party computation (SMPC) could provide input privacy, but at prohibitive computational cost (orders of magnitude overhead). This is a research frontier, not a near-term goal.

---

## 8. Comparison with Bittensor

This comparison reflects Bittensor's state as of early 2026, post-dTAO, post-Taoflow, and post-first-halving.

| Component | Bittensor (2026) | This Protocol |
|-----------|-----------------|---------------|
| L1 chain | Substrate (custom chain) | Kaspa (existing PoW BlockDAG) |
| Token | TAO + 128 per-subnet Alpha tokens | **KAS only** (no custom token) |
| Validators | Required (up to 64/subnet, configurable) | **None** (ZK proofs replace validators) |
| Quality evaluation | Validator subjective scoring (Yuma Consensus) | **ZK proof = computational integrity** + evaluation attestation |
| Consensus | Yuma Consensus (stake-weighted, commit-reveal) | **Not needed** (ZK proof validity suffices) |
| Emission model | Taoflow (net TAO inflow, EMA-smoothed) | N/A (no emissions) |
| Staking | Required (TAO → subnet Alpha tokens) | **Not needed** (PoW registration) |
| Reward model | Inflationary (0.5 TAO/block post-halving) | **Fee-based** (client payments only) |
| Trust model | N-of-M validator majority (≤50% stake) | **Mathematical** (ZK proof validity) |
| Compute execution | Subnet miners | **vProgs compute nodes** (GPU) |
| Collusion resistance | Economic (Yuma clipping, commit-reveal) | **Structural** (no validators to collude) |
| Economic overhead | ~33% to validators | **< 10%** (owner fee + protocol fee) |
| zkML integration | Subnet 2 (DSperse): 300M+ proofs, application-layer | **Protocol-native** (ZK proof is the settlement condition) |

### 8.1 What Bittensor Gets Right

Bittensor correctly identified the market need: a decentralized marketplace for AI compute. Its subnet architecture (specialized markets for different model types) is sound and has scaled to 128 subnets. The Taoflow emission model (flow-based, scale-invariant) is a significant improvement over the original root-validator-controlled allocation. The proposal adopts and extends the subnet concept.

Bittensor's Subnet 2 (DSperse/Omron) demonstrates that zkML is viable in production, with 300M+ proofs generated. Their "Proof-of-Weights" mechanism—requiring validators to submit ZK proofs alongside weight submissions—is a step toward ZK-based validation. However, it remains an add-on to the validator model, not a replacement.

### 8.2 What This Protocol Improves

1. **Trustlessness**: ZK proof provides computational integrity. No human in the evaluation loop. (With the caveat that computational correctness ≠ model quality—see §2.4.)
2. **Simplicity**: Eliminates 5 entire subsystems (validators, Yuma, staking, per-subnet tokens, Taoflow emission).
3. **Collusion immunity**: No validators means no collusion vector. Bittensor's Yuma Consensus resists collusion up to 50% of stake—an economic guarantee. This protocol's guarantee is mathematical.
4. **Capital efficiency**: No staking requirement. No Alpha token speculation. Revenue goes directly to computation.
5. **Integration**: Uses Kaspa's native KAS and existing consensus, rather than a purpose-built chain with 128+ fragmented token markets.

### 8.3 What Bittensor Does That This Protocol Cannot (Yet)

1. **Large model support**: Bittensor subnets serve LLMs, diffusion models, and other large architectures without proof overhead. This protocol is limited by zkML proof generation time—Phase 1 supports only small models.
2. **Subjective tasks**: Tasks with genuinely subjective quality criteria (creative writing, art generation) are better served by Bittensor's validator model. This protocol requires evaluation criteria expressible as deterministic algorithms.
3. **Network effect**: Bittensor has 128 subnets, thousands of miners and validators, and $2B+ market cap. This protocol starts from zero.

---

## 9. vProgs Integration

### 9.1 Cairo-Native Alignment

vProgs uses `CairoProgram` as its sole program type. Every vProg execution produces a STARK-verifiable execution trace. This means:

- **Registry vProg**: A Cairo program managing subnet and node registration state. Its execution is inherently provable.
- **Escrow vProg**: A Cairo program (or Silverscript covenant) managing payment conditions. Proof verification is native to the execution model—not an added opcode.

### 9.2 Transaction Model

vProgs transactions declare accessed objects upfront and execute a sequence of instructions:

```
Transaction {
    accessed_objects: [
        ObjectAccess(escrow_utxo_id, Write),
        ObjectAccess(registry_data_id, Read),
        ObjectAccess(node_reputation_id, Write),
    ],
    instructions: [
        CallProgram {
            program_id: ESCROW_VPROG_ADDRESS,
            args: [
                Scalar(zk_proof_bytes),
                Scalar(query_id),
                StoredData(escrow_utxo_address),
            ],
        },
    ],
}
```

This upfront declaration enables the vProgs scheduler to execute non-conflicting queries in parallel—critical for throughput at 10 BPS.

### 9.3 State Management

vProgs provides versioned state with rollback support, which handles BlockDAG reorganizations:

- **Subnet registry state**: Stored in vProg data objects owned by the registry program.
- **Node reputation state**: Updated atomically with each query resolution.
- **Escrow state**: Tied to UTXO lifecycle—created on escrow, consumed on resolution.

### 9.4 Inter-Contract Communication (ICC)

The Registry and Escrow vProgs need to communicate (e.g., Escrow queries Registry for subnet circuit_id). vProgs' ICC mechanism (when mature) will enable this. In Phase 1, a combined vProg can handle both functions.

---

## 10. Open Questions

### 10.1 Technical

1. **ZK circuit design**: Should circuits be custom Cairo programs, or generated from ONNX via LuminAIR? The latter is more developer-friendly but less flexible.

2. **Proof aggregation**: Can proofs from multiple queries be aggregated into a single on-chain verification? This would reduce L1 state bloat and verification cost.

3. **Incremental proving**: For iterative/streaming models, can proofs be generated incrementally (proving each layer or chunk) rather than after full inference?

4. **Model update mechanism**: When a model is retrained, a new commitment must be published. How are in-flight queries handled during the transition?

5. **Off-chain query routing**: The P2P mechanism for routing queries to compute nodes is unspecified. Options include: direct connection (client connects to node endpoint), relay network, or L1-coordinated matching.

### 10.2 Economic

6. **Cold start problem**: Without inflationary rewards, how are compute nodes incentivized to join before demand materializes? The subnet owner may need to subsidize early queries.

7. **Pricing dynamics**: Should pricing be fixed per subnet or auction-based per query? Fixed pricing is simpler; auctions capture willingness-to-pay more efficiently.

8. **Protocol fee governance**: How is `protocol_fee_pct` governed? Fixed at genesis? DAO-adjustable? Hardcoded in the vProg?

### 10.3 Research Frontiers

9. **Verifiable fine-tuning**: Can the protocol support provable model fine-tuning, not just inference? This would enable a marketplace for model adaptation.

10. **FHE + zkML**: Can fully homomorphic encryption enable private-input inference with ZK-verified correctness? Current FHE overhead makes this impractical, but the theoretical combination is powerful.

---

## 11. Related Work

### 11.1 Bittensor (TAO)

Decentralized AI network with 128 subnets, using validators and Yuma Consensus. Post-dTAO (Feb 2025) and Taoflow (Nov 2025), emissions are flow-based rather than root-validator-controlled. Subnet 2 (DSperse/Omron) operates a zkML proving network with 300M+ proofs. The primary comparison target for this proposal. See §8.

### 11.2 Ritual

Modular verifiable AI compute platform. Ritual does **not** use a single proof system—it offers four verification mechanisms: zkML (via EZKL/Halo2), opML (fraud proofs), TEE (hardware enclaves), and probabilistic proof ML. Applications choose the verification level matching their needs. Ritual Chain (sovereign EVM-compatible L1 with "Symphony" consensus) is on private testnet as of early 2026; no mainnet or token yet. The "Infernet" off-chain compute layer (~8,000 nodes) is live on EVM chains.

### 11.3 Gensyn

Decentralized ML training marketplace ($43M Series A, a16z). Focused on training (not inference), using probabilistic Proof-of-Learning with ~99.9% confidence. $AI token launched Dec 2025. Complementary to this proposal (Gensyn trains models; this protocol serves them).

### 11.4 ORA Protocol

Verifiable AI oracle on Ethereum mainnet. Uses opML (optimistic fraud proofs) with a Fraud Proof VM. Security depends on at least one honest verifier challenging incorrect results within the dispute window—economic, not cryptographic. Live in production.

### 11.5 Sentient

Model ownership and monetization protocol ($85M funding). Uses model fingerprinting (embedding key-response pairs via fine-tuning) to verify model identity and enforce royalties. Does not verify inference correctness—orthogonal to this proposal.

### 11.6 EZKL / LuminAIR / DeepProve

zkML frameworks that provide the proving infrastructure this protocol depends on. See Appendix A for a detailed comparison.

---

## 12. Conclusion

The fundamental contribution of this proposal is the observation that **ZK proofs can replace human validators in decentralized AI networks**. This is not a marginal improvement—it is a categorical change in the trust model, from social consensus to mathematical proof.

The protocol inherits Kaspa's security (GHOSTDAG consensus, PoW Sybil resistance) and extends it with ZK-verified computation. No new consensus mechanism, no new token, no new chain. The marketplace operates as a set of vProgs on Kaspa L1, paying compute nodes in KAS for provably correct AI inference.

The primary risk is zkML maturity—large-model proofs remain expensive. The phased deployment strategy (§6) addresses this by starting with small models that are provable today and scaling as the proving technology improves. The protocol design does not depend on any specific zkML framework; it is proof-system-agnostic by construction.

---

## Appendix A: zkML Framework Comparison

| Framework | Proof System | Strengths | Limitations | vProgs Alignment |
|-----------|-------------|-----------|-------------|------------------|
| **EZKL** | Halo2 (Plonkish) | Mature, EVM-verifiable, wide ONNX support | Expensive for transformers, SNARK (trusted setup for KZG) | Low (Plonkish, not STARK) |
| **LuminAIR** | Stwo (Circle STARK) | M31 field, no trusted setup, Giza-backed | Phase 1, limited operators | **High** (same STARK/M31 stack as vProgs) |
| **DeepProve** | Sumcheck + Basefold | Fastest for large models (GPT-2, Gemma3) | Closed-source, Lagrange-specific | Medium (proof-system agnostic) |
| **zkPyTorch** | Expander (Polyhedra) | PyTorch-native, hierarchical optimization | Newer, less proven | Medium |
| **zkLLM** | Custom (tlookup + zkAttn) | 13B parameter proof in < 15 min | Research prototype, CUDA-only | Low (custom, not reusable) |
| **Remainder** | GKR + Sumcheck | 180x overhead (efficient), production-deployed | Company status unclear | Medium |

**Recommendation**: LuminAIR (Stwo-based) is the highest-alignment choice due to shared infrastructure with vProgs (Cairo, Circle STARKs, M31 field). DeepProve is the strongest alternative for larger models, contingent on integration availability.

---

## Appendix B: Escrow Covenant Pseudocode (Silverscript)

See `escrow-covenant-design.md` for the full Silverscript pseudocode design.

---

## Appendix C: Comparison Table — Protocol Complexity

| Component | Bittensor | Ethereum restaking (EigenLayer) | This Protocol |
|-----------|-----------|-------------------------------|---------------|
| Consensus mechanisms | 2 (NPoS + Yuma) | 2 (PoS + restaking) | 1 (GHOSTDAG) |
| Token types | 129+ (TAO + 128 Alphas) | 2+ (ETH + LSTs) | 1 (KAS) |
| Validator roles | Up to 64 per subnet | AVS operators | **0** |
| Staking requirements | Yes (TAO → Alpha) | Yes (ETH/LST) | **No** |
| Smart contract complexity | Substrate pallets | Solidity contracts | Cairo vProgs |
| Attack surface | Weight gaming, Alpha manipulation, liquidity fragmentation | Slashing bugs, restaking cascade | Escrow timeout, PoW registration |

---

## References

[1] Bittensor Foundation. "Bittensor Whitepaper." 2023.

[2] Y. Sompolinsky, A. Zohar. "PHANTOM GHOSTDAG: A Scalable Generalization of Nakamoto Consensus." 2018.

[3] J. Sun, H. Li, H. Zhang. "zkLLM: Zero Knowledge Proofs for Large Language Models." ACM CCS 2024.

[4] D. Kang et al. "ZKML: An Optimizing System for ML Inference in Zero-Knowledge Proofs." EuroSys 2024.

[5] Polyhedra Network. "zkPyTorch: A Hierarchical Optimized Compiler for Zero-Knowledge Machine Learning." ePrint 2025/535.

[6] StarkWare. "Stwo: Circle STARKs Prover." 2025.

[7] Giza. "LuminAIR: Powering Verifiable ML with Circle STARKs." 2025.

[8] Lagrange Labs. "DeepProve-1: Verifiable LLM Inference." 2025.

[9] Kaspa Contributors. "vProgs: Based Computation on Kaspa." GitHub, 2025.

[10] ORA Protocol. "opML: Optimistic Machine Learning on Blockchain." arXiv:2401.17555, 2024.

[11] A. South et al. "Verifiable evaluations of machine learning models using zkSNARKs." arXiv:2402.02675, 2024.

[12] S. Qu et al. "zkGPT: An Efficient Non-interactive Zero-knowledge Proof Framework for LLM Inference." USENIX Security 2025.

[13] Inference Labs. "DSperse (Omron) — Bittensor Subnet 2: Zero-Knowledge Machine Learning." 2025.

[14] N. Garg et al. "Experimenting with Zero-Knowledge Proofs of Training." ePrint 2023/1345.
