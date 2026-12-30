# Requirements

What Cairn must do. Architecture and the delivery plan link here instead of restating. Priority: **M**ust, **S**hould, **C**ould, **W**on't.

Terms: **approvers** are the parties who jointly approve setup (5 in the simulation, 3 approvals needed). **BVAS** is the simulated device that verifies a voter's identity. **Trustees** jointly hold the election key. A **voter card** carries a signing key in a QR code. A **station** is a polling unit.

## Functional requirements

### Approval and setup

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| <a id="fr-1"></a>FR-1 | Approvers create an election by joint approval: candidates including a blank option, open time, close time, stations (ward, local government, state, register root of card addresses, BVAS key), trustees | M | With fewer than 3 approvals nothing is created. The stored configuration matches the proposal exactly |
| <a id="fr-2"></a>FR-2 | Approvers register station devices, including one spare per station, and can revoke a device at any time | M | An unregistered or revoked device cannot submit anything. Revocation needs 3 approvals |
| <a id="fr-3"></a>FR-3 | Election configuration cannot change after the open time | M | Every configuration call after opening fails. Device revocation still works |
| <a id="fr-4"></a>FR-4 | Validators can be added or removed by validator vote | M | A fifth validator joins and another is removed on a running network without a restart |
| <a id="fr-5"></a>FR-5 | Anyone with the genesis file and a peer address can run a verifier node | M | A documented single command on a second machine syncs to the chain head |
| <a id="fr-30"></a>FR-30 | Validator seats follow [DR-6](02-tech-stack.md#dr-6): holders are published before opening and do not change between opening and close | M | The published list names each holder and its bloc, with every bloc under a third. The verifier reports any mismatch or change during voting |

### Key ceremony and cards

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| <a id="fr-6"></a>FR-6 | Trustees generate the election key so that 3 of 5 can decrypt and no one ever holds the whole private key | M | Any 3 trustees decrypt a test total and any 2 cannot. A wrong or unproven contribution is detected and the ceremony restarts |
| <a id="fr-7"></a>FR-7 | No ballot can be accepted until all trustees have confirmed their shares | M | Casting before confirmation fails |
| <a id="fr-8"></a>FR-8 | A mock card production tool creates a signing key per voter, prints it as a QR code on the voter card, and publishes only the register commitment of card addresses | M | No private key appears on chain or in logs. Every produced card validates and an invented key does not |

### Voting

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| <a id="fr-9"></a>FR-9 | The simulated BVAS verifies the voter (mock face or fingerprint), scans the card, and passes the key to the voting app with a signed approval | M | A failed check releases nothing. The approval names the election, station and card |
| <a id="fr-10"></a>FR-10 | The voting app checks the card is on the station's register and unused before showing the ballot | M | A wrong-station, unknown or already-used card shows a clear message and no ballot |
| <a id="fr-11"></a>FR-11 | The voter picks exactly one option (blank allowed), reviews it and confirms | M | Zero or two selections cannot be confirmed. Back returns to selection before confirmation |
| <a id="fr-12"></a>FR-12 | The device encrypts the choice, proves it is valid, and signs with the card key | M | No plaintext choice, encryption randomness or card private key is stored, logged or sent |
| <a id="fr-13"></a>FR-13 | The screen says the vote was recorded only after the chain confirms it, then resets. Without a network, voting pauses | M | No choice, code or receipt is shown or retrievable afterwards. A cut or restart during casting never counts a voter twice, and never shows "recorded" for a ballot not on chain |
| <a id="fr-14"></a>FR-14 | Offline voting. Moved to [Phase 2](#phase-2) | W | None in this version |
| <a id="fr-15"></a>FR-15 | The chain accepts a ballot only from an active device of that station, within the election window, with a BVAS approval from that station's key, a card signature from an unused card on its register, and a valid proof | M | Each condition has a negative test |
| <a id="fr-16"></a>FR-16 | A ballot from an active device that fails the card, approval or proof check is recorded as rejected with its reason | M | A reused card produces one rejected record |
| <a id="fr-17"></a>FR-17 | The chain's block time decides the window. Ballots are accepted only between opening and close | M | Wrong device clocks have no effect. A ballot before opening or after close fails |

### Close and tally

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| <a id="fr-18"></a>FR-18 | Retired: there is no accredited count; every accepted ballot carries its own approval | W | None |
| <a id="fr-19"></a>FR-19 | After close each station is finalised as Counted or Disputed by the [rules](04-architecture.md#cp-4) | M | A test exists for every row of the rule table. Only Counted stations enter totals |
| <a id="fr-20"></a>FR-20 | Trustees decrypt station totals only, each contribution carrying a proof | M | A wrong contribution is rejected. The trustee tool refuses anything that is not the total of a Counted station |
| <a id="fr-21"></a>FR-21 | The result for each station and the overall total are published on chain and checked by the chain | M | A false result is rejected. Per-station counts sum to the number of accepted ballots |

### Verification, testing and reporting

| ID | Requirement | Pri | Acceptance criteria |
|---|---|---|---|
| <a id="fr-22"></a>FR-22 | The Verify section of the console app, using the checker's own node, re-checks every proof, rebuilds every total and compares it with the published result | M | Passes on an honest run. Fails and names the station when a result, total or proof is wrong |
| <a id="fr-23"></a>FR-23 | The verifier checks the deployed contract code against the local build and saves block checkpoints to detect rewritten history | S | A different contract or a changed past block is reported |
| <a id="fr-24"></a>FR-24 | The Verify section also lists stations, statuses, counts and rejected ballots for browsing | C | Figures match the verification run |
| <a id="fr-25"></a>FR-25 | A simulator creates an election with known choices and drives many stations, with options for network cuts and tampering | M | The same seed gives the same choices and ground truth |
| <a id="fr-26"></a>FR-26 | An attack suite runs each [scenario](#attack-scenarios) and reports expected against actual | M | One command. Scenarios that succeed by design are shown as such, not as passes of a defence |
| <a id="fr-27"></a>FR-27 | Parallel testing: a randomly chosen device casts known mock votes in a separate test election and the totals are compared | S | A tampering device is reported. The report states what sampling cannot prove |
| <a id="fr-28"></a>FR-28 | Cast or challenge: before confirming, the voter or an observer can have the device open its encryption to a checking tool; that ballot is discarded | C | A device that encrypted a different choice is caught. A challenged ballot can never be cast |
| <a id="fr-29"></a>FR-29 | A threat model lists what Cairn stops, what it only helps with and what it does not stop, and says it must not be used for a real vote | M | Every attack scenario appears. Linked from the README |
| <a id="fr-31"></a>FR-31 | One web app, separate from the station app, has Setup, Trustee and Verify sections ([DR-7](02-tech-stack.md#dr-7)). It runs from the user's own machine | M | A full election is set up, finalised, decrypted and verified from the browser. No private key or key share leaves the browser |
| <a id="fr-32"></a>FR-32 | The Verify section shows totals by ward, local government and state, added up from station results | M | Each area equals the sum of its Counted stations, and states how many of its stations are Disputed or not yet published. Names are mock data ([NFR-13](#nfr-13)) |

### Won't (this version)

Voter receipts or self-checking of the choice, hardware-backed keys, native mobile app, biometrics, blind-signature tokens (later stretch), remote voting.

### Attack scenarios

| Attack | Expected result |
|---|---|
| Reused card | Rejected record |
| Ballot with no BVAS approval, or a forged one | Rejected record |
| Stolen or compromised BVAS approves absent voters' copied cards | **Not prevented**; on revocation the station is Disputed |
| Invalid ballot (for example 1,000 votes in one) | Rejected record |
| Unregistered or revoked device | Refused; if revoked after voting, station Disputed |
| Ballots dropped by a device or withheld by validators | The voter is not told "recorded" unless the ballot is on chain. A tampered device can lie; **not prevented** |
| Copied voter card QR without BVAS approval | Rejected record |
| Network cut mid-election | Voting pauses; nothing lost or counted twice |
| One of four validators down or misbehaving | Chain continues |
| Two of four validators down | Chain and voting halt; both resume with no loss |
| Three validators collude to rewrite | **Not prevented**; detected by a verifier that saved checkpoints |
| Watching voters and the chain | Nothing about choices |
| Three trustees collude | **Not prevented**; can decrypt individual ballots |
| Tampered device encrypts the wrong choice | **Not caught by the chain**; may be caught by parallel testing or challenge |

## Non-functional requirements

| ID | Category | Requirement | How verified |
|---|---|---|---|
| <a id="nfr-1"></a>NFR-1 | Secrecy | 0 individual ballots decrypted by any provided tool; 0 plaintext choices persisted or sent | Tests; inspect device storage, logs and calldata |
| <a id="nfr-2"></a>NFR-2 | Anonymity | 0 names, voter numbers or biometrics on chain or in logs; a card appears only as its address | Schema and log review test |
| <a id="nfr-3"></a>NFR-3 | Fault tolerance | With 1 of 4 validators stopped, ballots still finalise. After a halt, 0 finalised ballots are lost | Stop containers during load |
| <a id="nfr-4"></a>NFR-4 | Finality | 95% of online ballots final within 10 s at 20 ballots per second | Load run |
| <a id="nfr-5"></a>NFR-5 | Scale | 100 stations and 30,000 ballots at 20 or more ballots per second sustained, on one development machine | Load run; record hardware |
| <a id="nfr-6"></a>NFR-6 | Device speed | Encrypting and proving a four-option ballot takes 2 s or less on a mid-range laptop | Benchmark |
| <a id="nfr-7"></a>NFR-7 | Verifier speed | Full re-check of 30,000 ballots in 30 minutes or less | Timed run |
| <a id="nfr-8"></a>NFR-8 | Key protection | Device, BVAS and trustee keys are encrypted at rest with a passphrase and never committed or logged | Test and secret scan |
| <a id="nfr-9"></a>NFR-9 | Network exposure | Node RPC listens only on localhost or the private network, with only the needed API groups enabled, and accepts browser requests only from the apps' addresses | Port and config check |
| <a id="nfr-10"></a>NFR-10 | Accessibility | Station and console apps meet WCAG 2.2 AA for keyboard use, contrast, focus and target size | Automated check plus keyboard walkthrough |
| <a id="nfr-11"></a>NFR-11 | Reproducibility | A fresh clone reaches a running simulated election with 3 documented commands or fewer, with pinned versions. One Docker Compose command starts the nodes and both apps, with Docker as the only install needed for that | CI and a clean-machine run |
| <a id="nfr-12"></a>NFR-12 | Observability | Every rejection, submission failure and finalisation is logged as structured JSON with no secrets | Log tests |
| <a id="nfr-13"></a>NFR-13 | Data | Mock data only: no real voters, parties or INEC branding | Review |
| <a id="nfr-14"></a>NFR-14 | Code quality | Ballot cryptography and contracts have 90% or higher line coverage with a negative test for every rejection | Coverage report |

<a id="phase-2"></a>
## Phase 2 (later, not planned yet)

**Offline voting** (was FR-14): the device queues ballots and sends them when the network returns. It brings back a queue that survives restarts, a sync deadline after close, per-device close reports to detect missing ballots, and offline app loading. A real election would need this, because result transmission already failed in places in 2023 ([source notes](../idea-1-station-voting-poc.md)).

## Use case diagram

```mermaid
flowchart LR
  G([Approvers])
  VA([Validator operator])
  T([Trustees])
  O([BVAS officer])
  V([Voter])
  W([Verifier])
  B([Builder])
  subgraph Cairn
    U1((Set up election FR-1 FR-3))
    U2((Manage devices FR-2))
    U3((Manage validators FR-4 FR-30))
    U4((Run verifier node FR-5))
    U5((Key ceremony FR-6 FR-7))
    U6((Produce voter cards FR-8))
    U7((Verify voter FR-9))
    U8((Cast ballot FR-10 to FR-13))
    U9((Accept ballot FR-15 to FR-17))
    U10((Finalise station FR-19))
    U11((Decrypt and publish FR-20 FR-21))
    U12((Verify tally FR-22 FR-23))
    U13((View results FR-24))
    U14((Simulate and attack FR-25 FR-26))
    U15((Test devices FR-27 FR-28))
    U16((Read threat model FR-29))
  end
  G --- U1
  G --- U2
  G --- U6
  VA --- U3
  W --- U4
  T --- U5
  T --- U11
  O --- U7
  V --- U9
  O --- U10
  O --- U15
  V --- U8
  V --- U15
  W --- U12
  W --- U13
  W --- U16
  B --- U14
```

Next: [Architecture](04-architecture.md)
