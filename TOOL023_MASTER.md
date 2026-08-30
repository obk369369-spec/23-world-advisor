# TOOL023 MASTER

## Canonical role
- Tool number: 23
- Historical conversation/file name: `23번 월드 어드바이저`
- Purpose: WIC 운영·영업·업무 판단을 보조하는 어드바이저 도구.

## Historical source-derived intent
- 독립적으로 단계별 개발한다.
- 입력 데이터의 분석·예측·실행계획을 지원한다.
- 필요한 경우 대시보드/자동화 실행계획을 제공하는 방향을 가진다.
- 사용자와 시스템이 할 수 있는 일을 구분해 불필요한 개입을 줄인다.
- 중간 확인을 과도하게 반복하지 않고, 필요한 피드백은 빠르게 반영한다.
- 최종 정합성 확인은 실제 변경 범위 중심으로 최소화한다.

## Current operating correction
- 예측·판단은 실제 입력과 검증 가능한 근거를 우선한다.
- 실시간 데이터는 실제 연결·조회가 확인된 경우에만 실시간으로 표기한다.
- 자동화나 대시보드는 실제 구현·검증 없이 완료로 간주하지 않는다.
- 기존 중앙 공통규칙과 다른 TOOL의 검증된 구성요소를 재사용하되 별도 대규모 공통화 작업은 하지 않는다.

## Evidence and execution gates
- 증거 없는 진행률·완료 선언 금지.
- PASS/VERIFIED/REMOTE_VERIFIED 구성요소는 재개발·재검증 금지.
- 변경 범위만 FIRST_VALIDATION 1회.
- FULL_AUDIT / REPEAT_WORK / AUTO_EXPAND_SCOPE 금지.
- 사용자 역할은 가능한 Observer-only로 유지한다.

## Current historical catch-up state
- Historical feedback canonicalization: COMPLETE when this file and WIC_RULE_SOURCE pointer are committed and remote read-back succeeds.
- TOOL023 자체 개발 완료를 의미하지 않는다.
