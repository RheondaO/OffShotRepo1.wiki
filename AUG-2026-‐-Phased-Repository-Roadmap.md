## Phase 1: Core Monorepo Only (OffShotRepo1) — START HERE

* **Active Slices:** Slice 1 (Auth), Slice 2 (Issues), Slice 3 (Chat), Slice 4 (Off-Chain XP)

Why: Everything needed for core user engagement, reporting, real-time messaging, and basic off-chain gamification lives inside your primary Web/Mobile Express app. You can build 60% of your product in this single repo.

## Phase 2: Smart Contracts Repo — Create at Slice 5 & Slice 6

* **Active Slices:** Slice 5 (Web3 Onboarding), Slice 6 (Marketplace & Token/NFT Redemptions)

Trigger to create: When you are ready to write Solidity/Rust contracts, set up Foundry/Hardhat test suites, or deploy token/escrow logic to a testnet.

## Phase 3: AI & Data Engine Repo — Create at Slice 7

* **Active Slices:** Slice 7 (Anonymized Data Graph & Custom ML Pipelines)

Trigger to create: When off-chain TypeScript/Node algorithms hit performance bottlenecks and you need dedicated Python microservices (FastAPI, PyTorch, vector databases) for advanced feed ranking or data aggregation.

---

# Why Just-In-Time (JIT) Works Best for Solo Devs

* Zero Premature Overhead: You maintain one CI/CD pipeline, one git history, and one workspace while establishing momentum.

* Focused AI Context: AI coding assistants perform better when you aren't managing cross-repo schemas or switching context across empty projects.

* Faster Time-to-Market: You stay focused on building UI and core functionality first before worrying about external infrastructure deployments.

---

## Slice 1: Auth, Age Groups & User Onboarding

What gets built: Web/mobile login and registration, profile creation, age-group categorization, age-gating middleware, and base app navigation.

* Included Features: User authentication, age group restrictions, profile preferences.

* Why first: Establishes secure user identity before anyone creates content, chats, or earns points.

## Slice 2: Issue Management, Schedules & Community Voting

What gets built: Issue submission forms (photos, descriptions, location tagging), priority filters (Urgent, High, Medium), upvoting mechanisms, nested comment sections, status schedules, and resolution timers.

* Included Features: Pseudo-issue management, comment section, community voting, timers, schedules, issue-based competitions.

* Why second: Establishes the core utility loop of the application—giving users a primary reason to open the app and interact.

## Slice 3: Real-Time Chat Rooms, Polls & Social Democratization

What gets built: WebSocket real-time messaging, age-partitioned community chat channels, direct messaging, dynamic community polls, and quadratic voting proposals.

* Included Features: Chat rooms, Decentralized Social (DeSoc) layer, polls, democratic decision-making.

* Why third: Converts passive issue readers into an active community, driving daily returning user engagement.

## Slice 4: Off-Chain XP Engine, Mini-Games & Leaderboards

What gets built: Off-chain XP earning engine (awarding points for voting, commenting, sharing, and playing games), mini-game web canvas embeds (e.g., Trash Dash, City Builder), global and local leaderboards, and achievement badges.

* Included Features: XP points system, mini-games, gamification loops, competitive leaderboards.

* Why fourth: Keeping reward logic off-chain initially lets you balance tokenomics, tweak earning rates, and eliminate exploit vectors without incurring blockchain gas fees.

## Slice 5: Invisible Web3 Onboarding & Wallet Abstraction

What gets built: Account Abstraction (ERC-4337 or social login smart wallets), guided non-custodial onboarding flows, invisible wallet creation, and gasless transaction relays.

* Included Features: Guided crypto setup for non-crypto users, seamless Web3 auth.

* Why fifth: Removes technical Web3 friction (seed phrases, gas fees) so mainstream users are ready for financial features without knowing they are using blockchain.

## Slice 6: Smart Contracts, Marketplace, Crypto Payouts & In-App Purchases

What gets built: Custom app token smart contracts, NFT minting and redemption contracts (trading off-chain XP for NFTs/Crypto/Gifts), marketplace escrow protocols, fiat-to-crypto in-app purchases (IAP), and user payout distribution pipelines.

* Included Features: Custom cryptocurrency, DeFi, smart contracts, marketplace, crypto payouts, in-app purchases, XP-to-NFT redemptions.

* Why sixth: Introduces financial transactions and immutable blockchain code only after user retention, security, and wallet mechanics are proven.

## Slice 7: AI Personalization & Anonymized Enterprise Data API

What gets built: Python ML microservices for feed sorting, ranking, and personalized issue/game recommendations, combined with Zero-Knowledge data aggregation pipelines and a B2B enterprise marketing API.

* Included Features: AI algorithms (sorting/ranking/suggesting), anonymized enterprise data-graph infrastructure, market research API, 1B-user scalability infrastructure.

* Why seventh: AI recommendation models and enterprise data analytics require a massive volume of active user interaction data to generate real value.