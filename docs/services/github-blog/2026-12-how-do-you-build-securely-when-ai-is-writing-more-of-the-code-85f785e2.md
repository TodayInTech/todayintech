---
title: "How do you build securely when AI is writing more of the code?"
sidebar_label: "How do you build securely when AI is writing more of the code?"
description: "GitHub은 AI가 더 많은 코드를 작성하는 환경에서 로컬 /security-review, CodeQL 기반 PR 검사와 AI Scanning, 리포지토리용 Standard AI Scan, 감사용 Deep Scan(private preview) 등 연계된 보안 검사·수정 워크플로를 제시했다. 2026년 1–10월 GitHub 내부 데이터로 2억 건 이상 취약점이 탐지돼 전년 대비 100% 증가했다고 밝혔다."
---

# How do you build securely when AI is writing more of the code?

> GitHub Blog · 2026-12-02 · Security

---

GitHub은 2026-12-02 게시물에서 AI가 더 많은 코드를 작성하는 상황에 맞춰 보안 검사를 개발 주기 전반에 걸쳐 연결하는 방식을 제시했다. 내부 집계로 **2026년 1–10월에 2억 건 이상의 취약점이 감지되었고, 이는 전년 대비 100% 증가**한 수치라고 밝혔다.

## 로컬 변경을 먼저 검토하는 명령: `/security-review`
로컬 변경에 대해 먼저 보안 검토를 돌리는 방식으로, Copilot 앱, Copilot CLI, Copilot Chat(Visual Studio Code)에서 사용할 수 있다. `/security-review` 명령은 변경 중인 파일을 중심으로 우선순위가 매겨진 결과와 수정 제안을 반환하며, 검토 자체는 코드를 수정하지 않는다. GitHub은 이 검토를 통해 사례(예: PHP 엔드포인트의 SQL 인젝션 가능성)를 빠르게 표면화하고, 파라미터화 쿼리 같은 권장 수정을 적용해 재검증할 수 있다고 설명한다.

## 풀 리퀘스트 검사: CodeQL 기반과 AI Scanning의 보완
CodeQL은 코드의 표현을 데이터베이스로 만들고 쿼리를 실행해 정밀한 탐지를 목표로 한다. 여기에 AI Scanning이 더해지는데, 에이전트가 저장소를 탐색해 코드 작동 방식을 추론하고 비즈니스 로직상의 취약점이나 CodeQL 커버리지를 벗어난 언어·패턴을 조사할 수 있다. PR 단계에서는 두 검사 결과가 보완적으로 동작하며 AI Scanning은 추가 언어(예: 예시에서 PHP)와 공격 패턴을 다룰 수 있다고 명시되어 있다.

## 저장소 전체 스캔: Standard AI Scan과 Deep Scan
기존 코드(최근 변경이 없는 부분)를 검사하려면 기본 브랜치에서 Standard AI Scan을 실행할 수 있다. 이 스캔은 **여러 모델을 활용하는 독점적 하니스**로 시간 한도 내에서 프로젝트를 탐색하고 중요 파일과 함수를 선택해 검사한다. 결과는 CodeQL 경보와 함께 코드 스캐닝 백로그에 나타나며, CodeQL이 이미 동일 문제를 감지한 경우 중복 경보를 억제한다.

보다 높은 주의가 필요한 상황(릴리스 테스트·감사 등)에는 Deep Scan을 권장한다. Deep Scan은 Microsoft의 Codename MDASH로 구동되며 현재 private preview 상태라고 밝혔다. Deep Scan도 동일한 백로그와 자동수정(workflow) 통합을 공유한다.

## 통합 워크플로와 실무적 영향
모든 검사 결과는 코드 스캐닝 백로그에 통합되며, 할당·이슈 연결·보안 캠페인 포함이 가능하다. 에이전트식 자동수정(autofix)은 CodeQL, Standard AI Scan, Deep Scan 및 파트너 도구 전반에서 동작해 발견→수정으로 이어지는 흐름을 지원한다. Copilot 앱의 보안 캔버스는 이런 경보를 한곳에서 찾아 설명을 요청하고 바로 수정을 시도할 수 있게 한다.

이 게시물의 핵심은 단일 통과(녹색 체크)가 전체 안전을 보장하지 않기 때문에, 로컬 검토→PR 검사→정기·심층 스캔으로 이어지는 반복적·다계층 검사 체계를 권장한다는 점이다. GitHub의 설명은 도구별 역할과 적용 시점을 명확히 제시해, 팀별로 어디서 어떤 검사를 배치해야 하는지를 실무적으로 가늠할 수 있게 한다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/security/application-security/how-do-you-build-securely-when-ai-is-writing-more-of-the-code/)

