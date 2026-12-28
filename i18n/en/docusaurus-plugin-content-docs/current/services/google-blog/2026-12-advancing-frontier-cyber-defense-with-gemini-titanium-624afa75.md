---
title: "Advancing frontier cyber defense with Gemini Titanium"
sidebar_label: "Advancing frontier cyber defense with Gemini Titanium"
description: "Google이 취약점 탐지와 패치, 침투 테스트 등을 위한 보안 특화 모델 Gemini Titanium을 공개했다. 승인된 파트너에게 새 Fairwind Beacon 등급을 통해 제공하며, API 가격과 단계적 출시 계획도 밝혔다."
---

# Advancing frontier cyber defense with Gemini Titanium

> Google Blog · 2026-12-16 · AI·보안

---

Google이 취약점 탐지부터 패치와 보안 운영까지 지원하는 모델 **Gemini Titanium**을 공개했습니다. 고도화된 보안 테스트에 필요한 기능을 제공하는 대신, 새로운 Fairwind Beacon 등급에서 추가 심사를 통과한 조직에 접근을 제한하는 방식입니다.

Google은 Chrome 보안팀이 자동 취약점 탐지·패치 에이전트 CodeMender에 Titanium을 적용해 Chromium의 다중 프로세스 C++ 코드베이스를 시험했다고 밝혔습니다. 회사에 따르면 동급 비교 모델보다 검증된 취약점을 5배 많이 발견했으며, 이전에 알려지지 않은 취약점 140개도 찾아냈습니다. 패치 평가에서는 테스트한 다른 주요 모델보다 97%가 넘는 사례에서 더 높은 품질의 패치를 생성했다고 설명했습니다.

## 탐지에서 패치와 사고 조사까지

Titanium은 취약점 탐지, 악용 가능성 검증, 침투 테스트, 패치, 리버스 엔지니어링, 보안 운영, AI 레드팀 테스트를 목표로 설계됐습니다. Google은 보안 데이터와 자체 전문성, 보안 분야 학습 기법을 활용했다고 밝혔지만, 구체적인 학습 방식은 공개하지 않았습니다.

회사 발표 기준으로 취약점 탐지 벤치마크 SEC-bench Pro의 pass@1 점수는 **92.2%**, 리버스 엔지니어링 평가 SRE-Bench 성공률은 99.2%였습니다. 또 실제 고객 경보와 모의 사고를 기반으로 한 Google Security Operations 평가에서는 각각 경보 정확도 85.2%, 근본 원인 분석 정확도 79.9%를 기록했습니다. Google은 이 기능을 SecOps 워크플로에 도입하는 작업을 진행 중입니다.

파트너 테스트도 공개했습니다. Wiz는 승인된 환경에서 AI 침투 테스트 도구 Red Agent에 Titanium을 적용했고, Mandiant는 격리된 모의 기업 네트워크에서 모델의 테스트 성능을 평가했습니다. 별도의 초기 테스트에서는 연구자와 연구 그룹 5곳이 48시간 동안 모델을 사용해 100개가 넘는 제로데이를 발견·신고했으며, Google은 발견 사항에 대해 책임 있는 공개 절차를 진행 중이라고 밝혔습니다. 이 수치들은 Google이 발표한 시험 결과로, 모든 환경에서 같은 성능을 뜻하지는 않습니다.

## Beacon 심사와 단계적 제공

Fairwind Beacon은 승인된 중요 인프라 운영자, 동맹국 정부, 인가된 레드팀·보안 연구 제공자에게 제공됩니다. 기존 Fairwind 등급은 심사를 거친 기업과 애플리케이션 보안·SOC 팀 등에 폭넓은 방어 워크플로와 기본적인 침투 테스트 지원을 계속 제공합니다.

Google은 Beacon에서 인가된 보안 테스트를 위해 사이버 오남용 통제를 설정할 수 있지만, 화학·생물·방사능·핵 위협과 모델 증류 방지 등 핵심 보호 조치는 유지한다고 설명했습니다. 프롬프트 인젝션 방어 평가인 Gray Swan Indirect Prompt Injection Benchmark 2.0에서는 공격 15회 기준 성공률이 **0.3%**였다고 발표했습니다.

일부 보안 파트너와 중요 인프라 고객은 현재 Beacon을 통해 Titanium을 이용할 수 있습니다. 추가 파트너와 정부기관 등을 대상으로 API 제공을 확대할 계획이며, 가격은 입력 토큰 100만 개당 6달러, 출력 토큰 100만 개당 30달러입니다. CodeMender를 통한 제공은 앞으로 몇 주 안에 시작할 예정입니다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

