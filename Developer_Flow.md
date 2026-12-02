# Roblox Developer Flow

High-level overview of the Roblox development lifecycle (as of November 2026).

How it differs from a typical "create account → build → publish → advertise" assumption:

- **There's no separate developer account.** You use a normal Roblox account.
- **Publishing now has eligibility requirements.** Roblox added these in 2026, and they decide who can see your game.
- **"Advertise" isn't the last step.** After launch, you go round a loop of analytics, updates and promotion.

## 1. Set up your account
- Create or use a regular Roblox account and verify your email.
- Turn on 2-step verification. Publishing needs it, and it protects your work.
- Optional for now: ID or age verification. You'll need it before going public (step 6), so it's worth starting early.

## 2. Install Roblox Studio (free, Windows or Mac)
- You build and script everything in Studio. Scripts are written in **Luau**, Roblox's version of Lua.
- **Creator Hub** (create.roblox.com) is the web dashboard where you manage games, docs, analytics, monetization and ads.

## 3. Learn the basics (worth doing before your real project)
- Studio's interface: Explorer, Properties, the toolbox and terrain tools.
- Luau basics, and the **client/server model**: server scripts, local scripts, and RemoteEvents between them. This is the concept that trips up most beginners.
- Creator Hub has official tutorials. Building a small throwaway game first is a good idea.

## 4. Develop
- Design your core loop: what the player does again and again, and why they come back.
- Build the world, script the mechanics, create or import assets (3D models, images, sounds), and add UI.
- Save player progress with DataStores.
- Optional: Team Create for working with others, and external tools such as Rojo with VS Code and Git if you'd rather code outside Studio.

## 5. Test
- **Play Solo** for quick checks.
- **Local Server** with several simulated players, to test multiplayer and client/server behaviour.
- **Device Emulator** to check phone and tablet layouts. A large share of Roblox players are on mobile.
- Private playtests with friends, done by publishing the game as private first.

## 6. Publish
- Publish from Studio to Roblox. It starts out private.
- Configure the game page in Creator Hub: name, description, icon, thumbnails, genre, and max players per server.
- Fill in the **Maturity & Compliance Questionnaire** to get a content maturity label.
- **New in 2026:** reaching the under-16 audience (the "Roblox Kids" and "Select" accounts) requires ID verification, 2-step verification and the full questionnaire. Some sources also mention a Roblox Plus subscription or alternatives such as a refundable Robux fee, but the official docs don't currently list these. If you don't meet the requirements, your game may be limited to players aged 16+. You can check your status on Creator Hub's publishing permissions page.
- Switch the game to public.

## 7. Monetize (optional, but it's how you earn)
- Game Passes (one-time purchases), Developer Products (repeatable purchases), subscriptions, and Premium Payouts (you earn based on how long Roblox Premium members play).
- **DevEx** turns earned Robux into real money. You need to be 13 or older and have at least 30,000 earned Robux. DevEx payments are classed as royalties from Nov 1, 2026.

## 8. Promote
- Most growth comes from Roblox's own recommendation algorithm, which favours games that keep players playing and bring them back. Icons, thumbnails and the first few minutes of play matter a lot.
- Roblox **Ads Manager** for paid ads and sponsored placements.
- Off-platform: TikTok and YouTube Shorts, Discord communities, and working with Roblox YouTubers.

## 9. Run the game after launch (the loop)
- Watch Creator Hub analytics: retention, session length, conversion.
- Ship regular updates and events. On Roblox, active, updated games get picked up more by the algorithm.
- Repeat steps 4 to 9.

## Where to go next
Good next topics: Studio and Luau basics (steps 2–3), the client/server model, monetization design, or the publishing requirements in detail, since they're new and still changing. Check Creator Hub for the current publishing rules before you launch.

## Sources
- [Roblox Kids and Select (Creator Hub docs)](https://create.roblox.com/docs/production/publishing/kids-and-select)
- [New Publishing Requirements & Evaluation Process (DevForum)](https://devforum.roblox.com/t/new-publishing-requirements-evaluation-process-for-games/4573166)
- [Roblox Kids and Select global launch: eligibility, Ads Manager, expedited review (DevForum)](https://devforum.roblox.com/t/roblox-kids-and-select-global-launch-upcoming-updates-to-eligibility-ads-manager-and-expedited-review/4685717)
- [Roblox newsroom: Kids and Select accounts](https://about.roblox.com/newsroom/2026/04/introducing-roblox-kids-and-select-accounts)
- [Content maturity & experience guidelines](https://create.roblox.com/docs/en-us/production/promotion/experience-guidelines)
- [Developer Exchange (DevEx)](https://create.roblox.com/docs/production/monetization/developer-exchange.md)
- [DevEx tax information](https://create.roblox.com/docs/en-us/production/monetization/tax-information)
- [Monetize on Roblox](https://create.roblox.com/docs/en-us/monetize)
- [RDC26: What We Announced](https://devforum.roblox.com/t/rdc26-what-we-announced/4865880)
