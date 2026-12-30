# Delivery plan

**Order:** M1, M2, M3, M4, M5. M1 proves the chain and rules with ballots **in the clear** (a known, temporary gap). M2 closes it and carries the most technical risk, so it starts with a spike. M4 needs M1 and the console app from M2.

**First vertical slice:** [M1](#milestone-m1-thin-slice): a simulated station casts, double votes are rejected, and a script on a separate node reproduces the count.

Sizes: S about a day or less, M 2 to 4 days, L 5 days or more. These are rough and assume focused days.

## Milestone M1: Thin slice

Goal: rules enforced on a real multi-validator chain.
Done when: the slice above runs from a fresh clone.
Depends on: nothing.
Covers: FR-8, 15, 16, 17 (clear ballots), NFR-11, UP-14.

<a id="m1-t1"></a>
### M1-T1 Workspace and tooling (S)
- [ ] M1-T1.1 pnpm workspace, repository layout, pinned Node and TypeScript versions, CI
- [ ] M1-T1.2 Install Foundry; load the `backend-design` skill and create `docs/backend-design/` from this PRD
- [ ] M1-T1.3 Env files, shared constants, JSON logging

Acceptance: build and tests run in CI on a clean checkout.

<a id="m1-t2"></a>
### M1-T2 Local network (M)
- [ ] M1-T2.1 Genesis for QBFT, free gas; Compose for 4 validators and 1 verifier node
- [ ] M1-T2.2 Health command

Acceptance: blocks continue with one validator stopped.

<a id="m1-t3"></a>
### M1-T3 Election contract, first version (M)
- [ ] M1-T3.1 Stations, devices, window, single admin standing in for approvers
- [ ] M1-T3.2 Register proof, BVAS and card signatures, used cards, rejected records
- [ ] M1-T3.3 Forge tests

Acceptance: [FR-15](03-requirements.md#fr-15), [FR-16](03-requirements.md#fr-16), [FR-17](03-requirements.md#fr-17) criteria pass, proof condition excluded until M2.

<a id="m1-t4"></a>
### M1-T4 Voter cards, simulator and count script (M)
- [ ] M1-T4.1 Mock card production: a key per voter, printable QR, register root
- [ ] M1-T4.2 Seeded simulator for one station
- [ ] M1-T4.3 Count script reading the verifier node

Acceptance: [FR-8](03-requirements.md#fr-8) criteria pass; script count equals simulator truth.

## Milestone M2: Secret ballots

Goal: encrypted ballots, verifiable totals, no ballot ever decrypted.
Done when: an encrypted simulated election is tallied by 3 trustees and matches ground truth.
Depends on: M1.
Covers: FR-6, 7, 12, 20, 21, 22, 31, 32, NFR-1, 6, 14, UP-10, 11, 17.

<a id="m2-t1"></a>
### M2-T1 Spike: proofs on chain (M)
- [ ] M2-T1.1 One 0-or-1 proof made in TypeScript and checked in Solidity
- [ ] M2-T1.2 Measure gas, set block gas limit, estimate throughput

Acceptance: record results against [A-3](06-assumptions-risks-questions.md#a-3). If NFR-5 looks unreachable, decide before continuing (lower target or check proofs off chain).

<a id="m2-t2"></a>
### M2-T2 Ballot cryptography package (L)
- [ ] M2-T2.1 Encryption, addition, validity and sum proofs, transcript binding
- [ ] M2-T2.2 Test vectors, negative and fuzz tests, benchmark

Acceptance: [NFR-6](03-requirements.md#nfr-6), [NFR-14](03-requirements.md#nfr-14) pass.

<a id="m2-t3"></a>
### M2-T3 Key ceremony (L)
- [ ] M2-T3.1 Commitments, knowledge proofs, encrypted shares, confirm and complain
- [ ] M2-T3.2 Load the `design-system` skill; create the console app and its Trustee section, with encrypted key files, backup and restore

Acceptance: [FR-6](03-requirements.md#fr-6), [FR-7](03-requirements.md#fr-7) criteria pass; restore rehearsed.

<a id="m2-t4"></a>
### M2-T4 Contract: proofs and encrypted totals (L)
- [ ] M2-T4.1 Replace clear ballots with ciphertexts and proof checks
- [ ] M2-T4.2 Running totals per station; curve point checks

Acceptance: [FR-15](03-requirements.md#fr-15) criteria pass in full.

<a id="m2-t5"></a>
### M2-T5 Decrypt and publish (M)
- [ ] M2-T5.1 Partials with proofs, on-chain combination, result check
- [ ] M2-T5.2 Publisher that finds counts, as a button in the console app

Acceptance: [FR-20](03-requirements.md#fr-20), [FR-21](03-requirements.md#fr-21) criteria pass (statuses stubbed until M3-T4).

<a id="m2-t6"></a>
### M2-T6 Verify section (M)
- [ ] M2-T6.1 Independent proof, total and result checks in the console app, off the main thread
- [ ] M2-T6.2 Bytecode comparison and block checkpoints (FR-23)
- [ ] M2-T6.3 Ward, local government and state on each station; totals by area (FR-32)

Acceptance: [FR-22](03-requirements.md#fr-22), [FR-23](03-requirements.md#fr-23), [FR-32](03-requirements.md#fr-32) criteria pass; [NFR-1](03-requirements.md#nfr-1) inspection passes.

## Milestone M3: Station app and close

Goal: a person can vote on a screen and the station closes correctly.
Done when: Playwright runs cast, network cut, restart, close and finalise.
Depends on: M2.
Covers: FR-9 to 13, 19, NFR-2, 8, 10, UP-2, 4, 5, 7, 18.

<a id="m3-t1"></a>
### M3-T1 Station screens (L)
- [ ] M3-T1.1 Load the `design-system` skill; design the card, ballot, review and confirmation states
- [ ] M3-T1.2 Camera scan (`@zxing/browser`) with typed fallback; passphrase unlock
- [ ] M3-T1.3 Container images for the station and console apps, added to Docker Compose

Acceptance: [FR-10](03-requirements.md#fr-10), [FR-11](03-requirements.md#fr-11), [FR-13](03-requirements.md#fr-13), [NFR-10](03-requirements.md#nfr-10) pass.

<a id="m3-t2"></a>
### M3-T2 Submit and confirm (M)
- [ ] M3-T2.1 Preload the register; submit and show "recorded" only on confirmation
- [ ] M3-T2.2 Paused state, and recovery after a network cut or restart

Acceptance: [FR-12](03-requirements.md#fr-12), [FR-13](03-requirements.md#fr-13) pass; kill the app or the network at each step of a cast and check the screen agrees with the chain.

<a id="m3-t3"></a>
### M3-T3 Simulated BVAS (M)
- [ ] M3-T3.1 Mock identity check, card scan, signed approval, BVAS key

Acceptance: [FR-9](03-requirements.md#fr-9), [NFR-2](03-requirements.md#nfr-2), [NFR-8](03-requirements.md#nfr-8) pass.

<a id="m3-t4"></a>
### M3-T4 Close and finalise (M)
- [ ] M3-T4.1 Finalisation rules, spare device

Acceptance: [FR-19](03-requirements.md#fr-19) criteria pass.

## Milestone M4: Shared control

Goal: no single person runs the network or the setup.
Done when: two or more machines run nodes and setup needs 3 approvals.
Depends on: M1, and the console app from M2 (real devices in M3 helpful, not required).
Covers: FR-1 to 5, 30, NFR-3, 9, 12, UP-15, 16.

<a id="m4-t1"></a>
### M4-T1 Approval contract (M)
- [ ] M4-T1.1 Propose and approve; move setup and devices behind it
- [ ] M4-T1.2 Setup section of the console app, including finalise

Acceptance: [FR-1](03-requirements.md#fr-1), [FR-2](03-requirements.md#fr-2), [FR-3](03-requirements.md#fr-3) and [FR-31](03-requirements.md#fr-31) criteria pass.

<a id="m4-t2"></a>
### M4-T2 Join a verifier node (S)
- [ ] M4-T2.1 Join guide and one command

Acceptance: [FR-5](03-requirements.md#fr-5) passes on a second machine.

<a id="m4-t3"></a>
### M4-T3 Validator membership (S)
- [ ] M4-T3.1 Scripts and guide for add and remove votes
- [ ] M4-T3.2 Publish seat holders and blocs; verifier check against the chain

Acceptance: [FR-4](03-requirements.md#fr-4) and [FR-30](03-requirements.md#fr-30) pass.

<a id="m4-t4"></a>
### M4-T4 Multi-machine network and hardening (M)
- [ ] M4-T4.1 Private network between machines, RPC restrictions, volumes
- [ ] M4-T4.2 Outage drills

Acceptance: [NFR-3](03-requirements.md#nfr-3), [NFR-9](03-requirements.md#nfr-9), [NFR-12](03-requirements.md#nfr-12) pass.

## Milestone M5: Prove it and explain it

Goal: the claims and limits are demonstrated.
Done when: the attack suite and load run pass and the threat model is published.
Depends on: M2 to M4.
Covers: FR-24 to 29, NFR-4, 5, 7, 11, 13, UP-1, 8, 12, 13.

<a id="m5-t1"></a>
### M5-T1 Attack suite (M)
- [ ] M5-T1.1 Multi-station simulator with network cuts and tamper options
- [ ] M5-T1.2 All scenarios with a report

Acceptance: [FR-25](03-requirements.md#fr-25), [FR-26](03-requirements.md#fr-26) pass.

<a id="m5-t2"></a>
### M5-T2 Parallel testing (S)
- [ ] M5-T2.1 Random device pick, test election, comparison

Acceptance: [FR-27](03-requirements.md#fr-27) passes.

<a id="m5-t3"></a>
### M5-T3 Load run (M)
- [ ] M5-T3.1 100 stations, record hardware, timings and gas

Acceptance: [NFR-4](03-requirements.md#nfr-4), [NFR-5](03-requirements.md#nfr-5), [NFR-7](03-requirements.md#nfr-7) pass or the gap is written down.

<a id="m5-t4"></a>
### M5-T4 Threat model, README and write-up (M)
- [ ] M5-T4.1 Threat model, including the case against blockchain voting
- [ ] M5-T4.2 Quick start, clean-machine check, mock-data review

Acceptance: [FR-29](03-requirements.md#fr-29), [NFR-11](03-requirements.md#nfr-11), [NFR-13](03-requirements.md#nfr-13) pass.

<a id="m5-t5"></a>
### M5-T5 Optional: challenge and results view (M)
- [ ] M5-T5.1 Cast or challenge (FR-28)
- [ ] M5-T5.2 Results view in the Verify section (FR-24)

Acceptance: [FR-24](03-requirements.md#fr-24), [FR-28](03-requirements.md#fr-28) criteria pass.
