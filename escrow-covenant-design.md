# Escrow Covenant Design — Silverscript Pseudocode

**Date**: 2026-03-19
**Purpose**: Design the escrow mechanism for the Verifiable AI Marketplace

---

## 1. Overview

The escrow covenant manages the payment lifecycle of an AI inference query:

```
Client locks KAS → Node performs inference + ZK proof → Proof verified → Payment released
                                                      → Proof invalid → Refund
                                                      → Timeout       → Refund
```

The covenant is a Kaspa UTXO with Silverscript lock conditions that enforce this logic without any trusted intermediary.

---

## 2. Data Structures

### 2.1 Escrow Parameters (encoded in UTXO script)

```
EscrowParams = {
    client_pubkey:    PubKey,     // Client's public key (for refund)
    node_pubkey:      PubKey,     // Compute node's public key (for payment)
    subnet_id:        Hash32,     // Subnet identifier
    circuit_id:       Hash32,     // ZK circuit for verification
    query_hash:       Hash32,     // H(query_input) — binds escrow to specific query
    timeout_daa:      u64,        // DAA score after which timeout refund is valid
    price_sompi:      u64,        // Total escrowed amount
    owner_address:    Address,    // Subnet owner (for fee)
    owner_fee_bps:    u16,        // Owner fee in basis points (e.g., 500 = 5%)
    protocol_address: Address,    // Protocol treasury
    protocol_fee_bps: u16,        // Protocol fee in basis points (e.g., 500 = 5%)
}
```

### 2.2 ZK Proof Public Inputs

```
ProofPublicInputs = {
    model_commitment: Hash32,     // H(model_weights) — must match subnet's on-chain commitment
    input_hash:       Hash32,     // H(query_input) — must match escrow's query_hash
    output_hash:      Hash32,     // H(inference_output)
    circuit_id:       Hash32,     // Must match escrow's circuit_id
}
```

---

## 3. Silverscript Covenant Pseudocode

### 3.1 Main Covenant Script

```silverscript
// AI_INFERENCE_ESCROW
//
// Lock script for the escrow UTXO.
// Three spending paths:
//   Path 1: Valid ZK proof → pay node (minus fees)
//   Path 2: Timeout → refund client
//   Path 3: Client cancel (before timeout, requires client sig)

covenant AI_INFERENCE_ESCROW {
    // Parameters baked into the script at creation
    params {
        client_pubkey:    PubKey,
        node_pubkey:      PubKey,
        subnet_id:        Hash32,
        circuit_id:       Hash32,
        query_hash:       Hash32,
        timeout_daa:      u64,
        owner_address:    Address,
        owner_fee_bps:    u16,
        protocol_address: Address,
        protocol_fee_bps: u16,
    }

    // PATH 1: Successful inference — ZK proof is valid
    spend proof_payment {
        // Witness data provided by the compute node
        witness {
            zk_proof:       Bytes,      // The STARK proof
            output_data:    Bytes,      // Inference output (for client to read)
            node_sig:       Signature,  // Node's signature over (query_hash, output_hash)
        }

        // Verify node identity
        verify_sig(node_sig, node_pubkey, blake2b(query_hash || blake2b(output_data)));

        // Verify ZK proof
        // Public inputs: (model_commitment, input_hash, output_hash, circuit_id)
        // model_commitment is looked up from the Registry vProg by subnet_id
        let model_commitment = registry_lookup(subnet_id);
        let output_hash = blake2b(output_data);

        let public_inputs = (model_commitment, query_hash, output_hash, circuit_id);
        require(zk_verify(circuit_id, public_inputs, zk_proof));

        // Calculate fee distribution
        let total = self.value;
        let owner_fee = total * owner_fee_bps / 10000;
        let protocol_fee = total * protocol_fee_bps / 10000;
        let node_payment = total - owner_fee - protocol_fee;

        // Enforce output UTXOs
        require(output[0].value == node_payment);
        require(output[0].script == p2pk(node_pubkey));

        require(output[1].value == owner_fee);
        require(output[1].script == p2addr(owner_address));

        require(output[2].value == protocol_fee);
        require(output[2].script == p2addr(protocol_address));
    }

    // PATH 2: Timeout — automatic refund to client
    spend timeout_refund {
        // No witness needed beyond the current DAA score

        // Check that timeout has elapsed
        require(current_daa_score() >= timeout_daa);

        // Full refund to client
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }

    // PATH 3: Client cancellation — before timeout
    spend client_cancel {
        witness {
            client_sig: Signature,
        }

        // Client must sign
        verify_sig(client_sig, client_pubkey, blake2b("CANCEL" || self.outpoint));

        // Full refund
        require(output[0].value == self.value);
        require(output[0].script == p2pk(client_pubkey));
    }
}
```

### 3.2 Notes on Silverscript Integration

**Current Silverscript status**: Silverscript is under development as part of the Covenants++ hard fork. The pseudocode above assumes:

1. **`zk_verify` opcode**: A native opcode (or built-in function) for STARK proof verification. This is the most critical dependency—without ZK verification in the script engine, the escrow cannot trustlessly verify proofs. This aligns with KIP-16 (ZK Verify opcode).

2. **`current_daa_score()`**: Access to the current DAA score for timeout checks. This is available in Bitcoin-style script via locktime/sequence mechanisms; Kaspa's equivalent would use DAA scores.

3. **`registry_lookup`**: Cross-vProg communication to read the model_commitment from the Registry vProg. If ICC is not available at launch, the model_commitment can be passed as a witness and verified against an on-chain Merkle proof.

4. **Output introspection**: The ability for the script to constrain the transaction's outputs (amounts and scripts). This is the fundamental capability of covenants.

---

## 4. Transaction Templates

### 4.1 Create Escrow (Client → Escrow UTXO)

```
Transaction {
    inputs: [
        { utxo: client_kas_utxo, sig: client_signature }
    ],
    outputs: [
        {
            value: price_sompi,
            script: AI_INFERENCE_ESCROW(
                client_pubkey, node_pubkey, subnet_id, circuit_id,
                query_hash, timeout_daa, owner_address, owner_fee_bps,
                protocol_address, protocol_fee_bps
            )
        },
        { value: change, script: p2pk(client_pubkey) }  // Change
    ]
}
```

### 4.2 Claim Payment (Node spends Escrow with ZK proof)

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "proof_payment",
                zk_proof: proof_bytes,
                output_data: inference_output,
                node_sig: signature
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

### 4.3 Timeout Refund (Anyone can trigger after timeout)

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "timeout_refund"
            }
        }
    ],
    outputs: [
        { value: full_amount, script: p2pk(client_pubkey) }
    ]
}
```

### 4.4 Client Cancel

```
Transaction {
    inputs: [
        {
            utxo: escrow_utxo,
            witness: {
                spend_path: "client_cancel",
                client_sig: signature
            }
        }
    ],
    outputs: [
        { value: full_amount, script: p2pk(client_pubkey) }
    ]
}
```

---

## 5. Alternative: vProg-Based Escrow

If Silverscript covenants cannot express ZK verification natively, the escrow can be implemented as a **vProg program** (Cairo) instead:

```
// Escrow vProg (Cairo pseudocode)

@program
fn create_escrow(
    client: PubKey,
    node: PubKey,
    subnet_id: Hash32,
    query_hash: Hash32,
    timeout_daa: u64,
    amount: u64,
) -> ObjectId {
    // Create escrow data object
    let escrow = EscrowData {
        client, node, subnet_id, query_hash,
        timeout_daa, amount,
        status: EscrowStatus::Active,
    };
    // Store and return object ID
    store(escrow)
}

@program
fn claim_with_proof(
    escrow_id: ObjectId,
    zk_proof: Bytes,
    output_data: Bytes,
) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active);

    // Lookup model commitment from registry
    let subnet = registry::get_subnet(escrow.subnet_id);

    // Verify ZK proof
    let public_inputs = ProofPublicInputs {
        model_commitment: subnet.model_commitment,
        input_hash: escrow.query_hash,
        output_hash: blake2b(output_data),
        circuit_id: subnet.circuit_id,
    };
    require(stark_verify(subnet.circuit_id, public_inputs, zk_proof));

    // Calculate fees
    let owner_fee = escrow.amount * subnet.owner_fee_bps / 10000;
    let protocol_fee = escrow.amount * PROTOCOL_FEE_BPS / 10000;
    let node_payment = escrow.amount - owner_fee - protocol_fee;

    // Transfer KAS
    transfer(escrow.node, node_payment);
    transfer(subnet.owner, owner_fee);
    transfer(PROTOCOL_TREASURY, protocol_fee);

    // Mark escrow as resolved
    escrow.status = EscrowStatus::Paid;
}

@program
fn timeout_refund(escrow_id: ObjectId) {
    let escrow = load_mut(escrow_id);
    require(escrow.status == EscrowStatus::Active);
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

**Trade-off**: The vProg approach is more flexible (full Cairo expressiveness) but adds execution overhead (vProg execution + state writes). The covenant approach is lighter (single UTXO, no persistent state) but requires the ZK verify opcode in Silverscript.

**Recommendation**: Start with the vProg approach (Phase 1) since it requires only the vProgs runtime. Migrate to Silverscript covenants when the ZK verify opcode is available, for lower overhead on high-volume subnets.

---

## 6. Security Considerations

### 6.1 Front-Running

**Threat**: Miner (or mempool observer) sees the ZK proof in a pending transaction and submits a competing transaction that steals the proof.

**Mitigation**: The `proof_payment` path requires `node_sig` — a signature from the registered node's key. The proof alone is insufficient to claim payment. An attacker would need the node's private key.

### 6.2 Replay

**Threat**: Node replays the same proof for a different escrow.

**Mitigation**: The proof's public inputs include `query_hash` (unique per query) and the escrow UTXO is consumed on spending (UTXO model prevents double-spend by construction).

### 6.3 Timeout Race

**Threat**: Node submits proof transaction just as timeout expires.

**Mitigation**: The timeout refund becomes valid at `timeout_daa`. If both the proof-payment and timeout-refund transactions are in the mempool simultaneously, miners include whichever they see first. The node should submit well before timeout. In practice, the timeout should be generous (e.g., 100 blocks = 10 seconds at 10 BPS) relative to inference + proof generation time.

### 6.4 Dust Attacks

**Threat**: Attacker creates many tiny escrow UTXOs to bloat the UTXO set.

**Mitigation**: Minimum escrow amount enforced by the covenant (e.g., `require(self.value >= MIN_ESCROW_SOMPI)`). Additionally, each escrow is consumed when resolved, so it does not persist indefinitely.

---

## 7. Gas/Fee Estimation

### 7.1 Transaction Sizes

| Transaction | Estimated Size | Notes |
|-------------|---------------|-------|
| Create escrow | ~300 bytes | Standard UTXO creation + covenant script |
| Claim with proof (STARK) | ~50-200 kB | Dominated by ZK proof size |
| Timeout refund | ~200 bytes | Minimal witness |
| Client cancel | ~250 bytes | Client signature |

### 7.2 Proof Size

STARK proofs are typically ~200 kB. Kaspa L1 block size limits will be expanded to accommodate proof-carrying transactions. This is a known requirement for vProgs-based ZK applications and is not a protocol-level concern for this design.
