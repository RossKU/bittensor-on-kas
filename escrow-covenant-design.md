# Escrow Covenant Design — Silverscript Pseudocode

**Date**: 2026-03-19
**Updated**: 2026-03-20
**Purpose**: Design the escrow mechanism for the Verifiable AI Marketplace (3 verification modes)

---

## 1. Overview

The escrow covenant manages the payment lifecycle of an AI inference query. The client selects one of three **verification modes** at escrow creation:

```
CCP (Commitment-Challenge-Prove) — Default
  Client locks KAS → Node delivers + commits activations → VRF audit?
    → Not audited:  payment after confirmation window
    → Audited + pass: payment
    → Audited + fail: refund + node penalized
    → Timeout: refund

DPS (Deferred Proof Settlement) — Premium
  Client locks KAS → Node delivers result immediately → Proof deadline
    → Proof submitted + valid: payment released
    → Proof invalid or deadline missed: refund + node penalized
    → Timeout: refund

Unverified — Cheapest
  Client locks KAS → Node delivers + signs → payment (immediate)
    → Timeout: refund
    → Client cancel: refund
```

Each mode is a separate covenant script. The client selects the mode when creating the escrow UTXO.

---

## 2. Data Structures

### 2.1 Shared Escrow Parameters

```
EscrowParams = {
    client_pubkey:    PubKey,     // Client's public key (for refund)
    node_pubkey:      PubKey,     // Compute node's public key (for payment)
    subnet_id:        Hash32,     // Subnet identifier
    query_hash:       Hash32,     // H(query_input) — binds escrow to specific query
    timeout_daa:      u64,        // DAA score after which timeout refund is valid
    price_sompi:      u64,        // Total escrowed amount
    owner_address:    Address,    // Subnet owner (for fee)
    owner_fee_bps:    u16,        // Owner fee in basis points (e.g., 500 = 5%)
    protocol_address: Address,    // Protocol treasury
    protocol_fee_bps: u16,        // Protocol fee in basis points (e.g., 500 = 5%)
}
```

### 2.2 CCP-Specific Parameters

```
CCPParams = {
    ...EscrowParams,
    circuit_id:       Hash32,     // ZK circuit for single-layer proof
    num_layers:       u16,        // Total model layers (for VRF layer selection)
    confirmation_daa: u64,        // DAA score after which unaudited payment is released
}
```

### 2.3 DPS-Specific Parameters

```
DPSParams = {
    ...EscrowParams,
    circuit_id:       Hash32,     // ZK circuit for full proof
    proof_deadline:   u64,        // DAA score by which proof must be submitted
}
```

### 2.4 Activation Commitment (CCP)

```
ActivationCommitment = {
    layer_hashes:     Hash32[],   // blake2b(activation) at each layer boundary
    output_hash:      Hash32,     // blake2b(inference_output)
    node_sig:         Signature,  // Over (query_hash || output_hash || layer_hashes_root)
}
```

### 2.5 ZK Proof Public Inputs

```
// Single-layer proof (CCP audit)
LayerProofInputs = {
    model_commitment: Hash32,     // Subnet's on-chain model commitment
    layer_index:      u16,        // Which layer is being proved
    input_activation: Hash32,     // activation[k]
    output_activation:Hash32,     // activation[k+1]
    circuit_id:       Hash32,
}

// Full proof (DPS)
FullProofInputs = {
    model_commitment: Hash32,
    input_hash:       Hash32,     // H(query_input)
    output_hash:      Hash32,     // H(inference_output)
    circuit_id:       Hash32,
}
```

---

## 3. Silverscript Covenant Pseudocode

### 3.1 CCP Escrow (Commitment-Challenge-Prove)

```silverscript
// CCP_ESCROW
//
// Lock script for CCP mode.
// Spending paths:
//   Path 1: Node commits activations → confirmation window passes → payment
//   Path 2: Node commits activations → VRF selects audit → ZK proof valid → payment
//   Path 3: VRF audit fails (invalid proof) → refund + slash
//   Path 4: Timeout → refund
//   Path 5: Client cancel (before node commits)

covenant CCP_ESCROW {
    params {
        client_pubkey:    PubKey,
        node_pubkey:      PubKey,
        subnet_id:        Hash32,
        circuit_id:       Hash32,
        query_hash:       Hash32,
        num_layers:       u16,
        timeout_daa:      u64,
        confirmation_daa: u64,
        owner_address:    Address,
        owner_fee_bps:    u16,
        protocol_address: Address,
        protocol_fee_bps: u16,
    }

    // PATH 1: Node delivers result, no audit triggered
    // (confirmation window has passed without VRF selecting this query)
    spend unaudited_payment {
        witness {
            output_data:      Bytes,
            activation_root:  Hash32,    // Merkle root of layer_hashes[]
            node_sig:         Signature,
        }

        // Verify node signed the commitment
        let output_hash = blake2b(output_data);
        verify_sig(node_sig, node_pubkey,
            blake2b(query_hash || output_hash || activation_root));

        // Confirmation window must have passed
        require(current_daa_score() >= confirmation_daa);

        // VRF check: this query was NOT selected for audit
        // VRF seed = block_hash at confirmation_daa (unpredictable at commit time)
        let vrf_seed = block_hash_at(confirmation_daa);
        let vrf_result = blake2b(vrf_seed || self.outpoint);
        let audit_threshold = MAX_HASH / AUDIT_FREQUENCY;  // e.g., 1-in-10
        require(vrf_result >= audit_threshold);  // NOT audited

        // Pay node (minus fees)
        let total = self.value;
        let owner_fee = total * owner_fee_bps / 10000;
        let protocol_fee = total * protocol_fee_bps / 10000;
        let node_payment = total - owner_fee - protocol_fee;

        require(output[0].value == node_payment);
        require(output[0].script == p2pk(node_pubkey));
        require(output[1].value == owner_fee);
        require(output[1].script == p2addr(owner_address));
        require(output[2].value == protocol_fee);
        require(output[2].script == p2addr(protocol_address));
    }

    // PATH 2: VRF selects audit → node provides valid layer proof → payment
    spend audited_payment {
        witness {
            output_data:       Bytes,
            activation_root:   Hash32,
            layer_hashes:      Hash32[],  // All layer activation hashes
            activation_proof:  MerkleProof,  // Proves layer_hashes match activation_root
            zk_proof:          Bytes,     // Single-layer STARK proof
            node_sig:          Signature,
        }

        // Verify node commitment
        let output_hash = blake2b(output_data);
        verify_sig(node_sig, node_pubkey,
            blake2b(query_hash || output_hash || activation_root));

        // Confirmation window must have passed
        require(current_daa_score() >= confirmation_daa);

        // VRF: this query WAS selected for audit
        let vrf_seed = block_hash_at(confirmation_daa);
        let vrf_result = blake2b(vrf_seed || self.outpoint);
        let audit_threshold = MAX_HASH / AUDIT_FREQUENCY;
        require(vrf_result < audit_threshold);  // IS audited

        // VRF also selects which layer to prove
        let layer_index = u16(blake2b(vrf_seed || self.outpoint || "LAYER")) % num_layers;

        // Verify activation_root matches layer_hashes
        verify_merkle(activation_root, layer_hashes, activation_proof);

        // Verify ZK proof of the selected layer
        let model_commitment = registry_lookup(subnet_id);
        let layer_input = layer_hashes[layer_index];
        let layer_output = layer_hashes[layer_index + 1];
        let public_inputs = (model_commitment, layer_index, layer_input, layer_output, circuit_id);
        require(zk_verify(circuit_id, public_inputs, zk_proof));

        // Pay node
        let total = self.value;
        let owner_fee = total * owner_fee_bps / 10000;
        let protocol_fee = total * protocol_fee_bps / 10000;
        let node_payment = total - owner_fee - protocol_fee;

        require(output[0].value == node_payment);
        require(output[0].script == p2pk(node_pubkey));
        require(output[1].value == owner_fee);
        require(output[1].script == p2addr(owner_address));
        require(output[2].value == protocol_fee);
        require(output[2].script == p2addr(protocol_address));
    }

    // PATH 3: Timeout → refund
    spend timeout_refund {
        require(current_daa_score() >= timeout_daa);
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }

    // PATH 4: Client cancellation (before node commits)
    spend client_cancel {
        witness { client_sig: Signature }
        verify_sig(client_sig, client_pubkey, blake2b("CANCEL" || self.outpoint));
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }
}
```

**CCP Audit Failure**: If a node is audited and cannot provide a valid layer proof, the `audited_payment` path will fail (ZK verify rejects). The escrow times out and the client is refunded. The node's on-chain reputation records the failure (`ccp_audits_failed++`). Repeated failures lead to slot eviction.

### 3.2 DPS Escrow (Deferred Proof Settlement)

```silverscript
// DPS_ESCROW
//
// Lock script for DPS mode.
// Spending paths:
//   Path 1: Node submits valid full ZK proof before deadline → payment
//   Path 2: Proof deadline passes without valid proof → refund
//   Path 3: Timeout → refund
//   Path 4: Client cancel

covenant DPS_ESCROW {
    params {
        client_pubkey:    PubKey,
        node_pubkey:      PubKey,
        subnet_id:        Hash32,
        circuit_id:       Hash32,
        query_hash:       Hash32,
        timeout_daa:      u64,
        proof_deadline:   u64,       // Must be <= timeout_daa
        owner_address:    Address,
        owner_fee_bps:    u16,
        protocol_address: Address,
        protocol_fee_bps: u16,
    }

    // PATH 1: Full ZK proof submitted and valid
    spend proof_payment {
        witness {
            zk_proof:    Bytes,      // Full STARK proof
            output_data: Bytes,      // Inference output
            node_sig:    Signature,
        }

        // Must be before proof deadline
        require(current_daa_score() < proof_deadline);

        // Verify node identity
        let output_hash = blake2b(output_data);
        verify_sig(node_sig, node_pubkey, blake2b(query_hash || output_hash));

        // Verify full ZK proof
        let model_commitment = registry_lookup(subnet_id);
        let public_inputs = (model_commitment, query_hash, output_hash, circuit_id);
        require(zk_verify(circuit_id, public_inputs, zk_proof));

        // Pay node
        let total = self.value;
        let owner_fee = total * owner_fee_bps / 10000;
        let protocol_fee = total * protocol_fee_bps / 10000;
        let node_payment = total - owner_fee - protocol_fee;

        require(output[0].value == node_payment);
        require(output[0].script == p2pk(node_pubkey));
        require(output[1].value == owner_fee);
        require(output[1].script == p2addr(owner_address));
        require(output[2].value == protocol_fee);
        require(output[2].script == p2addr(protocol_address));
    }

    // PATH 2: Proof deadline passed → refund
    spend deadline_refund {
        require(current_daa_score() >= proof_deadline);
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }

    // PATH 3: Timeout → refund
    spend timeout_refund {
        require(current_daa_score() >= timeout_daa);
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }

    // PATH 4: Client cancel
    spend client_cancel {
        witness { client_sig: Signature }
        verify_sig(client_sig, client_pubkey, blake2b("CANCEL" || self.outpoint));
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }
}
```

**DPS Flow**: The client receives the inference result immediately (node sends off-chain). The escrow KAS is held until the node submits the full ZK proof on-chain. The proof deadline is generous (hours to days depending on model size). If the proof never arrives, the client gets a full refund.

### 3.3 Unverified Escrow

```silverscript
// UNVERIFIED_ESCROW
//
// Lock script for Unverified mode.
// Simplest: signed delivery = payment.
// Spending paths:
//   Path 1: Node delivers signed response → payment
//   Path 2: Timeout → refund
//   Path 3: Client cancel

covenant UNVERIFIED_ESCROW {
    params {
        client_pubkey:    PubKey,
        node_pubkey:      PubKey,
        query_hash:       Hash32,
        timeout_daa:      u64,
        owner_address:    Address,
        owner_fee_bps:    u16,
        protocol_address: Address,
        protocol_fee_bps: u16,
    }

    // PATH 1: Node delivers signed result → immediate payment
    spend signed_delivery {
        witness {
            output_data: Bytes,
            node_sig:    Signature,
        }

        let output_hash = blake2b(output_data);
        verify_sig(node_sig, node_pubkey, blake2b(query_hash || output_hash));

        // Pay node
        let total = self.value;
        let owner_fee = total * owner_fee_bps / 10000;
        let protocol_fee = total * protocol_fee_bps / 10000;
        let node_payment = total - owner_fee - protocol_fee;

        require(output[0].value == node_payment);
        require(output[0].script == p2pk(node_pubkey));
        require(output[1].value == owner_fee);
        require(output[1].script == p2addr(owner_address));
        require(output[2].value == protocol_fee);
        require(output[2].script == p2addr(protocol_address));
    }

    // PATH 2: Timeout → refund
    spend timeout_refund {
        require(current_daa_score() >= timeout_daa);
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }

    // PATH 3: Client cancel
    spend client_cancel {
        witness { client_sig: Signature }
        verify_sig(client_sig, client_pubkey, blake2b("CANCEL" || self.outpoint));
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }
}
```

---

## 4. Silverscript Integration Notes

**Current Silverscript status**: Silverscript is under development as part of the Covenants++ hard fork. The pseudocode above assumes:

1. **`zk_verify` opcode** (CCP/DPS only): Native STARK proof verification. Critical dependency. Aligns with KIP-16. Not needed for Unverified mode.

2. **`current_daa_score()`**: Access to current DAA score for timeout/deadline checks. Kaspa's equivalent of Bitcoin's locktime.

3. **`block_hash_at(daa)`** (CCP only): Access to block hash at a specific DAA score. Required for VRF randomness. If not available, VRF can be computed off-chain and verified via Merkle proof against the block header.

4. **`registry_lookup`** (CCP/DPS only): Cross-vProg communication to read model_commitment. Fallback: pass as witness + verify against on-chain Merkle proof.

5. **Output introspection**: Covenant fundamentals — constraining transaction outputs (amounts and scripts).

**Launch strategy**: Unverified mode requires only signatures + output introspection (simplest). CCP/DPS require ZK verify opcode. Deploy Unverified first; add CCP/DPS when ZK opcodes are available.

---

## 5. Transaction Templates

### 5.1 Create Escrow (all modes)

```
Transaction {
    inputs: [
        { utxo: client_kas_utxo, sig: client_signature }
    ],
    outputs: [
        {
            value: price_sompi,
            script: CCP_ESCROW(...) | DPS_ESCROW(...) | UNVERIFIED_ESCROW(...)
        },
        { value: change, script: p2pk(client_pubkey) }
    ]
}
```

### 5.2 CCP: Unaudited Payment

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "unaudited_payment",
                output_data, activation_root, node_sig
            }
        }
    ],
    outputs: [
        { value: node_payment,  script: p2pk(node_pubkey) },
        { value: owner_fee,     script: p2addr(owner_address) },
        { value: protocol_fee,  script: p2addr(protocol_address) }
    ]
}
```

### 5.3 CCP: Audited Payment

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "audited_payment",
                output_data, activation_root, layer_hashes,
                activation_proof, zk_proof, node_sig
            }
        }
    ],
    outputs: [
        { value: node_payment,  script: p2pk(node_pubkey) },
        { value: owner_fee,     script: p2addr(owner_address) },
        { value: protocol_fee,  script: p2addr(protocol_address) }
    ]
}
```

### 5.4 DPS: Proof Payment

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "proof_payment",
                zk_proof, output_data, node_sig
            }
        }
    ],
    outputs: [
        { value: node_payment,  script: p2pk(node_pubkey) },
        { value: owner_fee,     script: p2addr(owner_address) },
        { value: protocol_fee,  script: p2addr(protocol_address) }
    ]
}
```

### 5.5 Unverified: Signed Delivery

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "signed_delivery",
                output_data, node_sig
            }
        }
    ],
    outputs: [
        { value: node_payment,  script: p2pk(node_pubkey) },
        { value: owner_fee,     script: p2addr(owner_address) },
        { value: protocol_fee,  script: p2addr(protocol_address) }
    ]
}
```

### 5.6 Timeout / Cancel / Deadline Refund (all modes)

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "timeout_refund" | "client_cancel" | "deadline_refund"
                // + client_sig for client_cancel only
            }
        }
    ],
    outputs: [
        { value: full_amount, script: p2pk(client_pubkey) }
    ]
}
```

---

## 6. Alternative: vProg-Based Escrow

If Silverscript covenants cannot express ZK verification natively, the escrow can be implemented as a **vProg program** (Cairo). This is the recommended Phase 1 approach.

```
// Escrow vProg (Cairo pseudocode)

enum VerificationMode { CCP, DPS, Unverified }
enum EscrowStatus { Active, AwaitingProof, Paid, Refunded, Cancelled }

struct EscrowData {
    client:           PubKey,
    node:             PubKey,
    subnet_id:        Hash32,
    query_hash:       Hash32,
    timeout_daa:      u64,
    amount:           u64,
    mode:             VerificationMode,
    status:           EscrowStatus,
    // CCP-specific
    activation_root:  Option<Hash32>,
    confirmation_daa: Option<u64>,
    // DPS-specific
    proof_deadline:   Option<u64>,
}

@program
fn create_escrow(
    client: PubKey,
    node: PubKey,
    subnet_id: Hash32,
    query_hash: Hash32,
    timeout_daa: u64,
    amount: u64,
    mode: VerificationMode,
    // Mode-specific params
    confirmation_daa: Option<u64>,  // CCP
    proof_deadline: Option<u64>,    // DPS
) -> ObjectId {
    let escrow = EscrowData {
        client, node, subnet_id, query_hash,
        timeout_daa, amount, mode,
        status: EscrowStatus::Active,
        activation_root: None,
        confirmation_daa,
        proof_deadline,
    };
    store(escrow)
}

// === CCP Mode ===

@program
fn ccp_commit(
    escrow_id: ObjectId,
    output_data: Bytes,
    activation_root: Hash32,
    node_sig: Signature,
) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active);
    require(escrow.mode == VerificationMode::CCP);
    require(verify_sig(node_sig, escrow.node,
        blake2b(escrow.query_hash || blake2b(output_data) || activation_root)));

    escrow.activation_root = Some(activation_root);
    escrow.status = EscrowStatus::AwaitingProof;  // Awaiting VRF resolution
}

@program
fn ccp_settle(escrow_id: ObjectId) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::AwaitingProof);
    require(current_daa_score() >= escrow.confirmation_daa.unwrap());

    // VRF: determine if audited
    let vrf_seed = block_hash_at(escrow.confirmation_daa.unwrap());
    let vrf_result = blake2b(vrf_seed || escrow_id);

    if is_audited(vrf_result) {
        // Audit path: require ZK proof (separate call)
        return;  // Must call ccp_audit_prove instead
    }

    // Not audited: pay node
    let subnet = registry::get_subnet(escrow.subnet_id);
    let owner_fee = escrow.amount * subnet.owner_fee_bps / 10000;
    let protocol_fee = escrow.amount * PROTOCOL_FEE_BPS / 10000;
    let node_payment = escrow.amount - owner_fee - protocol_fee;

    transfer(escrow.node, node_payment);
    transfer(subnet.owner, owner_fee);
    transfer(PROTOCOL_TREASURY, protocol_fee);
    escrow.status = EscrowStatus::Paid;
}

@program
fn ccp_audit_prove(
    escrow_id: ObjectId,
    layer_hashes: Vec<Hash32>,
    zk_proof: Bytes,
) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::AwaitingProof);

    // Verify layer_hashes match activation_root
    let computed_root = merkle_root(layer_hashes);
    require(computed_root == escrow.activation_root.unwrap());

    // VRF selects which layer
    let vrf_seed = block_hash_at(escrow.confirmation_daa.unwrap());
    let layer_index = u16(blake2b(vrf_seed || escrow_id || "LAYER")) % layer_hashes.len();

    // Verify single-layer ZK proof
    let subnet = registry::get_subnet(escrow.subnet_id);
    let public_inputs = LayerProofInputs {
        model_commitment: subnet.model_commitment,
        layer_index,
        input_activation: layer_hashes[layer_index],
        output_activation: layer_hashes[layer_index + 1],
        circuit_id: subnet.circuit_id,
    };
    require(stark_verify(subnet.circuit_id, public_inputs, zk_proof));

    // Proof valid: pay node
    let owner_fee = escrow.amount * subnet.owner_fee_bps / 10000;
    let protocol_fee = escrow.amount * PROTOCOL_FEE_BPS / 10000;
    let node_payment = escrow.amount - owner_fee - protocol_fee;

    transfer(escrow.node, node_payment);
    transfer(subnet.owner, owner_fee);
    transfer(PROTOCOL_TREASURY, protocol_fee);
    escrow.status = EscrowStatus::Paid;

    // Record audit pass
    reputation::record_ccp_pass(escrow.node, escrow.subnet_id);
}

// === DPS Mode ===

@program
fn dps_claim(
    escrow_id: ObjectId,
    zk_proof: Bytes,
    output_data: Bytes,
    node_sig: Signature,
) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active);
    require(escrow.mode == VerificationMode::DPS);
    require(current_daa_score() < escrow.proof_deadline.unwrap());

    let output_hash = blake2b(output_data);
    require(verify_sig(node_sig, escrow.node,
        blake2b(escrow.query_hash || output_hash)));

    // Full ZK proof
    let subnet = registry::get_subnet(escrow.subnet_id);
    let public_inputs = FullProofInputs {
        model_commitment: subnet.model_commitment,
        input_hash: escrow.query_hash,
        output_hash,
        circuit_id: subnet.circuit_id,
    };
    require(stark_verify(subnet.circuit_id, public_inputs, zk_proof));

    // Pay node
    let owner_fee = escrow.amount * subnet.owner_fee_bps / 10000;
    let protocol_fee = escrow.amount * PROTOCOL_FEE_BPS / 10000;
    let node_payment = escrow.amount - owner_fee - protocol_fee;

    transfer(escrow.node, node_payment);
    transfer(subnet.owner, owner_fee);
    transfer(PROTOCOL_TREASURY, protocol_fee);
    escrow.status = EscrowStatus::Paid;
}

@program
fn dps_deadline_refund(escrow_id: ObjectId) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active);
    require(escrow.mode == VerificationMode::DPS);
    require(current_daa_score() >= escrow.proof_deadline.unwrap());

    transfer(escrow.client, escrow.amount);
    escrow.status = EscrowStatus::Refunded;

    // Record DPS failure
    reputation::record_dps_fail(escrow.node, escrow.subnet_id);
}

// === Unverified Mode ===

@program
fn unverified_claim(
    escrow_id: ObjectId,
    output_data: Bytes,
    node_sig: Signature,
) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active);
    require(escrow.mode == VerificationMode::Unverified);

    let output_hash = blake2b(output_data);
    require(verify_sig(node_sig, escrow.node,
        blake2b(escrow.query_hash || output_hash)));

    // Immediate payment
    let subnet = registry::get_subnet(escrow.subnet_id);
    let owner_fee = escrow.amount * subnet.owner_fee_bps / 10000;
    let protocol_fee = escrow.amount * PROTOCOL_FEE_BPS / 10000;
    let node_payment = escrow.amount - owner_fee - protocol_fee;

    transfer(escrow.node, node_payment);
    transfer(subnet.owner, owner_fee);
    transfer(PROTOCOL_TREASURY, protocol_fee);
    escrow.status = EscrowStatus::Paid;
}

// === Shared ===

@program
fn timeout_refund(escrow_id: ObjectId) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active
         || escrow.status == EscrowStatus::AwaitingProof);
    require(current_daa_score() >= escrow.timeout_daa);

    transfer(escrow.client, escrow.amount);
    escrow.status = EscrowStatus::Refunded;
}

@program
fn client_cancel(escrow_id: ObjectId, client_sig: Signature) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active);
    require(verify_sig(client_sig, escrow.client));

    transfer(escrow.client, escrow.amount);
    escrow.status = EscrowStatus::Cancelled;
}
```

**Trade-off**: The vProg approach is more flexible (full Cairo expressiveness, persistent state for CCP two-phase flow) but adds execution overhead. The Silverscript covenant approach is lighter (single UTXO, no persistent state) but requires ZK verify opcode.

**Recommendation**: Start with vProg approach (Phase 1) since CCP's two-phase commit-then-settle flow naturally maps to mutable state. The Unverified covenant (simplest) can ship with Silverscript from day one.

---

## 7. Security Considerations

### 7.1 Front-Running

**Threat**: Mempool observer sees proof and submits competing transaction.

**Mitigation**: All payment paths require `node_sig`. Proof alone is insufficient.

### 7.2 Replay

**Threat**: Node replays proof for a different escrow.

**Mitigation**: ZK public inputs include `query_hash` (unique per query). UTXO model prevents double-spend by construction. vProg escrow objects are consumed on resolution.

### 7.3 CCP VRF Manipulation

**Threat**: Node predicts which queries will be audited and only cheats on unaudited ones.

**Mitigation**: VRF seed = `block_hash_at(confirmation_daa)`. The block hash is unpredictable at the time the node commits activations. The node commits BEFORE learning the audit outcome.

### 7.4 CCP Commitment Fraud

**Threat**: Node commits fake activation hashes, hoping it won't be audited.

**Mitigation**: If audited, the node must produce a ZK proof whose public inputs match the committed hashes. Fake hashes → proof fails → refund + reputation damage. Over many queries, detection probability approaches 1 exponentially (see KIP §4.4).

### 7.5 DPS Proof Withholding

**Threat**: Node delivers result but never submits proof.

**Mitigation**: Client gets full refund after `proof_deadline`. The node already spent GPU resources on inference — withholding proof is pure self-harm.

### 7.6 Timeout Race

**Threat**: Node submits proof just as timeout/deadline expires.

**Mitigation**: The deadline/timeout checks use DAA score comparison. At 10 BPS, the granularity is ~100ms. Deadlines should be generous relative to proof generation time.

### 7.7 Dust Attacks

**Threat**: Mass creation of tiny escrow UTXOs/objects.

**Mitigation**: Minimum escrow amount enforced at creation. vProg approach charges compute fees for object creation.

---

## 8. Gas/Fee Estimation

### 8.1 Transaction Sizes by Mode

| Transaction | Mode | Estimated Size | Notes |
|-------------|------|---------------|-------|
| Create escrow | All | ~300 bytes | UTXO creation + covenant script |
| Unverified claim | Unverified | ~300 bytes | Signature + output data hash |
| CCP unaudited payment | CCP | ~400 bytes | Signature + activation root |
| CCP audited payment | CCP | ~50-200 kB | Includes single-layer ZK proof |
| DPS proof payment | DPS | ~50-200 kB | Includes full ZK proof |
| Timeout/Cancel refund | All | ~200-250 bytes | Minimal witness |

### 8.2 Proof Sizes

| Proof Type | System | Size |
|-----------|--------|------|
| Single-layer STARK (CCP audit) | Stwo (Circle STARK) | ~30-80 kB |
| Full model STARK (DPS) | Stwo (Circle STARK) | ~80-200 kB |

Kaspa L1 block size will accommodate proof-carrying transactions. This is a known requirement for vProgs-based ZK applications.

### 8.3 Settlement Latency by Mode

| Mode | Client Result Latency | Payment Settlement |
|------|----------------------|-------------------|
| Unverified | Inference time only | Immediate (next block) |
| CCP (unaudited) | Inference + ~1% | Confirmation window (~seconds) |
| CCP (audited) | Inference + ~1% | Confirmation + proof time (~seconds for single layer) |
| DPS | Inference + ~1% | Proof deadline (minutes to days) |
