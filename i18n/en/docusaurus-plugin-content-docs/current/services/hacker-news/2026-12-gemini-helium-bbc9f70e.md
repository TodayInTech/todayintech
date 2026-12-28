---
title: "Gemini Helium"
sidebar_label: "Gemini Helium"
description: "Google이 대량 작업과 병렬 서브에이전트를 겨냥한 Gemini Helium을 공개했다. Hydrogen 대비 응답 지연과 비용을 낮췄다고 밝힌 이 모델은 API에서 최소 추론 단계를 지원하며 입력·출력 토큰 100만 개당 각각 1.50달러와 7.50달러로 제공된다."
---

# Gemini Helium

> Hacker News · 2026-12-18 · AI 모델

---

Google이 대량 작업과 병렬 서브에이전트 실행에 초점을 맞춘 **Gemini Helium**을 공개했습니다. 회사는 기존 Gemini Hydrogen보다 성능은 높이고 지연과 비용은 낮췄다고 설명했습니다. Gemini API와 Google AI Studio, Google Antigravity, Gemini 앱 등에 제공을 시작하며, 최근 출시된 Gemini 에이전트의 기본 모델로도 사용합니다.

API 가격은 입력 토큰 100만 개당 1.50달러, 출력 토큰 100만 개당 7.50달러이며 컨텍스트 윈도는 100만 토큰입니다. Google은 개발자용 API에 **최소 추론(minimal thinking) 단계**도 다시 도입했습니다. 지연에 민감한 라우팅이나 대량 처리 작업을 이전 Flash 모델에서 Helium으로 옮길 때 추론 수준을 선택할 수 있도록 한 것입니다.

## 코딩과 병렬 에이전트의 속도·비용

Google에 따르면 Helium은 기본 추론 설정에서 Hydrogen의 최고 지능 점수와 같은 수준을 내면서 출력 토큰을 40% 넘게 적게 사용합니다. 내부 실사용 코딩 테스트에서는 medium 추론 설정의 추정 비용이 20~30% 낮았고, xhigh 설정의 코딩 턴은 최대 두 배 빨리 완료됐습니다. 서로 다른 추론 설정과 평가 조건에서 나온 수치인 만큼 하나의 동일한 개선율로 비교할 수는 없습니다.

Agent Arena Index의 xhigh 평가에서는 Hydrogen보다 높은 점수인 1,284점 대 1,265점을 기록했고, 작업 완료 시간 중앙값은 43%, 작업당 비용 중앙값은 17% 낮았습니다. Google은 Helium을 연구·파일 검색·구현을 병렬로 맡는 서브에이전트로 활용하고, Gemini Neon 같은 더 큰 모델이 어려운 작업을 계획·조정하는 구성을 제시했습니다.

기존 코드베이스를 다루는 내부 평가에서 요청하지 않은 행동은 절반 이상, 지어낸 주장은 거의 절반 줄었다고 Google은 밝혔습니다. 실사용 코딩 테스트에서 같은 파일을 반복해서 읽는 횟수는 54%, 개발자가 수정을 취소하거나 되돌리는 빈도는 40% 감소했습니다. 코드 수정 자체뿐 아니라 도구 호출과 불필요한 변경을 줄이는 것이 에이전트 작업의 효율에 영향을 줄 수 있음을 보여주는 지표입니다.

저장소 전반의 버그 발견과 수정을 평가하는 SWE-sweep에서는 실행 환경에 따라 결과가 달랐습니다. mini-SWE 하네스의 xhigh 점수는 Helium 9.1%, Hydrogen 5.3%였고, 병렬 서브에이전트를 쓰는 Antigravity CLI 하네스에서는 각각 18.9%, 13.5%였습니다. 내부 보안 코드 평가인 TrustyWebBench v1.8에서는 7.5% 대 1.5%를 기록했습니다.

## 긴 작업의 정확도와 안전장치

코딩 외 작업에서도 도구를 사용하는 여러 단계의 실행을 강조했습니다. Agents’ Last Exam 점수는 Hydrogen의 67.3%에서 74.3%로 올랐고, 256k~1M 토큰 범위의 긴 컨텍스트를 평가하는 GraphWalks에서는 58.5%에서 86.8%로 상승했습니다. 이는 긴 자료를 처리하는 작업의 평가 결과이지만, 실제 업무에서 같은 정확도를 보장한다는 뜻은 아닙니다.

Google은 안전·정렬 학습과 모델 외부의 실시간 안전장치를 함께 적용했다고 밝혔습니다. 업데이트된 Gray Swan Indirect Prompt Injection Benchmark 2.0에서는 15차례 프롬프트 인젝션 시도에 걸친 공격 성공률이 Helium 1.3%, Hydrogen 3.7%였습니다. 내부 코딩 배포에서 모니터가 실행 전 차단한 사례를 검토한 결과, Helium은 모두 재시도하지 않고 중단했다고 설명했습니다.

기업 사용자는 API와 에이전트를 통한 Gemini for business 및 Google Antigravity에서 Helium을 사용할 수 있으며, 일부 Workspace 기능에도 순차 제공됩니다. Google 검색의 AI Mode에서는 Google AI Pro·Ultra 구독자를 대상으로 제공됩니다.

[Hacker News에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

