# Instawards LATAM (BAF) · Form answers (copy and paste, English only)

Fields in [BRACKETS] are things only you know. Fill them in before submitting.

**Project name:** WeFee
**Country:** Colombia
**Description (1-2 sentences):** WeFee lets a student who ran out of mobile data pay a nearby peer in XLM for temporary hotspot access. A Soroban escrow contract holds the payment until the requester confirms the connection.
**Repo / demo link:** https://github.com/AndresLizcano-Gjthub/WeFee · [DEMO URL]

**Team:** Andrés David Lizcano Cuadrado, [EMAIL], [TELEGRAM], Founder and full-stack / smart contract developer. [Add teammates if any.]
**Ambassador involvement:** [active / attended one or two events / not yet]. I am a participant in the Blockchain Builders 101 bootcamp (BAF) with this project.
**Stellar status:** Building on Stellar (Soroban escrow contract + XLM payments on testnet).
**Project stage:** Idea / prototype
**User validation evidence:** [Only what is true. Example: "No paying users yet. A short promo video was submitted to the BAF bootcamp challenge. Pilot with 20 students is deliverable 3 of this sprint." Add the pitch competition result only if it was for WeFee.]
**Prior Instawards:** 0
**Can the team dedicate the next 30 days:** [Yes / Partially]

**SOW file:** upload WeFee_SOW_Instaward.docx (fill the brackets first)
**GitHub repository:** https://github.com/AndresLizcano-Gjthub/WeFee
**Stellar wallet (G...):** [YOUR G ADDRESS]
**Requested amount:** 2500
**Suggested sprint start date:** [DATE]

**Problem statement:** Students often run out of mobile data at critical moments while people next to them have unused data. There is no trusted way to pay a stranger a few cents for it: nobody wants to pay first or give access first.
**Objective:** In 30 days, take WeFee from a working prototype (contract + wallet front end already built) to a deployed, multi-device testnet product with a hardened Soroban escrow contract, and validate it with at least 20 students in a closed pilot, with every session verifiable on the Stellar explorer.

**Deliverable 1 (USD 700):** Escrow contract hardened and redeployed on testnet (events, token-agnostic, 15+ tests up from 8, CI, security self-review). Evidence: contract ID, at least 3 explorer transactions, passing CI, SECURITY.md.
**Deliverable 2 (USD 900):** Shared offers across devices (Supabase backend, session status synced from the contract) and public deployment. Evidence: live URL, 2-device recording, at least 5 end-to-end transaction hashes.
**Deliverable 3 (USD 900):** Closed testnet pilot with 20+ students and 30+ completed escrow sessions, plus survey and public report. Evidence: session count verifiable from contract events, anonymized survey results in the repo.

**What already exists:** Soroban escrow contract with 8 passing tests, web front end with Stellar Wallets Kit (user signs, app never sees keys), GitHub Actions workflow to deploy to testnet. The contract is already deployed on testnet (CAZLCLUPEZ3HWQMV7UTR6X66NOQE7NBD2OKILGH5MWWWDBYR6AW332EJ). Not yet: offers shared across devices, user validation.
**Out of scope:** Mainnet and real money; native Android app and automatic hotspot / Bluetooth proximity; dispute arbitration; fiat on/off-ramps; third-party audit; telecom regulatory work.

**Week 1:** Add events and token-agnostic support, 15+ tests, CI, security self-review, first explorer transactions.
**Week 2:** Shared offers backend, session status synced from the contract, public deployment.
**Week 3:** Recruit and onboard 20+ students, run pilot sessions, collect transaction hashes and feedback.
**Week 4:** Iterate, run survey, compute metrics, publish report and demo video, define follow-on plan.

**Post-sprint plans:** SCF Build Award or follow-on Instaward (mainnet-ready release, external audit, legal review before any real-money use).
