---
title: "Intuit and OpenAI build NightFalcon to secure complex workflows"
sidebar_label: "Intuit and OpenAI build NightFalcon to secure complex workflows"
description: "Intuit와 OpenAI가 복수 서비스에 걸친 업무 흐름의 취약점을 자동으로 추적·분석하는 AI 보안검토 시스템 **NightFalcon**을 공동 개발해 오픈소스로 공개했다. Intuit는 내부 사용에서 **발견의 87%가 실제 취약점으로 확인돼 수정**됐다고 보고했다."
---

# Intuit and OpenAI build NightFalcon to secure complex workflows

> OpenAI Blog · 2026-12-03 · 사이버보안

---

Intuit와 OpenAI가 공동 개발한 **NightFalcon**은 서비스·저장소에 흩어진 비즈니스 규칙과 권한 구성을 코드 수준에서 연결해 복합 업무 흐름의 보안 취약점을 찾아내는 시스템이다. Intuit는 내부 도입 사례에서 **발견의 87%가 실제 취약점으로 확인돼 수정**되었다고 보고했다.

## 코드 그래프로 업무 흐름을 연결
NightFalcon은 애플리케이션의 서비스, 데이터, 워크플로 연결을 ‘코드 그래프’로 매핑한다. 팀은 정책과 권한 규칙을 입력해 어떤 서비스가 어느 권한을 강제해야 하는지 가이드로 제공할 수 있다. 이 그래프 기반 맥락을 바탕으로 시스템은 단일 서비스가 아닌 전체 비즈니스 흐름 관점에서 취약점을 탐지한다.

## 에이전트 조사와 적대적(Adversarial) 검토
플랫폼은 OpenAI 모델(문서에 따르면 Daybreak Blue와 Daybreak Red)을 조합해 에이전트형 조사 파이프라인을 운용한다. 에이전트들은 주어진 컨텍스트를 따라 워크플로를 추적하며 권한·인증·승인 흐름의 취약성을 검사한다. 심각도 높은 발견은 별도 에이전트가 증거에 반론을 제기하는 **적대적 검토**를 거쳐 결과를 좁히거나 기각하거나 추가 질문을 제시한다. 최종 보고서는 영향을 받는 코드, 증거, 재현 단계, 권장 수정안을 포함한다.

## 실사용 결과와 발견 유형
Intuit 보고에 따르면 NightFalcon의 발견 중 **87%가 확인된 취약점으로 수정**되었고, 나머지는 양성(benign)으로 평가됐다. 흔한 유형은 권한 부문(authorization gap)이 전체의 약 **3분의 1** 수준으로 가장 많았고, 과도한 권한(약 **2분의 1에 가까운 비율**의 범주로 표기), 인증 누락(약 **1/7** 수준) 등이 뒤를 이른다(원문 수치 표기는 `about 3 in 10`, `nearly 2 in 10`, `about 1 in 7`).

## 실무적 의미
Intuit는 NightFalcon이 보안팀의 수작업 조사 부담을 줄이고, '문제 → 비즈니스 영향 → 재현 단계 → 수정'으로 이어지는 엔지니어 작업 흐름을 명확히 해준다고 설명한다. 또한 반복되는 약점 패턴을 확인해 설계 시점부터 보안을 개선하거나 개발자 교육 우선순위를 정하는 데 도움이 된다고 보고했다. 이는 특히 코드 변경이 빈번하고 서비스 간 경계가 얇은 팀에서 유용하다.

Intuit와 OpenAI는 NightFalcon을 **오픈소스**로 공개해 다른 보안팀이 접근 방식과 코드를 확장할 수 있도록 했으며, 기여(워크플로 예제·피드백·코드 개선)를 환영한다고 밝혔다. 제공된 근거에 따르면 NightFalcon은 다중 서비스·저장소에 걸친 업무 흐름 보안 검토를 자동화하고 실무적 맥락을 연결하는 접근을 실무적으로 검증한 사례로 볼 수 있다.

[OpenAI Blog에서 원문 읽기 →](https://openai.com/business/customer-stories/intuit)

