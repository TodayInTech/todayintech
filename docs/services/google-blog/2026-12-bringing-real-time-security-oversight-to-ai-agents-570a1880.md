---
title: "Bringing real-time security oversight to AI agents"
sidebar_label: "Bringing real-time security oversight to AI agents"
description: "Google DeepMind가 AI 에이전트의 동작을 실행 전에 점검하는 보안 감시 에이전트의 초기 평가를 공개했다. Gemini 3.8 Flash 시험에서 기존 보호 장치와 함께 프롬프트 인젝션 성공을 약 3분의 1로 줄였다고 밝혔다."
---

# Bringing real-time security oversight to AI agents

> Google Blog · 2026-12-22 · AI 보안

---

Google DeepMind가 AI 에이전트의 동작을 **실행 전에 검사하는 내장형 보안 감시 에이전트**의 초기 평가를 공개했습니다. 에이전트가 외부 지시를 처리한 뒤 실제 행동에 옮기기 전에 이를 살피는 능동 방어 방식입니다.

이 감시 에이전트는 규칙 기반 코드와 Google의 Open Source Insights 같은 도구를 활용하고, 필요한 경우에만 AI 추론을 결합합니다. Google에 따르면 Gray Swan AI가 Gemini 3.8 Flash에서 실시한 시험에서 이 방식을 기존 보호 장치와 함께 적용하자 성공한 프롬프트 인젝션이 **약 3분의 1**로 줄었습니다.

정상적인 작업 흐름을 얼마나 방해하는지도 평가했습니다. Google은 운영 중인 내부 워크플로에서 전체 동작의 약 99%가 중단 없이 통과했다고 밝혔습니다. 다만 공개된 설명에는 시험의 구체적인 조건이나 비교 기준이 제시되지 않아, 이 수치만으로 다른 환경에서의 방어 성능을 판단하기는 어렵습니다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/)

