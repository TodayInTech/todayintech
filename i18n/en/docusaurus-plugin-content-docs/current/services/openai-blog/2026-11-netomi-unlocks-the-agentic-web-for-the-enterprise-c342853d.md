---
title: "Netomi unlocks the agentic web for the enterprise"
sidebar_label: "Netomi unlocks the agentic web for the enterprise"
description: "Netomi는 OpenAI 모델로 작동하는 Agentic Digital Experience(ADX) Studio를 공개했다. 핵심은 **스트림 기반 런타임**, **그래프 구조 디지털 월드 모델**, **프라이밍(reasoning)**이며 GPT‑Live로 페이지 내 음성·대화 상호작용도 지원한다."
---

# Netomi unlocks the agentic web for the enterprise

> OpenAI Blog · 2026-11-30 · AI/Enterprise

---

**Netomi의 ADX Studio — 웹 전체를 실시간으로 적응시키는 설계**

Netomi는 OpenAI 모델을 기반으로 브랜드의 웹·앱 경험을 방문자가 탐색할 때마다 실시간으로 형성하도록 설계한 **Agentic Digital Experience (ADX) Studio**를 선보였다. 회사는 고객 여정의 단편적 응답에 머무르던 AI를 전체 디지털 환경을 지속적으로 조정하는 방식으로 확장하는 것을 목표로 한다.

## 스트림 기반 에이전트 런타임

전통적 '턴 기반' 대화와 달리 Netomi는 고객의 행동·뷰포트·상태 변화를 연속 이벤트 스트림으로 처리하는 런타임을 구축했다. 런타임은 어떤 요소가 보이는지, 배열은 어떻게 되는지, 사용자가 어떻게 상호작용하는지를 추적해 OpenAI 모델을 호출하는 지점을 결정한다. 이 접근은 콘텐츠·오퍼·레이아웃 변화를 함께 고려해 하나의 통일된 경험으로 조정하는 데 초점을 맞춘다.

## 그래프 구조 디지털 월드 모델과 프라이밍(reasoning)

ADX의 디지털 월드 모델은 제품, 콘텐츠 자산, 정책, 행동을 별도 노드로 표현하는 그래프 구조다. 수백만 노드와 수천만 연결을 다룰 수 있도록 설계되었으며, **사전 프라이밍(prior reasoning)**을 통해 방문 전 브랜드의 구성 요소들이 어떻게 상호작용하는지 미리 추론해 모델에 저장한다. 방문 중에는 변화한 신호에만 실시간 추론을 집중시키고, 배경 레이어가 조건 변화를 지속적으로 확인한다는 점이 핵심이다. Netomi는 이 접근을 Waymo의 지도 비유로 설명했다: "Waymo maps the city before the customer’s first ride. We map the brand’s digital presence before the customer’s first visit." (Puneet Mehta).

실제 동작 예로는, 쇼핑 중인 사용자의 선호·휴일 일정·제품 가용성 등을 조합해 특정 색조와 배송 옵션을 우선 노출하는 결정이 있다. 또한 다목적 최적화(Multi-objective optimization)를 통해 프로모션의 반복구매 기여와 반품 위험을 함께 저울질한다.

## 실무 도구: Cortex, Experience Simulator, Observability

팀은 자연어 인터페이스인 **Cortex**로 성능을 조사하고 변경을 요청하며 권장 개선안을 탐색할 수 있다. **Experience Simulator**는 합성 사용자군을 통해 변경을 배포 전에 테스트할 수 있게 해주며, Observability와 분석은 경험이 어떻게 적응했는지와 고객 반응을 보여준다. 또한 방문 중 명확한 입력이 필요할 때는 인라인 대화 요소인 "micro-elicits"를 띄워 사용자 피드백을 얻는다.

## GPT‑Live와 Intelligent UI

ADX Studio는 **GPT‑Live**를 사용해 페이지 내에서의 음성·대화형 교류를 지원하고, OpenAI의 Intelligent UI로 상호작용 요소를 렌더링해 사용자가 페이지에서 바로 옵션을 평가하고 선택하도록 한다. Netomi는 장기적으로 브랜드 정책·런타임 통제 하에 실시간 생성·렌더링을 승인하는 흐름까지 고려하고 있다.

## 기술적 의미와 실무 영향

근거 문서에 따르면 ADX Studio는 웹의 지연 시간과 비용 제약 내에서 전체 디지털 경험을 연속적으로 조정하려는 설계다. 기술적으로 주목할 부분은 (1) 이벤트 스트림을 통한 상호의존성 처리, (2) 대규모 그래프 모델에 사전 추론을 저장해 라이브 추론 부담을 줄이는 프라이밍 전략, (3) 실무자가 모델의 결정·변경을 탐색·검증할 수 있는 도구 체계다. 이는 페이지 레벨의 개인화·레이아웃·오퍼 선택을 브랜드 정책에 맞춰 더 일관되게 통제·관측하려는 조직에 직접적 영향을 준다.

자료는 아키텍처와 도구를 상세히 설명하지만, 배포 성능 수치(지연 시간, 비용, 실제 고객 사례의 정량적 결과)는 포함하고 있지 않다. 해당 항목들은 기사 근거에 나오지 않으므로 추가 검증이 필요하다.

출처: OpenAI 블로그의 Netomi 사례 설명 (원문 근거: chunk-0001, chunk-0002).

[OpenAI Blog에서 원문 읽기 →](https://openai.com/business/customer-stories/netomi-2026)

