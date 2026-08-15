# Minot Features (Ranked)

### 1. Badges (Easiest)

* **Tech Stack:** Relational DB schema, trigger middleware.
* **Why:** Standard conditional logic. When a user meets a milestone (e.g., `xp > 1000` or `issues_created >= 5`), attach a badge ID to their profile record.

### 2. Animations

* **Tech Stack:** Client-side CSS, Framer Motion, Lottie, or React Spring.
* **Why:** Purely frontend presentation. It enhances visual feedback and micro-interactions without touching backend state or database models.

### 3. Personal Inbox (for higher-ranked players)

* **Tech Stack:** Message DB table, rank-checking middleware.
* **Why:** Standard asynchronous CRUD messaging. Adding a rank gate simply requires checking `user.rank >= required_rank` before serving or rendering the inbox view.

### 4. Modes

* **Tech Stack:** Global client state (Zustand/React Context), environment toggles.
* **Why:** State-driven conditional rendering (e.g., Dark/Light, Casual/Competitive, or Age-Group UI modes). Complexity depends on how heavily the mode alters core app rules.

### 5. Hidden Loot Triggers

* **Tech Stack:** Server-side event listeners, drop-table RNG logic.
* **Why:** Involves background trigger checks when users complete specific actions (e.g., clicking an easter egg or hitting a random threshold). Requires secure backend validation to prevent users from exploiting triggers.

### 6. Game Logic

* **Tech Stack:** HTML5 Canvas / Phaser, state machines, server-side score validation.
* **Why:** Requires managing interactive loop states, frame rates, input handling, and collision physics. Crucially, it needs server-side verification to prevent clients from manipulating local scores to farm XP.

### 7. Tournaments (In Issues) w/ Winner-Take-All Rule

* **Tech Stack:** Scheduled cron jobs, aggregation algorithms, automated payout routines.
* **Why:** Async competition management. Requires tracking user metrics over a defined window (e.g., highest-upvoted issue submission over 48 hours), handling tie-breakers, locking state at expiry, and distributing rewards automatically.

### 8. Tournaments (In Live Chats) w/ Winner (Hardest)

* **Tech Stack:** High-concurrency WebSockets, Redis Pub/Sub, real-time state synchronization.
* **Why:** Combines high-concurrency real-time networking with instant event auditing. You must track rapidly streaming chat actions, process real-time scoring without race conditions, and resolve a live winner across multiple simultaneous socket connections.