# Idea 1: station voting devices that record straight to a volunteer-run chain

Proof-of-concept notes for building it yourself. Not a PRD.
Written 2026-12-28. Claims with links are sourced. Everything marked **(proposal)** is my design suggestion, and **(unverified)** means I have not checked it against a source.

---

## 1. The idea in one paragraph

Voting stays in person. A voter is accredited at a polling station, then votes on a station device. The device itself records the vote to a chain, so no officer or agent types or relays the numbers. The chain is run by volunteer computers in clearly separated roles, so no single body, INEC included, holds the only copy or can silently change it. Anyone can run a node, copy the chain and recompute the tally.

## 2. Hypothetical world (the assumptions this PoC makes)

- Voters and volunteers are tech-savvy, and enough people will lend computers as nodes.
- Real-world adoption is not a goal. Law, INEC cooperation and procurement are out of scope.
- Vote buying, coercion and violence are handled by the polling station as today (phones and cameras are barred from cubicles under INEC's 2026 guidelines, per [Punch](https://punchng.com/what-nigerian-law-says-about-taking-photographs-of-ballot-papers/)). The PoC does not claim to solve them.
- The claim is narrow: **once a vote or station result is recorded, nobody can silently alter, delete or hide it, and anyone can verify the tally.**

## 3. Why this target (evidence)

- The best-documented tampering is between the polling unit and the declared result. BBC compared the signed Oyigbo LGA sheet (APC 2,731, LP 22,289) with what was read out (APC 16,630, LP 10,784) ([BBC](https://www.bbc.com/news/65163713)).
- INEC's e-EC8A already types figures into BVAS and blocks upload on a mismatch, but the data sits on INEC's system, the Act doesn't name the form, and the rule for electronic-versus-paper mismatches is undefined ([allAfrica/Premium Times](https://allafrica.com/stories/202611270189.html), [MedCenter](https://medcenter.com.ng/posts/inec-e-ec8a-electronic-result-form-legal-status-explained/)).
- In Osun 2026, E Don Kast says INEC replaced four sheets on election night and kept both versions; the reason for the replacement is not stated ([E Don Kast](https://www.edonkast.com/insights/the-osun-record-one-month-on)). That is the kind of event a record nobody can silently replace is for.
- Result-collation tools already exist (E Don Kast, ootcresults, Dataphyte, Mundx), so Idea 2 would duplicate them. They mostly aggregate INEC's own sheets ([allAfrica](https://allafrica.com/stories/202609300120.html)).

## 4. Roles

| Role | Who | Power |
|---|---|---|
| Validators | A limited, identified set of volunteers: parties, observer groups, universities, tech volunteers | Order and finalise blocks; vote to add or remove validators |
| Verifier nodes | Anyone | Copy and check the chain; no voting power; unlimited |
| Station devices | Registered polling-unit devices | Submit signed, encrypted ballots; they are not nodes |
| Key issuer | A body (or several) that registers device keys | Controls who may submit. Weak spot, see section 9 |
| Registrar / accreditation | Mock registrar plus simulated BVAS | Decides who gets one ballot token |

Rule **(proposal)**: no party or group may control a third of the validators. Open, anonymous validators invite one person running many (a Sybil attack, my reasoning, not sourced).

## 5. Consensus

**Proposed: BFT proof-of-authority, QBFT on Hyperledger Besu.**
Per [Besu's docs](https://docs.besu-eth.org/private-networks/concepts/poa): at least four validators, immediate finality with no forks, 4 to 5 validators tolerate one failure, 6 to 8 tolerate two, block time grows as validators are added, and it suits permissioned groups. Clique is no longer supported in Besu.
That points to a validator set of a few to a few dozen, with everyone else as verifier nodes.

Other option: CometBFT. Its docs say it does BFT state machine replication ([docs](https://docs.cosmos.network/cometbft/latest/docs/README)); I did not retrieve its fault-tolerance or validator details.

Not recommended: proof-of-work or proof-of-stake. They make joining costly; here joining is gated by identity and vouching *(my reasoning)*.

Rule of thumb from background *(unverified)*: BFT chains stay safe while fewer than a third of validators are faulty, and rewriting finalised history needs about two-thirds to collude.

## 6. What a central database would not give

- No admin password that can edit, delete or hide a record, or switch it off.
- Every verifier can recompute totals from its own copy.
- Tampering with history breaks hashes every node holds.
- Seizing or crashing one server does not end the record.

It does **not** give: truth of the input, who gets keys, or voter privacy by itself.

## 7. Voter and device flow (proposal)

```
1  Voter arrives, accredited in person (simulated BVAS check)
2  Registrar side issues ONE ballot token for this station
3  Voter picks a candidate on the device screen
4  Device encrypts the ballot, attaches the token proof, signs with the device key
5  Device queues it (works offline) and sends it to a validator or verifier node
6  Contract checks: device registered, token unused, station quota not exceeded, election open
7  Screen confirms only that a vote was recorded, never which choice. No receipt (decided, section 8)
8  After close: trustees decrypt, contract publishes the tally
9  Anyone re-tallies from their own node; random devices are tested with known mock votes
```

Design choices behind it:

**Ballot secrecy.** Posting each vote in the clear and in order lets anyone who watched the queue match order to choice. Options **(proposal, unverified)**:
- Encrypt to an election key split among trustees (threshold decryption), post in shuffled batches, reveal after close. My leading choice for the PoC.
- Commit then reveal: simpler, but needs voters to come back.
- Shuffle through a mixnet: strong but heavy.
- Zero-knowledge membership proofs: needs more build time.

**One person, one vote without linking identity to ballot.** Issue a per-voter token that proves eligibility without naming the voter, for example a blind-signed token or a nullifier-based proof *(unverified; verify the exact scheme before building)*. Keep voter identity off the chain.

**Overvoting rule enforced by code.** Each station has a quota equal to its accredited count, and the contract rejects ballots beyond it. This mirrors the existing rule that a unit's result is cancelled when votes exceed accredited voters ([NDI/IRI](https://www.ndi.org/sites/default/files/IRI_NDI%20Final%20Report_2023%20Nigeria%20IEOM.pdf)).

**Election window.** Open and close enforced by the contract against block time, not device clocks.

## 8. Device trust (the hardest part)

The chain keeps whatever the device writes. If a device is tampered with, it can record a different choice than the voter pressed, and the chain will faithfully keep it.

Mitigations to build and test:
- **Decision (2026-12-28): the voter gets no record of their choice**, to deny vote buyers any proof. The cost: a tampered device can record a different choice and the voter cannot notice. The US National Academies recommend against machines without a voter-verifiable printout ([report](https://www.nationalacademies.org/news/2018/09/securing-the-vote-new-report)).
- **Parallel testing in place of receipts (proposal).** Set aside randomly chosen devices on election day, cast known mock votes before witnesses and compare the totals. Brazil does a filmed version, per [Wikipedia](https://en.wikipedia.org/wiki/Electronic_voting_in_Brazil) (partly uncited). It samples devices, so it cannot prove every device is honest, and malware that detects a test could behave *(reasoning)*.
- **Open source and reproducible builds** so many parties can check that the device runs the published code *(proposal)*.
- **Public attack testing.** Brazil runs "Public Safety Tests" where citizens inspect and attack machines, plus a filmed parallel-voting audit on randomly chosen machines, per a Wikipedia article that is partly marked as needing citations ([Wikipedia](https://en.wikipedia.org/wiki/Electronic_voting_in_Brazil)).
- **Hardware-backed keys.** Android key attestation lets a verifier confirm a key lives in secure hardware, as long as the check runs off the device being attested; whether it reports biometric binding was not confirmed ([Android docs](https://developer.android.com/privacy-and-security/security-key-attestation)).
- **Cast-or-challenge style checks:** the voter can ask the device to prove it encrypted their actual choice, without revealing it afterwards *(background, unverified; check the Benaloh challenge literature)*.
- **Independent implementations:** two or more teams build the device software, and results are compared in testing *(proposal)*.

## 9. Keys and who controls them

- If one body issues device keys, you have rebuilt a central intermediary.
- **Proposal:** device keys registered through multi-party approval (a multisig among validators, parties and observers). Keys can be revoked the same way if a device is compromised.
- Per-device sequence numbers and a hash chain of each device's log, so missing or replayed ballots are detectable.
- Device manufacturer tags, so a bad hardware batch can be removed from the allowed list. Vitalik suggests this for iris scanners ([post](https://www.binance.com/en/square/post/854705)).

## 10. Offline and failure handling

BVAS had transmission problems in 2023 ([NDI/IRI](https://www.ndi.org/sites/default/files/IRI_NDI%20Final%20Report_2023%20Nigeria%20IEOM.pdf)), so:
- Devices store signed encrypted ballots and sync later, with a per-device counter.
- At close, each device publishes a final count and log hash. The contract compares it with what it received.
- Device failure falls back to paper at that station, then reconciles manually.

## 11. Smart contract sketch (proposal)

State: election parameters (open/close, candidates, encryption public key), registered devices, station quotas, used-token set, ballot list, tally.
Calls: `registerDevice`, `revokeDevice`, `castBallot(token, ciphertext, deviceSig)`, `closeElection`, `publishTally(proofOrKeyShares)`, `reportStationCount`.
Rejects: unregistered device, reused token, over-quota, outside window.

## 12. What to simulate

- 50 to 100 stations with a few hundred voters each, and volunteer validators on separate machines.
- Attack scenarios:

| Attack | Expected result |
|---|---|
| Tampered device records the wrong choice | Not caught by the chain or the voter; may be caught by parallel testing |
| Stolen device key | Votes under that key flagged; key revoked by multisig |
| Double vote with a reused token | Rejected by contract |
| Overvoting at a station | Rejected beyond quota |
| Minority of validators misbehaves | Chain keeps finalising while under the fault limit |
| Validators collude past the limit | Not stopped; document it |
| Network cut mid-election | Offline queue syncs later; counts reconcile |
| Observer queue-watching | Order leaks nothing when ballots are encrypted and batched |

- Measure: ballots per second, time to finality, verifier re-tally time.

## 13. Suggested milestones

1. **Thin slice:** local 4-validator QBFT network, election contract, one simulated station casting from a mock voter list. Double votes and overvotes rejected. A verifier script on a separate node reproduces the tally. Ballots are in the clear at this stage (known secrecy gap).
2. **Secrecy:** encrypted ballots, batching, trustee decryption after close.
3. **Device testing:** parallel-testing scenario with a tampered device.
4. **Volunteer governance:** real multi-machine join, a validator add/remove vote, device-key multisig.
5. **Attack suite and demo:** run section 12, produce a threat-model page that lists what is stopped and what is not.

## 14. Suggested stack (proposal, not approved)

Hyperledger Besu (QBFT), Solidity with Foundry, TypeScript, a web-based station app (device keys simulated first, WebAuthn or hardware keystore later), Docker for local validators.

## 15. What this solves, what it only helps, what it does not (say it in the pitch)

| Problem | Verdict | Why |
|---|---|---|
| Altering a result after it is recorded (collation tampering) | **Solves** | Records go straight from the device to a chain many parties hold; totals are recomputed by anyone. Targets the Oyigbo-style case ([BBC](https://www.bbc.com/news/65163713)) |
| Silent replacement or loss of a result | **Solves** | Nobody can replace or delete a recorded ballot; compare E Don Kast's replaced-sheet case ([E Don Kast](https://www.edonkast.com/insights/the-osun-record-one-month-on)) |
| One custodian (INEC) controls the record | **Solves** | Validators and verifiers are independent volunteers |
| Typing and transcription errors | **Solves** | Nobody types numbers |
| Overvoting at a station | **Solves, if the accredited count is honest** | Contract enforces a quota, but the quota comes from accreditation |
| "See and buy" post-payment proof | **Solves, by accepted trade-off** | No ballot paper and no on-screen choice to show ([ACCORD](https://www.accord.org.za/conflict-trends/practice-and-perils-of-vote-buying-in-nigerias-recent-elections/) says the method depends on such evidence). Phones stay barred from cubicles |
| Buying a PVC and sending someone else | **Mostly already covered** | BVAS already checks fingerprint or face. Face matching adds little, and BVAS thumbprint recognition sometimes failed in 2023 ([NDI/IRI](https://www.ndi.org/sites/default/files/IRI_NDI%20Final%20Report_2023%20Nigeria%20IEOM.pdf)) |
| Pre-payment ("vote for us, here is cash") | **May discourage, does not stop** | Buyers can't check the vote, so paying is a bigger gamble *(hypothesis)*. But a study in rural Paraguay found vote buying persists under a secret ballot partly because people feel obliged to repay, and brokers target those people ([Finan and Schechter](https://users.ssc.wisc.edu/~lschechter/votebuying.pdf)) |
| Voter checking their vote was recorded correctly | **Given up on purpose** | Traded for receipt-freeness ([IACR 2024](https://eprint.iacr.org/2024/1167.pdf) describes the tension) |
| Fake or padded register entries | **Does not solve** | A matching face on a fake identity passes. Yiaga reports duplicates and suspected AI-generated photos; INEC says some came from its own staff ([Channels](https://www.channelstv.com/2026/12/22/yiaga-africa-faults-inec-over-voter-register-irregularities-seeks-independent-audit/), [Arise](https://www.arise.tv/inec-e-ec8a-will-protect-polling-unit-results-prevent-substitution/)) |
| Pressure and violence at or near the station | **Does not solve** | NDI/IRI counted 586 incidents and 348 fatalities in the 2023 cycle |
| Compromised device or software | **Only through testing** | Chain keeps what the device writes |
| Who gets device keys | **Open design problem** | One issuer recreates a central intermediary |
| Face-match failures | **Creates a new problem** | A human override fallback is itself an opening for fraud *(reasoning)* |
| Trust, for tech-savvy participants | **Solves for the record** | They can run a verifier node, recompute the tally and read the open-source code. It does not prove a station device runs that code, or that the register is clean |

### Not solved (details)

- Vote buying, coercion and violence. Yiaga found Osun's counts matched polling-unit votes while still flagging vote buying ([Arise](https://www.arise.tv/yiaga-africa-osun-results-match-polling-unit-votes-but-vote-buying-raises-concerns/)). Accurate counts do not prove free choices.
- The voter register. Yiaga reports duplicates, suspected AI-generated photos and unexplained changes in unit populations; INEC says some AI images came from its own staff ([Channels](https://www.channelstv.com/2026/12/22/yiaga-africa-faults-inec-over-voter-register-irregularities-seeks-independent-audit/), [Arise](https://www.arise.tv/inec-e-ec8a-will-protect-polling-unit-results-prevent-substitution/)).
- Colluding validators beyond the fault limit.
- Compromised devices, except through testing.
- Legal status: the Electoral Act 2026 requires BVAS and electronic transmission, keeps paper EC8A primary, and does not address electronic casting ([Nigerian Lawyer](https://thenigerialawyer.com/leveraging-technology-for-electoral-credibility-in-nigeria-a-critical-appraisal-of-the-electoral-act-2026/)).

## 16. Rejected options (short)

- Phone voting from home: unsupervised voting can't be made fully coercion-proof in the research models ([IACR 2024](https://eprint.iacr.org/2024/1167.pdf)); screenshot blocking has stated limits ([Android docs](https://developer.android.com/security/fraud-prevention/activities)).
- Idea 2 (collation of agent and citizen submissions): already covered by existing platforms.
- Face or fingerprint matching on chain: research prototypes exist (BioZero) but report no false accept or reject rates and assume an honest sensor ([paper](https://arxiv.org/html/2409.17509v1)).
- Anon Aadhaar and Rarimo-style credential proofs: need government-issued signed credentials; Anon Aadhaar had a published linking attack ([write-up](https://y5yash.github.io/posts/Deanonymization-and-impersonation-attacks-on-AnonAadhaar)).

## 17. Open questions for you

1. Ballot secrecy approach: threshold encryption with batching, or something else?
2. Who plays the trustees and key issuers in the demo, and how many?
3. Will the PoC include a real hardware key (phone secure element) or only simulated keys at first?
4. How many real volunteer machines do you want for the demo?
5. Do you want a public dashboard for the verifier view, or only a command-line tool?
