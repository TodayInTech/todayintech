---
title: "How agents are reshaping software engineering"
sidebar_label: "How agents are reshaping software engineering"
description: "Google Antigravity가 Gemini 4 Neon·Hydrogen·Carbon과 Orchestrator, /swarm, Remote Agents를 결합해 장기·병렬 코딩·테스트 워크플로를 데스크톱 앱·CLI·IDE에서 지원하며, Orchestrator는 모델 간 동적 전환으로 작업을 19% 빠르게 완료하고 쿼터를 24% 줄였다고 보고했습니다."
---

# How agents are reshaping software engineering

> Google Blog · 2026-11-30 · AI 개발자 도구

---

Google DeepMind가 개발자용 도구 'Antigravity'에 **Gemini 4 Neon, Hydrogen, Carbon**과 새로운 에이전트 기능군을 결합해 장기적이고 병렬적인 코드 작업을 한 곳에서 실행할 수 있게 했다고 밝혔다. Antigravity는 데스크톱 앱, 커맨드라인(CLI), IDE 확장을 통해 긴 흐름의 코딩·테스트·다중 에이전트 워크플로를 지원한다.

## Orchestrator: 모델 간 동적 전환
Orchestrator는 한 작업 안에서 **Carbon(무거운 추론·검증)**과 **Hydrogen(빠른 실행, 네 단계의 조정 가능한 사고 수준)**을 동적으로 전환한다. Google은 Orchestrator가 Terminal-Bench 4.0에서 **near-Carbon 성공률**을 유지하면서 작업 완료 시간을 **19% 단축**하고 쿼터 사용을 **24% 절감**했다고 보고했다. 기존의 정적 모델 라우터가 세션 초기에 모델을 고정하는 방식과 달리 Orchestrator는 작업 중 복잡도가 바뀔 때 재계획을 수행한다.

## /swarm과 Remote Agents: 병렬화·비동기 작업
/swarm은 격리된 작업공간에서 병렬 에이전트를 조정해 파일 충돌을 방지하고, 검증자(verifier) 에이전트가 테스트와 변경사항 도전을 수행한다. Remote Agents는 클라우드 가상머신에서 독립 실행되어, 리팩터나 기능 빌드를 시작한 뒤 로컬에서 떨어져 있어도 모바일·데스크톱 브라우저로 진행 상황을 비동기적으로 확인할 수 있게 해준다. 또한 Antigravity는 Plugin Marketplace를 통해 50개 이상의 개발 도구·클라우드 서비스·MCP 서버에서 컨텍스트를 직접 끌어올 수 있다고 설명했다.

## 실무적 의미: 검증 가능한 코드베이스의 중요성
팀은 에이전트가 스스로 검증하고 수정할 수 있도록 저장소와 테스트를 설계해야 한다고 강조한다. Google은 빠르고 결정적(deterministic)인 테스트, 안정적 로컬 환경, 명확한 리포지터리 컨텍스트(재사용 가능한 스킬, living specs) 등이 에이전트의 자율적 작업을 가능하게 한다고 밝혔다. 내부적으로 100,000명 이상의 Googler가 Antigravity와 Gemini 4를 사용한 경험이 /swarm UI(라이브 메시지보드, 에이전트 목록, 상호작용 궤적 그래프)와 Orchestrator의 양방향 재계획 등 설계에 반영되었다.

## 무엇이 변했나, 그리고 개발자에게 주는 실질적 영향
기존의 ‘한 턴·한 모델’ 방식에서 벗어나 작업 난이도에 따라 모델을 교체하고, 병렬 에이전트로 대규모 수정·마이그레이션을 분할 실행하며 검증자를 통해 자동으로 품질을 점검하는 흐름을 도입했다. 실무적으로는 장기 작업의 자동화와 비동기 모니터링이 쉬워지고, 코드베이스가 검증 가능한 상태여야 에이전트 이점을 온전히 누릴 수 있다는 점이 핵심적이다.

기사에 인용된 수치와 기능 설명은 Google 블로그 인터뷰를 기반으로 한다. 추가적인 API, 라이선스, 요금 혹은 외부 도구와의 구체적 통합 방식은 원문에 자세히 기술되어 있지 않다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)

