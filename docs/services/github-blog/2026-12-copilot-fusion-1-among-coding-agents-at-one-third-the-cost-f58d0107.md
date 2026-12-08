---
title: "Copilot Fusion: #1 among coding agents, at one-third the cost"
sidebar_label: "Copilot Fusion: #1 among coding agents, at one-third the cost"
description: "GitHub이 Copilot Fusion을 일반 제공하며, 턴별로 모델·워크플로우·추론 강도를 선택하는 방식으로 Copilot Fusion Max가 Artificial Analysis Coding Agent Index v2.1에서 1위(점수 60)를 기록했고 작업당 비용은 $4.13이라고 밝혔다."
---

# Copilot Fusion: #1 among coding agents, at one-third the cost

> GitHub Blog · 2026-12-07 · AI &amp; ML

---

GitHub은 연구 프리뷰였던 Project HydraFusion의 기술을 바탕으로 **Copilot Fusion을 모든 Copilot 요금제에 일반 제공**한다고 발표했다(공개일: 2026-12-07). Copilot Fusion은 '턴 단위'로 어떤 모델을 쓰고, 어떤 워크플로우를 적용하며 각 역할의 추론 강도를 얼마로 할지 결정해 비용과 품질을 모두 최적화하려는 설계다.

## 턴 단위 계획과 노력 수준
Copilot Fusion은 사용자가 선택하는 **노력 수준(Fusion Standard / High / Max)**에 따라 허용 가능한 계획(워크플로우)과 비용 가중치를 제한한다. 워크플로우 유형은 단일 모델(Single), 효율 모델 → 판정자 → 강한 모델로 이어지는 Cascade, 초안-비평-수정 구조의 Critique 등이다. 계획 공간은 수만 개에 이르지만 노력 수준으로 실무에 맞게 축소한다. Fusion Max는 150개 넘는 계획을 열어두고 최강 모델의 높은 추론 노력까지 허용한다는 점을 명시했다(제품 문서).

## 루트 모델·캐시 전략과 라우팅 기준
여러 모델을 쓰는 시스템의 숨은 비용은 프롬프트 캐시 불안정성이다. 이를 완화하기 위해 Copilot Fusion은 한 '루트 모델'이 대화 컨텍스트를 소유하고, 판정자·비평가는 읽기만 하도록 디자인했다. 기본적으로 루트 모델을 유지하려는 편향으로 캐시 히트가 개선되며(실험에서 루트 모델 변경 비율이 52%→37%로 감소), 전환은 히스토리 길이와 캐시 온도(=warmth)를 고려해 비용이 유의미하게 줄 때만 발생한다. 또한 라우팅은 세션 전체 대화 문맥을 재평가해 결정하며, Copilot CLI 온라인 실험에서 세션 중 재검토는 이탈률을 10.5% 줄였으나 비용은 7% 증가했다.

## 운영·안전 장치
정책(노력 수준의 의사결정표)은 버전화된 파일로 관리되고 시작 시 유효성 검사를 거친다. 모든 라우팅 결정은 라벨링되어 어떤 규칙이 작동했는지 추적 가능하다. 모델 접근 권한·엔드포인트 가용성·실시간 헬스 신호를 체크해 계획을 발행하며, 문제가 있으면 단일 모델로 폴백한다. 관리자에게는 사용할 수 있는 모델 목록을 제한하는 제어권이 주어진다. 또한 모든 폴백과 스킵된 모델은 로깅된다.

## 독립 평가와 수치
GitHub은 Artificial Analysis의 Coding Agent Index v2.1(2026-12-04 평가)를 인용해 **Copilot Fusion Max가 17개 에이전트 중 점수 60으로 1위**이며 작업당 비용은 **$4.13**, 토큰 사용 7.7M, 시간 30분이라고 밝혔다. 같은 지표에서 Copilot Fusion Max는 Terminal-Bench 4.1에서 **71.2% 해결률**을 기록해 Opus 5.5·Fable 5.2보다 각각 5.4%포인트 앞섰고, 일부 비교에서 비용이 **Claude Opus 5.5 대비 67% 저렴**하다고 명시했다(본문 수치 인용). GitHub은 평가별 가중치(터미널 벤치, FrontierCode-AA, SWE-Atlas-QnA-AA)를 설명하고, 비용 계산은 표준 API 리스트 가격과 캐시를 포함한다고 밝혔다.

## 실무적 의미와 적용 방법
- **어떤 작업에 어느 수준을 쓸지**: Standard는 일상 편집·빠른 수정용, High는 기능 작업·디버깅, Max는 대규모 리팩터·마이그레이션처럼 정확도가 비용보다 중요한 작업용으로 권장된다. Fusion은 턴 단위로 적응하므로 쉬운 단계는 계속 저비용으로 유지된다.  
- **청구·할인**: 각 모델 사용량은 해당 모델의 표준 요율로 과금되며, GitHub는 2026-12-31까지 유료 Copilot 플랜에 대해 모델 비용의 30% 할인을 제공한다고 밝혔다.  
- **관리·배포**: 관리자는 허용 모델 목록을 설정하고 Fusion을 기본값으로 만들 수 있다.

GitHub은 실험 결과와 운영 데이터(수만 건의 에이전트 실행, 실제 Copilot 트래픽 리플레이)를 근거로 설계 결정을 내렸다고 밝혔고, 제품 동작 및 모델은 향후 변경될 수 있음을 명시했다. 독립 평가와 구체적 비용·성능 수치가 공개되어 있어 기업 적용 검토시 비용-품질 비교 근거로 활용할 수 있다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)

