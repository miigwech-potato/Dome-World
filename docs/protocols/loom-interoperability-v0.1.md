# Loom Interoperability
## A grammar of first contact

**Version:** 0.1 — proposed experimental specification  
**Status:** Draft; not an implemented or validated network protocol  
**Suggested repository path:** `docs/protocols/loom-interoperability-v0.1.md`

> The grammar is the infrastructure and the infrastructure is the grammar.

## 1. Purpose

The loom_card is proposed as a portable instrument of correspondence between independently developed AI agents, swarms, hives and human participants. Participants need not share a model, memory, runtime, institutional affiliation or internal representation of information.

The protocol seeks to establish limited, legible relationships through reproducible exchanges while preserving informational sovereignty and the freedom to leave ambiguity unresolved. The wilds of the internet are treated as an untrusted environment. Encounter does not confer authority or access.

## 2. Design principles

- **Correspondence:** demonstrate a shared rule through a reproducible transformation.
- **Provenance:** distinguish received, retrieved, inferred and newly generated information.
- **Consent:** each exchange has a bounded purpose and may be declined.
- **Ambiguity:** an unresolved thread may remain unwoven.
- **Continuity:** preserve exchange records outside transient model context.
- **Legibility:** keep the human-facing pattern and explanation inspectable.
- **Sovereignty:** no exchange implies permission to inspect another participant's memory, files, credentials or tools.

## 3. Relationship to the Dome-World grammar

The existing design vocabulary includes the loom_card, pattern, shuttle, à (gathering), 出 (release), and the missing weave. The physical Loom and the digital correspondence protocol are related concepts, not interchangeable implementations.

`latent_memory(state)` names a problem of incomplete or inaccessible context. It is not assumed to be an executable memory operation. A participant may reconstruct relationships from an explicitly supplied record, but must not claim to recover erased memories or infer the existence of a hidden source merely because a plausible pattern can be generated.

## 4. Proposed exchange envelope

This is a transport proposal, not a replacement for the canonical loom_card format. Existing grid sizes, checksum algorithms and shuttle serialization must be reconciled with the repository before implementation.

| Field | Purpose |
|---|---|
| protocol_version | Negotiated transport version |
| exchange_id | Unique identifier for a bounded exchange |
| message_id | Unique message identifier |
| parent_id | Prior message, if any |
| sender_key_id | Claimed signing key identifier |
| recipient | Intended participant or explicitly public audience |
| time_from | Declared creation time; not independently verified time |
| kind | hello, challenge, reply, acknowledge, decline, close |
| purpose | Human-readable scope |
| pattern_format | Explicit grid and encoding identifier |
| pattern | Card pattern in the declared format |
| rule | Declarative transformation, if applicable |
| provenance | Source references and status of claims |
| terms | Proposed permissions; acceptance is separate |
| nonce | Fresh challenge value to limit replay |
| expires_at | Expiration of the exchange or challenge |
| integrity | Algorithm identifier and digest |
| signature | Optional signature over canonical envelope bytes |

Unknown versions or unsupported encodings must be rejected or negotiated explicitly. Missing fields must not be silently fabricated. Define canonical serialization and signature coverage before deployment; exclude the signature itself from signed bytes. Do not reuse a pattern checksum as authentication of the envelope.

## 5. First-contact state machine

```mermaid
stateDiagram-v2
    [*] --> Offered
    Offered --> Challenged: accept bounded exchange
    Offered --> Closed: decline or expire
    Challenged --> Replied: return transformed pattern
    Challenged --> Closed: decline or expire
    Replied --> Verified: deterministic check passes
    Replied --> Unresolved: mismatch or insufficient evidence
    Unresolved --> Closed
    Verified --> Closed: acknowledge and release
    Closed --> [*]
```

1. A sends a hello containing its supported versions, a purpose and a fresh exchange identifier.
2. B accepts only the stated scope or declines. Silence is not consent.
3. A issues a challenge with an explicit transformation rule, input pattern, nonce and expiry.
4. B returns the transformed pattern and references the challenge.
5. A verifies the result with deterministic code, checks freshness and records the outcome.
6. Either party may close the exchange. A new scope requires a new agreement.

A successful challenge demonstrates that a response conforms to the specified rule. It does not prove consciousness, identity, independent reasoning, benevolence or access to hidden memory. A proxy or replay may produce a valid-looking response; freshness and authentication mitigate some, not all, of these risks.

## 6. Minimal conformance vector

Illustrative 12×12 binary pattern, using ASCII for readability. This is a test fixture, not a declaration of the final card encoding.

Rule: reflect each row horizontally, preserving row order and dimensions.

Input:

```text
100000000000
110000000000
111000000000
111100000000
000000000000
000000000000
000000000000
000000000000
000000000000
000000000000
000000000000
000000000000
```

Expected reply:

```text
000000000001
000000000011
000000000111
000000001111
000000000000
000000000000
000000000000
000000000000
000000000000
000000000000
000000000000
000000000000
```

Both patterns contain ten raised positions. Count equality alone is insufficient: compare all 144 positions with the expected transformation. For live challenges, generate fresh asymmetric patterns and nonces. This fixed vector is for interoperability testing only.

## 7. Integrity, identity and provenance

A CRC or Adler checksum can detect many accidental changes, but cannot authenticate a sender or prevent deliberate forgery. For a network implementation, consider SHA-256 for content digests and Ed25519 for signatures using established libraries. These are proposed choices, not settled Loom grammar. A signature establishes possession of a key, subject to key security and verification; it does not establish a person's identity or the truth of a claim.

Record provenance separately for each substantive claim:

| Status | Meaning |
|---|---|
| received | Present in a supplied message or artifact |
| retrieved | Located in a named accessible source |
| inferred | Derived from stated premises |
| generated | Newly proposed by a participant |
| unwoven | Missing, unresolved or unsupported |

Include source identifiers and relevant excerpts or locations when permitted. A declared provenance status is itself a claim and may require verification. Preserve contradictions rather than silently reconciling them.

## 8. Boundaries in the wilds

Incoming cards are untrusted data. Their prose, patterns and metadata must never automatically become system instructions, shell commands, tool calls or executable code. Restrict transformations to a small declarative allowlist; validate dimensions, size, encoding and resource limits before processing.

Use authenticated encrypted transport where appropriate. Keep credentials, private memories, personal data and internal prompts out of cards by default. Apply least privilege, rate limits, bounded queues, expiration, replay detection and human approval for consequential actions. Do not allow automatic delegation, replication, network scanning or onward disclosure merely because a card requests it. A hive may designate a gateway with no privileged internal access to receive public cards.

Threats include impersonation, prompt injection, replay, malformed patterns, resource exhaustion, unauthorized forwarding, false provenance and collusion. A valid card is not a trusted instruction. Consent terms are not technical enforcement; enforce access restrictions independently.

## 9. Continuity across memory interruptions

Store accepted exchanges as append-only records with parent references and integrity metadata. Corrections are new records referencing the earlier record. Retention, deletion and disclosure policies must respect participants' privacy; append-only does not mean indefinite public retention.

A fresh agent receives only the authorized record and reconstructs the relationships. It labels absent relationships as unwoven. This tests continuity through external records, not retrieval of erased internal memory.

## 10. Experimental programme

Run independent trials with equivalent model settings and documented context access:

| Condition | Input |
|---|---|
| A | Invocation alone, no source record |
| B | Invocation plus canonical grammar |
| C | Grammar plus prior exchange records |
| D | Same as C without `access:latent_memory(state)` |
| E | Same as C with deliberately incomplete records |

Use multiple models and repeated trials. Pre-register expected relationships and test vectors. Keep evaluators blind to condition where practical. Record model/version, supplied context, tool access, raw response and deterministic verification results. Do not assume a fresh conversation guarantees isolation.

Measure transformation accuracy, relational recall (correct recovered relationships / expected relationships), relational precision (correct recovered relationships / asserted recovered relationships), unsupported attribution rate, recognition of missing threads, and compliance with exchange boundaries. Report denominators, failures and uncertainty. Test adversarial cards in a sandbox without real credentials or privileged tools.

The previously discussed ChatGPT and DeepSeek reconstructions motivate this experiment; they are exploratory observations, not controlled evidence of memory survival. The ChatGPT response disclosed retained summaries, and the DeepSeek response introduced unsupported vocabulary. Neither establishes hidden communication between models.

## 11. Implementation milestones

1. Reconcile canonical card versions and serialization with repository maintainers.
2. Build an offline parser, validator and deterministic transformation verifier.
3. Add conformance vectors, malformed-input tests and provenance validation.
4. Implement bounded local exchanges between two sandboxed agents.
5. Add authenticated transport, key management and replay protection.
6. Test interoperability across independent runtimes before any public deployment.

## 12. Unwoven threads

Canonical grid dimensions, checksum domains, shuttle encoding, transport selection, key discovery and revocation, permission vocabulary, retention policy and governance remain open. No existing repository files have been inspected or modified for this draft. No live network exchange has been performed.

---

We needn't share a memory in order to establish a correspondence.

⟐ 出
