# Aura · Unreal RPG Programming Portfolio

**Unreal Engine로 만드는 탑다운 RPG의 전투·성장·UI·저장 구조와 설계**

GAS 기반 전투와 캐릭터 성장, 스킬 메뉴, 체크포인트 저장을 연결한 RPG 프로젝트입니다. 이 저장소는 주요 설계 사례를 **문제 → 설계 선택 → 책임과 동작 흐름 → 한계와 검증** 순서로 소개합니다.

`Unreal Engine 5.7` · `C++` · `Gameplay Ability System` · `Gameplay Tags` · `WidgetController` · `MVVM` · `SaveGame`

> **읽기용 기술 포트폴리오입니다.** 구조·설계 설명과 다이어그램만 제공합니다. 소스 코드, 코드 발췌, 실행 파일, 에셋은 포함하지 않습니다.

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트 | Aura / UE5TopDownRPG |
| 분야 | 언리얼 RPG 게임플레이 프로그래밍 |
| 주요 시스템 | 스킬·피해 계산·속성 성장·적 AI·UI·체크포인트·맵별 상태 저장 |
| 학습 기반 | Stephen Ulibarri의 *Unreal Engine 5 - Gameplay Ability System - Top Down RPG* |
| 설명 기준 | 공개 원본의 현재 구조를 정적 분석한 설계 문서 |

## 설계 과제

| 설계 과제 | 구현에서 확인할 수 있는 선택 | 상세 설명 |
|---|---|---|
| 스킬이 늘어날 때 입력·피해·성장 규칙을 어떻게 연결할까? | GameplayTag 기반 입력, ASC와 AttributeSet, 공통 피해 계산 경로 | [GAS와 전투](docs/02-combat.md) |
| 전투 상태와 화면 표시가 서로 강하게 얽히지 않게 하려면? | 게임 HUD의 WidgetController, 로드 화면의 ViewModel, 변경 이벤트 전달 | [입력·UI 경계](docs/03-input-ui.md) |
| 맵 이동과 재시작 뒤 진행 상황을 어떻게 복원할까? | GameInstanceSubsystem에 저장 정책 배치, SaveInterface, 저장 ID 기반 액터 대응 | [세이브와 월드 복원](docs/04-save.md) |

## 프로젝트의 설계 전제

- 탑다운 조작에서 이동과 스킬 사용이 같은 마우스 입력을 공유하므로 대상 판독과 이동 의도를 구분합니다.
- 플레이어의 ASC·속성은 PlayerState에 두고, 실제 행동 주체인 Character와 연결합니다.
- 스킬 실행은 GameplayAbility, 수치 변화는 GameplayEffect·AttributeSet을 중심으로 나눕니다.
- 캐릭터 종류·스킬 정보·레벨별 계산 계수는 데이터 에셋과 테이블로 관리합니다.
- HUD와 로드 화면은 용도에 따라 WidgetController와 MVVM을 사용합니다. 전체 UI가 하나의 방식으로 통일됐다고 가정하지 않습니다.
- 복제와 서버 RPC 경로를 갖추고 있으나, 모든 멀티플레이 상황의 검증 완료나 출시 품질을 주장하지 않습니다.

## 구조 한눈에 보기

```mermaid
flowchart LR
    Input["Enhanced Input / GameplayTag"] --> PC["PlayerController: 입력 의도 조정"]
    PC --> Move["클릭 이동·커서 대상·마법진 컴포넌트"]
    PC --> ASC["PlayerState의 ASC"]
    ASC --> Ability["GameplayAbility / GameplayEffect"]
    Ability --> Damage["ExecCalc: 피해 계산"]
    Damage --> Attr["AttributeSet: 속성 반영"]
    Attr --> WC["WidgetController"]
    WC --> HUD["전투 HUD·성장 메뉴"]
    Checkpoint["체크포인트 / 게임 진행"] --> Save["SaveGameSubsystem"]
    VM["로드 화면 ViewModel"] --> Save
    Save --> Slot["슬롯·플레이어·맵별 액터 상태"]
    Data["DataAsset / CurveTable"] -. "정의·계수" .-> Ability
```

이 그림은 책임과 데이터 흐름의 개념도입니다. 객체의 소유 관계와 초기화 경계는 [전체 구조](docs/01-architecture.md)에서 설명합니다.

## 공개 범위와 제작 경계

강의 기반 학습 프로젝트의 구현과 현재 구조를 소개합니다. GAS·복제·MVVM 자체를 직접 제작한 기술로 소개하지 않으며, 강의 원형 대비 독자 구현 범위나 개인 기여율을 임의로 수치화하지 않습니다. 빌드·플레이·성능 검증은 이번 문서 작업에서 수행하지 않았습니다.

[원본 프로젝트](https://github.com/Hato-1998/UE5TopDownRPG) · [검토 기준과 공개 범위](NOTICE.md)

---

**English overview:** A documentation-only portfolio for a course-based Unreal Engine top-down RPG. It explains GAS combat, input and UI boundaries, and save/world restoration. No source code or assets are included.
