# zkML Framework Survey for Kaspa vProgs Integration

**Date**: 2026-03-19
**Purpose**: Evaluate zkML frameworks for integration with the Verifiable AI Marketplace protocol on Kaspa

---

## 1. Framework Overview

### 1.1 EZKL

**Repository**: github.com/zkonduit/ezkl
**Language**: Rust + Python/JS bindings
**Proof System**: Halo2 (Plonkish), IPA or KZG commitment schemes
**Input Format**: ONNX

**What it does**: Converts ONNX neural network models into zk-SNARK circuits. Export a trained model to ONNX, EZKL compiles it into an arithmetic circuit, produces a proof that "this output was correctly computed from this model and this input."

**Supported operators**: ~50 of ONNX's 120+ operators. CNNs, linear models, tree ensembles, SVMs, random forests, smaller transformers.

**Benchmarks**:

| Model | Proving Time | Memory |
|-------|-------------|--------|
| Linear Regression | 0.118 s | 19.4 MB |
| SVM Classification | 0.318 s | 23.7 MB |
| Tree Ensemble | 0.308 s | 23.7 MB |
| Random Forest | 6.161 s | 382.8 MB |

**GPU acceleration**: ICICLE integration (Ingonyama) for MSM and NTT. Expected 5–10x speedups.

**Strengths**:
- Most mature and widely-used zkML framework
- Excellent developer experience (Python SDK)
- EVM-verifiable proofs (KZG mode)
- ~2.9x faster than Orion, ~65.9x faster than RISC Zero

**Weaknesses**:
- Plonkish arithmetization struggles with transformer attention
- KZG mode requires trusted setup
- Not STARK-based → does not align with vProgs' Cairo/STARK model

**vProgs alignment**: **Low**. Halo2/Plonkish is a fundamentally different proof system from Cairo/STARKs. Integration would require proof composition (wrapping a Halo2 proof inside a STARK), which is possible but adds complexity.

---

### 1.2 LuminAIR (Giza × Stwo)

**Repository**: Giza project (successor to archived Orion)
**Language**: Rust
**Proof System**: Circle STARKs via Stwo prover
**Input Format**: ONNX → Luminal computation graph → custom AIR

**What it does**: Converts ML computation graphs into polynomial constraints (AIR), proven by StarkWare's Stwo prover. Uses the M31 field (p = 2^31 - 1), same as vProgs' target.

**Architecture**:
```
ONNX model
  → Luminal (Rust ML framework, lazy DAG execution)
    → AIR constraints (per-operator polynomial constraints)
      → LogUp protocol (dataflow integrity between AIR components)
        → Circle STARK proof (Stwo prover)
```

**Phase 1 operators**: Add, Mul, Mod, LessThan, SumReduce, MaxReduce, Contiguous, Sin, Sqrt, Recip. Log2 and Exp2 in development.

**Roadmap**:
- Phase 1: Core operators, Rust SDK (current)
- Phase 2: Fused operators, Python SDK
- Phase 3: Cairo smart contract verifier on Starknet, GPU acceleration (Icicle-Stwo)

**Strengths**:
- **Same proof system as vProgs** (Circle STARKs, M31 field, Stwo prover)
- No trusted setup (transparent)
- Post-quantum secure
- Custom AIR per ML operator (more efficient than general-purpose arithmetization)
- Backed by StarkWare + Giza

**Weaknesses**:
- Phase 1 — limited operator coverage
- No GPU acceleration yet (Icicle-Stwo in progress)
- Smaller community than EZKL

**vProgs alignment**: **Highest**. LuminAIR shares the exact same proving stack (Stwo, M31 field, Circle STARKs) that vProgs targets. A LuminAIR proof could be verified natively by a vProgs Cairo program without any proof composition.

---

### 1.3 DeepProve (Lagrange Labs)

**Status**: Production at Lagrange Labs
**Proof System**: Sumcheck + basefold polynomial commitments
**Input Format**: Custom model specification

**What it does**: First production system to prove full LLM inference (GPT-2, extended to Gemma3). Uses graph-agnostic architecture for non-linear computation graphs (residual connections, parallel branches).

**Key innovations**:
- Sumcheck-based protocol with linear-time prover
- Basefold commitment for efficient polynomial evaluation
- Lookup tables for non-linear activations (GELU, softmax)
- Handles non-linear computation graphs natively

**Benchmarks**:
- 54–158x faster proving than EZKL
- 521–671x faster verification than EZKL
- CNN verification: ~0.5 seconds
- GPT-2 full inference: minutes

**Strengths**:
- Fastest available prover for large models
- Production-proven (defense/aerospace clients)
- Graph-agnostic (handles residual connections, skip connections)

**Weaknesses**:
- Closed-source / proprietary
- Custom proof system (not STARK, not SNARK)
- Company direction unclear (rumored acquisition)

**vProgs alignment**: **Medium**. DeepProve's proof system is independent of Cairo/STARKs. Proofs would need a wrapper for on-chain verification. However, DeepProve is the strongest candidate for Phase 2/3 large model proving if it becomes available as a library.

---

### 1.4 zkPyTorch (Polyhedra Network)

**Repository**: Polyhedra Network
**Proof System**: Expander proving engine
**Input Format**: PyTorch / ONNX

**What it does**: Hierarchical optimizing compiler that translates PyTorch models into ZK circuits via three optimization levels.

**Architecture**:
```
PyTorch model
  → ZKP preprocessor (structured computation graph)
    → Hierarchical optimizer (model → operation → circuit level)
      → Expander backend (DAG-optimized proving)
```

**Benchmarks**:

| Model | Proving Time |
|-------|-------------|
| VGG-16 (CIFAR-10) | 2.2 seconds |
| Llama-3 (per token) | 150 seconds |

**Strengths**:
- PyTorch-native (developer-friendly)
- Excellent VGG-16 performance (2.2s)
- Hierarchical optimization reduces circuit size

**Weaknesses**:
- Newer framework, less battle-tested
- Expander backend is Polyhedra-specific
- LLM proving still impractical for interactive use

**vProgs alignment**: **Medium**. Not STARK-based. Would require proof composition for vProgs verification. However, the compiler approach could be adapted to target Cairo/Stwo.

---

### 1.5 zkLLM

**Paper**: ACM CCS 2024 (Sun, Li, Zhang)
**Proof System**: Custom (tlookup + zkAttn)
**Implementation**: CUDA-based

**What it does**: First to prove 13B-parameter LLM inference in under 15 minutes.

**Key innovations**:
- **tlookup**: Parallelized lookup argument for non-arithmetic tensor operations
- **zkAttn**: Specialized ZK proof for attention mechanism

**Results**:
- 13B parameter model: < 15 minutes proving time
- Proof size: < 200 kB
- Model weights remain private (zero-knowledge preserved)

**Strengths**:
- Largest model proven to date (13B parameters)
- Compact proof size (< 200 kB)
- Open-source

**Weaknesses**:
- Research prototype, not production-ready
- CUDA-only (no CPU fallback)
- Custom proof system (limited reusability)

**vProgs alignment**: **Low**. Custom, non-standard proof system. Interesting for research but not suitable for production integration.

---

### 1.6 Remainder (Modulus Labs)

**Proof System**: GKR (Goldwasser-Kalai-Rothblum) + sumcheck
**Status**: Production-deployed (hundreds of thousands of results on Ethereum)

**Key property**: 180x overhead relative to raw inference (previous systems: 1000x+). The GKR protocol requires only linear field operations and is embarrassingly parallel.

**Strengths**:
- Lowest overhead ratio of any zkML system
- Production-proven on Ethereum
- Parallelizable by design

**Weaknesses**:
- Company acquired/rebranded ("Accountable Magic"), future unclear
- GKR requires polynomial commitment only on input layer

**vProgs alignment**: **Medium**. GKR proofs could be verified by a Cairo program, but integration requires custom verification circuits.

---

### 1.7 opML (ORA Protocol)

**Not ZK**. Uses optimistic fraud proofs instead.

**Strength**: Can run 7B LLaMA on standard PCs without GPUs.
**Weakness**: Not cryptographically binding. Relies on economic incentives + challenge periods.

**vProgs alignment**: **N/A**. The protocol requires ZK proofs, not optimistic fraud proofs. opML could serve as a supplementary fast path with weaker guarantees, but this complicates the trust model.

---

## 2. Comparison Matrix

| | EZKL | LuminAIR | DeepProve | zkPyTorch | zkLLM | Remainder |
|---|---|---|---|---|---|---|
| **Proof system** | Halo2 | Circle STARK | Sumcheck+Basefold | Expander | Custom | GKR |
| **Trusted setup** | KZG: yes, IPA: no | No | No | No | No | No |
| **Max model size** | Small-medium | Small (Phase 1) | GPT-2 / Gemma3 | Llama-3 | 13B | Medium |
| **Proving speed** | Medium | Unknown (new) | Fastest | Fast (VGG: 2.2s) | Fast (CUDA) | Low overhead |
| **Open source** | Yes | Yes | No | Partial | Yes | No |
| **Production ready** | Yes | No (Phase 1) | Yes | No | No | Yes (?) |
| **vProgs alignment** | Low | **Highest** | Medium | Medium | Low | Medium |
| **Developer experience** | Best | Good | N/A | Good | Academic | N/A |

---

## 3. Recommendation

### Primary: LuminAIR (Stwo-based)

**Rationale**: Direct stack alignment. LuminAIR and vProgs share the same proving infrastructure:

```
LuminAIR:  ONNX → Luminal → AIR → Stwo (Circle STARK, M31)
vProgs:    Cairo program → Execution trace → Stwo (Circle STARK, M31)
```

A LuminAIR proof is a Stwo proof. A vProgs verifier is a Cairo program that checks Stwo proofs. There is no impedance mismatch—the proof format is native.

**Risk**: LuminAIR is Phase 1 with limited operators. Mitigation: contribute to LuminAIR operator coverage or implement custom AIR constraints for missing operators.

### Secondary: EZKL (for immediate Phase 1)

**Rationale**: Most mature framework with best developer experience. Can generate proofs today for all Phase 1 model types (linear regression, SVM, random forest, small CNN).

**Integration path**: EZKL produces Halo2 proofs. These can be verified by a Cairo program that implements the Halo2 verification algorithm. This is a well-understood proof composition pattern (STARK verifies SNARK).

**Risk**: Ongoing maintenance of the Halo2-inside-STARK verifier. Acceptable for Phase 1 bridge.

### Phase 2/3: Monitor DeepProve and zkPyTorch

Both show strongest performance for larger models. Monitor for:
- Open-sourcing of DeepProve
- zkPyTorch compiler targeting Cairo/STARK backends
- Icicle-Stwo GPU acceleration closing the performance gap for LuminAIR

---

## 4. Key Technical Considerations

### 4.1 Quantization

All zkML frameworks operate on quantized (fixed-point) arithmetic, not floating-point. This introduces a small accuracy loss (typically < 0.01%). The model commitment on-chain must commit to the **quantized** weights, not the original floating-point weights.

### 4.2 Non-Linear Operations

The fundamental bottleneck in zkML is non-linear operations (softmax, GELU, layer norm, sigmoid). Different frameworks handle this differently:

- **Lookup tables** (EZKL, DeepProve): Precompute non-linear function values and prove correct lookup
- **Polynomial approximation** (LuminAIR): Approximate non-linear functions with polynomials
- **Custom protocols** (zkLLM/tlookup): Parallelized lookup arguments

For small models (Phase 1), non-linear operations are a minor cost. For transformers (Phase 2+), they dominate.

### 4.3 Proof Size

| Framework | Typical Proof Size |
|-----------|-------------------|
| EZKL (KZG) | ~1 kB |
| EZKL (IPA) | ~10 kB |
| LuminAIR (STARK) | ~50-200 kB |
| zkLLM | < 200 kB |
| DeepProve | Unknown (proprietary) |

STARK proofs are larger than SNARK proofs but require no trusted setup. For on-chain verification on Kaspa, proof size affects transaction size and fee cost.

### 4.4 Verification Cost

On-chain verification cost (gas/compute units) depends on the proof system:

- **STARK verification**: O(log^2(n)) — efficient, but constant factors are higher than SNARKs
- **Groth16 verification**: O(1) — cheapest, but requires trusted setup
- **Halo2 (IPA) verification**: O(log(n))

For Kaspa vProgs, STARK verification is the natural choice (no trusted setup, Cairo-native). The verification cost per query is a fixed overhead that should be small relative to the query price.
