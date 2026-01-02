\# Technical implementation guide for solo survival game development



A solo C++ developer can realistically build a wave defense game with base building, but \*\*consent-based PvP raiding adds 2-4 years to the timeline\*\*. The most efficient path uses Unreal Engine 5 with Epic Online Services, purchases key systems like inventory and building, and builds the AI director custom. Total development to Early Access ranges from \*\*18-30 months\*\* without PvP to \*\*4-6+ years\*\* with full competitive multiplayer.



\## Unreal Engine 5 emerges as the clear winner for this project



For a C++ developer building multiplayer wave defense with base building, UE5 offers battle-tested networking, the Gameplay Ability System for combat mechanics, and free access to \*\*1,500+ Megascans assets\*\* through the permanent Starter Pack. The engine's 5% royalty only kicks in after $1 million in lifetime revenue, making it effectively free during development and early launch.



The realistic \*\*Blueprint vs C++ split for this game type is 60-70% C++ / 30-40% Blueprint\*\*. Core systems requiring C++ include networking/replication logic, wave spawning performance-critical code, damage calculations, and grid placement validation. Blueprint handles animation state machines, UI/UMG, VFX triggers, and rapid parameter tuning. Epic's official guidance: "Use Blueprints extensively, then push things into C++ as they reach complexity."



| Engine | Multiplayer Maturity | C++ Workflow | Free Assets | Learning Curve | Verdict |

|--------|---------------------|--------------|-------------|----------------|---------|

| \*\*Unreal Engine 5.5\*\* | Battle-tested (Fortnite) | Native, excellent | Megascans Starter Pack free | 2-4 months to productive | \*\*Recommended\*\* |

| Unity 6 | NGO/Mirror viable | C# only (Burst helps) | No Megascans equivalent | 1-2 months | Good alternative |

| Godot 4.3 | Immature for PvP | GDExtension works but sparse docs | Very limited ecosystem | 1-2 months | Not recommended for competitive MP |



\*\*Unity's runtime fee controversy resolved\*\* in September 2024—it was cancelled before implementation. Current pricing: Free up to $200K revenue, Pro at $2,200/year required above that threshold. However, Unity lacks a GAS equivalent and the free asset ecosystem is smaller.



\*\*Godot 4's GDExtension\*\* enables C++ but with significantly less documentation and community support. For a competitive 4-6 player PvP game, the networking infrastructure would require substantial custom work that comes "free" with UE5.



\## C++ libraries and the Gameplay Ability System



The \*\*Gameplay Ability System (GAS)\*\* is ideal for wave survival mechanics—it handles abilities, cooldowns, attributes, status effects, and includes built-in multiplayer replication with prediction. Originally designed for Paragon, it now powers Fortnite. GAS \*\*must be set up in C++\*\* (adding GameplayAbilities, GameplayTags, GameplayTasks modules), but abilities themselves can be data-driven via Blueprint.



The definitive community resource is \*\*tranek/GASDocumentation on GitHub\*\* (5.4k+ stars), which includes a multiplayer sample project and covers all concepts with code examples updated for UE5.3. The learning curve is steep initially due to many interconnected concepts, but the investment pays off for any game with abilities and multiplayer combat.



For wave spawning and AI director systems, the \*\*Left 4 Dead AI Director pattern\*\* involves tracking emotional intensity/stress levels through states (Build-up → Sustained Peak → Peak Fade → Relaxed) and spawning based on player performance rather than fixed triggers. Open-source implementations include \*\*charlie2099/Director-Ai-For-Survival-and-Shooter-Games\*\* on GitHub, which provides a rule-based AI director with intensity and behavior rules engines.



\*\*Essential C++ libraries for this project:\*\*



\- \*\*EnTT\*\* (skypjack/entt): 5.4k+ stars, header-only C++17 ECS used in Minecraft Bedrock Edition

\- \*\*Flecs\*\* (SanderMertens/flecs): 7.8k stars, first ECS with full entity relationships support

\- \*\*BehaviorTree.CPP\*\* (BehaviorTree/BehaviorTree.CPP): Leading behavior tree library with XML-based definitions

\- \*\*simple\_web\_game\_server\*\*: C++ WebSocket-based matchmaking server template with JWT authentication



For matchmaking algorithms, \*\*FigBug/Multiplayer-ELO\*\* provides ELO implementations in C, C#, C++, Java, and Python, while \*\*EbTech/Elo-MMR\*\* offers Glicko and TrueSkill implementations in Rust.



\## Asset strategy balances cost against production timeline



\*\*Critical update for January 2025:\*\* Quixel Megascans is \*\*no longer free\*\* as of January 1, 2025. Users who claimed assets before end of 2024 retain permanent licenses. New pricing starts at $0.99 per individual asset, $4.99 for procedural kits, and $24.99 for packs. However, a \*\*free Starter Pack of 1,500+ popular assets\*\* remains permanently free, and Megaplants remain free with UE5's Procedural Vegetation Editor.



For sci-fi industrial environments, the best value options include:



| Asset Pack | Source | Price | Quality |

|------------|--------|-------|---------|

| Modular Sci-Fi Customizable Base (C4L1B05) | Fab | ~$60 | AAA-ready, 200+ meshes |

| Industrial Modular SciFi Environment Kit | Fab | ~$50-80 | AAA-ready, physical materials |

| POLYGON Sci-Fi City Pack (Synty) | Multiple stores | $49.99 | Stylized, 509 assets |

| Kenney Game Assets All-in-1 | kenney.nl | $19.95 | 60,000+ CC0 assets |

| Megascans Starter Pack | Fab | \*\*Free\*\* | AAA-ready, 1,500+ assets |



\*\*Synty Studios\*\* offers a $30/month subscription for access to their entire 130+ pack library, which includes extensive sci-fi content with characters already rigged to UE4 mannequin. Their stylized low-poly aesthetic matches the "semi-stylized sci-fi industrial" requirement perfectly.



For audio, the \*\*Sonniss GDC Archive\*\* (2016-2024 bundles totaling 200GB+) remains the best free source—royalty-free, commercial use, no attribution required, AAA-quality samples from professional libraries. Premium audio from \*\*BOOM Library's Sci-Fi Bundle\*\* ($239-255) provides 2,500+ sounds including mechanics, weapons, ambiences, and telemetry.



\*\*Animation recommendations:\*\* Mixamo remains completely free with 2,500+ motion-captured animations. For professional quality, \*\*Kubold's Movement Animset Pro\*\* ($50-70) provides 180+ locomotion animations with root motion support and frequent sales. \*\*Paragon's 39 hero characters\*\* ($17M worth of AAA content) are free for UE users and include full animation blueprints, VFX, and audio.



\## Multiplayer architecture requires hybrid approach for co-op and PvP



The game's requirements—wave survival PvE with co-op (2-4 players) plus consent-based PvP raiding (4-6 players)—call for a hybrid architecture:



\*\*Co-op sessions:\*\* Listen server with Steam Relay (one player hosts, zero cost)

\*\*PvP raids:\*\* Dedicated servers for fairness and anti-cheat enforcement



\*\*Epic Online Services (EOS) is the recommended backbone\*\*—completely free with matchmaking, lobbies, NAT traversal, voice chat, leaderboards, stats, player data storage, and Easy Anti-Cheat included. It works with any engine and supports 500M+ Epic accounts for cross-platform play.



| Hosting Solution | Cost (500 CCU) | Cost (1K CCU) | Matchmaking | Solo Dev Complexity |

|------------------|----------------|---------------|-------------|---------------------|

| \*\*Epic Online Services\*\* | Free | Free | Included | Medium |

| AWS GameLift | $100-300/mo | $200-500/mo | FlexMatch included | Medium-High |

| Photon Fusion | $125/mo (Growth) | $185/mo (Scale) | Room-based | Low |

| Steam Networking | Free | Free | Basic lobbies | Low |

| Self-hosted Nakama | ~$50/mo VPS | ~$200/mo | Fully customizable | High |



\*\*Photon Fusion\*\* deserves special consideration for its 100 CCU free forever tier (soft launch capable), excellent documentation, and proven performance for action games (supports 200 players at 60Hz). For the game's scope of 4-6 players, even the free tier covers development and early launch.



\*\*Unreal's built-in replication system\*\* handles 4-6 player sessions easily—it's the same system powering Fortnite. Key features include property replication via `UPROPERTY(Replicated)`, RPCs for server/client/multicast calls, and Push Model replication for 2x+ networking performance improvement.



\*\*Case study insights:\*\* Deep Rock Galactic uses P2P with Steam networking for 4-player co-op (works because it's purely cooperative). Valheim supports both player-hosted dedicated servers AND local hosting, with in-game server rental via Nitrado partnership—a model worth emulating. Rust's fully dedicated server model for 100-400 players demonstrates why authoritative servers are essential for competitive PvP.



\## Build versus buy decisions optimize development time



The build/buy analysis reveals clear recommendations that could save 12+ months of development:



| System | Recommendation | Cost | Integration Time | Priority |

|--------|---------------|------|------------------|----------|

| \*\*Wave Spawning/AI Director\*\* | Build custom | $30 (reference plugin) | 6-12 weeks | Critical |

| Grid Building System | Modify existing | $30-80 | 2-4 weeks | High |

| Inventory System | Buy plugin | $50-70 | 1-2 weeks | Medium |

| Matchmaking | Epic Online Services | Free | 2-4 weeks | High |

| Dedicated Servers | AWS GameLift | $100-300/mo | 4-6 weeks | High |

| Cloud Saves | Steam Cloud + EOS | Free | Hours-2 days | High |

| Analytics | GameAnalytics | Free (2M MAU) | 1-3 days | High |

| Anti-Cheat | EAC + Server validation | Free | 1-2 weeks | High (PvP) |

| Leaderboards | Steam + EOS | Free | 1-2 days | Nice-to-have |



\*\*The wave spawning/AI director must be custom-built\*\* because it's the core gameplay loop. Buy a basic spawner plugin (~$30) like Fab's "Wave Spawning System" as reference, then build custom AI director logic for dynamic difficulty based on player performance metrics.



\*\*The building system should be purchased and modified.\*\* The "Grid-Based Builder" by andrewesenin (~$30-50) includes multiplayer support, damage systems, and resource management. Building systems have hundreds of edge cases already solved—snapping logic, collision detection, server sync for building state—that would take 8-12 weeks to build from scratch.



\*\*The inventory system should be purchased outright.\*\* Dynomega's Inventory System ($50-70) represents 1000+ hours of development covering items, storage, crafting, equipment, currency, and multiplayer synchronization. Customize the UI and add survival-specific features like decay rather than reinventing the wheel.



\*\*For matchmaking, Epic Online Services eliminates infrastructure costs entirely.\*\* Unless you specifically need PlayFab's broader backend services, EOS provides matchmaking, lobbies, and P2P connectivity at zero cost.



\*\*GameAnalytics offers the most generous free tier\*\* at 2M monthly active users with real-time dashboards, retention analysis, and cohort tracking. Key metrics to track for wave defense include wave completion rates, building placement patterns, session length distribution, and PvP win rates.



\## Development timeline reality check from reference games



The research reveals sobering timelines from successful indie survival games:



| Game | Team Size | Pre-EA Development | EA to 1.0 | Total |

|------|-----------|-------------------|-----------|-------|

| \*\*Vampire Survivors\*\* | 1 (then 6) | ~1 year | 10 months | ~2 years |

| \*\*Deep Rock Galactic\*\* | 6-12 veterans | ~2 years | 2+ years | 4+ years |

| \*\*Risk of Rain 2\*\* | 2-3 | ~2.5 years | 17 months | ~4 years |

| \*\*Valheim\*\* | 1 (then 5) | ~4 years | Still in EA | 4+ years |

| \*\*Rust\*\* | Established team | ~1 year | 4+ years | 5+ years |

| \*\*7 Days to Die\*\* | ~22 people | ~1 year | \*\*11 years\*\* | 12+ years |



\*\*Critical finding: "Adding online multiplayer roughly DOUBLES programming time"\*\* (source: Ronimo Games, Awesomenauts developers). There is "at least as much work in matchmaking, handling invites, and handling network errors" as gameplay synchronization itself.



\*\*Realistic timeline for solo developer with C++ background:\*\*



| Phase | Scope | Timeline |

|-------|-------|----------|

| MVP/Vertical Slice | Single-player core loop, 1 map, basic building | 3-6 months |

| Playable Prototype | Polished single-player, 3-5 enemies, 5-10 weapons | 12-18 months |

| Co-op Multiplayer | 2-4 player networking | +12-18 months |

| PvP/Raiding | Server authority, anti-cheat, matchmaking | +12-24 months |

| EA Ready | Content, polish, marketing | +6-12 months |

| \*\*Total to EA (full scope)\*\* | | \*\*45-78 months (3.5-6.5 years)\*\* |



\## Recommended scope cuts and phased development approach



\*\*The most achievable path cuts PvP raiding from initial scope.\*\* Co-op wave defense with building (no PvP) reduces timeline to \*\*18-30 months to EA\*\*, following the Vampire Survivors approach of minimal scope with expansion after success. Add PvP post-launch if demand exists.



\*\*Phase 1 (Months 1-6): Core Loop\*\*

Build first: basic character controller, simple wave spawning, 1 enemy type, 1 weapon, basic building placement without snapping, win/lose conditions. \*\*Go/no-go criteria:\*\* Is the core loop fun without content? Kill the project if core loop isn't fun with placeholder content.



\*\*Phase 2 (Months 7-12): Single-Player Polish\*\*

Building system improvements (snapping, variety), 3-5 enemy types, 5-10 weapons, wave progression/difficulty scaling, basic progression system, 1-2 additional arenas, save/load system.



\*\*Phase 3 (Months 13-24): Multiplayer\*\*

Add co-op \*\*after\*\* single-player is fun and stable. Use existing networking solutions (Steam Networking, Photon, or UE5's built-in replication). Start with listen-server (one player hosts). Dedicated servers represent massive scope increase—add only when needed for PvP.



\*\*Phase 4 (Months 25-36): Content and EA\*\*

Minimum for EA: 3 maps, 10+ enemy types, 15+ weapons/tools, 40+ building pieces, 5+ hours of fresh gameplay, tutorial. Plan for 1-3 year EA period based on reference games.



\*\*Features that look simple but aren't:\*\* Building systems (snapping logic is deceptively complex), AI pathfinding around player-built structures, save systems for building-heavy games (version compatibility is a nightmare), and bandwidth optimization for syncing thousands of building objects.



\## Conclusion: Prioritize shipping over features



The path of least resistance for a solo C++ developer combines \*\*Unreal Engine 5\*\* (best multiplayer infrastructure, GAS for combat, free Megascans Starter Pack), \*\*purchased plugins\*\* for inventory ($60) and building systems ($40), \*\*custom-built AI director\*\* (core gameplay), and \*\*Epic Online Services\*\* (free matchmaking, lobbies, anti-cheat).



Total upfront costs approximate \*\*$100-200\*\* in assets and plugins. Ongoing costs for 500 concurrent users run \*\*$100-400/month\*\* primarily for dedicated server hosting via AWS GameLift, though Steam networking and listen servers can carry development and early launch at zero cost.



The fundamental strategic choice: build a smaller game well rather than an ambitious game poorly. Vampire Survivors succeeded with €1,100 in purchased assets and no multiplayer. Valheim's team deliberately stayed at 5-8 developers despite selling millions of copies in week one. The games that reach players are the ones that ship.



Cut PvP raiding for initial release. Ship co-op wave defense with building. Add competitive features post-launch if the market validates demand. An 18-month timeline to a polished, focused Early Access beats a 5-year grind toward an overscoped dream.

