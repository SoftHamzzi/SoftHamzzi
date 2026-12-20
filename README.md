# Hamrang (SoftHamzzi)

**English** · [한국어](README.ko.md)

**UE5 C++ Multiplayer Game Developer & AI-Native Game-Dev Toolmaker.**  
I build server-authoritative multiplayer systems in Unreal Engine 5 and open-source tools that make AI-assisted game production structured, inspectable, and fast.

[![Blog](https://img.shields.io/badge/Blog-softhamzzi.github.io-181717?style=flat-square&logo=githubpages&logoColor=white)](https://softhamzzi.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Youngjin_Lee-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/youngjin-lee-7211413b9/)
[![Email](https://img.shields.io/badge/Email-wnsgnswls1%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:wnsgnswls1@gmail.com)
[![Demo](https://img.shields.io/badge/YouTube-SSR_Latency_Demo-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/watch?v=bh4ao6mvxRY)

---

## Now Building

- **Unannounced UE5 4-Player Co-op Indie Game** *(In Progress · Targeting Steam: Late Feb 2027)* — Server-authoritative multiplayer physics & economy game built with an AI-driven production pipeline.
- **[GameDevHub](https://github.com/SoftHamzzi/GameDevHub)** & **[GameAssetHub](https://github.com/SoftHamzzi/GameAssetHub)** — Open-source AI game-development hub, architecture guardrails, live project dashboard, and local 3D/`.blend`/audio asset review studio with MCP integration.

---

## Open-Source Tools

| Project | What it solves | Stack |
| --- | --- | --- |
| **[GameDevHub](https://github.com/SoftHamzzi/GameDevHub)** | Central AI game-dev workflow hub: multi-engine (`UE5` / `Unity` / `Godot`) & multi-harness (`omp` / Claude Code / Codex) setup, header/asset architecture guards, live ProjectMap dashboard, and automatic `GameAssetHub` MCP wiring | `Python` `JavaScript` `MCP` |
| **[GameAssetHub](https://github.com/SoftHamzzi/GameAssetHub)** | Zero-dependency local game-asset browser, 3D / `.blend` wireframe viewer, audio waveform deck, image crop-sketch editor, and 1-click AI/MCP review bridge | `Python` `Three.js` `MCP` |
| **[code-mapper](https://github.com/SoftHamzzi/code-mapper)** | Generates a compact `PROJECT_CONTEXT.md` so LLMs understand a UE5 C++ codebase in one read instead of fifty | `Python` `UE5` |
| **[MallangQuiz](https://github.com/SoftHamzzi/MallangQuiz)** | Turns personal Markdown tech notes into daily AI quizzes with spaced error-note re-testing | `JavaScript` `LLM` |
| **[MC_TranslatePacker](https://github.com/SoftHamzzi/MC_TranslatePacker)** | Packages Minecraft modpack Korean translations into a one-click installer | `Python` |

---

## Game Projects

| Project | Role & Engineering Highlights | Stack |
| --- | --- | --- |
| **Unannounced 4P Co-op Indie Game**<br>*(Steam target: Late Feb 2027)* | Solo / AI-assisted UE5 multiplayer physics economy game. Built end-to-end with server-authoritative physics sync, automated headless QA, and modular DataTable/DataAsset architecture | `UE5` `C++` `Replication` |
| **[UE5-EmploymentProj](https://github.com/SoftHamzzi/UE5-EmploymentProj)**<br>*Multiplayer Extraction Shooter* | Solo UE5 C++ PvP prototype. Bone-level Server-Side Rewind reducing hit error from `242 cm` to `2.3 cm` at `200 ms` latency ([demo](https://youtube.com/watch?v=bh4ao6mvxRY)), GAS `LocalPredicted` abilities with local-timer cooldowns, `CMC` `CompressedFlags` sync, `FastArraySerializer` nested inventory | `UE5` `C++` `GAS` `Dedicated Server` |
| **[UE5-JustADream](https://github.com/SoftHamzzi/UE5-JustADream)**<br>*3D Top-Down Roguelike* | Team (5) — Monster AI, animation & procedural maps. Alertness-driven Behavior Tree (`14` custom tasks), shared hit interface, MST room/corridor generator with `ULevelStreamingDynamic` | `UE5` `C++` `Behavior Tree` |
| **[Drama Q's](https://github.com/SoftHamzzi/2026GGJ-DramaQ-s)**<br>*Global Game Jam 2026 (45h)* | Team (5) — Combat/stat core (`IEntity`), UI/shop, Animator Override Controller (`4×4` directional mask states), and Photon multiplayer migration | `Unity` `C#` `Photon` |
| **[UE5-Pathfinding](https://github.com/SoftHamzzi/UE5-Pathfinding)** · **[Capstone](https://github.com/SoftHamzzi/PNU-24-CapstonePublic)** | UE5 C++ grid/A* pathfinding study · Team Lead on Unity + LLM digital-human personality perception research (`LangChain`, `OpenAI`, `STT/TTS`) | `UE5 C++` `Unity` `Python` `LangChain` |

---

## Tech Stack

**Engines & Languages**  
![Unreal Engine 5](https://img.shields.io/badge/Unreal_Engine_5-0E1128?style=flat-square&logo=unrealengine&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)

**Multiplayer & Gameplay Systems**  
![Dedicated Server](https://img.shields.io/badge/Dedicated_Server-1F2937?style=flat-square)
![Replication & RPC](https://img.shields.io/badge/Replication_%26_RPC-1F2937?style=flat-square)
![GAS](https://img.shields.io/badge/Gameplay_Ability_System-1F2937?style=flat-square)
![Lag Compensation](https://img.shields.io/badge/Server--Side_Rewind-1F2937?style=flat-square)
![Client Prediction](https://img.shields.io/badge/Client_Prediction-1F2937?style=flat-square)
![FastArraySerializer](https://img.shields.io/badge/FastArraySerializer-1F2937?style=flat-square)

**AI Production & Tooling**  
![MCP](https://img.shields.io/badge/MCP-111827?style=flat-square)
![Multi-Agent Workflows](https://img.shields.io/badge/Multi--Agent_Workflows-111827?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Blender](https://img.shields.io/badge/Blender_Pipeline-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Rider](https://img.shields.io/badge/Rider-000000?style=flat-square&logo=rider&logoColor=white)

---

## Writing & Engineering Notes

- **Tech Blog ([softhamzzi.github.io](https://softhamzzi.github.io))** — `570+` posts covering *Effective C++*, *Effective Modern C++*, *Game Server Programming*, `29+` UE5 multiplayer devlogs, and a Korean translation of *GASDocumentation*.
- **Daily Retrospectives** — `180+` structured 5F retrospectives and continuous CS/networking review automated via `MallangQuiz`.
- **How I work** — Verify root causes directly in engine source and logs, design server-authoritative data-driven systems, and turn recurring production bottlenecks into reusable tools.
