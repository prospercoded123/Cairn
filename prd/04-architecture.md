# Architecture

How Cairn meets [the requirements](03-requirements.md) on the [approved stack](02-tech-stack.md).

## High-level architecture

```mermaid
flowchart TB
  subgraph Control["Election control (people)"]
    CA["Console app: Setup and Trustee"]
  end
  subgraph Voting["Voting (polling station)"]
    BV[Simulated BVAS]
    SA[Station app]
  end
  subgraph Network["Recording (Besu QBFT network)"]
    VAL[4 validators]
    C[Election and Approval contracts]
  end
  subgraph Checking["Checking (anyone)"]
    VN[Verifier node]
    VC["Console app: Verify"]
  end
  subgraph Testing["Testing only (not part of a real election)"]
    SIM[Simulator and attack suite]
  end
  CA -->|setup, approvals and key shares| VAL
  BV -->|card key and approval| SA
  SA -->|signed ballots| VAL
  VAL --- C
  VAL -->|blocks| VN
  VC -->|reads| VN
  SIM -->|fake and hostile ballots| VAL
```

The three main parties are the stations, the validators and the verifiers. Approvers and trustees control the election but do not record ballots. The console app is one web app with three sections, shown twice because different people use it. It has no server of its own.

| Component | Job | Trust |
|---|---|---|
| Station app (React) | Card and register check, ballot, encryption, proof, signing | Trusted to encrypt the voter's real choice. This is the weakest point ([UP-1](#up-1)) |
| Simulated BVAS | Mock identity check, card scan, signed approval. A screen in the station app with its own key; a real one is a separate device | Trusted to approve only the real card holder |
| Approval contract | M-of-N approval for setup and revocation | Code |
| Election contract | All acceptance rules, encrypted totals, finalisation, result checks | Code, not upgradeable |
| Validators | Order and finalise | Safe while fewer than a third are faulty |
| Console app (React) | Setup, Trustee and Verify screens | Run from the user's own machine ([UP-20](#up-20)) |
| Verifier node | Independent copy of the chain | The reader's own |
| Trustees | Key shares and decryption of totals | Fewer than 3 dishonest |

**Repository** (pnpm workspace): `contracts/`, `packages/crypto` (ElGamal, proofs, key sharing, card keys), `packages/chain` (ABI, client, shared constants and types), `apps/station`, `apps/console`, `tools/scripts` (cards, health, count), `tools/sim`, `network/` (genesis, Docker Compose), `docs/`.

Both apps and every script use the same `packages/crypto`, and the verifier's proof checks are a second implementation from the Solidity one. A disagreement between them is a bug.

## Critical path views

| Path | Requirements | Components |
|---|---|---|
| [CP-1](#cp-1) Set up and key ceremony | FR-1, 2, 6, 7, 8 | Console app, card script, contracts |
| [CP-2](#cp-2) Cast a ballot | FR-9 to 13, 15 | Station app, election contract |
| [CP-3](#cp-3) Interrupted cast | FR-13, 15 | Station app, contract |
| [CP-4](#cp-4) Close and finalise | FR-19 | Election contract |
| [CP-5](#cp-5) Decrypt and publish | FR-20, 21 | Console app, contract |
| [CP-6](#cp-6) Verify | FR-22, 23, 32 | Console app, own node |
| [CP-7](#cp-7) Revoke a device | FR-2, 19 | Console app, contracts |

<a id="cp-1"></a>
### CP-1 Set up and key ceremony

```mermaid
sequenceDiagram
  autonumber
  actor G as Approvers
  actor T as Trustees
  participant CL as Card script
  participant CA as Console app
  participant GC as Approval contract
  participant EC as Election
  G->>CL: Produce voter cards for each station
  CL-->>G: Printable cards and register roots
  G->>CA: Propose election and devices
  G->>CA: Approve, 3 of 5
  CA->>GC: Proposal and approvals
  GC->>EC: Create election
  T->>CA: Start key ceremony
  CA->>EC: Post commitments, proof and encrypted shares
  CA->>CA: Check own share against commitments
  alt Share does not match
    CA-->>T: Complain and restart ceremony
  else All 5 confirm
    CA->>EC: Confirm share
    EC-->>T: Election key finalised
  end
```

<a id="cp-2"></a>
### CP-2 Cast a ballot

```mermaid
sequenceDiagram
  autonumber
  actor V as Voter
  participant BV as BVAS
  participant SA as Station app
  participant EC as Election
  V->>BV: Present card and face or fingerprint
  alt Identity check fails
    BV-->>V: Refused
  else Verified
    BV->>SA: Card key and signed approval
    SA->>EC: Is this card unused
    EC-->>SA: Answer
    V->>SA: Choose and confirm
    SA->>SA: Encrypt, prove, sign with card key
    SA->>EC: Submit ballot and approval
    EC-->>SA: Accepted or rejected event
    SA-->>V: Vote recorded
  end
```

<a id="cp-3"></a>
### CP-3 Interrupted cast

```mermaid
sequenceDiagram
  autonumber
  actor V as Voter
  participant SA as Station app
  participant EC as Election
  V->>SA: Confirm choice
  SA->>EC: Submit ballot
  Note over SA,EC: Network drops or app restarts
  SA-->>V: Not confirmed yet, ask for help
  SA->>EC: When reachable, is this card used
  alt Card used
    EC-->>SA: Yes
    SA-->>V: Vote recorded
  else Card unused
    EC-->>SA: No
    SA-->>V: Not recorded, vote again with the same card
  end
```

<a id="cp-4"></a>
### CP-4 Close and finalise

```mermaid
sequenceDiagram
  autonumber
  actor W as Anyone
  participant EC as Election
  W->>EC: Finalise station after close
  EC-->>W: Station status
```

| Condition | Status |
|---|---|
| A revoked device or BVAS key has accepted ballots | Disputed |
| Otherwise | Counted |

<a id="cp-5"></a>
### CP-5 Decrypt and publish

```mermaid
sequenceDiagram
  autonumber
  actor T as Trustee
  participant CA as Console app
  participant EC as Election
  participant P as Publisher
  T->>CA: Decrypt election
  CA->>EC: Read Counted stations and their encrypted totals
  CA->>EC: Submit partial decryption with proof
  alt Proof invalid
    EC-->>CA: Refuse
  else 3 valid partials
    P->>P: Combine and find each count
    P->>EC: Publish station counts
    EC-->>P: Checked and stored
  end
```

The contract combines the partial decryptions and checks that the published count reproduces the result. It does not need to solve the discrete logarithm; the publisher does, by searching 0 to the number of accepted ballots.

<a id="cp-6"></a>
### CP-6 Verify

```mermaid
sequenceDiagram
  autonumber
  actor W as Verifier
  participant V as Console app
  participant N as Own node
  W->>V: Verify election
  V->>N: Read contract code, config and events
  N-->>V: Data
  V->>V: Compare code with local build
  V->>V: Re-check ciphertext proofs and rebuild totals
  V->>V: Re-check statuses, partials and results
  V->>V: Add station results into ward, local government and state totals
  alt Anything differs
    V-->>W: Fail with station and reason
  else All match
    V-->>W: Pass with totals and saved checkpoint
  end
```

<a id="cp-7"></a>
### CP-7 Revoke a device

```mermaid
sequenceDiagram
  autonumber
  actor G as Approvers
  participant CA as Console app
  participant GC as Approval contract
  participant EC as Election
  G->>CA: Propose revocation
  G->>CA: Approve, 3 of 5
  CA->>GC: Proposal and approvals
  GC->>EC: Revoke device
  alt Device already has accepted ballots
    EC-->>CA: Station will be Disputed
  else No accepted ballots
    EC-->>CA: Spare device can take over
  end
```

## Ballot cryptography

- Curve: BN254 G1 (generator `g`), election key `P`. For each option `i`: `A_i = r_i·g`, `B_i = r_i·P + v_i·g`, `v_i` is 0 or 1.
- Proofs, made non-interactive by Fiat-Shamir: for each `i`, a disjunctive Chaum-Pedersen proof that `v_i` is 0 or 1; one proof that the sum of `v_i` is 1.
- The proof challenge includes chain id, contract, election, station, card address and all ciphertexts, so a ballot cannot be copied elsewhere.
- Key sharing: Feldman verifiable secret sharing from 5 trustees with threshold 3, a Schnorr proof of knowledge on each constant term, shares encrypted on chain with hashed ElGamal. Known limit: this simple protocol lets a last mover bias the public key; acceptable here and recorded in the threat model.
- Partial decryption: `s_j·A` with a proof that the same `s_j` matches the trustee's public share.
- Contract and verifier reject points that are not on the curve or are the identity where not allowed. A failed precompile call counts as an invalid proof, not a revert.

## Data model

```mermaid
flowchart LR
  APR[Approval: Approver, Proposal]
  SET[Setup: Election, Station, Device, Trustee]
  VOTE[Voting: Ballot, UsedCard, StationAggregate]
  TAL[Tally: PartialDecryption, StationResult]
  APR -->|approves| SET
  SET -->|constrains| VOTE
  VOTE -->|aggregates feed| TAL
```

### Approval and setup

```mermaid
erDiagram
  PROPOSAL ||--o| ELECTION : creates
  ELECTION ||--|{ STATION : has
  ELECTION ||--|{ TRUSTEE : has
  STATION ||--|{ DEVICE : has
  PROPOSAL {
    uint id PK
    bytes32 payloadHash "what approvers approve"
    uint approvals "3 of 5"
  }
  ELECTION {
    uint id PK
    uint openAt
    uint closeAt
    point publicKey "set when all trustees confirm"
  }
  STATION {
    uint id PK
    string ward "fixed at setup"
    string localGovernment
    string state
    bytes32 registerRoot "card addresses"
    address bvas "approves voters"
    string status "open, counted, disputed"
  }
  DEVICE {
    address key PK
    uint stationId FK
    bool revoked
  }
  TRUSTEE {
    uint index PK
    bytes commitments
    bool confirmed
  }
```

### Voting and tally

```mermaid
erDiagram
  STATION ||--o{ BALLOT : receives
  STATION ||--o{ USED_CARD : marks
  STATION ||--|| AGGREGATE : holds
  AGGREGATE ||--o{ PARTIAL : decrypted_by
  AGGREGATE ||--o| RESULT : yields
  STATION {
    uint id PK
  }
  BALLOT {
    uint stationId FK
    address device FK
    bytes ciphertexts "kept in events"
    string status "accepted or rejected with reason"
  }
  USED_CARD {
    bytes32 leaf PK
  }
  AGGREGATE {
    uint stationId PK
    point sumA "one pair per option"
    point sumB
    uint acceptedCount
  }
  PARTIAL {
    uint stationId FK
    uint trusteeIndex UK
    point value
  }
  RESULT {
    uint stationId PK
    uints counts "sum equals acceptedCount"
  }
```

The station device holds only its encrypted keys and its station's register of card addresses. A card key is held in memory for one vote.

### Access and retention

| Entity | Who can see it | Kept for |
|---|---|---|
| Chain data (config, ciphertexts, statuses, results) | Anyone with a node | Life of the network |
| Device and BVAS keys, register | Station machine | Until the election is verified, then deleted |
| Card private keys | The printed card only | Production tool writes the file once; delete after printing |
| Trustee shares and keys | Each trustee, as an encrypted file; in browser memory only while in use | Until results are published and verified |

## API and integration contracts

There is no HTTP API of our own. The contract functions are the API; nodes serve standard Ethereum JSON-RPC.

| Function | Caller | Notes |
|---|---|---|
| `propose`, `approve` | Approver | Executes at the third approval |
| `createElection`, `registerDevice`, `revokeDevice` | Approval contract only | |
| `postCommitments`, `postShares`, `confirmShare` | Trustee | Complaint resets the ceremony |
| `castBallot(stationId, registerProof, bvasSignature, cardSignature, ciphertexts, proofs)` | Device | The card address is recovered from its signature; the private key is never sent |
| `finalise(stationId)` | Anyone | |
| `submitPartial(stationId, values, proofs)` | Trustee | Counted stations only |
| `publishResult(stationId, counts)` | Anyone | Verified against partials |

**Errors and idempotency.**
- Refused (revert, custom error): unregistered or revoked device, outside window, finalised station, wrong caller.
- Rejected (succeeds, emits `BallotRejected(reason)`): unknown card, used card, bad approval, invalid proof ([FR-16](03-requirements.md#fr-16)).
- Resubmission is safe: the card can be used once, and the app checks it before sending again.
- Reason codes are one shared enum, generated into TypeScript from the contract.

## Unhappy paths

<a id="up-1"></a>
### UP-1: Tampered device encrypts a different choice
Impact: wrong result that looks valid. Behavior: not preventable by the chain. Parallel testing (FR-27), challenge (FR-28), open source, and a plain statement in the threat model. Covered by [M5-T2](05-delivery-plan.md#m5-t2), [M5-T4](05-delivery-plan.md#m5-t4). Malware that detects a test election can behave during it.

<a id="up-2"></a>
### UP-2: Device dies mid-election
Behavior: every confirmed ballot is already on chain, so the pre-registered spare device takes over. A voter who was mid-cast is checked as in [CP-3](#cp-3). Covered by [M3-T4](05-delivery-plan.md#m3-t4).

<a id="up-3"></a>
### UP-3: Retired
Retired: applied only to offline voting ([Phase 2](03-requirements.md#phase-2)).

<a id="up-4"></a>
### UP-4: App restarts during a cast
Impact: voter unsure whether it counted. Behavior: check whether the card is used before saying anything; an unused card can vote again. Covered by [M3-T2](05-delivery-plan.md#m3-t2).

<a id="up-5"></a>
### UP-5: Ballot sent, confirmation lost
Behavior: ask the chain whether the card is used, never assume. A used card cannot be counted twice. Covered by [M3-T2](05-delivery-plan.md#m3-t2).

<a id="up-6"></a>
### UP-6: Retired
Retired: applied only to offline voting ([Phase 2](03-requirements.md#phase-2)).

<a id="up-7"></a>
### UP-7: Network down during voting
Behavior: voting at that station pauses with a clear message until the network returns. No extension past close; voters still waiting cannot vote, a stated limit of this version. Covered by [M3-T2](05-delivery-plan.md#m3-t2).

<a id="up-8"></a>
### UP-8: Compromised BVAS or device approves absent voters
Behavior: needs copies of their card keys as well. Every accepted ballot is public, and revoking the key marks the station Disputed. Not fully prevented. Covered by [M5-T4](05-delivery-plan.md#m5-t4).

<a id="up-9"></a>
### UP-9: Retired
Retired: there is no officer count ([DR-5](02-tech-stack.md#dr-5)).

<a id="up-10"></a>
### UP-10: Fewer than 3 trustees available or a key share lost
Behavior: results cannot be decrypted. Back up each share encrypted; rehearse restore. Covered by [M2-T3](05-delivery-plan.md#m2-t3).

<a id="up-11"></a>
### UP-11: Trustee misbehaves in the ceremony or at decryption
Behavior: bad share means complain and restart before opening; bad partial is refused and any other 3 trustees suffice. Covered by [M2-T3](05-delivery-plan.md#m2-t3), [M2-T5](05-delivery-plan.md#m2-t5).

<a id="up-12"></a>
### UP-12: A unanimous or tiny station reveals choices
Behavior: cannot be fixed with per-station results. Simulate a few hundred voters per station and state the limit. Covered by [M5-T4](05-delivery-plan.md#m5-t4).

<a id="up-13"></a>
### UP-13: The chain shows which cards voted
Impact: whoever holds the production list learns who voted, not how. Behavior: accepted limit, documented. Covered by [M5-T4](05-delivery-plan.md#m5-t4).

<a id="up-14"></a>
### UP-14: Voter card copied, lost or unreadable
Behavior: a copy is useless without a BVAS approval, which needs the holder's face or fingerprint. A lost or unreadable card cannot vote in this version. Covered by [M1-T4](05-delivery-plan.md#m1-t4).

<a id="up-15"></a>
### UP-15: Validators fail, halt or restart
Behavior: voting pauses until the chain resumes; confirmed ballots are not lost. Persist node data in volumes. Covered by [M4-T4](05-delivery-plan.md#m4-t4).

<a id="up-16"></a>
### UP-16: RPC flooded with junk transactions on a free gas network
Behavior: private network only ([NFR-9](03-requirements.md#nfr-9)). The contract refuses strangers but junk still uses block space. Covered by [M4-T4](05-delivery-plan.md#m4-t4).

<a id="up-17"></a>
### UP-17: Contract bug found during an election
Behavior: no upgrade path by design; abandon and redeploy as a new election. Covered by tests in [M2-T6](05-delivery-plan.md#m2-t6).

<a id="up-18"></a>
### UP-18: Machine clock wrong or camera unavailable
Behavior: the chain clock decides the window; the card code can be typed into the BVAS. Covered by [M3-T1](05-delivery-plan.md#m3-t1).

<a id="up-19"></a>
### UP-19: A losing bloc switches its validators off to stop voting
Impact: with more than a third of seats offline, the chain and voting halt. Behavior: the bloc limit means no bloc can do this alone; blocs acting together still can. Recorded ballots are kept and the health command shows who is offline. Not fully prevented. Covered by [M4-T3](05-delivery-plan.md#m4-t3), [M4-T4](05-delivery-plan.md#m4-t4).

<a id="up-20"></a>
### UP-20: A tampered console page steals a key or shows a false pass
Impact: a trustee share or approver key leaks, or a bad election looks verified. Behavior: run the app from your own build of the open source, verify against your own node, and never use a hosted copy for keys. Not prevented if the person's machine is compromised. Covered by [M5-T4](05-delivery-plan.md#m5-t4).

## Security, privacy and compliance

**Attackers:** compromised station device or BVAS or its builder, card producer, dishonest approver or trustee minority, colluding validators, network observer, card thief, outsider with RPC access, and a malicious dependency.

**Sensitive data:** card private keys, device, BVAS, approver, trustee and validator keys, key shares, encryption randomness (never stored).

**Controls:** M-of-N for setup and revocation; separate device and BVAS keys; passphrase-encrypted keys; pinned and locked dependencies with an audit step in CI; minimal RPC groups and explicit CORS origins; no admin override in contracts.

**Compliance:** mock data only, so no personal data processing. Not suitable for real elections.

## Observability and operations

- Tools write structured JSON logs to `logs/` daily; no secrets or choices. The station app keeps a local event log that can be exported.
- Health: a script reports peers, block height, last block age, validator set.
- Deploy: Docker Compose runs the nodes, the station app and the console app, with pinned image versions and named volumes. App and RPC ports are bound to localhost or the private network, and pages are opened on localhost so the camera and browser cryptography work ([A-13](06-assumptions-risks-questions.md#a-13)). Each approver and trustee runs their own console container, never a shared one ([UP-20](#up-20)). During development the apps run directly for faster reloads. Rollback means starting a new network from genesis; chain data is not migrated.
- Besu upgrades are deliberate: read the release notes, run the full suite first.

## Testing strategy

| Level | What |
|---|---|
| Unit (Vitest, Forge) | Cryptography against known vectors, every contract rule with a negative case, fuzzing of proof inputs |
| Cross-check | Ballots from TypeScript verified on chain; corrupted ones rejected by both implementations |
| Integration | Real 4-validator network, simulator, verifier |
| End to end (Playwright) | Station app: cast, cut the network, reconnect, restart, close. Console app: set up, decrypt, verify |
| Attack suite | [Scenarios](03-requirements.md#attack-scenarios) |
| Load | 30,000 ballots for NFR-4, 5, 7 |

Next: [Delivery Plan](05-delivery-plan.md)
