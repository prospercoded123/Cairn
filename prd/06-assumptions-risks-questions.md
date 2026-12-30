# Assumptions, Risks, Open Questions

## Assumption ledger

| ID | Assumption | Status | Evidence | Date checked |
|---|---|---|---|---|
| <a id="a-1"></a>A-1 | Besu supports QBFT on a free gas private network and is maintained | Verified | [releases](https://github.com/besu-eth/besu/releases), [QBFT](https://docs.besu-eth.org/private-networks/how-to/configure/consensus/qbft), [free gas](https://besu.hyperledger.org/private-networks/how-to/configure/free-gas/) | 2026-12-28 |
| <a id="a-2"></a>A-2 | BN254 add and multiply are cheap precompiles | Verified | [EIP-1108](https://eips.ethereum.org/EIPS/eip-1108) | 2026-12-28 |
| <a id="a-3"></a>A-3 | A four-candidate ballot costs 300k to 400k gas and 30,000 ballots fit in minutes of block space | Unverified | My estimate from precompile prices; measure in M2 | |
| <a id="a-4"></a>A-4 | No audited TypeScript DKG library fits | Unverified | One search found [vsslib](https://github.com/fmerg/vsslib), which says it needs an audit | 2026-12-28 |
| <a id="a-5"></a>A-5 | The common Solidity RSA library does not verify PSS | Verified | [OpenZeppelin](https://docs.openzeppelin.com/contracts/5.x/api/utils/cryptography) | 2026-12-28 |
| <a id="a-6"></a>A-6 | Foundry installs natively on Windows | Verified | [docs](https://getfoundry.sh/introduction/installation) | 2026-12-28 |
| <a id="a-7"></a>A-7 | The Electoral Act 2026 does not provide for electronic voting | Verified (secondary sources) | [Nigerian Lawyer](https://thenigerialawyer.com/leveraging-technology-for-electoral-credibility-in-nigeria-a-critical-appraisal-of-the-electoral-act-2026/) | 2026-12-28 |
| <a id="a-8"></a>A-8 | Five trustees with a threshold of three suits the simulation | Unverified | Proposal; [Q-2](#q-2) | |
| <a id="a-9"></a>A-9 | GitHub Actions is free for a public repository | Unverified | Not checked | |
| <a id="a-10"></a>A-10 | Retired: browser storage for the offline queue ([Phase 2](03-requirements.md#phase-2)) | Retired | | |
| <a id="a-11"></a>A-11 | The browser barcode API cannot be relied on for desktop Windows | Verified (partial data) | [caniuse](https://caniuse.com/mdn-api_barcodedetector) | 2026-12-28 |
| <a id="a-12"></a>A-12 | The latest tool versions (Node 26, TypeScript 7, Vite 8) work together | Unverified | Versions checked on npm only; prove in M1-T1 | |
| <a id="a-13"></a>A-13 | Web Crypto and camera access work when the station app is served from localhost | Unverified | Not checked; prove in M3-T1 | |
| <a id="a-14"></a>A-14 | WCAG 2.2 AA is the right accessibility bar | Unverified | Current status of the standard not checked | |
| <a id="a-15"></a>A-15 | A real voter card could hold this key and BVAS could pass it on | Unverified | Today BVAS [scans a code or takes voter number digits, then checks face or fingerprint](https://www.medianigeria.com/how-inec-bvas-works-nigeria-2023-election/); the project uses mock cards | 2026-12-28 |
| <a id="a-16"></a>A-16 | A browser can re-check 30,000 ballots within 30 minutes (NFR-7) | Unverified | Not measured; prove in M2-T6 | |

## Risk register

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|
| <a id="r-1"></a>R-1 | Hand-built cryptography is subtly wrong | High | High | Test vectors, negative tests, cross-check of contract and TypeScript verifiers, "do not use for real votes" notice | Author |
| <a id="r-2"></a>R-2 | A tampered device records a different choice and nobody can tell | High (by design) | High | Parallel testing; state it plainly | Author |
| <a id="r-3"></a>R-3 | The zero-knowledge work stalls the project | Medium | Medium | Gas and proof spike first in M2 | Author |
| <a id="r-4"></a>R-4 | Retired: offline queue loss ([Phase 2](03-requirements.md#phase-2)) | | | | |
| <a id="r-5"></a>R-5 | A Besu flaw stalls consensus | Medium | Medium | Pin and update deliberately, private network | Author |
| <a id="r-6"></a>R-6 | Three trustees collude and decrypt individual ballots | Low in simulation | High | Separate holders; documented | Author |
| <a id="r-7"></a>R-7 | Card producer keeps key copies and works with a dishonest BVAS | Low | High | BVAS approval required, public ballots, revocation, documented | Author |
| <a id="r-8"></a>R-8 | On-chain proof cost makes the scale target unreachable | Medium | Medium | Spike in M2-T1 | Author |
| <a id="r-9"></a>R-9 | A tampered console page or compromised machine leaks a key | Low in simulation | High | Run from own build, own node, encrypted key files | Author |

## Open questions

| ID | Question | Why it matters | Owner | Needed by |
|---|---|---|---|---|
| <a id="q-2"></a>Q-2 | How many trustees and key issuers in the demo? Proposed: 5 trustees, threshold 3 | Key setup and governance | Author | M2 |
| <a id="q-3"></a>Q-3 | How many real machines for the volunteer demo? Proposed: 2 to 3 | M4 scope | Author | M4 |
| <a id="q-6"></a>Q-6 | How many validator seats in the demo, and which simulated groups hold them? Proposed: 7 | Sets the failure limit and machine load | Author | M4 |

## Sources

Linked beside each claim above and in [Overview](01-overview.md) and [Tech Stack](02-tech-stack.md). Claims carried over from the source notes (allAfrica, Besu concepts page) were not rechecked.
