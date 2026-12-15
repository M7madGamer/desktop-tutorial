# SHIFT — Master Game Design & Development Plan (v1.3 — Clean Sequential Edition)

> **Document type:** Master Game Design Document (GDD) + Technical Design Document (TDD) + Production Roadmap  
> **Project codename:** SHIFT  
> **Version:** 1.3 (Milestone Ordering Fixed & Scope Realistic)  
> **Prepared:** 14 December 2026 (v1.0) · **Revised:** 15 December 2026 (v1.3)  
> **Engine baseline:** Unreal Engine 5.9 (Existing `InternetCafe` C++ project)  
> **Art style:** High-quality stylized 3D (AA-adjacent Indie quality); Tripo AI base meshes cleaned/optimized in Blender, assembled in UE 5.9 with Lumen  
> **Primary implementation agent:** Claude Code (with Unreal Editor / Unreal MCP access)  
> **Team structure:** 3 Indie Developers (C++ via Claude MCP + Blueprint/UMG/Level Design by Team)  
> **Target platform:** Windows PC (Steam — Listen Server / Host Architecture, Zero Dedicated Server Cost)  
> **Players:** 1–4 Online Players (Co-op Shared Café Mode at v1.0 + Post-Launch Competitive PvP / 2v2 Rival Café Mode)  
> **Perspective:** First-person  
> **Business model:** Premium game; no real-money gambling or real-money gameplay economy

---

## Revision History

| Version | Date | Change |
|---|---|---|
| 1.0 | 14 Dec 2026 | Initial master plan. |
| 1.1 | 15 Dec 2026 | Stylized 3D art direction, Blender pipeline, PC store & physical 3D PC assembly, furniture store & free placement, per-component wear/faults, per-player skill/XP system. |
| 1.2 | 15 Dec 2026 | Added `Cast To` prohibition, in-game Social Media platform, Second-Hand parts market, Vertical Floor Expansion, `CafeID` architecture, and Tripo AI + Blender pipeline. |
| 1.3 | 15 Dec 2026 | **Critical Fixes Applied:** (1) Eliminated all milestone numbering contradictions — established a single, strictly linear sequence from **M0 through M18** (`M0–M11 = v1.0 Release`, `M12–M15 = Update v1.1`, `M16–M18 = Update v1.2`); (2) Converted the 16-week timeline from a rigid deadline into an **internal target pace** governed by quality gates; (3) Locked core playable café loop (M0–M8) strictly ahead of Social Media (M9) and Polish/Steam Launch (M10–M11). |

---

# PART I — NON-NEGOTIABLE EXECUTION & ARCHITECTURE RULES FOR CLAUDE CODE

## 0. Read This First — Supreme Authority Rules

You are the **Lead C++ & Systems Architect** for **SHIFT**. This document (`Docs/MASTER_PLAN.md` v1.3) is the single source of truth.

You must execute this project in **strict, unbroken numerical order** starting from **M0** and advancing one milestone at a time (`M0 -> M1 -> M2 -> M3 -> M4 -> M5 -> M6 -> M7 -> M8 -> M9 -> M10 -> M11` for v1.0). You are strictly forbidden from jumping ahead, skipping dependencies, or generating multiple milestones in one pass.

### 0.1 Strict Sequential Progression Rule (Anti-Chaos Protocol)
- **Where we start:** Always start at **M0 (Project Foundation)**. Never touch M1 or any gameplay feature until M0 is 100% compiled, tested, and explicitly approved by the user.
- **Unbroken Linear Order (v1.0 Release):** `M0 -> M1 -> M2 -> M3 -> M4 -> M5 -> M6 -> M7 -> M8 -> M9 -> M10 -> M11`.
- **Post-Launch Linear Order:** `M12 -> M13 -> M14 -> M15` (Update v1.1) and `M16 -> M17 -> M18` (Update v1.2).
- **Timeline Policy:** Any week estimates are **internal target pacing guides**, not hard shipping deadlines. Never rush code or skip testing to meet a calendar date; advance only when Exit Criteria pass.
- **One Milestone Per Turn:** Plan only the active milestone, list exact files to create/modify, wait for user approval, implement, compile, test, document, and **STOP**.

### 0.2 Mandatory Architectural Standards (C++ & Blueprint Hybrid)
1. **NO `Cast To` CHAINS (Zero Heavy Hard References):**
   - Do **NOT** use or recommend Blueprint `Cast To` nodes for gameplay interactions, UI updates, or cross-actor communication.
   - Use **C++ Interfaces** (`ISHIFTInteractable`, `ISHIFTInstallable`, etc.) for all world interactions.
   - Use **C++ Multicast Delegates (`UPROPERTY(BlueprintAssignable)`)** for all data/state updates (cash changed, follower count changed, PC state changed, order delivered) so UMG widgets bind directly to events (`Bind Event`) without polling (`Tick`) or casting.
   - Provide clean, safe static/subsystem getters (`USHIFTEconomySubsystem`, `ASHIFTGameState`) in C++ for core data access.
2. **C++ Core + Blueprint Presentation Split:**
   - **C++ (Your Responsibility):** Replication, `Server RPC` / `Client RPC`, `GameState`, `PlayerState`, `CafeID` data arrays, `Structs`, `UDataTable` integration, compatibility math, wear timers, social media engagement math, and Save/Load serialization. Expose everything cleanly with `UPROPERTY(BlueprintReadWrite)` and `UFUNCTION(BlueprintCallable)`.
   - **Blueprint / UMG (Team's Responsibility):** UI widgets (PC OS, Instagram/YouTube app, Amazon store app), animations, sound cues, particle effects, and level placement. Always provide clear step-by-step Blueprint wiring instructions when exposing new C++ nodes.
3. **4-Player Listen Server Authority (Zero Dedicated Server Cost):**
   - Built for **1–4 players** via Steam Online Subsystem (`AdvancedSessions` / `AdvancedSteamSessions`, verified on UE 5.9 at M0/M1).
   - **Server Authority:** Client only sends intent (`Server_RequestPurchase`, `Server_InstallPart`, `Server_PostSocialPhoto`). Host validates range, state, and atomic cash balance before modifying state and replicating via `Replicated` / `RepNotify`.
   - **Free Simultaneous Purchasing:** In Co-op, all 4 players can open the store and buy items simultaneously without waiting for host pop-up approval. Server-side atomic balance deduction guarantees two players clicking "Buy" at the exact same millisecond on the last $500 never cause negative balance or item duplication.
4. **Future-Proof `CafeID` Data Architecture:**
   - Do **NOT** hardcode a single global cash variable or single shop owner.
   - Store business data in a replicated `TArray<FSHIFTCafeData>` on `ASHIFTGameState`, indexed by `CafeID` (0, 1, 2, 3).
   - **Launch Mode (v1.0 — 1–4 Co-op):** All 4 players are assigned `CafeID = 0`, sharing one café, one cash balance, and one social media account.
   - **Update v1.2 Mode (M17 — Competitive PvP / 2v2 / 4-Way):** Players can be assigned different `CafeID`s (e.g., `CafeID = 0` vs `CafeID = 1`), operating rival cafés in the same city with separate balances, separate social media accounts, and direct customer competition.
5. **Modular `UActorComponent` & `UDataTable` Design:**
   - Never bloat `ASHIFTCharacter` or `ASHIFTGameMode`. Isolate logic into `UActorComponent`s and `UWorldSubsystem`s (`USHIFTInteractionComponent`, `USHIFTPCAssemblyComponent`, `USHIFTSocialMediaComponent`, `USHIFTEconomySubsystem`).
   - Never hardcode prices, hardware stats, wear rates, or social media multipliers in C++. Drive all balance values from `UDataTable` and `UDataAsset`.
6. **Build & Compile Discipline:**
   - Never assume generated C++ compiles. Run an actual Development Editor build after every C++ change.
   - Warn the team to close Unreal Editor and run a clean IDE/UBT build whenever headers (`.h`), `UPROPERTY` replication layouts, or `USTRUCT` definitions change (avoid Live Coding memory corruption).
   - Never invent UE 5.9 APIs; verify headers against the installed engine.

### 0.3 Never Do These Things
- Never implement multiple milestones in one pass.
- Never leave stub functions, fake TODOs, or uncompiled code and claim completion.
- Never trust client-submitted prices, balances, XP gains, or follower counts.
- Never introduce real-money gambling, wagering, loot-box gambling, real cryptocurrency, or actionable hacking/theft instructions.

### 0.4 Definition of Done & Milestone Output Format
A milestone is complete **only** when C++ compiles cleanly, the editor/game launches, multiplayer (Host + Client) acceptance criteria pass, and `Docs/TASKS.md`, `Docs/CHANGELOG.md`, and `Docs/TEST_REPORTS/` are updated.

At the end of every milestone, output strictly in this format:
1. **Milestone Status:** Complete / Partially Complete / Blocked
2. **Files Created or Changed:** Exact relative paths
3. **Implementation Summary:** What works + Blueprint wiring guide for the team
4. **Build Result:** Exact build command and outcome
5. **Test Matrix:** Host, Client, 2-Player, 4-Player, Disconnect, Save/Load results
6. **Known Issues & Technical Debt:** Reproducible issues logged
7. **Documentation Updated:** Exact paths
8. **Next Milestone Proposal:** Stop and wait for explicit user approval

---

# PART II — LOCKED PRODUCT VISION & CORE SYSTEMS

## 1. High Concept & Core Loop
**SHIFT** is a first-person, 1–4 player online cooperative (with post-launch PvP rival café mode) modern internet café and gaming/creator hub simulation.

Players take over a run-down neighborhood café, buy parts or prebuilt systems from an Amazon-style online store (and risky second-hand market), physically assemble PCs in 3D, furnish the space, promote their business on an in-game social media platform (Instagram/YouTube clone), maintain degrading hardware, and eventually expand vertically across multiple floors (VIP rooms, console lounges, cafeteria, e-sports arena) while competing against rival cafés.

## 2. Complete System Specifications

### 2.1 Core Playable Café Loop (Built First: M0–M8)
- **Modular Workstations & Physical 3D PC Assembly:**
  - Standardized mount sockets (`Mount_Motherboard`, `Mount_CPU`, `Mount_RAM_0..n`, `Mount_M2_0..n`, `Mount_GPU`, `Mount_PSU`, `Mount_Fan_0..n`). No per-model bespoke animations.
  - 14-step physical assembly (Quick and Simple modes at v1.0; Advanced mode in v1.1).
  - Server-side compatibility validator (CPU socket, RAM DDR & slots, Motherboard form factor, GPU length, PSU wattage + headroom, Cooler height/radiator, M.2 SATA vs NVMe) returning clear, readable error messages.
  - Co-op assembly: multiple players can work on one PC simultaneously; each slot install is an atomic server transaction.
- **Modern E-Commerce (Amazon Clone) & Furniture Placement:**
  - Order prebuilt PCs (5 tiers), individual components, peripherals, furniture, decorations, snacks/drinks, and repair tools.
  - Physical delivery boxes arrive outside the café; players carry, unbox, and install items.
  - Free & snap furniture placement with ghost preview and server validation (no overlap, no blocking doors/navmesh).
- **Component Wear, Diagnostics & Maintenance:**
  - Every component instance tracks **Condition (0–100)** and **Operating Hours**.
  - Heat, dust, poor cooling, and usage degrade condition at server-controlled intervals.
  - Readable pre-failure warnings (noisy fans, thermal throttling, FPS drops) before breakdown. Players diagnose, clean dust, re-apply thermal paste, or replace broken parts.
- **Per-Player Skills & XP (No Class Locks):**
  - 6 Skills (Levels 1–10): *Technical Service*, *Hardware Knowledge*, *Business Management*, *Customer Service*, *Security*, *Design & Decoration*.
  - XP earned automatically from actions; grants speed/quality bonuses and diagnostic hints without locking any player out of tasks. Saved per Steam ID in Host save.
- **Customer AI, Satisfaction & Daily Business Cycle:**
  - Utility-based Customer AI evaluating hardware performance, comfort (chair/desk tier), cleanliness, network quality, and price.
  - Opening/closing hours, daily income/expense reconciliation report, and shared business quests.

### 2.2 In-Game Social Media Platform (Built After Core Café Works: M9)
Accessible from the café management PC and each player's handheld tablet:
- **Photo & Clip Posting:** Take in-game photos of new RTX builds, neon setups, or busy rooms and post them to the in-game social feed (Instagram/YouTube clone).
- **Dynamic Engagement Algorithm (Data-Driven):** Post quality (hardware tier + decoration score + cleanliness) generates Likes, Comments, and Followers, directly boosting daily customer demand and unlocking higher-tier customers.
- **Targeted Ad Campaigns:** Spend shared business funds on social ads (student budget ads vs. VIP/streamer ads).

### 2.3 Post-Launch Expansion Systems (Update v1.1 & Update v1.2: M12–M18)
- **Second-Hand / Used Parts Market (M12):** Discounted used components (40%–60% cheaper) carrying higher wear, dust, or hidden fault risks.
- **Streamer Visits & Hardware Brand Sponsorships (M13):** Invite creators to live-stream from VIP rooms for real-time popularity surges; sign contracts with fictional hardware/beverage brands for recurring daily payouts.
- **Vertical Multi-Floor Building Expansion (M14–M15):** Purchase upper floors unlocking soundproof VIP streamer rooms, console lounges, full cafeteria/kitchen, and a top-floor E-Sports Tournament Arena.
- **Compact City Neighborhood, Security & Rival Cafés / PvP (M16–M18):** Explorable city block with physical supplier stores, AI rival cafés, scheduled E-Sports tournaments, CCTV/theft & fictional cyber incidents, optional fictional mining/skill-arcade, and **Competitive Rival Café PvP mode (2v2 / 4-way)** powered by `CafeID`.

---

# PART III — 3-PERSON TEAM ROLES & ART PIPELINE

## 3. Team Division of Labor
1. **Member 1 — Core Gameplay, C++ Architecture & Multiplayer:** Manages Claude Code / MCP prompts, verifies C++ builds, configures Steam `AdvancedSessions`, builds Blueprint interaction/assembly wiring, customer AI, and Save/Load testing.
2. **Member 2 — UI/UX (UMG), Web Apps & Economy Balancing:** Builds all UMG widgets (PC desktop OS, Amazon store, assembly HUD, skill screen, Instagram/YouTube app) bound to C++ Delegates, and maintains `UDataTable` economy spreadsheets.
3. **Member 3 — Level Design, 3D Pipeline (Tripo AI + Blender) & Lighting:** Designs café floors and lighting; generates decorative props via Tripo AI, optimizes/cleans meshes in Blender, integrates stylized Fab packs, and configures Lumen lighting & audio.

## 4. Tripo AI + Blender + Unreal 5.9 Asset Pipeline
- **Tripo AI Usage:** Use for decorative props, figurines, snacks/drinks, custom signage, and desk accessories. Core architecture and modular furniture use cohesive stylized Fab packs or clean Blender base meshes.
- **Mandatory Blender Cleanup:** Never import raw Tripo meshes directly into UE 5.9. Every asset must pass through Blender to:
  1. Decimate/remesh polycount to game-ready budgets.
  2. Set real-world centimeter scale (`1 Blender unit = 1 cm`) and place pivot at exact contact/mount point.
  3. Add simple `UCX_` collision boxes and sockets (`Mount_*`).
  4. Apply consistent stylized roughness/material values so AI assets, Blender assets, and Fab packs share one unified visual identity under **Lumen** lighting.

---

# PART IV — SINGLE LINEAR PRODUCTION ROADMAP (M0–M18)

**Mandatory Team Discipline Rules:**
- **Early Playable Build Rule:** Every 2 weeks, produce a standalone build played for 15–20 minutes across all 3 team members' separate PCs/Steam accounts.
- **Early Save/Load:** Implement core Save/Load at **M5** (before Customer AI and Social Media).
- **Scope Guardian:** One designated team member guards the scope; any idea outside the active milestone goes into the post-launch backlog.
- **Technical Debt Log:** Every temporary shortcut is logged immediately in `Docs/TASKS.md`.
- **Feature Freeze:** Locked at the end of **M9**; **M10–M11** are strictly bug-fixing, 4-player optimization, and Steam launch preparation.

---

## RELEASE 1.0 — CORE PLAYABLE CAFÉ & SOCIAL MEDIA (`M0` through `M11`)

### M0 — Project Foundation (START HERE)
- **Objective:** Inspect existing `InternetCafe` UE 5.9 C++ project, verify compiler/SDK, verify `AdvancedSessions` / `AdvancedSteamSessions` plugins on UE 5.9, initialize Git + Git LFS (`.gitignore`), create `Content/SHIFT/`, `Source/InternetCafe/`, and `Docs/` folders, set up a minimal First-Person test map/character, and verify clean Development Editor compilation.
- **Gate:** Clean build + playable FP movement + initial Git commit.

### M1 — 4-Player Listen Server & Steam Lobby
- **Objective:** Implement session subsystem interface wrapping Steam Listen Server (Host + up to 3 Clients), replicate player movement, create `ASHIFTGameState` with `CafeData` array (`CafeID = 0` Co-op default), and handle graceful client disconnects.
- **Gate:** 3 team members connect over Steam from separate PCs, see each other, and disconnect without crashing Host.

### M2 — `Cast To`-Free Interaction Framework
- **Objective:** Implement `ISHIFTInteractable` C++ Interface and `USHIFTInteractionComponent` (trace, range check, hold-to-interact, server validation, anti-duplicate lock).
- **Gate:** Multiple clients interact with a shared test object simultaneously; server validates once and replicates state cleanly.

### M3 — Single-Floor Café Blockout
- **Objective:** Block out starting single-story café (entrance, counter, PC zone, repair bench area, back storage) with NavMesh and Lumen test lighting.
- **Gate:** 4 players navigate smoothly with zero collision/navmesh blockers.

### M4 — Modular Workstation & Physical 3D PC Assembly
- **Objective:** Replicated `ASHIFTWorkstation` built from `FSHIFTComponentInstance` data; socket-based mount points on case/motherboard; 14-step physical assembly (Quick & Simple modes); server-side compatibility validator (§2.1); co-op multi-player slot installation.
- **Gate:** Incompatible parts are rejected with clear messages; compatible builds power on and calculate performance score; 2 players cannot claim the same slot simultaneously.

### M5 — Shared Economy, E-Commerce Store, Furniture Placement & Early Save/Load
- **Objective:** Atomic server-side cash balance (`CafeData[CafeID]`) with `OnMoneyChanged` Multicast Delegate; Amazon-style store UI (prebuilt PCs, individual parts, furniture); physical delivery boxes; free/snap furniture placement; **Early Save/Load v1** (saving balance, placed furniture, component instances, and assembly state on Host).
- **Gate:** Simultaneous purchases never cause negative balance or item duplication; placed furniture and PC parts survive Host save/load.

### M6 — Component Wear, Faults & Maintenance
- **Objective:** Interval-based wear (heat, dust, operating hours), readable pre-failure warnings, diagnostics, dust cleaning, thermal paste re-application, and broken part replacement.
- **Gate:** Wear degrades condition consistently on Host and Client; warnings appear before breakdown; repairs restore performance and persist across save/load.

### M7 — Per-Player Skill & XP System
- **Objective:** Server-authoritative XP for the 6 skills (Levels 1–10), anti-farming cooldowns, data-driven speed/quality bonuses, and diagnostic hints saved per Steam ID.
- **Gate:** Level-1 players can perform all tasks; higher skill levels measurably speed up assembly/repairs; XP persists per player on reconnect and save/load.

### M8 — Customer AI, Satisfaction & Daily Business Loop
- **Objective:** Utility-based Customer AI (enter, evaluate hardware/comfort/cleanliness/price, rent PC, use, pay, leave), readable satisfaction feedback, opening/closing day cycle, daily financial report, and shared business quests.
- **Gate:** A complete 15–20 minute business day runs smoothly in 4-player Co-op with Customers paying into shared balance and end-of-day report reconciling all transactions.

### M9 — In-Game Social Media Platform (Instagram / YouTube Clone) — *FEATURE FREEZE AT END OF M9*
- **Objective:** In-game photo capture & posting to social feed, data-driven engagement algorithm (Likes, Comments, Followers), targeted ad campaigns, and follower-driven customer demand scaling.
- **Gate:** Posting high-tier PC/room photos increases followers and measurably boosts next-day customer traffic across all clients. **v1.0 Feature Freeze begins immediately upon M9 completion.**

### M10 — Visual Polish, Audio Pass & 4-Player Optimization
- **Objective:** Replace prototype meshes with cleaned Tripo AI + Blender + Fab stylized assets; finalize Lumen lighting, UI/UX consistency, and spatial audio; profile CPU/GPU/network under 4-player load (target 60 FPS @ 1080p); fix all blocker bugs.
- **Gate:** Zero critical crashes; 4-player standalone test report signed off.

### M11 — Steam Store Integration & v1.0 Release
- **Objective:** Finalize Steam lobby/invite/overlay integration, launch Steam store page (6+ weeks prior for Wishlists), distribute keys to Turkish & global simulation creators, verify clean packaged build on fresh PCs, and ship **SHIFT v1.0**.
- **Gate:** Clean packaged build launches and connects via Steam invite flow with zero exposed dev secrets.

---

## UPDATE v1.1 — CREATOR HUB & VERTICAL EXPANSION (`M12` through `M15`)

### M12 — Second-Hand / Used Parts Market & Advanced PC Assembly
- **Objective:** Add discounted used parts marketplace with randomized wear/fault risks and unlock **Advanced Assembly Mode** (cable routing, individual fan headers, higher XP).

### M13 — Streamer (Influencer) Visits & Hardware Brand Sponsorships
- **Objective:** Add NPC streamer bookings, real-time live-stream popularity surges, and recurring sponsorship contracts with fictional hardware/beverage brands.

### M14 — Vertical Building Expansion (VIP Rooms, Console Lounge & Cafeteria)
- **Objective:** Unlock multi-story building upgrades adding soundproof VIP streamer booths, console gaming lounges, and a full cafeteria/kitchen.

### M15 — Top-Floor E-Sports Tournament Arena
- **Objective:** Unlock top-floor tournament stage allowing players to schedule, host, and broadcast local E-Sports competitions for reputation and prize pool profits.

---

## UPDATE v1.2 — LIVING CITY, SECURITY & RIVAL CAFÉ PVP (`M16` through `M18`)

### M16 — Compact City Neighborhood & Physical Supplier Shops
- **Objective:** Expand exterior into a dense, walkable city neighborhood with physical hardware/furniture supplier shops and delivery errands.

### M17 — Rival Cafés (AI & 2v2 / 4-Way Competitive PvP Mode)
- **Objective:** Activate multi-`CafeID` competitive mode allowing 2v2 teams or 4 solo players to run rival cafés in the same city, alongside AI rival cafés executing dynamic price cuts and marketing wars.

### M18 — Security Systems (CCTV / Cyber Incidents) & Optional Mining / Arcade
- **Objective:** Add NPC shoplifters/thieves, CCTV cameras, alarms, security guards, fictional cybersecurity disruptions, optional server-room fictional mining, and skill-based non-gambling arcade machines.

---

# PART V — FIRST AUTHORIZED COMMAND FOR CLAUDE CODE

Save this file to `Docs/MASTER_PLAN.md` in your project root, then send this exact prompt to Claude Code:

> Read `Docs/MASTER_PLAN.md` (v1.3) completely. You are bound by Part I (Non-Negotiable Execution & Architecture Rules). Execute **Milestone M0 — Project Foundation ONLY**.
> 1. Inspect the installed Unreal Engine 5.9 environment, compiler/SDK, the existing `InternetCafe` C++ project, its `AdvancedSessions` / `AdvancedSteamSessions` plugins, and Git status.
> 2. Before modifying or creating any files, output a concise **M0 Implementation Plan** listing dependencies and exact files to create/change.
> 3. Upon my confirmation, initialize Git/Git LFS (`.gitignore`), create the `Content/SHIFT/`, `Source/InternetCafe/`, and `Docs/` folder structure, set up a clean First-Person test map/character, compile the Development Editor target, and verify it opens in UE 5.9.
> 4. Do **NOT** implement M1 multiplayer logic, gameplay systems, or UI in M0.
> 5. Update `Docs/TASKS.md`, `Docs/CHANGELOG.md`, and `Docs/TEST_REPORTS/M0_Report.md`, then **STOP** and wait for my approval before starting M1.
