# TraceLab

Unreal Engine 5와 C++를 이용해 개발 중인 **1인칭 연구소 추격·잠입 게임**입니다.

플레이어가 남긴 문, 아이템, 시설, 소리 등의 흔적을 AI가 **직접 감지한 뒤**, 그 증거와 구역 연결 정보를 이용해 플레이어의 이동 경로를 추론하는 것이 핵심 목표입니다.

> 개발 진행 중인 프로젝트입니다. 아래 상태 표는 **2026-12-21 GitHub `main` 브랜치의 소스 코드를 정적으로 확인한 결과**입니다. 실제 게임 실행 테스트로 검증했다는 뜻은 아니며, Unreal Blueprint·맵 에셋의 상세 동작과 로컬 작업 내용은 별도 확인이 필요합니다.

## 프로젝트 목표

- 플레이어는 연구소를 탐색하면서 보안 카드와 연구 시설을 이용해 탈출합니다.
- AI는 직접 시야를 확보한 동안 플레이어를 추격합니다.
- AI가 시야를 잃으면 마지막으로 확인한 위치를 수색합니다.
- AI는 직접 발견한 환경 증거를 결합해 예상 이동 구역을 계산하고, 일부 상황에서는 해당 경로를 선점합니다.
- 게임 플레이 전체를 Windows 실행 파일로 패키징하는 것이 1차 목표입니다.

## 현재 소스 코드 확인 상태

| 항목 | 상태 | 근거 |
| --- | --- | --- |
| AI 상태 머신 (Patrol/Investigate/Chase/Search/Attack) | C++ 코드 존재 | `StalkerAIController` |
| Sight 기반 플레이어 발견·추격·수색 | C++ 코드 존재 | `StalkerAIController` |
| AI 공격의 `ApplyDamage` 호출 | C++ 코드 존재 | `StalkerAIController` |
| 문 자동 개폐 및 `DoorOpened` 증거 생성 | C++ 코드 존재 | `TraceDoor` |
| 증거 ID/위치/발생시각/신뢰도/가중치 데이터 | C++ 코드 존재 | `TraceEvidenceSubsystem` |
| Hearing Sense 연동 및 실제 소음 이벤트 | 미확인/추가 개발 예정 | [#6](https://github.com/hannavii/TraceLab/issues/6) |
| 여러 증거로 경로 추론 및 Zone 선점 | 추가 개발 예정 | [#4](https://github.com/hannavii/TraceLab/issues/4), [#5](https://github.com/hannavii/TraceLab/issues/5), [#8](https://github.com/hannavii/TraceLab/issues/8) |
| 플레이어 체력·게임오버 UI | 추가 개발 예정 | [#19](https://github.com/hannavii/TraceLab/issues/19) |
| 기본 게임 시작 맵 | `ThirdPersonMap` 설정 확인 | `Config/DefaultEngine.ini` |

참고: `Content/Blueprints/BP_TraceLabPlayer.uasset`, `BP_StalkerCharacter.uasset`, `BP_TraceDoor.uasset`, `BP_TraceLabGameMode.uasset`가 저장소에 있습니다. 저장소의 블루프린트 에셋 바이너리 내용은 여기서 직접 검증하지 않았습니다.

## 계획된 게임 흐름

```text
메인 메뉴
   ↓
연구소에서 1인칭 시작
   ↓
아이템·시설 조작 → 환경 증거 생성
   ↓
AI의 증거 감지·경로 추론·추격
   ↓
탈출 성공 또는 게임오버
   ↓
엔딩 및 수집 정보 기록
```

현재 위 흐름은 완성된 기능을 뜻하지 않으며, 구현 목표입니다.

## 개발 진행 및 작업 목록

- [GitHub Issues](https://github.com/hannavii/TraceLab/issues): 작업별 구현 범위 및 완료 기준
- [겨울방학 MVP 개발 로드맵](docs/ROADMAP.md): 개발 순서, 의존성, 완료 기준
- [#15 로컬 프로젝트 및 원격 저장소 동기화](https://github.com/hannavii/TraceLab/issues/15): 우선 진행할 기준 버전 점검
- [#30 공격 거리 경계 판정](https://github.com/hannavii/TraceLab/issues/30): 코드 검토에서 발견한 구체적 불일치

## 개발 환경

- Engine: Unreal Engine 5 (정확한 패치 버전 및 로컬 환경은 검증 후 추가)
- Language: C++
- Target: Windows PC
- Version control: Git, Git LFS

> 게임 실행·패키징 방법은 테스트 완료 후 [#29](https://github.com/hannavii/TraceLab/issues/29)에 따라 추가할 예정입니다.
