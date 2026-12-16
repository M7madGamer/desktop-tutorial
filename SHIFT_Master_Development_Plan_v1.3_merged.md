# SHIFT — Master Game Design & Development Plan (v1.3)

> **Document type:** Master Game Design Document (GDD) + Technical Design Document (TDD) + Production Roadmap  
> **Project codename:** SHIFT  
> **Version:** 1.3 (single linear milestone sequence, realistic scope)  
> **Prepared:** 14 December 2026 (v1.0) · **Revised:** 15 December 2026 (v1.3)  
> **Engine baseline:** Unreal Engine 5.9 — existing `InternetCafe` C++ project  
> **Art style:** High-quality stylized 3D (AA-adjacent indie quality), not photorealistic; Tripo AI base meshes and Fab packs cleaned/optimized in Blender, Blender-made assets, assembled in UE 5.9 with Lumen  
> **Primary implementation agent:** Claude Code (with Unreal Editor / Unreal MCP access)  
> **Team:** 3 indie developers (C++ via Claude Code/MCP + Blueprint/UMG/level design by the team, §36.4)  
> **Target platform:** Windows PC; Steam; listen server / host architecture, zero dedicated-server cost  
> **Players:** 1–4 online players — co-op shared café at v1.0; post-launch competitive rival-café mode (2v2 / 4-way, M17)  
> **Perspective:** First-person  
> **Business model:** Premium game; no real-money gambling or real-money gameplay economy

## Revision history

| Version | Date | Change |
|---|---|---|
| 1.0 | 14 Dec 2026 | Initial master plan. |
| 1.1 | 15 Dec 2026 | User-approved core features added: stylized 3D art direction and Blender pipeline (§25, §25A); computer store with prebuilt systems and individual parts (§12A); physical 3D PC assembly with compatibility rules (§9.7–§9.10); furniture, seating and decoration store with free placement (§12B); per-component wear, failure and maintenance (§9.11–§9.13); per-player skill/XP system (§6.1); cross-system integration loop (§5.4); production order reworked around PC building (§36–§55, Appendix A). Conflicts with v1.0 are resolved in place and listed in §2.1. |
| 1.2 | 15 Dec 2026 | (Separate document by the user, merged here via v1.3.) Blueprint `Cast To` prohibition, in-game social media platform, second-hand parts market, vertical floor expansion, `CafeID` architecture, Tripo AI + Blender pipeline. |
| 1.3 | 15 Dec 2026 | User's v1.3 merged into this detailed plan, v1.3 winning every conflict: (1) one strictly linear milestone sequence M0–M18 (M0–M11 = v1.0 release, M12–M15 = Update v1.1, M16–M18 = Update v1.2); lettered milestones removed; (2) week estimates are internal pacing targets governed by quality gates; (3) core café loop (M0–M8) locked ahead of social media (M9) and polish/Steam launch (M10–M11); feature freeze at end of M9; (4) architecture rules: no Blueprint `Cast To`, C++ interfaces and multicast delegates, `CafeID` data model, free simultaneous purchasing; (5) fictional online store with physical delivery boxes replaces the launch city shops; (6) 3-person team roles and discipline rules. Changes listed in §2.2. |

---

# PART I — INSTRUCTIONS FOR THE IMPLEMENTATION AGENT

## 0. Read this first — non-negotiable project rules

You are the **lead C++ and systems architect** for **SHIFT**. This document (`Docs/MASTER_PLAN.md`, v1.3) is the single source of truth for the product vision, approved design decisions, architecture direction, production order, and acceptance criteria.

Your job is to implement the game in small, verifiable milestones. You are not authorized to redesign the product, silently change core decisions, or generate the entire game in one pass.

### 0.0 Strict sequential progression (anti-chaos protocol, v1.3)

- **Where we start:** always at **M0 — Project foundation**. Do not touch M1 or any gameplay feature until M0 is compiled, tested and explicitly approved by the user.
- **v1.0 release order:** `M0 → M1 → M2 → M3 → M4 → M5 → M6 → M7 → M8 → M9 → M10 → M11`.
- **Post-launch order:** `M12 → M13 → M14 → M15` (Update v1.1), then `M16 → M17 → M18` (Update v1.2).
- Never jump ahead, skip dependencies, or generate several milestones in one pass.
- **Timeline policy:** week estimates are internal pacing targets, not shipping deadlines. Never rush code or skip testing to meet a date; advance only when exit criteria pass.
- **One milestone per turn:** plan only the active milestone, list the exact files to create/modify, wait for user approval, implement, compile, test, document, and **stop**.

### 0.1 Mandatory workflow

For every milestone:

1. Inspect the current project, source files, assets, documentation, engine version, and Git state.
2. Read this document and all directly related design documents before changing anything.
3. Identify dependencies, risks, relevant Unreal Engine APIs, and the smallest complete implementation scope.
4. Write a short milestone implementation plan and list the exact files expected to change.
5. Implement only the approved milestone. Keep changes narrow and reversible.
6. Compile the project. Do not assume code compiles because it was generated.
7. Launch the project/editor when the milestone requires it.
8. Test the feature in the required configuration, including at least two game instances for multiplayer features.
9. Fix regressions caused by your changes.
10. Update `TASKS.md`, `CHANGELOG.md`, the relevant design document, and a test report.
11. Report what works, what was tested, what was not tested, known limitations, and the next safe step.
12. Stop at the milestone boundary and wait for approval before starting the next milestone (one milestone per turn, §0.0).

### 0.2 Never do these things

- Do not implement all milestones at once.
- Do not replace working systems just because a new architecture is easier to generate.
- Do not delete, rename, move, or bulk-regenerate assets without checking references and dependencies.
- Do not invent Unreal Engine classes, functions, plugin APIs, module names, or configuration keys. Verify them against the installed UE 5.9 headers, documentation, or engine examples.
- Do not claim a feature is complete unless it has been compiled and tested against its acceptance criteria.
- Do not leave fake implementations, empty event handlers, TODO-only systems, or placeholder success messages and report them as finished.
- Do not put important business rules only in Level Blueprint or UI Blueprint graphs.
- Do not make shared game state client-authoritative.
- Do not trust client-submitted prices, rewards, inventory quantities, customer satisfaction, quest completion, or cash balances.
- Do not add a plugin simply because it appears useful. Verify license, engine version, maintenance state, build compatibility, and whether the project can function without it.
- Do not introduce real-money gambling, player-to-player wagering, paid random rewards, real cryptocurrency, or real-money cash-out systems.
- Do not implement real-world actionable hacking or cybercrime instructions. Cyber incidents are fictional gameplay abstractions.
- Do not add content that contradicts the approved design without proposing the change and receiving approval.
- Do not use Blueprint `Cast To` chains for gameplay, UI or cross-actor communication (§0.5).
- Do not trust client-submitted XP gains, follower counts or engagement numbers.

### 0.3 Definition of done

A task is complete only when:

- The implementation exists in the project.
- C++ compiles without new errors.
- The editor or packaged build loads where applicable.
- The feature behaves correctly in its intended single-player/host/client context.
- Multiplayer state is validated on host and client where applicable.
- Important edge cases have been tested.
- No known regression has been hidden.
- Documentation and task status are current.
- The test report clearly separates **Passed**, **Failed**, **Not Tested**, and **Known Limitation**.
- `Docs/TASKS.md`, `Docs/CHANGELOG.md` and `Docs/TEST_REPORTS/` are updated.

### 0.4 Agent output format

At the end of every milestone, provide strictly:

1. **Milestone status:** Complete / Partially Complete / Blocked.
2. **Files created or changed:** exact relative paths.
3. **Implementation summary:** what now works, plus a step-by-step **Blueprint wiring guide** for the team for every new C++ node, delegate or interface.
4. **Build result:** exact build command/configuration and result.
5. **Test matrix:** host, client, two-player, four-player, disconnect, save/load as relevant.
6. **Known issues and technical debt:** no vague language; list reproducible issues.
7. **Documentation updated:** exact paths.
8. **Next milestone proposal:** stop and wait for explicit user approval.

### 0.5 Mandatory architectural standards (C++ / Blueprint hybrid, v1.3)

1. **No `Cast To` chains (no heavy hard references).**
   - Do not use or recommend Blueprint `Cast To` nodes for gameplay interactions, UI updates or cross-actor communication.
   - Use **C++ interfaces** (`ISHIFTInteractable`, `ISHIFTInstallable`, ...) for all world interactions.
   - Use **C++ multicast delegates** (`UPROPERTY(BlueprintAssignable)`) for every data/state change (cash changed, follower count changed, PC state changed, order delivered), so UMG widgets bind to events instead of polling on Tick or casting.
   - Provide clean, safe subsystem/static getters in C++ for core data access (`USHIFTEconomySubsystem`, `ASHIFTGameState`).
   - (Agent's interpretation, to confirm: type-safe `Cast<>` inside C++ implementation code is not covered by this Blueprint rule, but must not be used to bypass interfaces between gameplay systems.)
2. **C++ core + Blueprint presentation split.**
   - **C++ (agent's responsibility):** replication, Server/Client RPCs, GameState, PlayerState, `CafeID` data arrays, structs, `UDataTable` integration, compatibility math, wear timers, social media engagement math, save/load serialization. Expose cleanly with `UPROPERTY(BlueprintReadWrite)`/`BlueprintReadOnly` and `UFUNCTION(BlueprintCallable)`.
   - **Blueprint/UMG (team's responsibility):** UI widgets (café PC OS, social media app, store app), animations, sound cues, particle effects, level placement. Always give clear step-by-step Blueprint wiring instructions when exposing new C++ nodes.
3. **4-player listen-server authority (zero dedicated-server cost).**
   - 1–4 players via Steam Online Subsystem using `AdvancedSessions` / `AdvancedSteamSessions`, verified on UE 5.9 at M0/M1 and kept behind the session interface (§30.6).
   - Clients only send intent (`Server_RequestPurchase`, `Server_InstallPart`, `Server_PostSocialPhoto`). The host validates range, state and atomic cash balance before changing state and replicating via `Replicated`/`RepNotify`.
   - **Free simultaneous purchasing:** in co-op, all players can shop at the same time without host approval pop-ups. Atomic server-side deduction guarantees that two players buying with the last money at the same moment never cause a negative balance or duplicated items.
4. **Future-proof `CafeID` data architecture** (§8.1A). Never hardcode a single global cash variable or a single shop owner.
5. **Modular `UActorComponent` and `UDataTable` design.**
   - Never bloat `ASHIFTCharacter` or `ASHIFTGameMode`; isolate logic in components and subsystems (`USHIFTInteractionComponent`, `USHIFTPCAssemblyComponent`, `USHIFTSocialMediaComponent`, `USHIFTEconomySubsystem`).
   - Never hardcode prices, hardware stats, wear rates or social media multipliers in C++. Drive balance values from `UDataTable` and `UDataAsset`.
6. **Build and compile discipline.**
   - Run an actual Development Editor build after every C++ change.
   - Tell the team to close Unreal Editor and run a full IDE/UBT build whenever headers, replicated `UPROPERTY` layouts or `USTRUCT` definitions change (avoid Live Coding corruption).
   - Never invent UE 5.9 APIs; verify against installed engine headers.

---

# PART II — PRODUCT DEFINITION

## 1. High concept

**SHIFT** is a first-person, 1–4 player online cooperative internet-café and creator-center management simulation.

A small group of friends takes over an outdated neighborhood internet café. Together, they repair old computers, welcome customers, manage stock and staff, pay bills, improve the network, respond to theft and cybersecurity incidents, host streamers and tournaments, and gradually transform the business into a well-known gaming and creator destination in the city.

The fantasy is not simply “buy machines and wait for money.” The fantasy is **running a living business together**. Players should naturally split responsibilities, help each other, react to unexpected problems, and see the consequences of their decisions in the same shared location.

### One-sentence pitch

> Build a neighborhood internet café with your friends, keep its customers happy, survive the chaos of daily operations, and grow it into the city's most talked-about gaming and creator hub.

### Signature promise (v1.1)

> You don't just manage an internet café. You build its computers by hand, repair them, choose its furniture, develop your own skills, and build your own gaming center together with your friends.

### Full concept (v1.3)

Players take over a run-down neighborhood café, buy parts or prebuilt systems from a fictional Amazon-style online store (and, post-launch, a risky second-hand market), physically assemble PCs in 3D, furnish the space, promote the business on a fictional in-game social media platform (Instagram/YouTube-style), maintain degrading hardware, and eventually expand vertically across several floors (VIP rooms, console lounge, cafeteria, e-sports arena) while competing against rival cafés.

All platforms, stores and brands in the game are fictional. "Amazon-style", "Instagram/YouTube-style" and similar phrases describe the kind of experience only; no real names, logos or UI copies are used (§4).

### Product category

- Cooperative life simulation.
- Small-business management.
- First-person interaction simulation.
- Light urban exploration.
- Social and event management.

### Core audience

Players who enjoy cooperative games, hands-on simulator tasks, progression, customization, management systems, and emergent funny situations with friends.

### Target experience

- Relaxed enough to socialize and plan.
- Busy enough that the team has meaningful work.
- Systems-driven rather than scripted-only.
- Readable and approachable for casual players.
- Deep enough for long-term upgrades and optimization.

## 2. Locked design decisions

These decisions are approved and should not be changed without explicit user approval.

| Area | Approved decision |
|---|---|
| Engine | Unreal Engine 5.9 baseline |
| Game type | Online cooperative simulation; post-launch competitive rival-café mode (v1.3) |
| Players | 1–4 players |
| Perspective | First-person |
| World | v1.0: the café and its street front, supplied through the online store with delivery boxes; compact explorable city neighborhood in Update v1.2 (M16) (v1.3) |
| Business ownership | v1.0: one jointly managed café; post-launch rival cafés per `CafeID` (M17) (v1.3) |
| Economy | One shared balance per café, stored in `CafeData[CafeID]`; at launch every player is on `CafeID = 0` (v1.3) |
| Camera | First-person in gameplay |
| Code | C++ for core rules; Blueprint for configuration and presentation |
| First platform | Windows PC |
| Distribution target | Steam, subject to integration validation |
| Session model | Listen server for the initial game |
| Saving | Host-managed save for initial release |
| Gambling | No casino, wagering, paid random rewards, or real-money gambling |
| Mining | Fictional in-game production only; no real cryptocurrency or cash-out |
| Illegal activity | Optional fictional risk/event mechanics; disabled by default until separately approved |
| Art style (v1.1) | High-quality stylized 3D; not photorealistic |
| Asset pipeline (v1.1) | Blender for modelling, UV, rigging/animation and asset preparation; Unreal Engine 5.9 for materials, lighting, interaction, animation and scenes |
| Modular hardware (v1.1) | PCs are never a single mesh: case, motherboard, CPU, GPU, RAM, storage, PSU, cooling, fans and monitor are separate, swappable assets |
| PC acquisition (v1.1) | Players can buy prebuilt systems or buy parts one by one and build a PC themselves |
| PC assembly (v1.1) | Physical, in-world 3D assembly (place case on desk, open panel, install parts, close, power on) — not menu-only part selection; built on shared mount points, not per-PC bespoke animations |
| Hardware wear (v1.1) | Every installed component has its own condition value; parts wear, fail and need maintenance or replacement |
| Player skills (v1.1) | Per-player skill levels earned through XP from doing the work; they reward specialization but never lock anyone out of a task |
| Furnishing (v1.1) | Desks, chairs and decorations are bought from a store and placed freely; quality affects comfort, appearance and layout affects capacity and flow |
| Milestone order (v1.3) | One linear sequence M0–M18; M0–M11 = v1.0 release, M12–M15 = Update v1.1, M16–M18 = Update v1.2 (§36) |
| Feature freeze (v1.3) | At the end of M9; M10–M11 are bug fixing, optimization and launch only |
| Blueprint architecture (v1.3) | No Blueprint `Cast To` chains; C++ interfaces and multicast delegates (§0.5) |
| Session provider (v1.3) | Steam Online Subsystem through AdvancedSessions / AdvancedSteamSessions, behind a session interface, verified on UE 5.9 |
| Purchasing (v1.3) | Free simultaneous purchasing by all co-op players; atomic server-side deduction |
| Store (v1.3) | Fictional online store app with physical delivery boxes at launch; physical city shops in M16 |
| Social media (v1.3) | Fictional in-game social platform with data-driven engagement driving demand (M9) |
| Save (v1.3) | Early save/load at M5; skills saved per Steam ID in the host save |
| Asset sourcing (v1.3) | Tripo AI for decorative props, Fab stylized packs and Blender base meshes; every asset cleaned in Blender before import (§25A) |
| Lighting (v1.3) | Lumen |
| Team (v1.3) | 3 developers with fixed responsibilities (§36.4) |
| Module name (v1.3) | Keep the existing `InternetCafe` module (`Source/InternetCafe/`); classes use `SHIFT` prefixes; content under `Content/SHIFT/` |

### 2.1 v1.1 resolutions of earlier text

The user approved the v1.1 systems as core features. Where they collide with v1.0 text, v1.1 wins:

1. **Art direction:** §25's "modern, believable" lounge is now delivered in a **stylized** (non-photorealistic) style; Pillar 6 and §25 are updated accordingly.
2. **Production order:** PC building, the stores, furniture, wear and skills now come **before** the customer simulation (§36). Settled in v1.3: the economy is built together with the store in M5.
3. **Roles and specializations:** §6's four optional specializations are replaced by the six skill categories of §6.1, keeping the "no class locks" rule.
4. **Persistence:** skills are per-player while saving is host-managed; skill data is stored in the host save keyed by stable player identity (§31.2).
5. **Session plugin:** the project already contains the AdvancedSessions / AdvancedSteamSessions plugins (descriptor reports version 5.8). They are the chosen session provider (v1.3), must be validated on UE 5.9 at M0/M1 (§34), and must stay behind the session interface (§30.6) so the game does not depend on them directly.

### 2.2 v1.3 resolutions of earlier text

The user's v1.3 wins every conflict with v1.0/v1.1:

1. **Roadmap:** v1.1's lettered milestones M4A–M4D are gone. The old milestone numbers no longer apply; §36–§55 hold the only valid sequence.
2. **Rival cafés / PvP:** v1.0 listed player-owned rival businesses as a non-goal. They are now a post-launch mode (M17) built on `CafeID`. PvP *combat* remains a non-goal.
3. **Spending permissions:** v1.0 §8.7's host confirmation for large purchases is replaced by free simultaneous purchasing.
4. **City and shops:** the city with physical suppliers moves from the core game to Update v1.2 (M16); v1.0 supplies the café through the online store and delivery boxes.
5. **AI-generated and store assets:** v1.0 §25 discouraged AI assets. v1.3 allows Tripo AI for decorative props and Fab stylized packs, with mandatory Blender cleanup and review (§25A).
6. **Advanced assembly mode** moves to M12.
7. **Settled questions:** economy timing (M5), co-op assembly on one PC, module name `InternetCafe`, skills per Steam ID, six skills.

## 3. Design pillars

### Pillar 1 — Cooperative work is the main attraction

The game must make four players feel like colleagues and co-owners. There should be multiple useful jobs at the same time, without forcing rigid character classes.

### Pillar 2 — One connected business simulation

Customers, hardware, internet quality, pricing, cleaning, staff, stock, security, events, and reputation must influence one another. Avoid disconnected minigames that have no effect on the business.

### Pillar 3 — A small but believable living city

The city should provide useful suppliers, competitors, errands, and points of interest. It should not be a large empty open world. (v1.3: the city arrives in Update v1.2, M16; v1.0 focuses on the café itself.)

### Pillar 4 — Hands-on tasks with systemic outcomes

Players should physically interact with equipment, stock, doors, workstations, cameras, and service counters. The action should update the simulation, not merely play an animation.

Building a PC part by part on a desk is the flagship example of this pillar (§9.7–§9.10).

### Pillar 5 — Long-term progression with meaningful trade-offs

Better equipment costs more, premium services need better infrastructure, larger spaces increase expenses, and high customer expectations require better service.

### Pillar 6 — Strong visual identity

The game should look like a polished contemporary gaming business, not a generic low-effort simulator. Materials, lighting, props, signage, UI, sound, and spatial layout must feel coherent.

The look is **high-quality stylized 3D**, not photorealism: clean, characterful models with readable shapes, consistent across every asset (§25, §25A). This keeps a strong identity at a scale a small team can produce.

## 4. Explicit non-goals for the initial release

Do not expand the initial scope into:

- A huge seamless open world.
- Hundreds of active NPCs.
- MMO-scale multiplayer.
- Dedicated servers before the listen-server product is proven.
- Player-owned rival businesses in the same session (v1.3: planned post-launch as M17, not in v1.0).
- Competitive PvP combat (rival cafés compete only through business, never combat).
- Real brand licensing dependencies.
- Real cryptocurrency, blockchain, wallets, trading, or cash-out.
- Casino games, betting, roulette, slots, loot-box gambling, or player wagers.
- Real-world hacking tutorials or executable cyberattack mechanics.
- Complex law-enforcement simulation.
- Console release before PC foundations are stable.

---

# PART III — GAMEPLAY EXPERIENCE

## 5. Main gameplay loops

### 5.1 Moment-to-moment loop

1. Notice a need, customer, warning, or opportunity.
2. Move to the relevant object or person.
3. Interact with the object or accept a task.
4. Perform a short hands-on action or management decision.
5. The simulation updates: customer satisfaction, business money, equipment state, stock, reputation, or incident progress.
6. The player returns to another useful activity.

Examples:

- A customer reports a slow PC. A player checks the workstation, identifies a faulty component, replaces it, and the workstation's service quality improves.
- The stock shelf is nearly empty. A player checks inventory, places a supplier order, receives the delivery, and restocks the counter.
- A security alert appears. One player checks camera feeds while another secures the storage room and a third continues serving customers.

### 5.2 Business-day loop

1. **Preparation:** inspect machines, clean the café, restock products, review bills, assign staff, and choose opening hours.
2. **Opening:** customers arrive according to demand, local events, reputation, weather/time conditions if implemented, and current service capacity.
3. **Operations:** serve customers, maintain equipment, process payments, manage queues, and solve incidents.
4. **Peak period:** customer flow increases; unexpected events and special visitors can create pressure.
5. **Closing:** customers leave, machines are checked, stock and cash are reconciled, expenses are calculated, and the daily report is generated.
6. **Planning:** spend or save shared funds, accept new objectives, and prepare the next day.

The day length must be configurable. Do not hardcode final day duration before playtesting. Early prototype can use a short accelerated day for iteration.

### 5.3 Long-term loop

- Earn revenue and protect profit.
- Improve reputation and customer loyalty.
- Upgrade hardware and facilities.
- Unlock new rooms and service categories.
- Recruit and train staff.
- Attract streamers and run tournaments.
- Expand into a premium gaming and creator center.
- Reach city-wide milestones and unlock new business challenges.
- Build better PCs, keep them healthy, furnish the café, and level up personal skills.

### 5.4 Connected systems loop (v1.1)

No v1.1 feature may be built as an isolated minigame. PC building, stores, furniture, wear and skills must feed the same business simulation (Pillar 2).

Example business day:

1. Four players open the café.
2. Customers start renting computers.
3. A case fan in one computer fails (§9.11).
4. The player specialised in Technical Service opens the PC and replaces the fan (§9.9, §6.1).
5. Another player buys a new gaming chair and places it (§12B).
6. Customer satisfaction rises (comfort factor, §11.1).
7. Day-end revenue is calculated (§5.2).
8. The team spends the money on new graphics cards and desks (§12A, §12B).
9. Next day they can serve more customers.

As this loop repeats, new tasks, parts, better furniture and bigger venues unlock (§22).

**Dependency map:**

| Source system | Feeds into |
|---|---|
| PC parts and assembly | Workstation performance score → customer fit → satisfaction and price tier |
| Component wear | Faults → incidents/events → repair tasks → expenses (replacement parts) |
| Furniture quality | Comfort score → satisfaction; appearance → decoration score → reputation |
| Furniture layout | Seat capacity, walking routes, customer access → demand capacity |
| Stores | Shared balance (expenses) → delivery boxes → inventory (parts, furniture as items) |
| Social media (v1.3) | Hardware tier + decoration + cleanliness → followers → customer demand and customer tier |
| Player actions | Skill XP → speed/quality bonuses on those same actions |

## 6. Player roles without class locks

Players do not select permanent classes. Any player can do any available task. Skills or experience may improve efficiency, but must not prevent other players from participating.

v1.1 replaces the v1.0 list of four suggested specializations with the skill system below. Technician maps to Technical Service/Hardware Knowledge, Operator to Customer Service, Security specialist to Security. The v1.0 Event manager has no matching skill yet (open question in §62).

The team should be able to complete all essential tasks even if only one or two players are present. Staff AI and scalable customer demand should help smaller groups.

### 6.1 Player skill system (v1.1)

Every player has their own skill levels. Players keep a reason to play beyond earning more money: developing their own character.

| Skill | Covers | Example benefits as it levels |
|---|---|---|
| Technical Service | PC assembly and repair | Faster repairs; more successful assembly; fewer assembly mistakes; diagnosing advanced faults |
| Hardware Knowledge | Part compatibility and performance | Better part selection hints; spotting system bottlenecks; analysing cooling and power problems; optimising PC performance |
| Business Management | Income, expenses, customer management | Better budget insight; supplier advantages; staff efficiency; new business investments |
| Customer Service | Satisfaction and service quality | Faster service; resolving complaints; handling VIP customers; raising satisfaction |
| Security | Theft and incident response | Spotting suspicious customers earlier; improving security systems; faster incident response |
| Design & Decoration | Decoration and layout | More efficient layouts; decoration score; new furniture and theme options; more attractive venue |

**Levels:** 1–10 per skill (initial range, tunable). The character screen shows each skill's level and progress.

**Earning XP — players learn by doing:**

| Action | XP to |
|---|---|
| Assembling a computer | Technical Service |
| Diagnosing a fault | Hardware Knowledge |
| Satisfying a customer | Customer Service |
| Making a profit | Business Management |
| Catching a thief | Security |
| Redesigning the café | Design & Decoration |

**Balance rule (locked):** the skill system encourages specialization inside the team; it must not make one player strictly superior. A high Technical Service player is faster and makes fewer mistakes, but every player can still do basic assembly and repair. Skills give efficiency and quality bonuses and may unlock *advanced* options (e.g. advanced diagnostics, extra furniture themes); they never gate the essential tasks of the core loop.

**Rules:**

- XP is granted only by the server, from authoritative outcomes (a completed assembly, a resolved fault), never from client claims.
- XP grants are idempotent per action ID.
- Anti-farming: repeated trivial loops (e.g. disassembling and reassembling the same PC, placing and removing the same chair) give diminishing or zero XP. Exact rules are tuned in playtests.
- Skill effects are data-driven modifiers (duration multipliers, error chance, unlock flags), not hardcoded branches.
- Skills are saved per Steam ID in the host save (§31.2).

## 7. Interaction framework

Create one consistent interaction system.

### Requirements

- Contextual interaction prompt.
- Short and long interactions.
- Hold-to-interact support for selected actions.
- Server validation for state-changing actions.
- Clear feedback for unavailable, busy, locked, or invalid interactions.
- Interaction range and line-of-sight validation where appropriate.
- Shared object state visible to all players.
- Avoid duplicate simultaneous actions on a single-use object.

### Interaction categories

- Inspect.
- Use.
- Pick up / place down.
- Repair.
- Clean.
- Stock / restock.
- Purchase / confirm purchase.
- Open / close.
- Configure.
- Start / stop service.
- Accept / complete task.
- Respond to incident.
- Install / remove PC component (v1.1).
- Place / move / rotate furniture and decoration (v1.1).

### Multiplayer rule

The owning server validates the interaction, applies the state change once, and replicates the resulting state. The client can show immediate local feedback, but must not authoritatively apply shared changes.

---

# PART IV — BUSINESS AND GAMEPLAY SYSTEMS

## 8. Shared business economy

### 8.1 Core rule

There is one shared business cash balance per café. It belongs to the business, not to an individual player. All players of that café can view the balance and transaction history.

### 8.1A `CafeID` data architecture (v1.3, locked)

- Never hardcode a single global cash variable or a single shop owner.
- Business data lives in a replicated `TArray<FSHIFTCafeData>` on `ASHIFTGameState`, indexed by `CafeID` (0, 1, 2, 3). `FSHIFTCafeData` holds at least the balance, transaction summary, reputation, social account/followers and owned-floor state; component instances, inventory and placed furniture carry the `CafeID` that owns them.
- **Launch mode (v1.0, 1–4 co-op):** all players are assigned `CafeID = 0` and share one café, one balance and one social media account.
- **Update v1.2 mode (M17, competitive 2v2 / 4-way):** players can be assigned different `CafeID`s and run rival cafés in the same city with separate balances, separate social accounts and direct customer competition.
- Every server action validates that the requesting player belongs to the `CafeID` whose data it changes.
- Balance changes broadcast through an `OnMoneyChanged` multicast delegate (§0.5).

### 8.2 Income sources

- PC workstation rental.
- Premium workstation rental.
- Private/VIP room rental.
- Food and beverage sales.
- Accessory or peripheral rental where supported.
- Streaming room rental.
- Tournament/event income.
- Arcade skill-game income with transparent fixed rewards or service fees.
- Fictional mining production, when unlocked and enabled.
- Sponsorship contract payouts from fictional brands (v1.3, M13).

### 8.3 Expense sources

- Rent.
- Electricity.
- Internet service.
- Staff wages.
- Product stock and supplier orders.
- Computer components and prebuilt systems.
- Furniture and decoration (v1.1).
- Used parts (v1.3, M12).
- Social media ad campaigns (v1.3, M9).
- Upper-floor purchases (v1.3, M14).
- Repairs and maintenance.
- Facility upgrades.
- Security systems.
- Event setup and prizes.
- Taxes or business fees if included in the design.

### 8.4 Transaction model

Every business transaction must be created by a server-side economy service and contain:

- Unique transaction identifier.
- Transaction category.
- Positive or negative amount with explicit direction.
- Source and destination/reason.
- In-game day/time reference.
- Initiating player or system identifier.
- Related object/order/quest/incident identifier where applicable.
- Server validation result.

### 8.5 Transaction safety

- Never trust a client-supplied balance or amount.
- Recalculate costs and rewards on the server from authoritative data.
- Use idempotency/request IDs so retries cannot charge or reward twice.
- Reject negative, zero-invalid, overflow, or impossible transactions.
- Log rejected transactions for debugging.
- Do not replicate every ledger record if only a summary is needed; replicate current balance and selected recent records.
- Use integer minor units for money (for example, cents) rather than floating-point currency calculations.

### 8.6 Pricing model

Prices should be data-driven. Final values must be tuned through playtesting.

Possible pricing inputs:

- Service tier.
- Workstation quality.
- Duration.
- Business reputation.
- Current demand.
- Optional event modifiers.

Avoid excessive dynamic pricing that feels unfair. Players should see prices before using a service.

### 8.7 Shared spending permissions

v1.3 (locked): **free simultaneous purchasing.** In co-op, all players can open the store and buy at the same time without waiting for host approval pop-ups. The server deducts atomically, so two players buying with the last money at the same moment never cause a negative balance or item duplication. (This replaces v1.0's host confirmation for large purchases.)

Provide a transaction history UI so players understand where money went.

## 9. Computer and workstation simulation

This is a signature system. Computers should be physical, upgradeable business assets.

### 9.1 Workstation states

- Unconfigured.
- Available.
- Reserved.
- Occupied.
- In use.
- Needs cleaning.
- Needs maintenance.
- Broken.
- Offline.
- Under upgrade.

### 9.2 Hardware categories

Use fictional or licensed-safe generic hardware naming unless real brand licensing is secured. Prebuilt systems and parts use fictional in-game brands.

Internal components (each a separate item and a separate model):

| Part | Variants / data that matter |
|---|---|
| Case | Mini Tower, Mid Tower, Full Tower; supported motherboard form factors; max GPU length; max CPU cooler height; radiator mounts; fan slots; drive bays |
| Motherboard | Form factor; CPU socket; RAM generation (DDR) and slot count; M.2 slots and supported interfaces (SATA / NVMe); SATA ports; expansion slots; power connectors |
| CPU | Performance tier; socket; power/heat output |
| GPU | Performance tier; physical length; power draw; heat output; power connectors |
| RAM | DDR generation; capacity; speed; modules per kit |
| Storage | HDD; 2.5" SATA SSD; M.2 SSD (SATA or NVMe) |
| PSU | Wattage; efficiency tier; available connectors |
| Cooling | CPU air cooler (height); liquid cooler (radiator size); case fans |
| Thermal paste | Consumable; affects heat transfer between CPU and cooler |
| Cables and screws | Consumables needed for assembly and cable management |

Peripherals and workstation furniture:

- Monitor.
- Keyboard.
- Mouse.
- Headset.
- Microphone and webcam (creator setups).
- Chair and desk tier (now real items from the furniture store, §12B).

### 9.3 Simulated performance

The game does not need to run actual third-party games. It needs a readable simulated hardware rating used by customer requirements and service tiers.

Example derived scores:

- Gaming performance.
- Stability.
- Load speed.
- Comfort/peripheral score.
- Reliability/condition.

The formula must be configurable and documented. Avoid one component making all other components irrelevant.

### 9.4 Computer actions

- Inspect specifications.
- Inspect component condition (v1.1).
- Assemble from parts / disassemble (v1.1).
- Turn on / shut down.
- Diagnose a fault.
- Replace component.
- Upgrade component.
- Clean dust.
- Apply maintenance.
- Restore network connection.
- Return workstation to service.

### 9.5 Repair gameplay

Create short, readable repair tasks, not frustrating precision simulations. Early repairs can use inspection steps and component selection. More advanced repairs can introduce timed or multi-step tasks, but must remain accessible in co-op.

### 9.6 Acceptance criteria

- A workstation has one authoritative state.
- Two clients see the same state.
- Two players cannot both complete the same repair and duplicate the reward.
- Customer requirements can evaluate the workstation score.
- Upgrades affect performance, service tier, customer fit, or reliability.

### 9.7 Component instances (v1.1)

Because parts wear individually and move between storage, cases and stores, a component is not just a definition:

- **Component definition** (data asset): stable ID, category, fictional brand/model name, stats, compatibility attributes, price, mesh, mount type.
- **Component instance** (runtime/save): unique instance ID, definition ID, condition values, hours in use, current location (inventory slot, PC slot, store, dropped in world).

A PC is a set of installed component instances, each in a named slot. The workstation performance score (§9.3) is derived from installed instances and their condition.

### 9.8 Compatibility rules (v1.1)

Players cannot install any part in any PC. A server-side compatibility validator checks every install and the full build before first power-on:

| Check | Rule |
|---|---|
| CPU – Motherboard | Socket must match |
| RAM – Motherboard | DDR generation must match; module count ≤ free slots |
| Motherboard – Case | Case must support the motherboard form factor |
| GPU – Case | GPU length must fit the case |
| PSU – System | PSU wattage must cover total estimated draw plus a configurable headroom |
| Cooling – Case | Air-cooler height and radiator size must fit the case |
| M.2 SSD – Motherboard | A free M.2 slot must exist **and** support the drive's interface (SATA or NVMe) — the physical slot alone is not enough |

When a part is incompatible, the player gets a clear message instead of a silent failure, for example:

- "This motherboard does not support this RAM generation."
- "The case is not long enough for this graphics card."
- "The power supply's capacity is insufficient."
- "The CPU socket is incompatible."
- "This M.2 slot does not support this storage type."

Rules are data-driven attributes on definitions, not per-model special cases. Hardware Knowledge skill (§6.1) may surface warnings earlier (e.g. while browsing the store) but never changes the rules.

### 9.9 Physical 3D assembly (v1.1)

PC assembly is a real 3D interaction, not a menu. Reference flow:

1. Place the empty case on a desk or repair bench.
2. Open the side panel.
3. Install the motherboard.
4. Seat the CPU.
5. Apply thermal paste.
6. Mount the CPU cooler.
7. Install RAM.
8. Install SSD/HDD.
9. Install the graphics card.
10. Mount the PSU.
11. Connect cables.
12. Connect fans.
13. Close the side panel.
14. Power on and test.

Every step has an animation, sound and player interaction.

**Assembly modes:**

- **Quick assembly:** fewer steps, snapping parts in; accessible to everyone.
- **Simple assembly:** the reference flow without fine detail.
- **Advanced assembly (Update v1.1, M12):** more steps (e.g. cable routing, individual fan headers); more Technical Service XP. v1.0 ships Quick and Simple modes only.

Players never have to drive every screw one by one for realism's sake.

**Implementation rule (locked):** build assembly on **shared mount points** (named sockets on case and motherboard meshes: `Mount_Motherboard`, `Mount_CPU`, `Mount_RAM_0..n`, `Mount_M2_0..n`, `Mount_GPU`, `Mount_PSU`, `Mount_Fan_0..n`, ...) and swappable parts. Do not author bespoke animations per PC model. Any GPU model must fit any compatible case through the same mount type.

**Multiplayer:** the build in progress is server-authoritative. Locked in v1.3: several players may work on the same case together; each install/remove is a separate server transaction that claims one slot, so two players racing for the same slot result in exactly one success. A disconnect releases any slot claim and leaves already-installed parts installed.
**First power-on test:** the server evaluates the build. A failed test explains the cause (missing part, incompatible part, cable not connected). Assembly mistakes may be possible in advanced mode; skill lowers their chance.

### 9.10 Repair bench (v1.1)

A repair/assembly bench is a placeable furniture item with assembly mount space, tool storage and better lighting. PCs can also be serviced in place at a desk; the bench speeds up work or allows advanced repairs (tunable).

Service tools (screwdriver, thermal paste, screws, cleaning supplies) are inventory items.

### 9.11 Component condition and wear (v1.1)

Every installed component has its own **condition value (0–100)**. The workstation also shows an **overall condition** derived from its parts.

Example inspection panel (illustrative values; real values come from the simulation):

| SHIFT GAMING 04 | Condition |
|---|---|
| **Overall** | **64 / 100** |
| Graphics card | 72 |
| CPU cooler | 42 |
| RAM | 90 |
| SSD | 78 |
| Case fans | 35 |
| PSU | 83 |

**Wear factors:**

- Operating hours.
- Temperature.
- Dust build-up.
- Insufficient cooling.
- Electrical problems.
- Usage intensity.
- Delayed maintenance.

Wear is evaluated by the server at controlled intervals (e.g. per in-game hour or on session end), never per frame.

### 9.12 Faults (v1.1)

| Part | Possible problem |
|---|---|
| Fan | Noise or stopping |
| CPU cooler | Overheating |
| GPU | Performance drop or failure |
| HDD | Slowdown and failure |
| SSD | Falling health value |
| PSU | Power instability |
| RAM | Memory errors |
| Thermal paste | Worse heat transfer |

Faults follow the Event Director rules (§15): they become readable (noise, heat warning, customer complaint, slowdown) before they become a breakdown, and low condition raises fault probability rather than triggering a fixed timer.

### 9.13 Maintenance and replacement (v1.1)

- Maintenance (dust cleaning, re-applying thermal paste, fan cleaning) can raise condition or reduce fault risk.
- Not every problem is fixed by cleaning: some parts must be replaced with a new component instance.
- Replaced parts become broken/used items that can be discarded (resale or recycling is a later decision, §62).
- Diagnosing the faulty part is a gameplay step; Hardware Knowledge and Technical Service speed it up.

### 9.14 Acceptance criteria for v1.1 hardware systems

- An incompatible part is rejected by the server with the correct readable reason.
- A compatible PC built part-by-part powers on and produces a performance score.
- Two clients see the same build progress; two players cannot install a part into the same slot.
- Each component instance keeps its own condition through save/load.
- Wear increases with use and heat; maintenance and replacement measurably restore performance/reliability.
- A replaced component is charged once and the old one is removed once.

## 10. Customer AI and customer lifecycle

Customers are core simulation actors, not decorative crowds.

### 10.1 Customer archetypes

Initial archetypes:

1. Budget student — sensitive to price; accepts modest equipment.
2. Competitive gamer — values frame-rate tier, low latency, and stable machines.
3. Casual gamer — values availability, comfort, and friendliness.
4. Streamer/creator — values a private room, stable network, quietness, and premium equipment.
5. VIP customer — expects fast service and high quality; pays more but is less tolerant of failure.
6. Social group — prefers adjacent machines and may arrive with friends.
7. Difficult customer — may complain more often; must still behave fairly and legibly.
8. Loyal regular — returns more often when previous experiences were positive.

### 10.2 Customer lifecycle state machine

Recommended high-level states:

- Spawn/SelectDestination.
- TravelToCafé.
- EnterCafé.
- EvaluateServices.
- QueueOrSelectWorkstation.
- RequestService.
- Pay.
- TravelToWorkstation.
- UseWorkstation.
- RequestHelp (optional).
- FinishSession.
- EvaluateExperience.
- Exit.
- ReturnLater (scheduled through the spawn/demand system, not by keeping every customer active forever).

Each transition must have timeout and failure handling. Do not allow NPCs to remain permanently stuck in a queue or navigation state.

### 10.3 Customer decision inputs

- Budget.
- Desired service tier.
- Current workstation availability.
- Expected waiting time.
- Distance/path cost.
- Price.
- Hardware suitability.
- Business reputation.
- Cleanliness.
- Current noise/crowding.
- Friend/group preference.
- Customer personality.

Use a weighted utility/score model that can be inspected and tuned. Avoid a giant chain of hardcoded branches.

### 10.4 Customer demand director

A server-controlled demand manager should determine how many customers can reasonably be active based on:

- Business reputation.
- Day/time period.
- Local event modifiers.
- Service capacity.
- Available workstations.
- Current active NPC count.
- Player count and performance budget.

For the first playable build, target approximately 12–20 active customers as a tunable test range, not a hard product promise. Benchmark on the actual development hardware before increasing it.

### 10.5 Navigation and performance

- Use Unreal navigation systems appropriately.
- Keep customer AI server-authoritative.
- Avoid expensive per-frame logic for every customer.
- Use event-driven state transitions and staggered evaluations.
- Consider pooling or controlled spawn/despawn for customers.
- Do not replicate every cosmetic thought or internal AI variable.
- Replicate meaningful state: movement as needed, assigned service/workstation, interaction status, and visible outcomes.

## 11. Customer satisfaction, reputation, and loyalty

These are three separate systems.

### 11.1 Satisfaction

Per-customer satisfaction is a short-term evaluation of the current visit.

Potential factors:

- Hardware suitability.
- Network quality.
- Price fairness.
- Waiting time.
- Cleanliness.
- Staff service.
- Noise/crowding.
- Equipment comfort — includes chair and desk quality from the furniture store (v1.1).
- Venue appearance — decoration score from furniture and decoration (v1.1).
- Incident disruption.

Each archetype uses different configurable weights. A competitive gamer should care more about network and performance; a budget student should care more about price and availability.

Use normalized values and clamp results to a documented range, such as 0–100. Avoid changing satisfaction every frame. Update it on meaningful events or timed evaluation intervals.

### 11.2 Business reputation

Business reputation is a slower-moving public score influenced by:

- Aggregated visit outcomes.
- Completed events.
- Service consistency.
- Security incidents.
- Failed payments or outages.
- Special visitors.
- Business upgrades.

Reputation affects customer demand, special opportunities, and competitor responses. It must not instantly jump from one ordinary customer interaction.

### 11.3 Loyalty

Loyalty tracks repeat-customer preference. A customer who has several good visits may become a regular and provide predictable revenue or referrals. Loyalty should decay slowly and be affected by major negative experiences.

### 11.4 Feedback clarity

Customers must communicate why they are unhappy through readable barks, icons, short messages, or post-visit feedback. Do not show only a mysterious score change.

## 12. Inventory, suppliers, and delivery

### 12.1 Inventory categories

- Snacks and drinks.
- Cleaning supplies.
- Replacement PC components.
- Peripherals.
- Cables and network items.
- Security equipment.
- Event supplies.
- Furniture and decoration awaiting placement (v1.1).
- Service tools and consumables: screwdrivers, thermal paste, screws, cable ties (v1.1).

### 12.2 Inventory actions

- Inspect stock.
- Place supplier order.
- Pay from shared business funds.
- Wait for or collect delivery.
- Store items in designated storage.
- Restock shop counter or vending area.
- Use components in repairs/upgrades.

### 12.3 Supplier design

v1.3: suppliers are reached through the online store app (§12A) with delivery boxes in v1.0; city shops join in M16. Begin with a simple reliable order/delivery loop. Do not build a complex logistics simulation in the first prototype.

### 12.4 Acceptance criteria

- Stock decreases when an item is sold or consumed.
- Stock cannot become negative.
- A purchase creates exactly one expense transaction.
- A delivery adds the correct quantity exactly once.
- Clients see consistent stock and order status.

## 12A. Online store and computer purchasing (v1.1, updated v1.3)

v1.3: at launch the store is a **fictional Amazon-style e-commerce app** opened on the café PC (and the player tablet). It sells prebuilt PCs (5 tiers), individual components, peripherals, furniture, decorations, snacks/drinks and repair tools. Orders arrive as **physical delivery boxes** outside the café; players carry, unbox, and install or place the contents. Physical hardware and furniture shops in the city come with Update v1.2 (M16) and use the same catalogue.

Computer purchases offer two ways to buy.

### 12A.1 Prebuilt systems

Buy a whole computer in one purchase and place it in the café with no assembly. Prebuilt systems come at different price/performance levels (fictional brands):

| System | Level | Use |
|---|---|---|
| Basic Office | Cheap | Simple games |
| Entry Gaming | Entry | Low-to-mid performance |
| Gaming Pro | Mid | Competitive games |
| High Performance | Upper | High FPS |
| Extreme | Premium | The most powerful systems |

A prebuilt system is a normal set of component instances underneath, so it wears, breaks and can be upgraded exactly like a self-built PC.

### 12A.2 Individual parts

Choose every part and build a compatible PC yourself (§9.8–§9.9). Parts are usually the cheaper and more flexible route; prebuilts save time. Exact price relationships are tuned in the economy prototype.

### 12A.3 Rules

- Browsing happens in the store app (UMG, built by the team, bound to C++ delegates); purchases go through the server economy service (§8.4) as `Server_RequestPurchase` intents.
- Bought items become delivery boxes, then component instances or inventory items owned by the buyer's `CafeID`.
- Store catalogue is data-driven (`UDataTable`, §32).
- In M16 the city shops sell from the same catalogue; in-world shelves and display PCs arrive then.

## 12C. Second-hand / used parts market (v1.3, Update v1.1 — M12)

- A used-parts marketplace offers components 40%–60% cheaper than new.
- Used parts carry higher wear, dust, or hidden fault risks, generated by the server from data-driven tables when the listing is created.
- Hidden faults show up only through diagnosis or use; Hardware Knowledge (§6.1) helps spot them.
- Used parts are normal component instances (§9.7) and follow all wear, fault and compatibility rules.
- Not a loot box: the player always knows exactly which part they buy, its price and its visible condition. The only uncertainty is the part's hidden condition, like a real used part. Proposal: show a seller-rated risk level (low/medium/high) on the listing so the risk is informed (§62).

## 12B. Furniture, seating and decoration store (v1.1)

Players don't only buy computers; they design the café interior themselves.

### 12B.1 Desks

| Desk | Description |
|---|---|
| Economy desk | Cheap, plain, starter level |
| Gaming desk | More modern, tidy cable management |
| Premium desk | Large surface, custom design |
| Streamer desk | Room for multiple monitors and equipment |

### 12B.2 Seating

Seat quality affects customer comfort.

- Economy chair.
- Standard office chair.
- Gaming chair.
- Ergonomic chair.
- Premium chair.
- Streamer chair.

### 12B.3 Decoration

- Wall decor.
- Neon signs.
- Plants.
- Shelves.
- Rugs.
- Lighting.
- Trash bins.
- Air conditioning.
- Wall panels.
- Acoustic foam.
- Custom logo and signage.

### 12B.4 Placement system

Players buy furniture and decoration and place it where they want:

- Placement mode with move, rotate, and remove; grid/snap with a free-placement option (tunable).
- Validation: no overlap, no blocking doors or required routes, must be on a valid surface (floor/wall/desk).
- Placement and removal are server-authoritative and replicated.
- Moving furniture rebuilds navigation where needed (dynamic nav mesh modifiers); test performance.
- A workstation = desk + chair + PC + peripherals; the workstation actor links to the placed desk.

### 12B.5 Gameplay effects

- **Quality:** furniture tier affects customer comfort (§11.1) and the venue's appearance.
- **Decoration score:** an aggregate of decoration items and their placement; feeds satisfaction and slowly feeds reputation (§11.2). Design & Decoration skill improves it (§6.1).
- **Layout:** placement changes walking space, desk capacity and customer access. A crowded or blocked layout must have real costs (slower movement, unreachable seats, noise/crowding).
- Air conditioning reduces room heat and therefore hardware wear (§9.11) — stated in the user's v1.2 document. *Proposal (needs playtest):* acoustic foam lowers noise; lighting helps security visibility (§16.4).

## 13. Staff management

Staff are optional support systems that reduce repetitive chores; they should not remove the need for player participation.

v1.3 note: no milestone in M0–M18 currently includes staff (only security guards in M18). This section stays as design reference; scheduling is an open decision (§62).

### Initial staff roles

- Cashier/service assistant.
- Cleaner.
- Technician.
- Security guard.
- Stock assistant (later milestone).

### Staff attributes

- Wage.
- Skill level.
- Work speed.
- Reliability.
- Availability/shift.
- Assigned role.

### Staff rules

- Staff wages are expenses.
- Staff can handle simple routine tasks.
- Players handle emergencies, upgrades, special customers, and high-value decisions.
- Staff AI must use limited, predictable behaviors.
- Do not create a full employee life simulator in the first release.

## 14. Quest, objective, and progression task system

### 14.1 Quest categories

- Tutorial/onboarding.
- Daily business tasks.
- Weekly business targets.
- Technical maintenance tasks.
- Customer service tasks.
- Security incident tasks.
- Social/streamer tasks.
- Tournament/event tasks.
- Main story milestones.
- Optional exploration/errand tasks.

### 14.2 Objective types

- Reach a numeric count.
- Interact with a target.
- Repair an object.
- Deliver or restock items.
- Serve a customer type.
- Reach a satisfaction or reputation threshold.
- Complete an event.
- Prevent or resolve an incident.
- Purchase or install an upgrade.

### 14.3 Shared vs individual progress

The business progression is shared. Some onboarding tasks can be player-specific, but core business objectives must be visible to all players and update consistently.

### 14.4 Quest data

Use Data Assets/Data Tables or another verified data-driven approach. Do not hardcode every quest into a central switch statement.

Each quest definition should include:

- Stable ID.
- Display name and description localization keys.
- Category.
- Prerequisites.
- Objective definitions.
- Reward definition.
- Shared/individual flag.
- Repeatability and cooldown.
- Optional time limit.
- Failure/cancel conditions.

Rewards are issued on the server and must be idempotent.

## 15. Dynamic incidents and event director

Use a server-side Event Director to schedule and resolve systemic events.

### Event categories

- Equipment malfunction — driven by the component wear model (§9.11–§9.12), not random from nothing.
- Network outage.
- Power problem.
- Customer complaint.
- Special/VIP customer visit.
- Streamer opportunity.
- Theft attempt.
- Cybersecurity incident.
- Tournament opportunity.
- Supplier delay or stock problem.

### Event rules

- Use weighted selection with cooldowns.
- Avoid stacking multiple severe incidents without recovery time.
- Scale event frequency and difficulty to business stage and player count.
- Make incidents readable before they become catastrophic.
- Give players a response window and meaningful counterplay.
- Avoid unfair events that cannot be prevented or mitigated.
- Record event outcomes for reputation, economy, quests, and future demand.

### Difficulty progression

Early days teach one issue at a time. Later days can combine moderate issues, but the player should have unlocked tools to respond to them.

## 16. Theft and physical security

### 16.1 Approved framing

Theft is primarily an NPC incident directed against the business. The initial design does not require players to become thieves or receive rewards for robbing customers.

### 16.2 Theft targets

- Cash drawer.
- Storage inventory.
- Small peripherals.
- PC components.
- Unsecured equipment.

### 16.3 Thief NPC behavior

High-level behavior only:

1. Enter the business as a visitor or suspicious actor.
2. Evaluate an opportunity through abstract gameplay variables.
3. Attempt a theft when conditions permit.
4. React to staff, cameras, alarms, and player presence.
5. Escape, abandon the attempt, or be stopped.
6. Trigger a report and consequences.

Do not simulate real-world theft techniques or provide actionable security bypass instructions. The behavior should remain a fictional game AI system.

### 16.4 Security tools

- CCTV cameras and monitor station.
- Alarm system.
- Lockable storage.
- Security staff.
- Better lighting and visibility.
- Incident log.
- Equipment tracking/insurance-style recovery upgrade if approved.

### 16.5 Consequences

- Lost stock or money.
- Temporary business disruption.
- Reputation impact.
- Investigation objective.
- Recovery opportunity.

Security upgrades should reduce risk, not make the system permanently irrelevant.

## 17. Cybersecurity and hacker incidents

### 17.1 Fictional gameplay scope

Hacker attacks are abstract fictional events. Do not implement real attack code, real credential theft, real network intrusion tools, or real-world exploit instructions.

### 17.2 Incident types

- Temporary network disruption.
- Workstation lockout event.
- Fake payment alert.
- Customer account safety incident.
- Server-room service disruption.

### 17.3 Player counterplay

- Review an alert.
- Isolate an affected service through a simple in-game control.
- Run a fictional security scan.
- Restore a backup/configuration through a repair interaction.
- Upgrade firewall/security software.
- Call a fictional service provider or use a support objective.

### 17.4 Network quality

Customer internet experience can be represented through a simulated network quality score based on service tier, current load, infrastructure, and incidents. No real packet manipulation or network attack simulation is required.

## 18. Streamer and creator system

### 18.1 Streamer profiles

Each streamer has:

- Popularity.
- Preferred content style.
- Equipment expectations.
- Room/privacy requirements.
- Network quality requirement.
- Personality and service expectations.
- Visit schedule or opportunity conditions.
- Satisfaction and relationship score.

### 18.2 Facilities

- Basic streaming desk.
- Dedicated creator room.
- Acoustic treatment.
- Camera.
- Microphone.
- Lighting.
- Capture/streaming workstation.
- Network upgrade.
- Decoration and branding.

### 18.3 Outcomes

Successful visits can increase awareness and attract customers. Poor service can reduce the relationship and cause a missed opportunity. v1.3 (M13): a live stream from a VIP room creates a real-time popularity surge while it runs. The surge size, duration and after-effect are data-driven and tunable; avoid a permanent instant-viral jump.

Streamers are booked for VIP rooms from the vertical expansion (§22A); before M14 the basic streaming desk is enough for testing.

## 18A. In-game social media platform (v1.3 — M9)

A fictional Instagram/YouTube-style platform, accessible from the café management PC and each player's handheld tablet.

### 18A.1 Features

- **Photo and clip posting:** players take in-game photos (e.g. of a new high-end build, a neon setup or a busy room) and post them to the in-game feed.
- **Engagement algorithm (data-driven):** post quality = hardware tier + decoration score + cleanliness of what the photo shows. Quality generates likes, comments and followers.
- **Business effect:** followers raise daily customer demand (§10.4) and unlock higher-tier customers.
- **Targeted ad campaigns:** spend shared business funds on ads aimed at audiences (student-budget ads vs VIP/streamer ads).
- One social account per `CafeID` (§8.1A).

### 18A.2 Rules

- The client sends `Server_PostSocialPhoto` with the capture context; the server evaluates what the photo shows from authoritative world data (which PCs, furniture, cleanliness are in view) and computes engagement. The image itself is cosmetic and never used as proof of quality.
- Engagement, followers and ad results are calculated by the server and broadcast via delegates (`OnFollowersChanged`).
- Multipliers, decay and ad costs live in `UDataTable`s; nothing is hardcoded.
- *Proposal (agent, not in v1.3):* repeated posts of the same scene give diminishing engagement, and followers decay slowly without new activity, so the system stays a loop rather than a one-off (§62).
- `USHIFTSocialMediaComponent` / social service handles the logic; the UMG app is built by the team.

## 18B. Hardware and beverage brand sponsorships (v1.3 — M13)

- The café can sign contracts with **fictional** hardware and beverage brands.
- Reaching follower and reputation milestones unlocks contracts; displaying the brand's gear/posters in the café yields recurring daily payouts (user's v1.2 wording). Exact thresholds are data-driven.
- Payouts are server-issued once per business day per contract and appear in the transaction history.

## 19. Tournaments and events

### Features

- Event setup.
- Registration list.
- Participant/team slots.
- Schedule.
- Match or round progression.
- Spectator area.
- Fixed reward pool funded by the business or event sponsor.
- Event report and reputation result.

The initial version can simulate matches and results without implementing a full competitive game inside SHIFT. Use fictional games and fictional tournament brands unless licensing is secured.

## 20. Fictional mining system

### 20.1 Scope

Mining is a fictional business production mechanic. It does not connect to actual cryptocurrencies, blockchains, wallets, exchanges, or real-world money.

### 20.2 Legal mining loop

1. Unlock a server/storage room.
2. Purchase compatible production units.
3. Install and configure equipment.
4. Supply electricity and cooling capacity.
5. Pay operating costs.
6. Generate fictional credits/resources over business time.
7. Maintain equipment and improve efficiency (reuses the component condition/wear model of §9.11).

### 20.3 Risk and balance

- Production must not become a passive infinite-money exploit.
- Electricity and equipment depreciation must be visible.
- Mining must compete with café needs for power, space, and cash.
- The economy must be tuned so ordinary café service remains viable and central.

### 20.4 Optional illegal-mode decision

A fictional unauthorized-operation variant is **not approved for the initial build**. Keep the system architecture data-driven so a future content decision can add or exclude risk events, but do not implement hidden electricity theft, evasion techniques, or other realistic criminal instructions. Default configuration must keep illegal-operation content disabled.

## 21. Arcade and entertainment zone — non-gambling design

Include skill-based or transparent entertainment:

- Racing simulator.
- Basketball arcade.
- Reaction/reflex game.
- Trivia.
- Air hockey.
- Score-based competitions.

Rules:

- No casino.
- No roulette, slots, dice betting, or chance-based wagering.
- No player-to-player betting.
- No paid random rewards.
- No real-money gambling or cash-out.
- Rewards, when present, must be fixed in advance or earned through demonstrated skill.

This keeps the entertainment area focused on arcade activity and competitions rather than gambling.

## 22. Business expansion and progression

### Example business tiers

**Tier 0 — Struggling neighborhood café**
- Small room.
- Basic counter.
- Old workstations.
- Minimal storage.
- Low customer capacity.

**Tier 1 — Reliable local café**
- Better PCs.
- Improved internet.
- Basic staff support.
- Clean and organized space.
- Growing regular customers.

**Tier 2 — Gaming lounge**
- Premium workstation section.
- Better seating and lighting.
- Arcade corner.
- Expanded inventory.
- Security system.

**Tier 3 — Creator hub**
- Streamer studio.
- VIP/private room.
- Better network infrastructure.
- Event facilities.
- Higher-value customers.

**Tier 4 — City destination**
- Expanded venue.
- Tournament space.
- Multiple service areas.
- Strong reputation.
- Advanced staff and operations.

Tier names and unlock conditions are tunable. Do not hardcode large fixed costs before economy playtests.

v1.3 note: in v1.0 (M0–M11) the café is a single floor. The tier features above arrive across releases: arcade and security in M18, streamer studio/VIP in M14, tournament space in M15. The tiers are progression labels, not milestones.

## 22A. Vertical multi-floor expansion (v1.3 — M14–M15)

The café grows **upward** in the same building instead of moving to a bigger venue.

- Players purchase upper floors with shared funds.
- Floors unlock: soundproof VIP streamer rooms/booths, console gaming lounge, full cafeteria/kitchen (M14), and a top-floor e-sports tournament arena (M15).
- Each floor adds capacity; *proposal:* it also adds running costs (rent/electricity scaling) so expansion is a trade-off (Pillar 5).
- Floors are owned per `CafeID`.
- The starting building is designed with the vertical expansion in mind (stairs/elevator location reserved in the M3 blockout), so later floors do not require rebuilding the ground floor.

---

# PART V — WORLD, LEVEL, AND CONTENT DESIGN

## 23. City scope

The world is a compact, carefully designed neighborhood. Density and useful activities are more important than map size.

v1.3: the walkable city is Update v1.2 (M16). For v1.0 the playable world is the café building and its street front with the delivery drop-off; suppliers are reached through the online store (§12A). The list below is the M16 target.

### Initial city points of interest

1. Main café — the central player hub.
2. Electronics/hardware supplier — the computer store with prebuilt systems and parts (§12A).
3. General supply shop.
4. Furniture and decoration store (§12B) — may share a building with the general supply shop in the first city blockout.
5. Food and beverage supplier.
6. Rival café exterior/interior as content allows.
7. Small event or community venue.
8. Utility/service interaction point.
9. A limited number of mission or narrative locations.

### World rules

- Use a blockout before final art.
- Verify walking routes and task distances with actual players.
- Keep essential suppliers easy to find.
- Avoid long empty walks.
- Use landmarks, signage, lighting, and color to support navigation.
- Start with a small playable section and expand only when loops require it.
- Avoid fully interiorizing every city building.

## 24. Main café layout

Suggested initial zones:

- Entrance and reception/cashier.
- Standard PC area.
- Premium PC area (later unlock).
- Food/drink counter.
- Storage/back room.
- Repair/workbench area — where the repair bench (§9.10) and PC assembly live.
- Staff area.
- Server/network closet.
- Toilet/cleaning space where feasible.
- Future streamer room expansion.

The first prototype may use only entrance, counter, one PC section, and a small back room. Build the rest as expansion-ready spaces, not mandatory initial content.

Because players place their own furniture (§12B), zones are rooms and floor areas the players furnish, not fixed pre-placed layouts. The starting café comes with old, cheap furniture and PCs that players replace over time.

## 25. Art direction

### Visual identity

Modern, slightly aspirational neighborhood gaming lounge, rendered in a **high-quality stylized 3D** style (v1.1) at AA-adjacent indie quality, lit with **Lumen** (v1.3). It should feel used and lived-in, not sterile, but also not cluttered. The world is believable in its proportions and logic, not photorealistic in its rendering.

### Stylized 3D targets (v1.1, locked)

- Not photorealistic.
- Clean, high-quality, characterful 3D models.
- Computer parts are recognizable even from a distance (distinct silhouettes for GPU, RAM, PSU, coolers, drives).
- Furniture has softened edges and clear silhouettes.
- Materials are simple but high quality.
- Lighting, shadows and color create the game's own mood.
- All assets share one art style. Tripo AI meshes, Fab packs and Blender-made assets must be brought to the same stylized look (§25A.6); photoreal assets are not mixed in.

### Recommended visual language

- Dark charcoal and warm neutral materials.
- Selective RGB/neon accents rather than excessive rainbow lighting.
- Warm practical lights combined with monitor glow.
- Readable signage and clear room silhouettes.
- Distinct material quality between old and upgraded equipment.
- High-quality close-up props for frequently handled objects.
- Strong visual storytelling between the struggling starting café and the upgraded business.

### Art production rule

Prioritize player-facing assets first: counter, PC, monitor, keyboard, mouse, chair, repair parts, drinks, doors, storage, CCTV, and UI. Distant city dressing comes later.

Do not import unreviewed AI or store assets. v1.3 allows Tripo AI and Fab packs only through the §25A.6 pipeline: every asset is cleaned in Blender and checked for geometry, UVs, materials, collision, scale, licensing, and visual consistency.

Reference images gathered during design (stylized gaming cafés and desk setups, stylized chairs, PC-building and repair games) are mood references only. Do not copy any specific game's models, layouts, UI or look. Keep a curated moodboard in `Docs/ART/` with source notes.

## 25A. Blender production pipeline and asset standards (v1.1)

### 25A.1 Tool split

- **Blender:** modelling, UV, rigging/animation (e.g. side-panel hinge, fan spin, assembly helper animations) and asset preparation; FBX export.
- **Unreal Engine 5.9:** materials and material instances, lighting, interaction, animation playback, scene assembly.
- **Modular models:** the same parts are reused with different colors and variations (material instances, swappable trims) instead of new meshes.

### 25A.2 First asset groups

| Model group | First assets to produce |
|---|---|
| PC parts | Case, motherboard, CPU, GPU, RAM |
| Storage | HDD, SATA SSD, M.2 SSD |
| Cooling | Fan, air cooler, liquid cooler |
| Peripherals | Monitor, keyboard, mouse, headset |
| Furniture | Desk, chair, armchair, shelf |
| Decoration | Lamp, poster, plant, sign |
| Technical service | Screwdriver, thermal paste, screws, cleaning supplies |

### 25A.3 Interchangeability rule

Different models of the same part type must be interchangeable. For example, every graphics card shares the same mount type and its size/connectors are data the system reads, so any compatible GPU fits any compatible case without new code or animation.

### 25A.4 Per-asset standard

Every asset defines:

| Item | Standard (initial; refine in `Docs/ART/ASSET_STANDARDS.md`) |
|---|---|
| Naming | `SM_` static mesh, `SK_` skeletal mesh, `M_`/`MI_` materials, `T_` textures; part meshes as `SM_<Category>_<Variant>` (e.g. `SM_GPU_Mid_A`, `SM_Case_MidTower_A`) |
| Pivot | Placed at the mount/contact point (e.g. GPU at its PCIe contact, chair at floor center, case at bottom center) so snapping is exact |
| Scale | Real-world centimetres; Blender scene set so 1 unit exports as 1 cm in Unreal; checked against a reference human and a reference desk |
| Collision | Simple custom collision (`UCX_`) for furniture and interactable parts; no per-poly collision on props |
| UV | Non-overlapping lightmap UV channel where static lighting is used; consistent texel density per asset class |
| Material | Small shared material library with material instances for color variants; avoid unique materials per prop |
| LOD | Required for furniture and city props; small internal parts evaluated case by case (often visible only up close) |
| Interaction points | Named sockets for mount points (§9.9), hand/grab points, seat points, and UI anchor points |

### 25A.5 Source files

- Blender source files live outside `Content/` (e.g. `SourceArt/` in the repository, tracked with Git LFS once verified, §60).
- Every imported asset has a source-file reference and a provenance note (own work, Fab licence, etc.).
- Asset review checklist before import: geometry, scale, pivot, UVs, materials, collision, naming, style consistency.

### 25A.6 Tripo AI + Blender + Unreal 5.9 pipeline (v1.3)

**Asset sources:**

| Source | Used for |
|---|---|
| Tripo AI | Decorative props, figurines, snacks/drinks, custom signage, desk accessories |
| Fab stylized packs | Core architecture and modular furniture, when cohesive with the style |
| Blender base meshes | Core architecture, modular furniture, PC parts with mount points |

**Mandatory Blender cleanup — never import raw Tripo meshes into UE 5.9.** Every asset passes through Blender to:

1. Decimate/remesh to game-ready polygon budgets.
2. Set real-world centimetre scale (1 Blender unit = 1 cm) and place the pivot at the exact contact/mount point.
3. Add simple `UCX_` collision and `Mount_*` sockets.
4. Apply consistent stylized roughness/material values so AI assets, Blender assets and Fab packs share one visual identity under Lumen.

Fab assets also need a recorded licence check (§60). Tripo outputs need their usage terms recorded in the provenance note.

Tripo AI and Blender are reachable from the development environment through MCP connectors; using them is a team workflow choice, and they are never runtime dependencies.

## 26. Audio direction

- Distinct café room ambience.
- PC fans and keyboard/mouse interactions.
- Door and customer entry audio.
- Cash register and payment feedback.
- Repair and hardware handling sounds.
- PC assembly sounds per step (panel, seating parts, clips, screws, power-on/POST) (v1.1).
- Wear audio cues: noisy or failing fans, coil whine-style PSU warning, slowing HDD (v1.1).
- Furniture placement feedback (v1.1).
- Customer chatter at controlled volume.
- Clear incident alerts.
- Streamer-room acoustic contrast.
- Distinct day-end report cue.

Audio must not obscure important voice chat or UI alerts. Use sound attenuation and audio categories.

## 27. UI/UX specification

The UI should feel like a polished business-management product embedded in a believable game world. Do not cover the screen with permanent panels.

### Required screens/widgets

1. Main menu.
2. Host/join session screen.
3. Loading/connecting screen.
4. In-game interaction prompt.
5. Shared cash and business status HUD.
6. Customer/queue overview.
7. Workstation inspection panel.
8. PC hardware/upgrade panel.
9. Repair interaction UI.
10. Inventory and storage UI.
11. Supplier/shop UI.
12. Business transaction history.
13. Customer satisfaction/reputation dashboard.
14. Task and quest journal.
15. Event/incident alert panel.
16. CCTV/security monitor screen.
17. Staff management panel.
18. Streamer relationship/room panel.
19. Tournament setup/result panel.
20. Mining equipment panel.
21. Daily report.
22. Pause/settings menu.
23. Computer store UI — prebuilt systems and parts, with compatibility hints (v1.1).
24. PC assembly HUD — current step, next step, compatibility errors, assembly mode (v1.1).
25. Component condition panel — overall and per-part condition (v1.1).
26. Furniture/decoration store UI (v1.1).
27. Placement mode HUD — move, rotate, remove, invalid-placement feedback (v1.1).
28. Character/skills screen — six skills, levels and XP progress (v1.1).
29. Café PC desktop OS — the in-world computer that hosts the store app, social media app, transaction history and reports (v1.3).
30. Social media app — feed, photo posting, followers, ad campaigns (v1.3, M9).
31. Handheld player tablet — mobile access to store and social media apps (v1.3).
32. Photo capture mode (v1.3, M9).

v1.3: all widgets are built in UMG by the team and bind to C++ multicast delegates; no widget polls on Tick or uses `Cast To` to reach game data (§0.5).

### HUD principles

- Show only important persistent information.
- Shared money is visible to all players.
- Use clear alert priority: informational, warning, critical.
- Every warning should explain what happened and what the player can do.
- Support scalable text and controller-friendly navigation as a future-proofing measure, even though the initial focus is PC.
- Keep screen layout consistent across panels.
- Avoid tiny text and icon-only controls without tooltips or labels.

### Accessibility

- Remappable keyboard controls.
- Mouse sensitivity and field-of-view settings.
- Subtitle controls.
- UI scale.
- Audio sliders by category.
- Color is not the only way to indicate status.
- Clear visual/audio distinction for critical incidents.

---

# PART VI — TECHNICAL DESIGN

## 28. Engine and version policy

The approved baseline is **Unreal Engine 5.9**.

UE 5.9 was announced as available on 10 December 2026. Epic describes expanded Python APIs and Unreal MCP support for editor automation, scene context, profiling, debugging, gameplay testing, and level-building workflows. Epic also labels Unreal MCP as experimental. Therefore:

- Use UE 5.9 as the project baseline.
- Verify the installed engine build before project creation.
- Use Unreal MCP and editor automation as productivity tools only.
- Do not make core runtime gameplay dependent on Unreal MCP, Unreal Assistant, or experimental editor features.
- If a critical plugin or project dependency is incompatible with 5.9, stop and report the issue; do not silently downgrade or migrate the project.
- Reconsider UE 5.8 only before substantial project content exists and only with explicit approval.

### Official references

- UE 5.9 release announcement: https://www.unrealengine.com/news/unreal-engine-5-9-is-now-available
- UE networking overview: https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine
- UE networking and multiplayer: https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-and-multiplayer-in-unreal-engine
- Online subsystems and services: https://dev.epicgames.com/documentation/unreal-engine/online-subsystems-and-services-in-unreal-engine
- Online Subsystem Steam: https://dev.epicgames.com/documentation/en-us/unreal-engine/online-subsystem-steam-interface-in-unreal-engine

## 29. Programming architecture

Use a modular C++ architecture. Blueprints should configure and present systems, not own authoritative business rules.

### Suggested runtime modules/classes

The exact class names may change after codebase inspection, but responsibilities must remain clear.

**Core / Game Framework**
- `ASHIFTGameMode`: server-only game rules and match/session flow.
- `ASHIFTGameState`: replicated shared business/session summary.
- `ASHIFTPlayerState`: player identity, ready state, contribution statistics, and non-sensitive player progression.
- `ASHIFTPlayerController`: player input/UI ownership and validated interaction requests.
- `ASHIFTCharacter`: first-person movement and interaction component host.
- `USHIFTGameInstanceSubsystem`: session orchestration and local persistent settings.

**Gameplay components / actors**
- `USHIFTInteractionComponent`.
- `USHIFTInventoryComponent` where appropriate.
- `ASHIFTWorkstation`.
- `USHIFTComputerComponent` or equivalent component set.
- `ASHIFTCustomerCharacter`.
- `ASHIFTStaffCharacter`.
- `ASHIFTIncidentActor` or data-driven incident controller.
- `ASHIFTPCCase` / `USHIFTPCAssemblyComponent` — mount slots, installed component instances, per-slot claims and step state (v1.1).
- `USHIFTComponentConditionComponent` or equivalent — per-instance condition and wear (v1.1).
- `ASHIFTPlaceableActor` — base for furniture/decoration placed by players (v1.1).
- `USHIFTPlacementComponent` — client preview + server-validated placement (v1.1).
- `USHIFTSkillComponent` on `ASHIFTPlayerState` — replicated skill levels and XP (v1.1).
- `USHIFTSocialMediaComponent` — posting, engagement and followers per `CafeID` (v1.3).
- `USHIFTEconomySubsystem` — atomic balance changes on `CafeData[CafeID]`, `OnMoneyChanged` delegate (v1.3).
- `FSHIFTCafeData` struct and `TArray<FSHIFTCafeData>` on `ASHIFTGameState` (v1.3).
- `FSHIFTComponentInstance` struct (v1.3 name for the §9.7 component instance).

**Interfaces (v1.3)**
- `ISHIFTInteractable` — all world interactions.
- `ISHIFTInstallable` — parts and items that can be installed into slots.

**Data definitions (v1.1)**
- `USHIFTComponentDefinition` (Data Asset) — part stats, compatibility attributes, mount type, mesh.
- `USHIFTPrebuiltSystemDefinition` — list of component definitions + price tier.
- `USHIFTFurnitureDefinition` — category, tier, comfort/decoration values, footprint, mesh.
- `USHIFTSkillDefinition` — XP curve and data-driven effect modifiers.

**Server-side management services/subsystems**
- Business/Economy manager.
- Customer demand manager.
- Quest manager.
- Event director.
- Inventory/order manager.
- Staff manager.
- Security/incident manager.
- Save/load manager.
- Hardware compatibility validator (stateless rule service) (v1.1).
- Wear/maintenance simulation service (interval-based) (v1.1).
- Store/catalogue service (prebuilt and parts, furniture) (v1.1).
- Skill/XP service (v1.1).

Choose `UWorldSubsystem`, `UGameInstanceSubsystem`, `UActorComponent`, or replicated actors according to lifetime, authority, and networking needs. Do not put every system into one giant manager class.

### Architecture principles

- Single responsibility.
- Explicit server authority.
- Data-driven tuning.
- Stable IDs for persistent entities.
- Versioned save data.
- Minimal and purposeful replication.
- Avoid circular dependencies.
- Avoid heavy Blueprint event chains for core transactions.
- Avoid per-frame polling when event-driven updates are sufficient.

## 30. Multiplayer architecture

### 30.1 Initial topology

Use a listen-server model for the initial 1–4 player product. The host runs the authoritative world and clients connect to the host.

This is a small-session co-op architecture, not an MMO architecture.

### 30.2 Authority rules

Server authoritative:
- Shared money.
- Purchases and refunds.
- Inventory quantities.
- Customer state changes that affect gameplay.
- Workstation reservations and repairs.
- Quest completion and rewards.
- Event creation and resolution.
- Theft outcomes.
- Cyber incident outcomes.
- Business reputation and progression.
- Save data.
- PC assembly state, installed parts and compatibility results (v1.1).
- Component condition, wear and faults (v1.1).
- Furniture placement and removal (v1.1).
- Skill XP and levels (v1.1).
- Social media engagement, followers and ad results (v1.3).
- `CafeID` membership and every write to `CafeData[CafeID]` (v1.3).
- Used-part hidden faults and sponsorship payouts (v1.3).

Client predicted/local only where safe:
- Immediate interaction animation feedback.
- Local UI transitions.
- Local camera effects.
- Cosmetic sound/visual response that does not change shared state.
- Placement ghost preview and part-held-in-hand preview before the server confirms (v1.1).

### 30.3 Replication rules

- Replicate only state required by other players.
- Prefer replicated properties/RepNotify for durable state changes over unnecessary multicast RPCs.
- Use reliable RPCs only for important discrete actions; avoid flooding them.
- Use relevancy, dormancy, update frequency, and actor ownership appropriately.
- Do not replicate full internal customer AI decision data.
- Use server-side validation for all client requests.
- Add rate limits or interaction cooldowns where repeated requests could be abused.

### 30.4 Concurrent interaction handling

When two clients interact with one object:

1. Client requests an action with target ID and request ID.
2. Server checks the target exists and is in range.
3. Server checks permission, current state, cost, capacity, and cooldown.
4. Server either rejects with a reason or applies one transaction.
5. Server changes authoritative state and replicates it.
6. Duplicate request IDs return the previous result or are safely rejected.

### 30.5 Player join/leave

- A joining player receives the current authoritative business snapshot.
- In-progress customer, workstation, quest, and incident states must be restored from replicated state.
- A disconnected player must not leave reserved machines or interactions permanently locked.
- Host disconnect ends the initial listen-server session. Host migration is a future research item, not an initial requirement.
- If the last client leaves, the host can continue solo.

### 30.6 Session service selection

Do not hardcode assumptions about the online provider before validating the installed UE 5.9 configuration.

At M0/M1:
- Verify the exact online plugin availability and supported interfaces.
- Test local LAN/IP listen-server travel first.
- Validate Steam Online Subsystem through AdvancedSessions / AdvancedSteamSessions (the v1.3 provider choice) for lobby/session, invite, presence, and overlay requirements.
- Evaluate Online Services/EOS only if the chosen provider fails validation on UE 5.9.
- Isolate the provider behind a small session interface.
- Do not mix multiple session frameworks without a written design and tests.
- Do not commit private keys, app secrets, credentials, or developer tokens.

### 30.7 Network acceptance tests

- Host starts a session.
- Client finds/joins a session.
- Both players see each other.
- Both players see the same business balance.
- A purchase by one player updates the other player's UI.
- Concurrent purchase cannot double-spend or double-charge.
- Both players see the same workstation state.
- Customer state remains consistent.
- A client disconnect releases temporary reservations.
- Save/load restores the host's authoritative business state.
- Four-client test is run before declaring the milestone complete.

## 31. Persistence and save format

### 31.1 Initial policy

Host-managed persistent business save. The host owns the saved business world for the initial release.

### 31.2 Save data groups

- Save schema version.
- Business identity and progression tier.
- Cash balance and recent/important transaction ledger data.
- Business reputation.
- Purchased upgrades.
- Workstation configurations and conditions.
- Component instances: definition ID, instance ID, location/slot, condition, hours in use (v1.1).
- PCs under assembly and their installed parts (v1.1).
- Placed furniture and decoration: definition ID, instance ID, transform (v1.1).
- Per-player skills and XP, keyed by Steam ID; a returning player gets their skills back in that host's business; behaviour for a player joining a different host's save is a §62 decision (v1.1, v1.3).
- `CafeData` per `CafeID`: balance, reputation, social account and followers, owned floors, sponsorship contracts (v1.3).
- Pending deliveries and unopened delivery boxes (v1.3).
- Core save/load exists from M5 (balance, furniture, component instances, assembly state) and is extended each milestone (v1.3).
- Inventory and pending orders.
- Staff assignments and levels.
- Quest progression.
- Streamer relationships.
- Tournament history where appropriate.
- Mining equipment and production state.
- World/object persistent IDs and relevant state.

Do not save transient cosmetic effects, temporary navigation paths, or every customer movement state.

### 31.3 Save safety

- Version every save schema.
- Provide migration functions when fields change.
- Write to a temporary save slot/file and promote it only after a successful save where feasible.
- Handle corrupt/missing saves gracefully.
- Avoid saving partial transaction state.
- Save after meaningful checkpoints and at day-end; consider a configurable periodic autosave after testing.
- Do not claim cloud saving unless implemented and tested.

## 32. Data-driven content

Use Data Assets or Data Tables for configurable definitions such as:

- Customer archetypes.
- Workstation tiers.
- Hardware components, including compatibility attributes (v1.1).
- Prebuilt PC systems (v1.1).
- Compatibility and power-headroom rules (v1.1).
- Wear rates and fault tables (v1.1).
- Furniture and decoration items (v1.1).
- Skills, XP curves and skill effects (v1.1).
- Social media engagement multipliers, decay and ad campaigns (v1.3).
- Used-part listing rules and hidden-fault tables (v1.3).
- Sponsorship contracts (v1.3).
- Building floors and their unlocks (v1.3).
- Items and stock.
- Supplier catalogues.
- Quest definitions.
- Incident definitions.
- Staff roles.
- Streamer profiles.
- Tournament templates.
- Upgrade definitions.
- Economy balance values.

Every content definition should have a stable ID and validation. Avoid relying solely on display names as identifiers.

## 33. Input, UI, AI, and engine systems

Evaluate and use native Unreal systems where they fit:

- Enhanced Input for input mapping.
- UMG for initial UI; evaluate CommonUI only if its added complexity is justified.
- Navigation System and AI Controller for NPC movement.
- AI Perception only where required by the incident behavior.
- Gameplay Tags for extensible state/category labeling if useful.
- Data Assets/Data Tables for configuration.
- Unreal's standard replication framework first; do not adopt Iris or Replication Graph without a measured reason and compatibility test.
- Audio Components, Sound Mixes, MetaSounds, or other native audio systems as appropriate.

Before using a system or API, verify the exact UE 5.9 implementation in the installed engine. Do not cargo-cult snippets from older engine versions.

## 34. Plugin policy

Potentially relevant plugins must be checked at M0, not blindly enabled:

- Enhanced Input.
- Online Subsystem Steam or a validated Online Services provider.
- Gameplay Tags (engine module/plugin status as appropriate).
- Modeling/PCG tools for editor-side environment workflows only if useful.
- Unreal MCP for editor automation, where available.
- AdvancedSessions / AdvancedSteamSessions (v1.1; chosen provider in v1.3): already present in `Plugins/`; descriptor reports version 5.8. Verify it builds and works on UE 5.9 at M0/M1, keep it behind the session interface (§30.6), and record license and redistribution terms.

For every plugin, record:

- Exact plugin name.
- Engine version compatibility.
- Runtime/editor-only status.
- License and redistribution considerations.
- Required configuration.
- Build/package test result.
- Whether the game can still open without the plugin.

Unreal MCP is an editor productivity tool and is experimental in UE 5.9 according to Epic's release announcement. It must not be a runtime dependency.

## 35. Recommended project folder structure

Adapt this to actual Unreal conventions while keeping the intent:

v1.3: the project root is the existing `InternetCafe` project; the C++ module stays `Source/InternetCafe/`; game content lives under `Content/SHIFT/`; classes use `SHIFT` prefixes.

```text
InternetCafe/
├── Config/
├── Content/
│   └── SHIFT/
│       ├── Core/
│       ├── Maps/
│       │   ├── Dev/
│       │   ├── Café/
│       │   └── City/            (M16)
│       ├── Characters/
│       │   ├── Player/
│       │   ├── Customers/
│       │   └── Staff/
│       ├── Business/
│       │   ├── Workstations/
│       │   ├── Hardware/
│       │   │   ├── Cases/
│       │   │   ├── Motherboards/
│       │   │   ├── CPUs/
│       │   │   ├── GPUs/
│       │   │   ├── RAM/
│       │   │   ├── Storage/
│       │   │   ├── PSUs/
│       │   │   ├── Cooling/
│       │   │   ├── Peripherals/
│       │   │   └── Prebuilt/
│       │   ├── Furniture/
│       │   ├── Decoration/
│       │   ├── Tools/
│       │   ├── Inventory/
│       │   └── Upgrades/
│       ├── Progression/
│       │   └── Skills/
│       ├── Social/              (M9)
│       ├── Environment/
│       ├── Props/
│       ├── Materials/
│       ├── Textures/
│       ├── Audio/
│       ├── UI/
│       ├── VFX/
│       └── Data/
├── Source/
│   └── InternetCafe/
├── Docs/
│   ├── MASTER_PLAN.md
│   ├── GAME_DESIGN.md
│   ├── TECHNICAL_ARCHITECTURE.md
│   ├── MULTIPLAYER_RULES.md
│   ├── ECONOMY_DESIGN.md
│   ├── CUSTOMER_AI_DESIGN.md
│   ├── QUEST_SYSTEM.md
│   ├── SECURITY_SYSTEM.md
│   ├── CITY_AND_LEVEL_DESIGN.md
│   ├── UI_UX_DESIGN.md
│   ├── DEVELOPMENT_ROADMAP.md
│   ├── TASKS.md
│   ├── CHANGELOG.md
│   ├── DECISIONS.md
│   ├── PC_BUILDING_DESIGN.md
│   ├── ART/
│   │   ├── ART_DIRECTION.md
│   │   ├── ASSET_STANDARDS.md
│   │   └── MOODBOARD/
│   └── TEST_REPORTS/
├── SourceArt/ (Blender .blend sources, outside Content/)
├── Plugins/ (only approved project plugins)
├── .gitignore
├── .gitattributes        (Git LFS)
└── InternetCafe.uproject
```

### Naming conventions

- C++ classes use clear `SHIFT` prefixes, following Unreal naming conventions.
- Blueprint assets use consistent prefixes such as `BP_`, `WBP_`, `DA_`, `DT_`, `M_`, `MI_`, `T_`, `S_`, and `NS_` where appropriate.
- Use stable IDs for data definitions.
- Avoid vague names such as `NewBlueprint`, `TestFinal2`, or `ThingManager`.
- Keep temporary assets in a clearly named development folder and remove them only after reference checks.

---

# PART VII — PRODUCTION ROADMAP (v1.3: single linear M0–M18)

## 36. Production strategy

Build a vertical slice before expanding content. The vertical slice must prove that the game's core promise—two to four friends jointly operating one café—is fun and technically stable.

Do not start with the full city, all customer archetypes, every incident, all UI, and all expansion tiers.

### 36.1 One linear sequence (v1.3, locked)

Milestones run in strict, unbroken numerical order. There are no lettered or parallel milestones.

| Release | Milestones | Contents |
|---|---|---|
| **v1.0 Release** | M0 → M1 → M2 → M3 → M4 → M5 → M6 → M7 → M8 → M9 → M10 → M11 | Core playable café loop (M0–M8), in-game social media (M9), polish and Steam launch (M10–M11) |
| **Update v1.1** — Creator Hub & Vertical Expansion | M12 → M13 → M14 → M15 | Used parts + advanced assembly, streamers + sponsorships, upper floors, e-sports arena |
| **Update v1.2** — Living City, Security & Rival Café PvP | M16 → M17 → M18 | City and physical shops, rival cafés / PvP, security, cyber incidents, mining, arcade |

The core playable café loop (M0–M8) is locked ahead of social media (M9) and polish/Steam launch (M10–M11).

### 36.2 Mandatory team discipline rules (v1.3)

- **Early playable build rule:** every 2 weeks, produce a standalone build played for 15–20 minutes across all 3 team members' separate PCs/Steam accounts.
- **Early save/load:** core save/load is implemented at **M5**, before wear, skills, customer AI and social media.
- **Scope guardian:** one designated team member guards scope; any idea outside the active milestone goes into the post-launch backlog.
- **Technical debt log:** every temporary shortcut is logged immediately in `Docs/TASKS.md`.
- **Feature freeze:** locked at the end of **M9**. M10–M11 are strictly bug fixing, 4-player optimization and Steam launch preparation.
- **Timeline policy:** week estimates are internal pacing targets, not shipping deadlines. Advance only when exit criteria pass; never rush code or skip tests for a date.

### 36.3 Production stages

- **Foundation (M0–M3):** project, source control, build, listen server, interaction, café blockout.
- **PC-building core (M4–M7):** physical assembly and compatibility, economy + store + furniture + early save, wear, skills.
- **Business loop (M8):** customers, satisfaction, day cycle, daily report, shared quests.
- **Marketing (M9):** in-game social media; feature freeze.
- **Ship (M10–M11):** art/audio polish, optimization, Steam release.
- **Post-launch (M12–M18):** creator hub and vertical expansion, then city, rival cafés, security and optional systems.

### 36.4 Team division of labor (v1.3)

1. **Member 1 — Core gameplay, C++ architecture and multiplayer:** manages Claude Code / MCP prompts, verifies C++ builds, configures Steam AdvancedSessions, builds Blueprint interaction/assembly wiring, customer AI, and save/load testing.
2. **Member 2 — UI/UX (UMG), in-game apps and economy balancing:** builds all UMG widgets (café PC desktop OS, store app, assembly HUD, skill screen, social media app) bound to C++ delegates, and maintains the `UDataTable` economy spreadsheets.
3. **Member 3 — Level design, 3D pipeline (Tripo AI + Blender) and lighting:** designs café floors and lighting; generates decorative props with Tripo AI, cleans/optimizes meshes in Blender, integrates stylized Fab packs, and sets up Lumen lighting and audio.

Claude Code works for Member 1's C++ side and must hand every exposed node, delegate and interface to Members 2 and 3 with a Blueprint wiring guide (§0.4).

---

## RELEASE 1.0 — CORE PLAYABLE CAFÉ & SOCIAL MEDIA (M0–M11)

## 37. Milestone M0 — Project foundation (START HERE)

### Objective
Inspect and adopt the existing `InternetCafe` UE 5.9 C++ project and turn it into a clean, compiling foundation with a minimal first-person test environment.

### Tasks
- Verify installed UE 5.9 build (confirmed via Unreal MCP on 15 Dec 2026: `5.9.0-61469031+++UE5+Release-5.9`, project `InternetCafe.uproject`).
- Verify IDE, compiler, Windows SDK, and toolchain compatibility.
- Verify `AdvancedSessions` / `AdvancedSteamSessions` build and load on UE 5.9 (on-disk descriptor reports 5.8).
- Initialize Git + Git LFS with an Unreal `.gitignore`.
- Create `Content/SHIFT/`, keep the `Source/InternetCafe/` module, create `Docs/` documentation files.
- Verify required engine modules and plugin availability.
- Replace the third-person template setup with a minimal first-person test map and character.
- Compile Development Editor target.
- Open project in editor.
- Record environment versions and build procedure.

### Exit criteria (gate)
- Clean Development Editor build.
- Playable first-person movement on the test map.
- Initial Git commit exists.
- No unapproved runtime plugin dependency exists.
- Documentation and environment report are present.

Do not implement M1 multiplayer logic, gameplay systems, or UI in M0.

## 38. Milestone M1 — 4-player listen server & Steam lobby

### Objective
Host plus up to 3 clients enter the same world over Steam and see consistent replicated player state.

### Tasks
- Session subsystem interface wrapping the Steam listen server (AdvancedSessions / AdvancedSteamSessions behind it, §30.6).
- Local LAN/IP listen-server travel as the first test path.
- Replicate player presence, movement and basic player state.
- `ASHIFTGameState` with the `CafeData` array; co-op default `CafeID = 0` for everyone (§8.1A).
- Connection failure feedback.
- Graceful client disconnect.
- Debug network status.

### Exit criteria (gate)
- 3 team members connect over Steam from separate PCs and see each other.
- Host remains authoritative.
- Client disconnect does not crash the host.
- A four-client smoke test is completed before sign-off.

## 39. Milestone M2 — `Cast To`-free interaction framework

### Objective
Reusable first-person interaction mechanics built on C++ interfaces (§0.5).

### Tasks
- `ISHIFTInteractable` C++ interface (and `ISHIFTInstallable` where needed).
- `USHIFTInteractionComponent`: trace/range detection, line of sight, hold-to-interact.
- Interaction prompt bound to delegates, no polling.
- Server RPC request with request ID and validation.
- Shared test interactable.
- Busy/invalid feedback.
- Anti-duplicate lock for simultaneous interaction.

### Exit criteria (gate)
- Multiple clients interact with a shared test object simultaneously; the server validates once and replicates state cleanly.
- Invalid range and invalid state requests are rejected by the server.
- Duplicate interaction cannot apply the action twice.
- No Blueprint `Cast To` is used for the interaction path.

## 40. Milestone M3 — Single-floor café blockout

### Objective
Block out the starting single-story café, not the final art pass.

### Tasks
- Entrance, counter, PC zone, repair bench area, back storage.
- Collision and NavMesh.
- Doors and Lumen test lighting.
- Placeholder desks and workstations.
- Delivery drop-off spot outside the entrance (used from M5).
- Reserve the stair/elevator position for the later upper floors (§22A), without building them.
- Verify player scale and walking routes.
- Test four players in the same room.

### Exit criteria (gate)
- 4 players navigate smoothly with zero collision/NavMesh blockers.
- Workstation spots and the repair bench are reachable.
- Layout supports the first customer loop.

## 41. Milestone M4 — Modular workstation & physical 3D PC assembly

### Objective
Replicated workstations built from component instances, assembled physically in 3D with server-validated compatibility.

### Tasks
- `ASHIFTWorkstation` built from `FSHIFTComponentInstance` data (§9.7); availability/reservation/occupancy states (§9.1).
- Component definitions for a minimal part set: 1–2 cases, 2 motherboards (different sockets/DDR), 2 CPUs, 2 GPUs (different lengths), 2 RAM kits, HDD, SATA SSD, M.2 SATA and M.2 NVMe SSD, 2 PSUs, air cooler, case fan, thermal paste.
- Socket-based mount points on case and motherboard placeholder meshes (§9.9, §25A.4).
- `USHIFTPCAssemblyComponent`: slots, install/remove, per-slot atomic claims (co-op assembly).
- Compatibility validator with all §9.8 rules and readable messages.
- 14-step assembly in Quick and Simple modes (Advanced mode is M12).
- Power-on test producing the performance score (§9.3).
- Inspect UI and assembly HUD bound to delegates.
- Power on/off and simple fault state.

### Exit criteria (gate)
- Every §9.8 rule rejects the matching incompatible part with the correct message (automated test where possible).
- A compatible build powers on and calculates a performance score; an incomplete build explains what is missing.
- 2 players cannot claim the same slot simultaneously; host and clients see identical build and workstation state.
- A workstation cannot be reserved twice (tested with a debug actor until M8).
- Disconnect during assembly releases the player's slot claim without losing installed parts.
- Placeholder meshes are acceptable.

## 42. Milestone M5 — Shared economy, e-commerce store, furniture placement & early save/load

### Objective
Secure shared money, a fictional online store with physical deliveries, free/snap furniture placement, and the first host save.

### Tasks
- Atomic server-side cash balance in `CafeData[CafeID]` with `OnMoneyChanged` multicast delegate.
- Transaction records with stable IDs, income/expense categories, idempotent requests (§8.4–§8.5).
- Shared cash HUD and recent transaction history.
- Fictional online store app (§12A) on the café PC: prebuilt PCs (5 tiers), individual parts, peripherals, furniture, decorations, snacks/drinks, repair tools.
- Free simultaneous purchasing by all players (§8.7).
- Physical delivery boxes at the café entrance; carry, unbox, install/place (§12.2).
- Inventory items and component instances created from deliveries.
- Placement mode: ghost preview, free and snap, move, rotate, remove; server validation (no overlap, no blocked doors/NavMesh) (§12B.4).
- Workstation = placed desk + chair + PC link; comfort values on chairs/desks and first decoration score.
- **Early save/load v1** on host: balance, transactions summary, placed furniture, component instances, assembly state.

### Exit criteria (gate)
- Simultaneous purchases never cause a negative balance or item duplication; repeated requests never charge twice.
- A delivery adds items exactly once; a prebuilt system arrives as a normal set of component instances.
- Placement is identical for host and clients; invalid placements are rejected with a reason.
- Placed furniture and PC parts survive host save/load; corrupt/missing save is handled gracefully.

## 43. Milestone M6 — Component wear, faults & maintenance

### Objective
Components age and fail in readable ways; players maintain and replace them.

### Tasks
- Per-instance condition (0–100) and operating hours; overall PC condition.
- Interval-based wear from heat, dust, cooling and usage (§9.11).
- Fault table (§9.12) with pre-failure warnings (noisy fans, thermal throttling, FPS drop).
- Diagnose, clean dust, re-apply thermal paste, replace broken parts.
- Condition panel UI.
- Debug tools: time acceleration, force a fault, set condition.

### Exit criteria (gate)
- Wear degrades condition consistently on host and client.
- Warnings appear before breakdown.
- Cleaning raises condition where allowed; replacement-only faults cannot be cleaned away.
- Repairs restore performance and persist across save/load.

## 44. Milestone M7 — Per-player skill & XP system

### Objective
Per-player skills that reward specialization without locking anyone out.

### Tasks
- Six skill definitions, levels 1–10, XP curves (§6.1).
- Server-authoritative XP grants from M4–M6 actions; customer service and business XP sources hook in at M8.
- Anti-farming cooldowns for repeat actions.
- Data-driven speed/quality bonuses and diagnostic hints.
- Character/skills screen.
- Save per Steam ID in the host save.

### Exit criteria (gate)
- Level-1 players can perform all tasks.
- Higher skill levels measurably speed up assembly/repairs.
- XP is granted once per real action and cannot come from a client request.
- XP persists per player on reconnect and save/load.

## 45. Milestone M8 — Customer AI, satisfaction & daily business loop

### Objective
A complete customer journey inside a full business day, with shared quests and a daily report.

### Tasks
- Customer data definitions; first archetypes (§10.1).
- Customer spawn/demand manager (§10.4).
- Utility-based AI: enter, evaluate hardware/comfort/cleanliness/price, rent PC, use, pay, leave (§10.2–§10.3).
- Readable satisfaction feedback (§11.4).
- Opening/closing day cycle with configurable duration.
- End-of-day financial report reconciling all transactions.
- Data-driven quest definitions and manager; shared business quests and daily tasks (§14).
- Customer Service and Business Management XP hooks.

### Exit criteria (gate)
- A complete 15–20 minute business day runs smoothly in 4-player co-op, with customers paying into the shared balance.
- The end-of-day report reconciles all transactions.
- Customers complete the lifecycle without becoming permanently stuck and never use unavailable workstations.
- Customer state and occupancy are consistent for all clients.
- Satisfaction changes for explainable reasons.
- Shared quests update consistently; rewards cannot be duplicated.

## 46. Milestone M9 — In-game social media platform — FEATURE FREEZE AT END OF M9

### Objective
A fictional in-game social media platform that turns the café's quality into followers and customer demand (§18A).

### Tasks
- In-game photo capture and posting to the social feed (café PC and handheld tablet).
- Data-driven engagement algorithm: post quality (hardware tier + decoration score + cleanliness) → likes, comments, followers.
- Targeted ad campaigns paid from shared funds (student-budget vs VIP/streamer ads).
- Follower-driven customer demand scaling and higher-tier customer unlocks.
- Per-`CafeID` social account.

### Exit criteria (gate)
- Posting high-tier PC/room photos increases followers and measurably boosts next-day customer traffic, consistently across all clients.
- Engagement and ad spend are server-calculated and cannot be submitted by a client.
- **v1.0 feature freeze begins immediately on M9 completion.**

## 47. Milestone M10 — Visual polish, audio pass & 4-player optimization

### Objective
Replace prototype presentation with cohesive stylized production quality and stabilize 4-player sessions.

### Tasks
- Replace prototype meshes with cleaned Tripo AI + Blender + Fab stylized assets following §25A.
- Finalize Lumen lighting and material pass.
- UI/UX consistency, icons, typography, HUD cleanup, accessibility settings.
- Spatial audio, ambience and interaction sounds (§26).
- Animation pass and key VFX.
- Profile CPU, GPU, memory and network under 4-player load; reduce unnecessary Tick.
- Long-session, save/load, corrupt-save and disconnect/rejoin tests.
- Fix crashes and progression blockers.

### Exit criteria (gate)
- Zero critical crashes in the main loop.
- 4-player standalone test report signed off.
- Target 60 FPS at 1080p measured and documented on the target PC, not guessed.
- No major placeholder visuals remain in the main playable loop.

## 48. Milestone M11 — Steam store integration & v1.0 release

### Objective
Prepare, validate and ship SHIFT v1.0 on Steam.

### Tasks
- Finalize Steam lobby, invite and overlay integration.
- Launch the Steam store page at least 6 weeks before release for wishlists; store media.
- Distribute keys to Turkish and global simulation content creators.
- Build configuration, packaging, clean-machine test on fresh PCs.
- First-launch settings, crash log collection policy, release checklist.
- Version and save compatibility documented.

### Exit criteria (gate)
- Clean packaged build launches and connects via the Steam invite flow.
- No developer secrets are packaged.
- SHIFT v1.0 shipped.

---

## UPDATE v1.1 — CREATOR HUB & VERTICAL EXPANSION (M12–M15)

## 49. Milestone M12 — Second-hand parts market & advanced PC assembly

### Objective
Add a risky used-parts marketplace (§12C) and unlock Advanced Assembly Mode (§9.9).

### Tasks
- Used-part listings 40%–60% cheaper, carrying higher wear, dust or hidden fault risk (server-generated, data-driven).
- Hidden faults revealed through diagnosis (Hardware Knowledge helps).
- Advanced assembly mode: cable routing, individual fan headers, higher XP.

### Exit criteria
- Used parts behave as normal component instances with their generated condition and faults.
- Hidden-fault generation is server-side and saved.
- Advanced mode is optional; Quick/Simple modes still work.

## 50. Milestone M13 — Streamer visits & hardware brand sponsorships

### Objective
NPC streamer bookings with live popularity surges, and recurring sponsorship contracts with fictional brands (§18, §18B).

### Tasks
- Streamer profiles, bookings and room/equipment requirements (§18.1–§18.2).
- Real-time live-stream popularity surges feeding demand (gradual and tunable, §18.3).
- Sponsorship contracts with fictional hardware/beverage brands paying recurring daily amounts.
- Visitor satisfaction and relationship score.

### Exit criteria
- Streamer needs are visible and testable; equipment/room quality affects satisfaction.
- Sponsorship payouts are server-issued once per day per contract.
- Outcomes influence business progression in a controlled way.

## 51. Milestone M14 — Vertical building expansion (VIP rooms, console lounge & cafeteria)

### Objective
Multi-story building upgrades (§22A).

### Tasks
- Purchasable upper floors.
- Soundproof VIP streamer booths, console gaming lounge, full cafeteria/kitchen.
- Capacity and expense scaling; progression UI.
- Save migration for floor unlocks.

### Exit criteria
- Upgrades unlock visible and functional improvements.
- Costs and benefits are understandable.
- Existing saves migrate safely.

## 52. Milestone M15 — Top-floor e-sports tournament arena

### Objective
Schedule, host and broadcast local e-sports competitions on the top floor (§19).

### Tasks
- Tournament stage and spectator area.
- Event definitions, registration, schedule, simulated rounds/results.
- Fixed prize pool and reputation result; broadcast effect feeds social media.

### Exit criteria
- An event can be created and completed.
- Rewards are issued once; no wagering of any kind.
- Event outcome is shared and saved.

---

## UPDATE v1.2 — LIVING CITY, SECURITY & RIVAL CAFÉ PVP (M16–M18)

## 53. Milestone M16 — Compact city neighborhood & physical supplier shops

### Objective
Expand the exterior into a dense walkable neighborhood (§23).

### Tasks
- City blockout and navigation landmarks.
- Physical hardware and furniture supplier shops alongside the online store.
- Delivery errands.
- Travel distance/playtest review.

### Exit criteria
- City spaces support real tasks; no oversized empty areas.
- Suppliers and objectives are easy to locate.

## 54. Milestone M17 — Rival cafés (AI & 2v2 / 4-way competitive PvP)

### Objective
Activate multi-`CafeID` competitive mode (§8.1A) alongside AI rival cafés.

### Tasks
- Assign players to different `CafeID`s: 2v2 teams or 4 solo players running rival cafés in one city.
- Separate balances, social accounts and save data per `CafeID`.
- Customer competition between cafés.
- AI rival cafés with dynamic price cuts and marketing wars.
- Mode selection in lobby; co-op stays the default.

### Exit criteria
- Two `CafeID`s never share or leak money, inventory or followers.
- Customers choose between cafés for explainable reasons.
- Competition is business-only: no PvP combat or wagering. (*Proposal:* no direct sabotage of the other café's property either.)

## 55. Milestone M18 — Security systems, cyber incidents & optional mining / arcade

### Objective
Add security incidents and the optional production and entertainment systems (§15–§17, §20–§21).

### Tasks
- NPC shoplifters/thieves, CCTV, alarms, security guards (§16).
- Fictional cybersecurity disruptions and network quality simulation (§17).
- Optional fictional server-room mining (§20).
- Skill-based non-gambling arcade machines (§21).
- Security XP sources.

### Exit criteria
- Incidents can start, be detected, and be resolved or fail; outcomes replicate and losses are recorded once.
- Security upgrades have measurable influence.
- No real-world attack tooling, crypto connection, wagering or paid random rewards.
- Mining stays balanced against café revenue; illegal-operation content remains disabled unless separately approved.


---

# PART VIII — TESTING AND QUALITY

## 56. Test strategy

Every system must be tested in at least three contexts:

1. Host alone.
2. Host plus one client.
3. Host plus three clients when the feature is multiplayer-relevant.

Do not treat editor single-player testing as sufficient for multiplayer systems.

### 56.1 Economy tests

- Starting balance is correct.
- Purchase uses server-calculated price.
- Two simultaneous purchases cannot overspend.
- Duplicate request does not duplicate charge.
- Failed purchase leaves balance and inventory unchanged.
- Refund is valid and recorded once.
- Save/load restores balance and relevant transactions.

### 56.2 Customer tests

- Customer can enter, queue, use a PC, and leave.
- Customer handles no available workstation.
- Customer handles service outage.
- Customer times out safely if navigation fails.
- Customer satisfaction has explainable causes.
- Client and host see matching occupancy.

### 56.3 Theft/security tests

- Incident cooldown works.
- Theft target is valid.
- Detection and response work.
- Incident resolves once.
- Inventory or cash loss is recorded once.
- Security equipment changes incident probability/outcome as designed.

### 56.4 Quest tests

- Prerequisites are enforced.
- Shared progress is consistent.
- Progress cannot be submitted by an untrusted client.
- Reward is granted once.
- Save/load preserves progress.

### 56.5 Persistence tests

- New save.
- Existing save load.
- Missing save.
- Invalid/corrupt save.
- Schema migration.
- Save during or immediately after a transaction.
- Host restart.

### 56.6 Multiplayer edge cases

- Client joins during active business operation.
- Client disconnects while interacting.
- Two players use the same workstation.
- Two players buy the last stock item.
- Host closes the session.
- Network latency and packet loss simulation where tools allow.

### 56.7 PC building tests (v1.1)

- Each compatibility rule rejects its case and accepts a valid part (data-driven test table).
- M.2 SATA drive in NVMe-only slot is rejected, and the reverse.
- PSU headroom boundary values.
- Two players install into the same slot at the same time → one succeeds.
- Assembler disconnects mid-build → slot claim released, parts kept.
- Prebuilt and self-built PCs with the same parts produce the same score.

### 56.8 Store, placement and wear tests (v1.1)

- Simultaneous purchase of the last item / with insufficient balance.
- Placement overlap, door blocking, invalid surface, and late-joining client sees placed furniture.
- Wear over an accelerated week matches the configured curve.
- Clean vs replace outcomes per fault type.
- Save/load keeps every component instance's condition and location.

### 56.9 Skill tests (v1.1)

- XP granted once per action ID.
- Farming loop gives diminishing/zero XP.
- Skill effects apply on the server and display correctly on the client.
- Skills restore for a reconnecting player.

### 56.10 Social media and `CafeID` tests (v1.3)

- A post's engagement is computed on the server from world state; a forged client post cannot raise followers.
- If the anti-spam proposal is approved: spam-posting the same scene gives diminishing engagement.
- Follower growth changes next-day demand by the configured amount on all clients.
- Ad campaign charges once and applies once.
- Data changes only for the requesting player's `CafeID`; in M17 two cafés never share or leak balance, inventory or followers.
- Free simultaneous purchasing: four players buying with the last money at once never produce a negative balance.

## 57. Performance targets

Initial target is a stable, playable 60 FPS at 1080p on the selected minimum/target PC configuration, subject to profiling and visual-quality trade-offs. Do not promise this until benchmarks exist.

### Performance priorities

- Keep the first city block small.
- Limit active NPCs and evaluate AI at controlled intervals.
- Avoid expensive per-frame polling.
- Use appropriate LODs and streaming.
- Avoid excessive dynamic lights and shadow casters.
- Lumen is the chosen lighting system (v1.3); profile it on the target hardware and tune its quality settings. Use Nanite only where its performance is acceptable.
- Profile 4-player sessions with Lumen enabled before M10 sign-off.
- Profile packaged builds, not only editor viewport performance.
- Track memory use with the development PC's actual constraints.

## 58. Risk register

| Risk | Impact | Mitigation |
|---|---|---|
| UE 5.9 is newly released | Plugin/API compatibility risk | Verify toolchain and plugins at M0; isolate experimental tooling |
| Online provider setup fails | Multiplayer release delay | Test local listen server first; provider abstraction; early Steam validation |
| Too many systems too early | Scope and integration failure | Vertical slice; strict milestones; no parallel feature sprawl |
| AI-generated code does not compile | Lost time and fragile project | Mandatory build/test gates and exact reports |
| NPC simulation becomes expensive | Low FPS | Active NPC cap, event-driven logic, profiling |
| Shared economy duplication exploit | Save/economy corruption | Server authority, transaction IDs, idempotency |
| Host disconnect loses session | Session interruption | Explain listen-server limitation; host migration deferred |
| City becomes too large | Slow production and empty gameplay | Dense small map and functional points of interest |
| Customer AI gets stuck | Broken business loop | State timeouts, recovery paths, debug visualizers |
| Scope inflation | Delayed playable build | Non-goals and milestone approval gates |
| PC assembly scope (v1.1) | Assembly becomes a separate game that delays the café loop | Shared mount points; quick/simple modes in v1.0; advanced mode in M12; minimal part set in M4 |
| Asset count explosion (v1.1) | Blender production can't keep up with parts, furniture and decor | Modular parts, material-instance variants, first asset groups only (§25A.2), placeholders until M10 |
| Mixed art styles (v1.1) | Stylized identity breaks | One style guide, asset review checklist, no unreviewed store/AI assets |
| Furniture moves break navigation (v1.1) | Customers get stuck | Placement validation, dynamic nav updates, stuck-NPC timeouts |
| Wear feels punishing (v1.1) | Players feel taxed rather than engaged | Warnings before failures, tunable rates, maintenance options, playtests |
| Skill imbalance (v1.1) | One player dominates or others feel useless | Efficiency-only bonuses, no essential-task gating, playtest with mixed levels |
| Third-party session plugin on new engine (v1.1) | AdvancedSessions 5.8 descriptor may not build on 5.9 | Validate at M0/M1; isolate behind session interface; fallback to native Online Subsystem |
| Social media becomes a second game (v1.3) | M9 delays the launch | Data-driven scoring only, simple feed UI, feature freeze at end of M9 |
| Raw AI meshes in the project (v1.3) | Inconsistent style, heavy geometry, bad collision | Mandatory Blender cleanup (§25A.6), review checklist |
| Real brand look-alikes (v1.3) | Legal risk from Amazon/Instagram/YouTube/hardware-brand imitation | Fictional names, logos and UI everywhere; check store and social UI against this rule |
| `CafeID` added late (v1.3) | PvP mode needs a data rewrite | `CafeData[CafeID]` from M1; all data owned by a `CafeID` from the start |
| Live Coding with header changes (v1.3) | Corrupted editor state, false bugs | Close the editor and do a full build after header/struct/replication changes |
| Lumen cost with 4 players (v1.3) | FPS below target | Profile from M3; quality presets; measure in M10 |

---

# PART IX — DOCUMENTATION AND COLLABORATION

## 59. Required documentation set

Create and maintain these files as implementation progresses:

- `Docs/MASTER_PLAN.md` — this document; top-level source of truth.
- `Docs/GAME_DESIGN.md` — player experience and gameplay rules.
- `Docs/TECHNICAL_ARCHITECTURE.md` — code modules, class responsibilities, subsystem ownership, save strategy.
- `Docs/MULTIPLAYER_RULES.md` — authority, replication, RPC, session and disconnect rules.
- `Docs/ECONOMY_DESIGN.md` — balance, transaction categories, formulas and validation.
- `Docs/CUSTOMER_AI_DESIGN.md` — archetypes, state machine, demand and satisfaction.
- `Docs/QUEST_SYSTEM.md` — objective types, data definitions, shared progress and rewards.
- `Docs/SECURITY_SYSTEM.md` — theft and fictional cyber incidents.
- `Docs/CITY_AND_LEVEL_DESIGN.md` — city layout, café zones, navigation and progression.
- `Docs/UI_UX_DESIGN.md` — HUD, widgets, style, interaction feedback and accessibility.
- `Docs/DEVELOPMENT_ROADMAP.md` — milestone breakdown and dependencies.
- `Docs/TASKS.md` — current status, task owners, blockers and acceptance criteria.
- `Docs/CHANGELOG.md` — dated change history.
- `Docs/DECISIONS.md` — approved architecture/design decisions and changes.
- `Docs/PC_BUILDING_DESIGN.md` — parts, compatibility rules, assembly flow and modes, wear/fault tables (v1.1).
- `Docs/ART/ART_DIRECTION.md` — stylized 3D style guide and moodboard notes (v1.1).
- `Docs/ART/ASSET_STANDARDS.md` — Blender naming, pivot, scale, collision, UV, material, LOD, sockets, export and review checklist, Tripo/Fab cleanup (v1.1, v1.3).
- `Docs/SOCIAL_MEDIA_DESIGN.md` — engagement formula, ad campaigns, demand effect (v1.3, before M9).
- `Docs/TEST_REPORTS/M<n>_Report.md` — one report per milestone, starting with `M0_Report.md` (v1.3).
- Post-launch backlog section in `Docs/TASKS.md`, kept by the scope guardian (v1.3).

Do not create empty documents just to make the folder look complete. Populate each with the relevant information extracted from this master plan and update it when implementation reveals a necessary refinement.

## 60. Git and asset safety

- Commit after a clean milestone or meaningful stable checkpoint.
- Never rewrite shared project history without approval.
- Do not commit DerivedDataCache, Intermediate, Saved, Binaries, local IDE caches, or other generated folders unless a specific project requirement says otherwise.
- Keep large source assets and generated assets under clear folder conventions.
- Use Git LFS or another approved large-file solution if necessary; verify it before adding large binary assets.
- Do not commit marketplace/Fab assets if their license or source-control policy prohibits it.
- Keep a source/asset provenance note for externally obtained assets.

## 61. Claude Code operating protocol

When started in the project root, Claude Code must:

1. Read `Docs/MASTER_PLAN.md` first.
2. Read the relevant supporting documents.
3. Inspect `git status` and current branch.
4. Inspect `.uproject`, engine version, source tree, and recent build state.
5. Confirm which milestone is authorized.
6. Make a small plan before editing.
7. Avoid editing generated Unreal files directly unless there is a verified reason.
8. Use Unreal MCP only for editor tasks it can safely perform; verify all results in the editor/build.
9. Never assume MCP completion means gameplay correctness.
10. Stop and report blockers rather than inventing a workaround that changes the design.

### First instruction to Claude Code

This file is saved as `Docs/MASTER_PLAN.md` in the project root. Send this exact prompt to Claude Code (v1.3):

> Read `Docs/MASTER_PLAN.md` (v1.3) completely. You are bound by Part I (non-negotiable execution and architecture rules). Execute **Milestone M0 — Project Foundation ONLY**.
> 1. Inspect the installed Unreal Engine 5.9 environment, compiler/SDK, the existing `InternetCafe` C++ project, its `AdvancedSessions` / `AdvancedSteamSessions` plugins, and Git status.
> 2. Before modifying or creating any files, output a concise **M0 Implementation Plan** listing dependencies and exact files to create/change.
> 3. Upon my confirmation, initialize Git/Git LFS (`.gitignore`), create the `Content/SHIFT/` and `Docs/` folder structure (keeping the `Source/InternetCafe/` module), set up a clean first-person test map/character, compile the Development Editor target, and verify it opens in UE 5.9.
> 4. Do **NOT** implement M1 multiplayer logic, gameplay systems, or UI in M0.
> 5. Update `Docs/TASKS.md`, `Docs/CHANGELOG.md`, and `Docs/TEST_REPORTS/M0_Report.md`, then **STOP** and wait for my approval before starting M1.

---

# PART X — OPEN DECISIONS AND DEFAULTS

## 62. Decisions intentionally deferred

The following details need prototyping or user approval. The agent must not silently turn them into permanent design decisions.

| Decision | Current default | When to decide |
|---|---|---|
| Final title/logo | SHIFT is working title | Before public store page/branding |
| Exact day duration | Configurable; M8 gate uses a 15–20 minute business day | After day-loop playtest |
| Exact starting money | Tunable data value | During M5 economy prototype |
| Exact component prices | Tunable | During M5 economy prototype |
| Exact city map dimensions | Compact blockout | After M16 navigation playtest |
| Final target PC specs | Not locked | Before M10 |
| Voice chat | Not required initially; consider platform voice later | After core co-op test |
| Host migration | Excluded initially | Post-release research only |
| Public matchmaking | Private/invite co-op first | Later, if needed |
| Illegal-operation content | Disabled by default; separate approval required | Before M18 content implementation |
| Final language/localization set | English-ready keys; initial language scope to confirm (Turkish creators are a launch audience) | Before M10 UI polish |
| Part prices, prebuilt vs parts price gap (v1.1) | Tunable | M5 |
| Wear rates and fault probabilities (v1.1) | Tunable, conservative | After M6 playtest |
| Max skill level and XP curve (v1.1) | 1–10, tunable | After M7 playtest |
| Skills when joining another host's save (v1.1) | Saved per Steam ID in each host's save (v1.3); whether a profile carries across hosts is not decided | Before M7 implementation |
| Advanced assembly mode depth (v1.1) | Quick/Simple at v1.0; Advanced in M12 | M12 |
| Broken part resale or recycling (v1.1) | Not included; used-parts *buying* is M12 | M12 |
| Functional effects of decorations (v1.1) | AC lowers heat/wear (user's v1.2); acoustic foam and lighting effects are proposals | After M6/M8 playtest |
| Grid vs free placement (v1.1) | Free and snap with ghost preview (v1.3) | M5 prototype tuning |
| Event/streamer/tournament specialization (v1.1) | Not one of the six skills (v1.3 keeps six) | Before M13 |
| Staff management (§13) (v1.3) | No milestone in M0–M18 schedules hired staff (security guards only in M18) | Before M8 sign-off or as a post-launch backlog item |
| Network quality in customer AI (v1.3) | The user's v1.3 system spec lists network quality as a customer factor, but its simulation (§17.4) is in M18 | Before M8: either a fixed/simple network value until M18, or drop the factor until then |
| Used-part risk disclosure (v1.3) | Proposal: seller-rated risk level on listings (§12C) | M12 |
| Social media engagement formula; anti-spam and follower decay (v1.3) | Formula data-driven; anti-spam and decay are agent proposals | During M9 |
| Streamer timing (v1.3) | M13 streamers broadcast from VIP rooms, which unlock only in M14 | Before M13: test with the basic streaming desk, or swap M13/M14 order |
| Cleaning system (v1.3) | Customers (M8) and social posts (M9) score cleanliness, but no milestone builds dirt/cleaning | Before M8: add cleaning to M8, or use a simple cleanliness value until a later milestone |
| `Cast<>` in C++ code (v1.3) | Agent reading: the `Cast To` ban covers Blueprint graphs and cross-system coupling, not internal C++ type checks | M2 |
| Fictional names for store, social platform and brands (v1.3) | Working descriptions only ("Amazon-style", "Instagram/YouTube-style") | Before M5 store UI and M9 social UI |

Settled in v1.3 and removed from this table: online provider (AdvancedSessions/Steam), module name (`InternetCafe`), co-op building of one PC (per-slot claims), economy timing (M5), milestone order (M0–M18).

## 63. Product success criteria

The first playable version is successful when:

- Two friends can join one café and play together for a complete short business day.
- They can divide tasks naturally without waiting on one player.
- Customers complete a working visit lifecycle.
- Workstations are usable, reservable, and upgradeable at a basic level.
- Shared income and expenses work correctly.
- Customer satisfaction reacts to service quality.
- The day-end report accurately summarizes the business.
- The host can save and reload the business.
- Players can build a working PC from parts, buy and place furniture, and keep hardware healthy (v1.1).
- Each player's skills grow from what they do, without locking others out (v1.1).
- Posting good photos on the in-game social platform measurably brings more customers (v1.3).
- A 15–20 minute business day runs smoothly with four players (v1.3, M8 gate).

The broader product is successful when the same cooperative loop remains engaging as used parts, streamers, sponsorships, upper floors, tournaments, the city, rival cafés, theft, fictional cyber incidents, mining and arcade activities are added in M12–M18.

## 64. Final development principle

**Build a small, complete, multiplayer café before building a large simulator.**

Do not measure progress by the number of generated classes, Blueprints, assets, or documents. Measure progress by a stable playable loop that two to four people can actually use together.

SHIFT must grow through tested, connected systems—not through an accumulation of unfinished features.

---

# APPENDIX A — QUICK REFERENCE

## Core decisions

- UE 5.9, existing `InternetCafe` C++ project (`Source/InternetCafe/`, `Content/SHIFT/`).
- C++ core + Blueprint/UMG presentation; no Blueprint `Cast To` chains; C++ interfaces and multicast delegates.
- First-person.
- Online, 1–4 players: co-op shared café at v1.0; rival-café PvP (2v2 / 4-way) post-launch (M17).
- `CafeData[CafeID]`; everyone on `CafeID = 0` at launch; free simultaneous purchasing with atomic server deduction.
- Listen server via Steam (AdvancedSessions / AdvancedSteamSessions), zero dedicated-server cost.
- Host-managed saving from M5; skills per Steam ID.
- PC/Steam first.
- No casino or wagering.
- Fictional mining only; no external crypto or cash-out.
- Illegal-operation variant disabled unless separately approved.
- Stylized 3D art with Lumen; Tripo AI + Fab + Blender, always cleaned in Blender; modular parts.
- PCs bought prebuilt or built part by part in physical 3D.
- Per-component wear; per-player skills without class locks.
- All stores, platforms and brands are fictional.
- 3-person team; feature freeze at end of M9.

## Core gameplay systems

- Player interaction.
- Workstations and PC hardware.
- Physical PC assembly and compatibility.
- Online store with delivery boxes; furniture/decoration placement.
- Component wear, faults and maintenance.
- Player skills and XP.
- Shared economy and transaction ledger.
- Customer AI, satisfaction, daily cycle and shared quests.
- In-game social media and ad campaigns.
- Post-launch: used parts, advanced assembly, streamers, sponsorships, upper floors, e-sports arena, city, rival cafés, security, cyber incidents, mining, arcade.

## Milestone sequence

**v1.0:** M0 foundation → M1 4-player listen server & Steam lobby → M2 `Cast To`-free interaction → M3 single-floor café blockout → M4 workstation & physical PC assembly → M5 economy, store, furniture & early save → M6 wear & maintenance → M7 skills → M8 customer AI & daily loop → M9 social media (feature freeze) → M10 polish & optimization → M11 Steam release.

**Update v1.1:** M12 used parts & advanced assembly → M13 streamers & sponsorships → M14 upper floors → M15 e-sports arena.

**Update v1.2:** M16 city & physical shops → M17 rival cafés / PvP → M18 security, cyber incidents, mining & arcade.

## First agent task

M0 only. No full-game implementation in one pass.
