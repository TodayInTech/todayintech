---
title: "OpenAI and AWS expand partnership at re:Invent"
sidebar_label: "OpenAI and AWS expand partnership at re:Invent"
description: "OpenAI와 AWS는 re:Invent에서 사이버용 Daybreak 모델을 Amazon Bedrock에 통합하고, 최대 2,500만 달러 규모의 AWS 크레딧(기업당 최대 5만 달러, 만료 2027-03-31)을 제공하며 AWS Continuum 연동과 공동 엔지니어링 프로그램을 발표했다."
---

# OpenAI and AWS expand partnership at re:Invent

> OpenAI Blog · 2026-12-01 · Company

---

OpenAI와 AWS가 re:Invent에서 기업용 AI의 보안·운영 적용을 겨냥한 파트너십 확장을 발표했다. 발표에 따르면 **사이버 테스트·레드팀용 모델을 Bedrock에서 제공하고, AWS 환경과의 긴밀한 연동으로 실제 운영 전 검증을 지원**한다.

## Daybreak 모델의 Bedrock 통합과 제공 모델
OpenAI는 AWS Amazon Bedrock에서 Cyber 전용 모델을 포함한 Daybreak 제품군을 제공한다고 밝혔다. 구체적으로 **GPT‑6 Cyber는 Daybreak Red**로, **GPT‑6 Sol과 GPT‑6 Luna는 Daybreak Blue**를 통해 접근할 수 있다. 또한 **GPT‑6.2 Cyber가 곧 Bedrock에 추가될 예정**이라고 명시되어 있어 사이버 태스크에서 성능과 토큰 효율이 향상되는 점을 내세운다.

기업 적용 예로 JPMorgan Chase가 Bedrock 상의 OpenAI Cyber 모델을 레드팀·침투테스트 용도로 활용 중이라고 밝히며, 보안팀이 잠재적 취약점을 빠르게 식별하고 대응안을 검토하는 워크플로우에 모델을 적용하고 있다.

## AWS Continuum 연동: 증거 기반 우선순위·패치 검증
발표문은 AWS Continuum과 Daybreak의 연동을 통해 취약점 증거(네트워크 경로, 접근 권한 등)를 기반으로 ‘실제로 악용 가능한가’를 검증하고 우선순위를 정할 수 있게 된다고 설명한다. 개발자는 Continuum이 제안한 패치와 근거를 Codex(또는 Daybreak를 통한 코드 생성)로 가져와 코드에 맞게 조정하고, 변경이 취약점을 닫으면서도 기존 동작을 유지하는지 테스트한 뒤 병합 여부를 판단할 수 있다. 이는 취약점 우선순위화와 패치 검증 사이의 피드백 루프를 좁히는 실무적 변화다.

## 도입 지원: 크레딧·공동 엔지니어링·온프레미스 옵션
OpenAI는 핵심 서비스 산업의 자격을 갖춘 AWS 고객을 대상으로 **최대 2,500만 달러 규모의 OpenAI 지원 AWS 크레딧**을 제공하며, **각 고객당 최대 50,000달러**를 Daybreak 모델에 쓸 수 있다고 밝혔다. 이 크레딧은 **2027년 3월 31일에 만료**된다.

또한 AWS와 OpenAI는 공동 엔지니어링 프로그램(Forward Deployed Engineering, FDE)을 신설해 AWS·OpenAI·OpenAI Deployment Company 소속 엔지니어들이 고객의 자체 AWS 환경에서 직접 협업하며 AI 도입을 지원한다고 명시했다. 이를 통해 기업의 데이터·시스템·통제 하에서 실무적인 생산 배포를 가속화하는 것이 목표다.

마지막으로 Bedrock API를 통해 **AWS AI Factories를 이용한 고객 온프레미스 배포**도 제공된다. AWS가 전용 인프라를 배포·운영하고 추론(프롬프트와 응답 포함)이 고객의 보안 경계 안에서 처리되도록 해 규제·데이터 주권 요건이 있는 기관이 베드록 API로 프론티어 모델을 쓸 수 있게 한다.

## 기술적·실무적 함의
팩트에 근거하면 이번 협력 확장은 세 가지 축에서 실무 영향이 크다. 첫째, 사이버 전용 모델의 Bedrock 통합은 레드팀·자동화된 취약점 탐지 워크플로우에 바로 연결될 수 있다. 둘째, Continuum 연동은 단순 취약점 스캔을 넘어 '악용 가능성' 근거에 기반한 우선순위화와 패치 전·후의 증거 기반 검증을 엔지니어링 흐름에 넣는다. 셋째, 크레딧과 FDE, 온프레미스 배포 옵션은 규제가 엄격하거나 내부 운영에서 보안 통제를 유지해야 하는 엔터프라이즈의 채택 장벽을 낮추기 위한 구체적 지원이라는 점에서 실무 도입 여지를 넓힌다.

근거는 OpenAI의 발표문(수록 내용)이며, 기술 통합의 구체적 구현 방식과 범위는 발표문에 명시된 내용에 한정해 설명했다.

[OpenAI Blog에서 원문 읽기 →](https://openai.com/index/openai-aws-reinvent-2026)

