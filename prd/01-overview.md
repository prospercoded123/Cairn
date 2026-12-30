# Overview

Status: Draft | Owner: project author | Last updated: 2026-12-28

Source notes: [idea-1-station-voting-poc.md](../idea-1-station-voting-poc.md). Name "Cairn" is the working project name.

## Problem and opportunity

In Nigeria, the best-documented tampering happens between the polling unit and the declared result. BBC compared a signed local government collation sheet (APC 2,731, LP 22,289) with the figures read out (APC 16,630, LP 10,784) ([BBC](https://www.bbc.com/news/65163713)). The Electoral Act 2026 requires BVAS accreditation and electronic transmission of results, keeps paper as the fallback, and does not provide for electronic voting ([Vanguard](https://www.vanguardngr.com/2026/03/the-electoral-act-2026-promise-progress-and-persistent-challenges/amp/), [Nigerian Lawyer](https://thenigerialawyer.com/leveraging-technology-for-electoral-credibility-in-nigeria-a-critical-appraisal-of-the-electoral-act-2026/)). The electronic record still sits on one custodian's system.

Cairn asks a narrow question: **if station devices record ballots straight to a chain that many independent parties hold, can anyone verify the tally while nobody can read a single ballot?**

The claim it tries to prove: once a ballot is recorded, nobody can silently alter, delete or hide it, and anyone can verify the tally.

## Target audience

This is a learning project with no external users and no deadline. The segments below are roles the software plays in simulation, not a market.

| Segment | Pain | Current workaround | Evidence |
|---|---|---|---|
| The builder | Wants working knowledge of BFT chains, threshold encryption and zero-knowledge proofs | Reading, without a system to test ideas in | Project intake |
| Voter (simulated) | Must trust that the station result is the one collated | Paper EC8A, result portal | [BBC](https://www.bbc.com/news/65163713) |
| Party or observer (simulated) | Cannot independently recompute a result from data they hold | Agents collect signed sheets, collation tools aggregate them | [allAfrica](https://allafrica.com/stories/202609300120.html) |
| Volunteer node operator (simulated) | No way to hold and check a copy of the record | None | Source notes |

## Market and competitors

Cairn does not compete for users. These are the systems to learn from.

| System | What it does well | Gap for this question | Cost | Source |
|---|---|---|---|---|
| Paper ballots, BVAS, result portal (status quo) | Voter-marked paper evidence | One custodian; collation can be altered | Public | [Nigerian Lawyer](https://thenigerialawyer.com/leveraging-technology-for-electoral-credibility-in-nigeria-a-critical-appraisal-of-the-electoral-act-2026/) |
| ElectionGuard | Threshold ElGamal with encrypted tallying, used in US public elections | Toolkit beside existing equipment, not a shared ledger. Its C++ core only encrypts | Open source | [IACR](https://eprint.iacr.org/2024/955.pdf), [core2](https://github.com/Election-Tech-Initiative/electionguard-core2) |
| Belenios, Helios | Mature end-to-end verifiable online voting | Remote voting, one election server; Helios is not receipt-free | Open source | [arXiv 2602.12398](https://arxiv.org/pdf/2602.12398), [arXiv 2111.04210](https://arxiv.org/pdf/2111.04210) |
| Vocdoni DAVINCI | Chain-based, zero-knowledge verified voting | Remote voting; its contracts are marked not for production | Open source | [contracts](https://github.com/vocdoni/davinci-contracts) |
| Voatz (cautionary) | Shipped a blockchain voting app | MIT researchers reported flaws that could alter or expose votes; Voatz disputed them | Commercial | [MIT News](https://news.mit.edu/2020/voting-voatz-app-hack-issues-0213) |
| Agora, Sierra Leone 2018 (cautionary) | Publicity | Was an observer's own tally, not the election system | Commercial | [TechCrunch](https://techcrunch.com/2018/03/19/sierra-leone-government-denies-the-role-of-blockchain-in-its-recent-election/) |

**The strongest argument against this whole idea** is Park, Specter, Narula and Rivest, ["Going from bad to worse"](https://dspace.mit.edu/handle/1721.1/143858): blockchain voting does not fix the risks of electronic voting, can add new ones, and risks undetectable large-scale failure. Cairn has no voter-verifiable paper, so their concern applies fully. The README and demo must say so.

## Positioning and ship plan

Cairn is a lab, not a product. Its value is an honest, runnable answer to "what does a chain fix, and what does it not?"

**MVP:** four validators on one machine, one election contract, one simulated station, encrypted ballots with validity proofs, double and over-voting rejected, and a verifier that reproduces the tally from its own node. It is built in two steps, [M1 then M2](05-delivery-plan.md).

**Release path:** a public repository with a one-command local run, a threat model listing what is stopped and what is not, and a short write-up.

## Groundwork

- **Legal:** none for a simulation with mock voters and fictional candidates. No real voter data, no real party names, no INEC branding. A real election would be unlawful to run this way and is out of scope.
- **Accounts:** a GitHub account. Nothing else is needed for a local run.
- **Data:** generated mock voters and candidates only.
- **Tooling:** Node 26, pnpm 12 and Docker are installed. Foundry is not, and installs on Windows through foundryup ([docs](https://getfoundry.sh/introduction/installation)).
- **Security honesty:** the cryptography is hand-built for learning and unaudited. The repository must say it must not be used for a real vote.

## Goals, non-goals, success metrics

**Goals**
1. A simulated election runs end to end and any node operator reproduces the tally.
2. No individual ballot is decrypted at any point in normal operation.
3. Every attack in the suite ends with its documented result, including the attacks Cairn does not stop.
4. The builder can explain each security property and its limit from the threat model.

**Non-goals**
- Real elections, real voters, legal compliance, INEC cooperation, procurement
- Stopping vote buying, coercion, violence, or a padded voter register
- A voter receipt or any way for a voter to verify their own choice (decided in the source notes)
- Proof that a device runs the published code (only parallel testing samples it)
- Hardware-backed keys, a native mobile app, biometrics, remote voting
- Public or token-based chains, proof-of-work, proof-of-stake
- Offline voting in this version ([Phase 2](03-requirements.md#phase-2))

| Metric | Baseline | Target | Timeframe | How measured |
|---|---|---|---|---|
| **Primary:** verifier tally equals the simulator's known ground truth | None | 100% of runs | From M2 | Automated end-to-end test |
| Attack scenarios with their documented outcome | 0 | All | M5 | Attack suite |
| Simulated load completed | 0 | 100 stations, 30,000 ballots | M5 | Load run |
| Guardrail: individual ballots decrypted by the trustee tool | 0 | 0 | Always | The tool accepts only station aggregates; test |
| Guardrail: names, voter numbers or biometrics on chain | 0 | 0 | Always | Schema review and test |

Next: [Tech Stack and Tools](02-tech-stack.md)
