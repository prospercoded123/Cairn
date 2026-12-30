# Tech Stack and Tools

Approved by user: **yes, 2026-12-28** (DR-1 to DR-4)

## Core stack

| Layer | Choice | Why | Alternatives considered |
|---|---|---|---|
| Chain | Hyperledger Besu, QBFT, free gas, in Docker | Immediate finality, permissioned validators, built-in validator voting | CometBFT, plain Anvil ([DR-1](#dr-1)) |
| Ballot crypto | Exponential ElGamal on BN254, t-of-n trustee key, encrypted tallying, zero-knowledge validity proofs checked on chain | Individual ballots are never decrypted | Shuffled batches, mixnet ([DR-2](#dr-2)) |
| Voter credential | A signing key in the QR code on the voter's card, released through a simulated BVAS check | One card per registered voter, no spare tokens, no self-reported count | Drawn ballot cards, BVAS-made passes ([DR-5](#dr-5)) |
| Application shape | Two static web apps (station and console) that talk to nodes directly, plus scripts for setup and testing. No application server, no database | A server in the middle would be the custodian the project is trying to remove | NestJS relay API ([DR-4](#dr-4)) |
| Contracts | Solidity, Foundry | Fast tests and fuzzing | Hardhat |
| Language and tooling | TypeScript, pnpm workspace, viem | One language across apps, simulator and tools | ethers |
| Station and console apps | React and Vite | Static, no server needed | Next.js (server features unused) |
| QR scanning | @zxing/browser, with a typed code fallback | The browser barcode API is not dependable on desktop Windows | BarcodeDetector |
| Curve library | @noble/curves | Includes BN254 and has had several audits | Hand-written curve code |
| Tests | Vitest, Foundry tests, Playwright | | |

## External services and integrations

Everything runs locally. No paid service is required.

| Component | Purpose | Price (checked 2026-12-28) | Limits and caveats | Source |
|---|---|---|---|---|
| Besu 26.12.1 (latest release) | Chain nodes | Free, open source | 2026 releases fixed several QBFT denial-of-service flaws, so pin a version and update deliberately | [releases](https://github.com/besu-eth/besu/releases), [QBFT docs](https://docs.besu-eth.org/private-networks/how-to/configure/consensus/qbft), [advisory](https://github.com/besu-eth/besu/security/advisories/GHSA-g5j7-4r2x-rx9j) |
| Foundry 1.x | Build and test contracts | Free | Not installed yet; Windows install is supported | [install](https://getfoundry.sh/introduction/installation) |
| viem 2.58 | Chain client | Free, MIT | | npm |
| @noble/curves 2.5 | BN254 point arithmetic | Free, MIT | BN254 gives about 100 bits of security, below the usual 128 | [noble-curves](https://github.com/paulmillr/noble-curves) |
| BN254 precompiles | Cheap proof checks on chain | 150 gas add, 6,000 gas multiply | Same curve caveat | [EIP-1108](https://eips.ethereum.org/EIPS/eip-1108) |
| OpenZeppelin Contracts 5.6 | Merkle proof verification | Free, MIT | Its RSA library checks PKCS1 v1.5 only | [docs](https://docs.openzeppelin.com/contracts/5.x/api/utils/cryptography) |
| GitHub and GitHub Actions | Repository and CI | Free for a public repository (unverified, [A-9](06-assumptions-risks-questions.md#a-9)) | | |
| Tailscale (M4, optional) | Private network between volunteer machines | Free Personal plan: 6 users | Non-commercial use only; confirm on the pricing page | [pricing](https://tailscale.com/pricing?plan=personal) |

## Decision records

All are **accepted** (2026-12-28) unless marked superseded.

<a id="dr-1"></a>
### DR-1: Chain and consensus

**Context.** Several identified parties must order ballots with no single party able to rewrite them.

**Options.**
1. Besu with QBFT: finality with no forks, needs at least four validators, 4 to 5 tolerate one failure, 6 to 8 tolerate two ([Besu](https://docs.besu-eth.org/private-networks/concepts/poa)). Mature EVM tooling.
2. CometBFT with a custom application in Go: more control and more to learn, far more to build.
3. Anvil only: fastest, but a single process, so it proves nothing about shared custody.

**Decision (accepted).** Option 1. Contract tests still run on Foundry's local chain.

**Consequences.** Java-based nodes in Docker (memory use on one machine to be measured). Validator membership uses QBFT's block-header voting.

<a id="dr-2"></a>
### DR-2: How ballots stay secret

**Context.** You chose threshold encryption. The notes suggested encrypting, posting in shuffled batches, and revealing after close.

**Options.**
1. **Encrypted tallying.** Each ballot is a vector of exponential ElGamal ciphertexts, one per candidate. The contract adds ciphertexts per station. Trustees decrypt only the station totals. A proof shows each entry is 0 or 1 and the entries sum to 1.
2. Shuffled batches then decrypt each ballot: simpler maths, but every ballot is decrypted, and ordering leaks depend on an honest batcher.
3. Mixnet: keeps individual ballots and unlinks them, but needs shuffle proofs.

**Decision (accepted).** Option 1, which follows the approach ElectionGuard uses ([IACR](https://eprint.iacr.org/2024/955.pdf)). It replaces the "shuffled batches" idea in the notes.

**Consequences.**
- Watching the order of voters reveals nothing about choices, with no batching.
- Proofs must be checked, or one bad device could add 1,000 votes in one ciphertext. Checking on chain costs an estimated 300,000 to 400,000 gas per ballot with four candidates ([A-3](06-assumptions-risks-questions.md#a-3), to be measured in M2).
- Key generation is a small distributed protocol (Feldman verifiable secret sharing) that we implement ourselves. I found no audited TypeScript library for it ([A-4](06-assumptions-risks-questions.md#a-4)).
- A threshold of trustees could still decrypt individual ballots if they collude.

<a id="dr-3"></a>
### DR-3: One person, one vote without naming the voter (superseded by [DR-5](#dr-5))

**Context.** Each accredited voter needs one ballot, and the chain must not link it to them.

**Options.**
1. **Token cards.** Before election day, each station's random tokens are printed and sealed, and the Merkle root is committed on chain. An accredited voter draws one card from a box, the device scans it, and the contract checks the proof and marks it used.
2. Blind RSA signatures ([RFC 9474](https://www.rfc-editor.org/rfc/rfc9474.html), [blindrsa-ts](https://github.com/cloudflare/blindrsa-ts)): cryptographic unlinkability, but the standard uses PSS padding and OpenZeppelin verifies only PKCS1 v1.5, so we would write our own on-chain verifier.
3. Semaphore-style zero-knowledge membership: strongest, much more to build.

**Decision (accepted).** Option 1, with option 2 as a later stretch.

**Consequences.** Unlinkability rests on a physical draw, not maths. Whoever prints the cards could use spare tokens, limited by the device signature and the close-time count check. A voter could note their card number and show they voted, though not how.

<a id="dr-4"></a>
### DR-4: No application server or database

**Context.** Apps need to submit and read ballots.

**Options.**
1. Apps talk to a node over JSON-RPC. All shared state is on chain.
2. A NestJS API between apps and chain: familiar, but one more trusted custodian and more code.

**Decision (accepted).** Option 1.

**Consequences.** The device's key signs its own transactions. The only stored data off chain is the device's card list and encrypted key, trustee key shares, and local config. Node RPC must not be exposed to the open internet.

<a id="dr-5"></a>
### DR-5: The voter's card carries the key

**Context.** Drawn ballot cards were tied to no person, so spare cards could be voted, limited only by an officer's count.

**Options.**
1. Each voter card carries its own signing key in a QR code, created at card production. BVAS verifies the person and passes the scanned key to the voting app with its own signed approval. The contract checks both.
2. Drawn ballot cards (DR-3).
3. BVAS creates a one-time pass after each check.

**Decision (accepted).** Option 1.

**Consequences.**
- One vote per registered card. No ballot cards and no accredited count.
- A copied QR code alone is useless, because the contract also needs a BVAS approval.
- The chain records which card voted, as an address. Whoever holds the production list can tell who voted, but not how, unless 3 trustees collude.
- Whoever produces cards could keep key copies. Misusing them also needs a dishonest or stolen BVAS.
- Real PVCs are not used. The project prints mock cards ([A-15](06-assumptions-risks-questions.md#a-15)).

<a id="dr-6"></a>
### DR-6: Who holds validator seats

**Context.** A permissioned chain is only as independent as its seat holders. Proof of stake was considered and set aside, because control would follow money and the parties with most to gain could buy it.

**Decision (accepted).**
- Any registered party may apply for a seat. Some seats go to non-party groups such as observers, universities and civil society.
- No bloc (a party and its allies) holds a third or more of the seats.
- Seats are published and fixed before voting opens.
- Anyone without a seat can still run a verifier.

**Consequences.** At least 4 seats; the demo can grow beyond that ([Q-6](06-assumptions-risks-questions.md#q-6)). Alliances cannot be detected by code, so the bloc limit is a judgement made by governors. No change to contracts or cryptography.

<a id="dr-7"></a>
### DR-7: One web app for governing, decrypting and checking

**Context.** Governors, trustees and verifiers were to use command-line tools.

**Options.**
1. One web app with Govern, Trustee and Verify sections, talking to a node over JSON-RPC.
2. Command-line tools: less to build and fewer places for a key to leak, but harder to learn from and to demo.

**Decision (accepted, 2026-12-30).** Option 1. Card production, the simulator, the attack suite and the health check stay as scripts.

**Consequences.**
- Still no backend. Nodes must accept requests from the app's address.
- Keys are loaded from an encrypted file into the browser and never sent.
- Whoever serves the page can tamper with it, so each person runs it from their own machine and checkers point it at their own node ([UP-20](04-architecture.md#up-20)).
- The logic lives in shared packages, so the simulator can run the same steps without a screen.

## Estimated running cost

| Scale | Setup | Monthly cost |
|---|---|---|
| Development and demo | Four validators and one verifier in Docker on one machine | 0 |
| Volunteer demo (M4) | Spare or friends' machines over Tailscale | 0 |
| Optional, if machines are unavailable | Small virtual servers | Not priced; only if you choose it |

Next: [Requirements](03-requirements.md)
