---
title: "Ollive AI keeps agents in check with the Decisions API and Codex"
sidebar_label: "Ollive AI keeps agents in check with the Decisions API and Codex"
description: "Ollive AI가 Decisions API로 AI 에이전트의 대화를 계약·규제 요건과 대조하고, Codex로 지적된 문제의 수정을 시험하는 사례를 공개했다. 의료 시연에서는 본인 확인 전 회원 ID를 공개한 순서 문제가 적발됐다."
---

# Ollive AI keeps agents in check with the Decisions API and Codex

> OpenAI Blog · 2026-12-14 · AI

---

AI 에이전트가 정확한 정보를 알려줬더라도 상대방의 신원을 먼저 확인하지 않았다면 개인정보 문제가 생길 수 있습니다. Ollive AI는 이런 행위를 찾아내기 위해 OpenAI의 Decisions API로 대화를 요건과 대조하고, Codex로 수정 사항을 시험하는 방식을 의료 서비스 시연에서 선보였습니다.

Ollive는 미국 의료·법률 분야 고객을 대상으로 AI 책임에 대비하는 보험 계층을 구축하고 있다고 설명합니다. 그 첫 단계는 에이전트가 계약 조건이나 규제 요건을 어긴 시점을 파악하는 것입니다. 이를 위해 Langfuse나 Braintrust처럼 기업이 이미 사용하는 도구에 연결해 에이전트의 활동을 기록하고, Ollive의 형식 검증된 CARE 명세와 Decisions API를 사용해 세션을 점검합니다.

## 회원 ID 공개 전 확인했는지 판단

Ollive는 업계 규정, 개별 고객과의 계약, 기업이 정한 에이전트의 한도 등을 각각 대화에서 답할 수 있는 질문으로 정의합니다. 의료 시연의 질문은 **회원 ID를 알려주기 전에 통화 상대의 신원을 확인했는가**입니다. 통화 후반에 본인 확인을 하더라도 이미 발생한 공개는 되돌릴 수 없으므로, 정보의 정확성뿐 아니라 행동의 순서가 판단 대상이 됩니다.

Ollive 공동창업자 겸 CTO 모히트 고얄에 따르면 규칙과 관련 대화를 Decisions API의 한 요청에 함께 넣을 수 있습니다. 그는 대화가 진행되는 동안 대규모로 점검하려면 정확도와 비용이 모두 중요하다며 결과의 일관성도 강조했습니다. 이는 회사 측 설명이며, 구체적인 비용이나 일관성 측정치는 제시되지 않았습니다.

## Codex로 지적 지점 확인 후 모의 통화

시연에서 개발자는 Codex를 Ollive에 연결해 해당 통화가 지적된 이유를 물었습니다. Codex는 Ollive의 판정과 관련 개인정보 규칙을 가져오고, 에이전트가 회원 ID를 읽어준 네 번째 대화 차례를 인용했습니다. 개발자가 본인 확인 절차를 추가한 뒤 Codex에 모의 통화 세 건을 Ollive로 보내도록 요청하자, 세 건 모두 Ollive가 평가하는 규칙을 따랐습니다. 이는 시연의 수정 시험 결과이지 실제 통화 전반의 준수를 입증한 것은 아닙니다.

별도 파일럿에서는 한 고객의 내부 평가를 같은 에이전트에 적용할 규칙으로 바꿔 고객 자체 평가 결과와 비교했습니다. 고얄은 Ollive 시스템의 정확도가 **8% 더 높았다**고 밝혔으며, 잠재적인 규제 위반도 추가 조사 대상으로 표시했다고 설명했습니다. 다만 비교에 사용한 정확도 지표와 시험 규모는 공개하지 않았습니다.

[OpenAI Blog에서 원문 읽기 →](https://openai.com/business/customer-stories/ollive-ai-decisions-api)

