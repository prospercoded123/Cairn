# Cairn: the concepts and decisions, explained

Read sections 1 to 3 in order. Each builds on the one before.

## The whole system in five sentences

1. A voter is checked by a simulated BVAS, which scans the voter card, and then votes on a screen.
2. The device locks the vote so nobody can read it, and attaches evidence that it is a legal vote.
3. It sends this to a shared record that several independent parties each keep a copy of.
4. The locked votes are added together while still locked.
5. Three of five keyholders unlock only each station's total, and anyone can check the sums.

---

## 1. Blockchain concepts

**Hash.** A short fingerprint of any data. The same data always gives the same fingerprint, changing one character gives a completely different one, and you can't work backwards to the data.

**Blockchain.** A list of records grouped into **blocks**, where each block contains the hash of the one before it. Edit an old record and its hash changes, so every later block no longer matches. This makes tampering *visible*. It doesn't by itself make it impossible.

**Node.** A computer running the blockchain software and holding a copy. Cairn has two kinds:
- **Validator:** helps decide which block comes next. We run 4.
- **Verifier:** only copies and checks. Anyone can run one.

**Digital signature, private and public key.** A private key is a secret number you keep. The matching public key is shared. Signing with the private key lets anyone confirm, using the public key, that *you* sent this and nothing changed. Each station device has its own key, so the chain knows which device sent a ballot.

**Transaction.** A signed request to change something on the chain. Casting a ballot is one transaction.

**Consensus.** The rule by which nodes agree on the next block when some might be broken or dishonest.

**BFT (Byzantine fault tolerant).** A kind of consensus that stays correct even if some participants lie, as long as fewer than a third do. With 4 validators, 1 can misbehave, and 3 must sign each block.

**Finality.** The point after which a block can't be undone. Bitcoin's finality is gradual ("wait a few more blocks"). Ours is immediate.

**Permissioned / proof of authority.** Only known, approved parties can be validators. The alternatives let strangers join by spending electricity (**proof of work**) or locking up money (**proof of stake**). We know who our validators are, so we need neither, and there is no coin.

**QBFT.** The specific BFT consensus we use.

**Smart contract.** A program stored on the chain. Every node runs it and must get the same answer. Ours holds the voting rules: registered device, BVAS approval, unused registered card, inside voting hours. No administrator can override it.

**Solidity** is the language those programs are written in. The **EVM** (Ethereum Virtual Machine) is the engine that runs them. Using the EVM doesn't mean using Ethereum's public network; ours is private.

**Gas.** A measure of how much computing a transaction uses. On public chains you pay money for it. Ours has a price of zero, but each block still has a gas limit, so expensive checks limit how many ballots fit.

**Genesis file.** The settings for block number zero: who the first validators are and how the network behaves. Every node needs the same one.

---

## 2. Privacy concepts

The problem: everyone can read the chain, so how can votes be secret *and* checkable?

**Encryption with a public key.** Anyone can lock a message with the public key. Only the private key opens it.

**ElGamal and homomorphic encryption.** *Homomorphic* means you can do arithmetic on locked data without unlocking it. With ElGamal, set up the way we use it, adding two locked votes gives a locked total:

```
locked(1) + locked(0) + locked(1) = locked(2)
```

A ballot is one locked number per candidate: 1 for your choice, 0 for the others. Add all ballots candidate by candidate and unlock only the totals. No single ballot is ever opened. Locking the same vote twice looks different each time, because fresh randomness goes in.

**Zero-knowledge proof.** Evidence that a statement is true without revealing the underlying secret. Without it, a bad device could lock the number 1,000 and nobody would see. Our proof says: "each of these locked numbers is 0 or 1, and together they add to 1", without saying which is the 1.

**Threshold decryption.** The unlocking key is split among 5 **trustees** so that any 3 can unlock and 2 cannot. The idea underneath (**Shamir secret sharing**): three points fix one parabola, two points don't. Each trustee holds one point.

**Distributed key generation.** The trustees create the key together so the whole private key never exists anywhere. **Feldman verifiable secret sharing** is the version we use: each trustee can check that the piece they were sent is genuine.

**Elliptic curve (BN254).** The type of mathematics used for the locking. You can treat it as a system where multiplying is easy and reversing it is practically impossible. BN254 is one particular curve. We use it because the EVM has built-in shortcuts for it (**precompiles**) that make proof checks cheap. The cost is that it is weaker than current best practice (about 100 bits against the usual 128), which is fine for learning and not for a real election.

**Merkle tree.** A way to fingerprint a whole list with one hash. You hash items in pairs, then hash the results in pairs, until one remains (the **root**). To show an item is in a list of 500, you supply about 9 hashes instead of the whole list. We publish the root of each station's register of cards before voting, so nobody can invent a card later.

**Blind signature** (the option we did not take). An authority signs your token without seeing it, like signing through carbon paper inside a sealed envelope.

---

## 3. One vote, end to end

| Step | What happens | Concept |
|---|---|---|
| Before the day | Voter cards are produced with a key each; trustees create the election key; register roots are published | Distributed key generation, Merkle tree |
| 1 | BVAS checks face or fingerprint, scans the card and signs an approval | Digital signature |
| 2 | Device checks the card is registered and unused | Merkle proof |
| 3 | Voter chooses; device locks the choice | ElGamal |
| 4 | Device proves the ballot is legal | Zero-knowledge proof |
| 5 | Device signs, sends and waits for confirmation | Digital signature, transaction |
| 6 | Contract checks the rules and adds it to the station total | Smart contract, homomorphic addition |
| 7 | Validators finalise the block | QBFT |
| 8 | After close, 3 trustees unlock each station total | Threshold decryption |
| 9 | Anyone recomputes everything from their own copy | Verifier node |

---

## 4. The decisions

### Chain: Hyperledger Besu with QBFT

Besu is free, open-source software, written in Java, that runs an Ethereum-style chain you control.

| Option | What it is | Why or why not |
|---|---|---|
| **Besu + QBFT** (chosen) | Private EVM chain | Built-in validator voting, instant finality, widely used Solidity tools |
| CometBFT | A consensus engine; you write the application yourself, usually in Go | Teaches more about internals, far more to build |
| Anvil alone | A one-process practice chain from Foundry | Great for tests, but one owner, so it proves nothing about shared custody |
| Hyperledger Fabric | Another permissioned chain, not EVM-based | I did not evaluate it |
| Public Ethereum | The open network | Fees, and strangers decide ordering |

### Secrecy: add up locked ballots

| Option | How it works | Trade-off |
|---|---|---|
| **Encrypted tallying** (chosen) | Add locked ballots, unlock totals | No ballot opened; needs proofs |
| Shuffled batches | Mix ballots, then unlock each | Simpler; you trust whoever mixes |
| Mixnet | Several parties each shuffle and prove it | Strong and heavy |
| Commit then reveal | Publish a fingerprint now, the vote later | Voters must come back |

### Voter credential: a key on the voter card

| Option | Trade-off |
|---|---|
| **Signing key in the card's QR code, released by BVAS** (chosen) | One vote per real card. The chain shows which card voted, not how |
| Drawn ballot cards | Hides who voted, but spare cards can be misused |
| Blind signatures or Semaphore | Hides who voted and stays tied to a person; much more to build |

### No application server or database

The screen talks straight to a node. A server in the middle would be one more party that could drop or alter ballots, which is what the project tries to remove. The cost: all shared state must live on chain, where it is public and hard to change.

### Tools

These were not part of your approval questions in detail. Most are my defaults, compared only lightly.

| Tool | Its job | Alternative | Why this one |
|---|---|---|---|
| **Foundry** | Compile and test contracts | Hardhat (tests in TypeScript) | Fast, and has **fuzzing**: it throws random inputs at your code |
| **TypeScript** | Apps, tools, simulator | Go, Python | One language across everything outside the contracts |
| **viem** | Lets TypeScript talk to the chain | ethers | Strong typing |
| **@noble/curves** | The curve mathematics | Writing it yourself | Audited several times |
| **OpenZeppelin** | Ready-made contract building blocks | Writing your own | Standard library for Merkle checks |
| **React + Vite** | The station screen | Next.js | No server features needed |
| **@zxing/browser** | Reads the voter card's QR code | The browser's own reader | The built-in one is unreliable on Windows |
| **Docker** | Runs 4 validators on one computer | 4 physical machines | Easy to start and stop |
| **pnpm, Vitest, Playwright** | Packages, unit tests, browser tests | npm, Jest, Cypress | Your standard setup and common choices |

---

## 5. Do you even need a blockchain?

Worth asking, and the PRD does not answer it fully.

- **The privacy half needs no blockchain.** Encryption, proofs and trustees would work on an ordinary database.
- **A simpler option I left out:** a **transparency log**, an append-only list with hash fingerprints that independent witnesses sign. It also makes tampering visible, with much less machinery.
- **What the blockchain adds:** several parties jointly decide what gets recorded, and they all enforce the same rules through the contract, with no single operator.
- **What it doesn't add:** it can't tell whether the device recorded what the voter pressed, or whether the voter register is honest.

A good outcome of this project is being able to say which of those you actually needed.

---

## 6. Learning it as you build

| Milestone | What you learn | A small experiment to try |
|---|---|---|
| M1 | Blocks, consensus, contracts | Stop one validator, then two. Watch the chain continue, then halt |
| M2 | Encryption and proofs | Lock a "1,000" ballot and see the contract reject it |
| M3 | What happens when the network drops | Pull the network mid-vote and reconnect |
| M4 | Shared control | Vote a validator out |
| M5 | Where it breaks | Tamper with a device and confirm the chain does not notice |

Before M2, try the arithmetic with tiny numbers in a script: lock three votes, add them, unlock the total. The homomorphic idea is the hardest one to believe until you have seen it work.
