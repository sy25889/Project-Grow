# 🎮 Project Grow

**개인 게임기획 프로젝트 · 1인 기획 · 진행 중**

> 자동 전투의 편의성은 유지하면서, 직업별 역할과 파티 편성, 보스 방어 게이지를 통해 전략성을 더한 2D 방치형 RPG

**기획자: 윤성한**

### ▶ [바로 플레이하기](https://sy25889.github.io/Project-Grow/demo/)

설치 없이 브라우저에서 바로 실행됩니다. (PC·모바일 가로 화면 권장)

<img src="docs/images/play_boss.gif" width="640" alt="Project Grow 보스전 플레이 화면: 방어 게이지를 깎아 그로기를 만드는 장면" />

보스의 방어 게이지를 깎아 그로기 상태로 만드는 1-5 보스전 장면이다.

<img src="docs/images/play_clear.gif" width="640" alt="보스 처치 후 챕터 클리어와 다음 챕터 입장 연출" />

보스를 쓰러뜨린 뒤 이어지는 챕터 클리어 연출과, 다음 챕터에 처음 들어갈 때의 챕터 소개 장면이다.

## 🖼 플레이 화면

| 전투 (챕터 2) | 보스 그로기 |
|---|---|
| ![일반 전투 화면](docs/images/screen_battle.jpg) | ![보스 그로기 화면](docs/images/screen_boss_break.jpg) |

| 캐릭터 성장 | 소환 (확률·천장 공개) |
|---|---|
| ![캐릭터 화면](docs/images/screen_character.jpg) | ![소환 화면](docs/images/screen_summon.jpg) |

| 일일 던전 | 목표 미션 |
|---|---|
| ![던전 화면](docs/images/screen_dungeon.jpg) | ![미션 화면](docs/images/screen_mission.jpg) |

## 📌 프로젝트 개요

- 장르: 캐주얼 판타지 방치형 RPG
- 플랫폼: 모바일 목표 (현재 플레이 데모는 웹 브라우저)
- 화면 방향: 가로형
- 그래픽 방향: 2D
- 전투 시점: 고정형 횡스크롤 2D
- 전투 방식: 4인 파티 자동 전투
- 핵심 컨셉: 거대한 세계수를 올라가며 각 지역의 몬스터와 수호자를 공략하는 모험

## 🌳 세계관

세계의 중심에는 생명을 유지하는 거대한 세계수가 존재한다.

어느 날 세계수 상층에서 정체불명의 오염이 발생하고, 오염은 점차 아래로 퍼지며 세계수에 살던 생명체들에게 영향을 주기 시작한다.

플레이어는 새로운 원정대를 이끄는 지휘관이 되어 다양한 모험가를 영입하고 4명의 파티를 구성해 세계수를 올라간다.

정상에 가까워질수록 세계수의 오염과 세계의 역사에 숨겨진 비밀을 발견하게 된다.

## 🌳 Chapter 1 전투 배경

![World Tree Lower Background](docs/11_Stage/images/backgrounds/world_tree_lower_bg.png)

Chapter 1 세계수 하층의 2D 전투 배경 콘셉트이며, 현재 플레이 데모의 배경으로 사용한다.

## ✨ 핵심 기획

각 결정의 이유와 참고 게임 비교는 [설계 의도](docs/12_Design_Intent/Design_Intent.md), 실제 수치는 [밸런스 시트](docs/13_Balance/Balance_Sheet.md)에 정리했다.

### 1. 실패해도 멈추지 않는 성장 루프

스테이지 공략에 실패해도 플레이가 종료되지 않는다.

직전에 클리어한 스테이지로 복귀하여 반복 사냥을 진행하고, 성장 재화를 획득한 뒤 캐릭터 성장과 파티 조정을 통해 다시 도전한다.

**플레이 흐름**

자동 전투
→ 스테이지 진행
→ 전투 실패 또는 보스 도달
→ 직전 스테이지 반복 사냥
→ 성장
→ 파티 조합 변경
→ 재도전
→ 상위 스테이지 진행

### 2. 직업 역할과 보스 방어 게이지

5개 직업(탱커, 근접, 원거리, 서포터, 암살자)이 서로 다른 역할을 맡고, 파티는 한 직업당 1명으로 구성한다.

- 탱커: 도발, 피해 감소, 보호막
- 근접: 방어 게이지를 가장 빠르게 깎아 보스 그로기 유도
- 원거리: 안정적인 지속 피해, 전체·저격 공격
- 암살자: 후방·HP가 낮은 적을 노린 순간 피해
- 서포터: 회복, 보호막, 공격력 버프

보스는 방어 게이지가 0이 되면 5초 동안 그로기에 빠져 큰 피해를 받는다. 추천 직업별 전용 효과를 두는 "직업 대응 시스템"은 정식 버전에서 검토한다. ([Combat.md](docs/04_Combat/Combat.md) 참고)

### 3. 캐릭터 성장 시스템

**캐릭터 태생 등급:** B → A → S → SS

- 최대 레벨: Lv.100
- Lv.1~100 골드 기반 레벨업 (HP·공격력 상승)
- 일반 레벨과 돌파 시스템 분리
- 최대 돌파: ⭐⭐⭐⭐⭐
- 돌파 1회 필요 조각: 20개
- 중복 캐릭터 획득 시 해당 캐릭터 조각 20개 획득
- 무기 / 방어구 장착 및 강화 (+15까지, +11부터는 장비 조각 사용)
- 장비 소환을 통한 장비 획득

**돌파 방향**

- ⭐ 1돌파: 기본 능력치 대폭 강화
- ⭐⭐ 2돌파: 기본 공격 강화
- ⭐⭐⭐ 3돌파: 일반 스킬 강화
- ⭐⭐⭐⭐ 4돌파: 기본 능력치 추가 강화
- ⭐⭐⭐⭐⭐ 5돌파: 고유 특성 개방 또는 강화

## 🛡️ Character Lineup

<img src="docs/09_Character/images/tank_paladin_sheet.png" width="360" alt="셀리온 전투 스프라이트 프레임" />

직업 5종 × 등급 4종, 총 20명의 캐릭터가 있다. 전체 목록과 스킬은 [Character.md](docs/09_Character/Character.md)를 참고한다.

- 탱커: 카일(B) / 레이아(A) / 바르칸(S) / 셀리온(SS)
- 근접: 레온(B) / 라이넬(A) / 그람(S) / 아르카(SS)
- 원거리: 린(B) / 시에나(A) / 세라(S) / 미라(SS)
- 서포터: 미나(B) / 루트(A) / 세레나(S) / 엘리아(SS)
- 암살자: 렌(B) / 벡스(A) / 자이라(S) / 느와르(SS)

## 👹 Monster Lineup

- 챕터 1 나무: 새싹 포포, 덩굴 하운드
- 챕터 2 돌: 조약돌 골렘, 유적 거북
- 챕터 3 원소: 불꽃 위습, 바람 실프
- 정예: 3번째 웨이브부터 등장 (HP 배율 1.7배)
- 보스: 챕터 1 고목의 수호자, 챕터 2 거암 수문장, 챕터 3 원소의 심장

## ⚔️ Boss Design

보스는 높은 능력치만으로 난이도를 만들지 않고 방어 게이지와 그로기 시스템을 활용한다.

1. 기본 공격
2. 챕터별 고유 패턴
   - 고목의 수호자: 파티 전체 공격(가시 덩굴)과 자가 회복(뿌리 재생) → 딜러가 필요
   - 거암 수문장: 앞줄 강타(암석 붕괴), 방어 게이지 2배 → 근접·탱커가 필요
   - 원소의 심장: 뒷줄 폭발(원소 폭발) → 서포터·탱커가 필요
3. 방어 게이지가 0이 되면 BREAK
4. 5초 동안 그로기 상태에서 큰 피해를 받음

보스마다 필요한 직업이 달라서, 직업당 1명 편성 규칙과 함께 챕터가 바뀔 때 편성을 다시 고민하게 만든다. 상세는 [Combat.md](docs/04_Combat/Combat.md)와 [Monster.md](docs/10_Monster/Monster.md)를 참고한다.

## 🧪 Play Demo

기획 내용을 실제로 검증하기 위해 브라우저에서 바로 실행되는 단일 파일 데모를 제작했다. ([demo/](demo/))

**구현 기능**

- 4인 파티 자동 전투, 스킬 자동/수동, 배속
- 3개 챕터 15스테이지, 웨이브·정예·보스, 방어 게이지와 그로기, 제한시간
- 캐릭터 20명 소환(확률·천장 공개), 레벨업, 돌파
- 장비 소환·강화·한계 돌파·분해
- 일일 던전 3종, 목표 미션, 일일 미션, 출석, 방치 보상
- 튜토리얼, 설정, 자동 저장

## 🛠 Tools

- Notion
- GitHub
- Codex / AI-assisted prototyping

## 📁 저장소 구조

| 위치 | 내용 |
|---|---|
| `demo/` | 브라우저에서 바로 실행되는 플레이 데모 |
| `docs/` | 기획 문서 (01 개요 ~ 14 플레이 데모·버그 수정 기록) |
| `docs/13_Balance/sheets/` | 밸런스 수치 원본 표 (CSV) |
| `docs/archive/` | 초기 기획 문서와 예전 웹 프로토타입 보관 |

## 📚 기획 문서

- [프로젝트 개요](docs/01_Project_Overview/Project_Overview.md)
- [핵심 성장 루프](docs/02_Core_Loop/Core_Loop.md)
- [게임플레이](docs/03_Gameplay/Gameplay.md)
- [전투](docs/04_Combat/Combat.md)
- [성장](docs/05_Growth/Growth.md)
- [재화](docs/06_Economy/Economy.md)
- [콘텐츠(던전·미션·출석)](docs/07_Content/Content.md)
- [가챠](docs/08_Gacha/Gacha.md)
- [캐릭터](docs/09_Character/Character.md)
- [몬스터](docs/10_Monster/Monster.md)
- [스테이지](docs/11_Stage/Stage.md)
- [설계 의도 (참고 게임 비교, 결정 이유)](docs/12_Design_Intent/Design_Intent.md)
- [밸런스](docs/13_Balance/Balance.md)
- [밸런스 시트 (스테이지·몬스터·캐릭터 수치 표)](docs/13_Balance/Balance_Sheet.md)
- [플레이 데모](docs/14_Demo_Update/Demo_Update.md)
- [버그 수정 기록](docs/14_Demo_Update/Bug_Fix_Log.md)
- [초기 기획 문서 보관](docs/archive/initial_planning/)

## 🎮 플레이 데모

**플레이 주소: https://sy25889.github.io/Project-Grow/demo/**

설치 없이 실행되는 단일 파일 데모입니다. [`demo/index.html`](demo/index.html)을 브라우저로 열면 플레이할 수 있습니다. 자세한 설명은 [demo/README.md](demo/README.md)를 참고하세요.
