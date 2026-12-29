[English](README.md) · [日本語ポートフォリオ](https://hato-1998.github.io/GGOResume/ja/)

# Aura · UE5 Top-Down RPG · 구조·설계 포트폴리오

**Unreal Engine 5로 만든 탑다운 RPG의 전투·성장·UI·저장 구조와 설계**

GAS 기반 전투와 캐릭터 성장, 스킬 메뉴, 체크포인트 저장을 연결한 개인 학습 프로젝트(2026.03 ~ 2026.05)입니다. 이 저장소는 주요 설계 사례를 **문제 → 설계 선택 → 책임과 동작 흐름 → 한계와 검증** 순서로 소개합니다.

`Unreal Engine 5.7` · `C++` · `Gameplay Ability System` · `Gameplay Tags` · `WidgetController` · `MVVM` · `SaveGame`

> **읽기용 기술 포트폴리오입니다.** 구조·설계 설명과 다이어그램만 제공합니다. 소스 코드, 코드 발췌, 실행 파일, 에셋은 포함하지 않습니다.

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 프로젝트 | Aura · UE5 Top-Down RPG (저장소 이름 UE5TopDownRPG) |
| 구분 | 개인 학습 프로젝트 |
| 기간 | 2026.03 ~ 2026.05 |
| 엔진·기술 | Unreal Engine 5.7 · C++ · GAS |
| 데모 영상 | [youtu.be/M6sWZnHQJJM](https://youtu.be/M6sWZnHQJJM) |
| 분야 | 언리얼 RPG 게임플레이 프로그래밍 |
| 주요 시스템 | 스킬·피해 계산·속성 성장·적 AI·UI·체크포인트·맵별 상태 저장 |
| 학습 기반 | Stephen Ulibarri의 *Unreal Engine 5 - Gameplay Ability System - Top Down RPG* |
| 설명 기준 | 비공개 원본 저장소의 현재 구조를 정적 분석한 설계 문서 |

## 프로젝트의 설계 전제

- 탑다운 조작에서 이동과 스킬 사용이 같은 마우스 입력을 공유하므로 대상 판독과 이동 의도를 구분합니다.
- 플레이어의 ASC·속성은 PlayerState에 두고, 실제 행동 주체인 Character와 연결합니다.
- 스킬 실행은 GameplayAbility, 수치 변화는 GameplayEffect·AttributeSet을 중심으로 나눕니다.
- 캐릭터 종류·스킬 정보·레벨별 계산 계수는 데이터 에셋과 테이블로 관리합니다.
- HUD와 로드 화면은 용도에 따라 WidgetController와 MVVM을 사용합니다.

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

강의 기반 학습 프로젝트의 구현과 현재 구조를 소개합니다.

원본 저장소는 비공개입니다. [검토 기준과 공개 범위](NOTICE.md)

---

**English overview:** A documentation-only portfolio for *Aura*, a course-based personal learning project (2026.03–2026.05) built with Unreal Engine 5.7, C++ and GAS. Demo video: https://youtu.be/M6sWZnHQJJM. It explains GAS combat, input and UI boundaries, and save/world restoration. No source code or assets are included.
