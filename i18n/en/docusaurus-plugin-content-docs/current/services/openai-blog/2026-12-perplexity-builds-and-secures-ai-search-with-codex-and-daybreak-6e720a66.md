---
title: "Perplexity builds and secures AI search with Codex and Daybreak"
sidebar_label: "Perplexity builds and secures AI search with Codex and Daybreak"
description: "Perplexity는 GPT‑6 Astra·GPT‑6 Sol과 Codex를 통합한 에이전트 플랫폼 'Computer'로 장기·복잡 작업을 지원하고, **Daybreak**와 Cyber 모델로 제품·인프라의 보안 검토를 수행한다고 밝혔습니다."
---

# Perplexity builds and secures AI search with Codex and Daybreak

> OpenAI Blog · 2026-12-08 · AI/Enterprise

---

Perplexity는 사용자 작업을 ‘완료(get to done)’하는 것을 목표로 하는 에이전트 플랫폼 **Computer**에서 OpenAI 기술을 광범위하게 활용하고 있다고 밝혔다. 핵심은 **GPT‑6 Astra**, **GPT‑6 Sol**(및 GPT‑6.1 Sol) 등 고성능 모델을 작업 유형에 맞게 배치하고, 엔지니어링과 보안 검토에는 **Codex**와 **Daybreak/Cyber 모델**을 쓰는 구성이다.

## 모델 선택과 장기 작업 지원
Perplexity는 Computer에서 사용자가 직접 모델을 선택하거나 플랫폼이 작업 난이도에 맞춰 모델을 자동 선택하도록 구성한다고 밝혔다. Nate Kupp는 “우리의 목표는 매우 복잡하고 수 시간이 걸리는 장기 작업도 완료하도록 돕는 것”이라며 GPT‑6 계열의 성능을 특히 코딩·소프트웨어 작업에서 높게 평가했다. 또한 GPT‑6.1 Sol 출시를 환영하며 성능·품질 향상과 비용 절감 노력을 병행한다고 전했다.

## 개발 파이프라인: Codex의 역할
엔지니어링 측면에서 Perplexity는 **Codex와 GPT‑6 Astra**를 모든 소프트웨어 개발에 활용한다고 밝혔다. 구체적으로 코드·테스트 작성, 코드 리뷰, 풀 리퀘스트(PR)의 보안 영향 검토까지 에이전트가 참여하며 “엔지니어들이 휴대전화나 Slack에서 작업을 트리거하면 Codex가 나가서 PR을 생성한다”는 사례가 제시되어 있다. 이로써 팀은 소프트웨어 개발 라이프사이클의 일부 또는 전 과정을 에이전트에 위임하는 비중을 늘리는 중이다.

## 보안 검토: Daybreak의 '연결' 관점
Perplexity는 제품·인프라 보안 검토에 **Daybreak**와 Cyber 모델을 광범위하게 테스트했다고 밝히며, Daybreak가 여러 시스템을 종합해 보안 문제를 드러내는 데 가치를 제공한다고 평가했다. Nate는 “개별 시스템만 보면 문제가 없어 보일 수 있지만 여러 시스템을 함께 보면 해결해야 할 사항이 드러난다”고 말했다. 이는 단일 검사에서 놓치기 쉬운 상호작용·연쇄 취약점을 찾아내는 목적에 Daybreak를 활용하고 있음을 뜻한다.

## 실무적 의미
공식 근거에 따르면 Perplexity의 구성은 (1) 사용자 작업 난이도·시간축에 맞춘 모델 배치, (2) Codex를 중심으로 한 개발 자동화·PR 생성, (3) Daybreak로 다중 시스템 연관 보안 이슈 식별의 세 축으로 정리된다. 이 사례는 고급 LLM과 코딩 에이전트, 사이버 분석 도구를 결합해 제품 개발과 보안을 동시에 다루려는 시도를 보여준다. 근거는 Perplexity의 적용 방식과 일부 사례(휴대전화·Slack에서 PR 생성, Ultrafast 모드의 금융·법률 워크플로우 적용 등)를 제시하지만, 배포 규모·성능 수치·운영상 안전장치의 상세는 제공되지 않았다.

[OpenAI Blog에서 원문 읽기 →](https://openai.com/business/customer-stories/perplexity-builds-and-secures-codex)

