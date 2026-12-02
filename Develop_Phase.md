# Develop Phase: Structuring a New Game

A closer look at step 4 of [Developer_Flow.md](Developer_Flow.md): how to take an idea to a buildable plan before writing serious code.

> **Note on sources:** Items marked *(sourced)* are supported by the links at the bottom. These come from web search summaries, not full reads of the pages. Items marked *(general knowledge)* are common game-dev advice that wasn't checked against a source.

## Suggested structure for a new idea

**Idea → One-pager → Core loop → Greybox prototype → Playtest → Lightweight GDD → MVP build → Launch → Iterate**

Write a little, prototype quickly, and only write more once a playtest shows the idea is fun. Treat the design document as a living document that evolves as you build *(sourced: RDC Plan & Design slides)*.

## Documents to write, in order

### 1. One-page concept (write it before anything else)
- **Pitch:** one sentence. For example: "Co-op tycoon where you and friends run a haunted hotel."
- **Genre and reference games:** what's similar, and how yours is different.
- **Target player:** age range, casual or competitive, solo or with friends.
- **The hook:** why someone would click on it, and why they'd come back tomorrow *and next month*.
- **Session shape:** how long a typical visit lasts and what a player does in it.

### 2. Core loop diagram (the most important page)
- Roblox defines the core loop as "the fundamental gameplay cycle that keeps players engaged and returning" *(sourced: Recommended strategies)*.
- The action players repeat, for example: *collect → upgrade → unlock new area → collect more*.
- The short-term loop (seconds to minutes), the session loop (one visit), and the long-term loop (days and weeks).
- If you can't draw this as a few boxes and arrows, the idea isn't ready.

### 3. MVP scope list
- The smallest version that proves the loop is fun, split into a **must-have** list and a **later** list.
- Cut hard. Launch small and grow through updates *(general knowledge)*.

### 4. Lightweight GDD (game design document), written after the prototype is fun
- Mechanics and rules, progression (levels, unlocks, rebirths), the economy (currencies and how fast players earn and spend them), and the first-time player experience.
- A few pages, not a book.
- Free community templates to copy *(sourced, but community-made rather than official)*:
  - [Roblox Game Design Document 2023 Edition](https://devforum.roblox.com/t/roblox-game-design-document-2023-edition/2152139)
  - [Open source game design document](https://devforum.roblox.com/t/open-source-game-design-document/61111)
  - [Simple planning document](https://devforum.roblox.com/t/simple-document-for-planning-out-your-future-game/526598), which pairs with Trello

### 5. Technical design (short, but write it before serious coding)
- **Client/server split:** what the server must own (currency, inventory, damage) and what the client handles (UI, effects).
- **Never trust the client:** the official docs call this the foundational security principle. Anything enforced only on the client will eventually be bypassed, and every piece of data a client sends must be checked by the server *(sourced: Security tactics, Client-server boundary)*.
- Keep game logic and data in **ServerScriptService**, not in ReplicatedStorage or Workspace, because clients can see the contents of those two *(sourced)*.
- **Data model:** what you save per player in DataStores, and how you'll handle changes to that data shape later *(general knowledge)*.
- **Script architecture:** for example, server modules for services and client controllers. Settle this early *(general knowledge)*.

### 6. Monetization plan
- What players pay for (Game Passes, Developer Products, subscriptions) and where those purchases fit into the loop.
- Design it in from the start. Adding it at the end usually feels forced or pay-to-win *(general knowledge)*.

### 7. Art direction and roadmap (optional early on)
- A mood board of reference images, the art style, and a rough list of planned updates after launch.

## Roblox-specific things to consider

### How the recommendation algorithm affects your design *(sourced)*
- **June 2026 change:** the "Recommended For You" algorithm moved from a 7-day window to a **28-day** window that directly measures long-term retention.
- It measures play-through behaviour, session quality and spending as separate signals. Creators can see these signals in Creator Analytics.
- A high rate of players **leaving after a short session** is a negative signal.
- **What this means for your design:** a strong first session still matters, but reasons to return over weeks matter more. That means progression, quests, dailies and regular updates. Roblox's quest design guide covers this.

### The first-time experience *(sourced)*
- Roblox judges onboarding by **day-1 retention**.
- Players must understand both **what** to do and **why** they should do it.

### Other considerations *(general knowledge)*
- **Mobile first.** A large share of players are on phones, so you need touch controls, a readable UI on small screens, and good performance on low-end devices.
- **Social by default.** Players often join with friends, so think about how friends play together and what makes them invite others.
- **Audience age and content maturity.** Your target audience affects your maturity label and the publishing requirements (see step 6 of the flow).
- **Server size.** Decide the players per server early, because it shapes the map and the gameplay.
- **Scope.** As a first-time developer, pick something you can ship in weeks, not months. Simple, proven genres such as obby, tycoon, simulator or a small round-based game are good for learning.

## Sources
- [Design games on Roblox (Creator Hub)](https://create.roblox.com/docs/en-us/production/game-design)
- [Recommended strategies (Creator Hub)](https://create.roblox.com/docs/get-started/strategies)
- [Onboarding (Creator Hub)](https://create.roblox.com/docs/production/game-design/onboarding)
- [Discovery (Creator Hub)](https://create.roblox.com/docs/en-us/discovery.md)
- [Optimizing discovery so great games reach millions (Roblox newsroom, June 2026)](https://about.roblox.com/newsroom/2026/06/optimizing-discovery-great-games-reach-millions-players-roblox)
- [Security and cheat mitigation tactics (Creator Hub)](https://create.roblox.com/docs/scripting/security/security-tactics)
- [Securing the client-server boundary (Creator Hub)](https://create.roblox.com/docs/en-us/scripting/security/client-server-boundary.md)
- [RDC Plan & Design slides (Roblox)](https://corp.roblox.com/wp-content/uploads/2016/10/RDC-Plan-Design_final2.pdf)
- [Roblox Game Design Document 2023 Edition (DevForum)](https://devforum.roblox.com/t/roblox-game-design-document-2023-edition/2152139)
- [Open source game design document (DevForum)](https://devforum.roblox.com/t/open-source-game-design-document/61111)
- [Simple planning document (DevForum)](https://devforum.roblox.com/t/simple-document-for-planning-out-your-future-game/526598)
