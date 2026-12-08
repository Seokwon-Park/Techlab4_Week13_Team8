# Techlab4_Week13_Team8 — 물리(PhysX), 블루프린트, 에디터 편의 기능

> 크래프톤 정글 게임테크랩 4기 · 13주차 (2026-11-19 ~ 2026-11-25) · 8팀
> 12주차 엔진을 옮겨와서 시작했습니다 (`Seokwon-Park/Techlab4_Week12_Team8@cc3ca00`).

## 개요

PhysX를 붙여 스태틱·스켈레탈 메시 물리, 래그돌, Physics Asset 에디터, 차량을 만들었습니다.
나는 물리 바디 생성과 함께 데이터 블루프린트, 입력 시스템, 레벨 에디터 편의 기능(Undo/Redo, 다중 선택, 복제)을 맡았습니다.

## 팀

`SeokwonPark`(박석원), `tiresomenist`, `minkyole`, `kimpro4214`

## 주요 기능

- PhysX: 스태틱·스켈레탈 메시 물리, 래그돌, CCD, Cloth(NvCloth)
- Physics Asset 에디터: 바디·Shape·Constraint 편집, Simulate
- 차량 Pawn: 4륜 서스펜션, 접지 판정, 추적 카메라, 레이싱 데모
- 데이터 블루프린트, 컴포넌트 블루프린트, 부모 클래스 선택 창
- Enhanced Input 방식 입력 (Input Action / Mapping Context)
- 레벨 에디터 Undo/Redo, 다중 선택, 복사·붙여넣기·복제, World Settings와 GameMode
- 피사계 심도(DOF)

## 내가 맡은 부분

- **물리**: 필요한 인터페이스, Shape 데이터, StaticMesh 물리, SkeletalMesh 물리·래그돌, 바디 자동 생성
- **블루프린트**: 데이터 블루프린트 런타임·에디터 연결·배치된 액터 차이 저장, 컴포넌트 블루프린트, Pick Parent Class 창, 블루프린트 에디터 기즈모
- **입력**: Enhanced Input 방식 입력 시스템
- **레벨 에디터**: Undo/Redo, 다중 선택, F 포커스, 복사·붙여넣기·복제, UE5식 기즈모·아웃라이너·디테일, 액터 Attach와 폴더
- **프레임워크**: World Settings 패널, GameMode, Default Pawn
- **빌드**: 에디터를 `HitoriEditorCore` 라이브러리로 분리, 프로젝트별 C++ 모듈과 솔루션 생성, ImGui 도킹 포크 서브모듈

## 구조

```mermaid
flowchart LR
    SM[UStaticMesh] --> BS["UBodySetup<br/>Shape: Box · Sphere · Capsule · Convex"]
    SK[USkeletalMesh] --> PA["UPhysicsAsset<br/>Bodies + Constraints"]
    PA --> BS
    BS --> BI[FBodyInstance]
    BI --> PX["PhysX Scene<br/>Simulate · Sweep · CCD"]
    PX -->|Transform 동기화| Comp[UPrimitiveComponent]
    PA --> Rag[래그돌]
```

```mermaid
flowchart LR
    Key[키·패드 입력] --> IMC[Input Mapping Context]
    IMC --> IA[Input Action]
    IA --> PC[PlayerController / Pawn 바인딩]
```

## 빌드 및 실행

1. 서브모듈을 받습니다: `git submodule update --init --recursive`
2. `SlnGenerator.bat`으로 `Hitori.slnx`를 생성합니다.
3. Visual Studio 2022에서 `x64`로 빌드하고 에디터에서 `Hitori.hproject`를 엽니다.

## 저장소 이력

이전: [Week12](https://github.com/Seokwon-Park/Techlab4_Week12_Team8) · 다음: [Week14](https://github.com/Seokwon-Park/Techlab4_Week14_Team8)
