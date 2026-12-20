# 햄랑 (SoftHamzzi)

[English](README.md) · **한국어**

**UE5 C++ 멀티플레이 게임 개발자 & AI 네이티브 게임 개발 툴메이커.**  
언리얼 엔진 5에서 서버 권한 멀티플레이 시스템을 구현하고, AI와 함께하는 게임 제작을 구조화·시각화·자동화하는 오픈소스 도구를 만듭니다.

[![Blog](https://img.shields.io/badge/Blog-softhamzzi.github.io-181717?style=flat-square&logo=githubpages&logoColor=white)](https://softhamzzi.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Youngjin_Lee-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/youngjin-lee-7211413b9/)
[![Email](https://img.shields.io/badge/Email-wnsgnswls1%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:wnsgnswls1@gmail.com)
[![Demo](https://img.shields.io/badge/YouTube-SSR_지연보상_시연-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/watch?v=bh4ao6mvxRY)

---

## 지금 만들고 있는 것

- **미공개 UE5 4인 협동 인디 게임** *(개발 중 · 2027년 2월 말 Steam 출시 목표)* — 서버 권한 물리 동기화 기반 협동 경제 게임. 자체 제작한 AI 협업 파이프라인으로 개발 중입니다.
- **[GameDevHub](https://github.com/SoftHamzzi/GameDevHub)** & **[GameAssetHub](https://github.com/SoftHamzzi/GameAssetHub)** — AI 게임 개발 워크플로 중앙 허브, 아키텍처 가드, 실시간 대시보드, 그리고 MCP로 AI에 바로 리뷰를 전달하는 로컬 3D/`.blend`/오디오 에셋 스튜디오.

---

## 오픈소스 도구 (Tools)

| 프로젝트 | 해결하는 문제 | 스택 |
| --- | --- | --- |
| **[GameDevHub](https://github.com/SoftHamzzi/GameDevHub)** | 멀티 엔진(`UE5` / `Unity` / `Godot`)·멀티 하네스(`omp` / Claude Code / Codex)용 AI 게임 개발 허브. 워크플로 규칙, 헤더·에셋 아키텍처 가드, 실시간 ProjectMap 대시보드, `GameAssetHub` MCP 자동 연결 제공 | `Python` `JavaScript` `MCP` |
| **[GameAssetHub](https://github.com/SoftHamzzi/GameAssetHub)** | 외부 의존성 없는 로컬 게임 에셋 브라우저·3D/`.blend` 와이어프레임 뷰어·오디오 파형 플레이어·이미지 영역 스케치 편집기. 리뷰 저장 후 원클릭으로 AI/MCP 전달 | `Python` `Three.js` `MCP` |
| **[code-mapper](https://github.com/SoftHamzzi/code-mapper)** | LLM이 UE5 C++ 코드베이스를 수십 번 탐색하지 않고 한 번에 파악하도록 경량 `PROJECT_CONTEXT.md`를 생성 | `Python` `UE5` |
| **[MallangQuiz](https://github.com/SoftHamzzi/MallangQuiz)** | 기술 블로그 마크다운 글을 바탕으로 매일 AI가 CS·C++ 퀴즈를 출제하고 오답노트를 변형 재출제하는 복습 도구 | `JavaScript` `LLM` |
| **[MC_TranslatePacker](https://github.com/SoftHamzzi/MC_TranslatePacker)** | 마인크래프트 모드팩 한국어 번역을 원클릭 설치 파일로 패키징·배포하는 도구 | `Python` |

---

## 게임 프로젝트 (Games)

| 프로젝트 | 역할 및 기술 포인트 | 스택 |
| --- | --- | --- |
| **미공개 4인 협동 인디 게임**<br>*(2027년 2월 말 Steam 출시 목표)* | 1인 / AI 협업 UE5 멀티플레이 물리 경제 게임. 서버 권한 물리 동기화, 헤드리스 자동 QA, DataTable/DataAsset 기반 데이터 드리븐 구조로 제작 중 | `UE5` `C++` `Replication` |
| **[UE5-EmploymentProj](https://github.com/SoftHamzzi/UE5-EmploymentProj)**<br>*멀티플레이 익스트랙션 슈터* | 1인 UE5 C++ PvP 프로토타입. 본(Bone) 단위 Server-Side Rewind로 200ms 지연 환경 판정 오차를 `242cm → 2.3cm`로 단축([시연 영상](https://youtube.com/watch?v=bh4ao6mvxRY)), GAS `LocalPredicted` + 로컬 타이머 쿨다운 구조, `CMC` `CompressedFlags` 동기화, `FastArraySerializer` 계층형 인벤토리 | `UE5` `C++` `GAS` `Dedicated Server` |
| **[UE5-JustADream](https://github.com/SoftHamzzi/UE5-JustADream)**<br>*3D 탑뷰 슈팅 로그라이크* | 5인 팀 — 몬스터 AI·애니메이션·맵 생성 담당. 경계도 기반 Behavior Tree(커스텀 Task 14종), 공용 피격 인터페이스, 신장 트리(MST) 방/통로 생성 및 `ULevelStreamingDynamic` 연동 | `UE5` `C++` `Behavior Tree` |
| **[Drama Q's](https://github.com/SoftHamzzi/2026GGJ-DramaQ-s)**<br>*Global Game Jam 2026 (45시간)* | 5인 팀 — 전투·스탯 코어(`IEntity`), 상점·HUD UI, Animator Override Controller(가면 4종×4방향 상태) 및 Photon 멀티플레이 전환 참여 | `Unity` `C#` `Photon` |
| **[UE5-Pathfinding](https://github.com/SoftHamzzi/UE5-Pathfinding)** · **[졸업과제](https://github.com/SoftHamzzi/PNU-24-CapstonePublic)** | UE5 C++ A* 패스파인딩 구현 학습 · 팀장: Unity + LLM 디지털 휴먼 성격 인식 연구(`LangChain`, `OpenAI`, `STT/TTS`) | `UE5 C++` `Unity` `Python` `LangChain` |

---

## 기술 스택 (Tech Stack)

**엔진 & 언어**  
![Unreal Engine 5](https://img.shields.io/badge/Unreal_Engine_5-0E1128?style=flat-square&logo=unrealengine&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-222222?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=flat-square&logo=javascript&logoColor=F7DF1E)

**멀티플레이 & 게임플레이 시스템**  
![Dedicated Server](https://img.shields.io/badge/Dedicated_Server-1F2937?style=flat-square)
![Replication & RPC](https://img.shields.io/badge/Replication_%26_RPC-1F2937?style=flat-square)
![GAS](https://img.shields.io/badge/Gameplay_Ability_System-1F2937?style=flat-square)
![Lag Compensation](https://img.shields.io/badge/Server--Side_Rewind-1F2937?style=flat-square)
![Client Prediction](https://img.shields.io/badge/Client_Prediction-1F2937?style=flat-square)
![FastArraySerializer](https://img.shields.io/badge/FastArraySerializer-1F2937?style=flat-square)

**AI 워크플로 & 도구**  
![MCP](https://img.shields.io/badge/MCP-111827?style=flat-square)
![Multi-Agent Workflows](https://img.shields.io/badge/Multi--Agent_Workflows-111827?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Blender](https://img.shields.io/badge/Blender_Pipeline-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Rider](https://img.shields.io/badge/Rider-000000?style=flat-square&logo=rider&logoColor=white)

---

## 기록과 개발 방식

- **기술 블로그 ([softhamzzi.github.io](https://softhamzzi.github.io))** — `570+`편의 글 작성 (*Effective C++*, *Effective Modern C++*, *게임 서버 프로그래밍 교과서* 정리, UE5 멀티플레이 데브로그 29편+, *GASDocumentation* 한국어 번역).
- **일간 회고와 복습** — 5F 형식 회고 `180+`편을 꾸준히 기록하고, 직접 만든 `MallangQuiz`로 CS·네트워크 학습을 이어갑니다.
- **일하는 기준** — 엔진 소스와 로그로 원인을 직접 확인하고, 서버 권한·데이터 드리븐 구조를 지키며, 반복되는 개발 병목은 재사용 가능한 도구로 해결합니다.
