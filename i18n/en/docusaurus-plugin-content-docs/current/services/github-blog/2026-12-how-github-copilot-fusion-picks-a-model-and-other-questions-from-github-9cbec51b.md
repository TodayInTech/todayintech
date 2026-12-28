---
title: "How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day"
sidebar_label: "How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day"
description: "GitHub가 Copilot Fusion의 작업별 모델 선택 방식과 과금 구조를 설명하고, 코드 리뷰의 Adaptive 노력 수준과 클라우드 에이전트 관리 기능을 소개했습니다."
---

# How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day

> GitHub Blog · 2026-12-17 · AI

---

GitHub Copilot Fusion은 사용자가 모델 하나를 직접 고르는 대신, **작업과 선택한 노력 수준에 맞춰 모델 또는 모델 조합을 선택**합니다. GitHub는 Copilot Day에서 추론·코드 생성·디버깅·도구 사용 등 요청의 성격과 모델의 실시간 상태를 살펴 라우팅한다고 설명했습니다.

## 단일 모델부터 병렬 검토까지

Fusion은 세 가지 방식으로 요청을 처리합니다. 대부분은 모델 하나가 수행하는 Single 방식입니다. Cascade에서는 효율적인 모델이 초안을 작성하고 판정 모델이 이를 수용하거나 더 강력한 모델로 넘깁니다. Critique에서는 첫 모델의 초안을 다른 모델들이 병렬로 검토한 뒤, 최초 모델이 피드백을 반영합니다. 검토 모델은 초안을 직접 수정하지 않습니다.

선택 범위는 사용자 요금제에 포함되고 조직이 허용한 모델로 제한됩니다. 응답 아래의 노력 수준에 마우스를 올리면 처리에 사용된 모델을 확인할 수 있습니다. 특정 모델이 필요하면 기존처럼 모델 선택기에서 직접 지정할 수도 있습니다.

Fusion 자체의 추가 요금은 없지만 호출된 모델마다 해당 모델의 표준 요금이 적용됩니다. High와 Max는 작업당 여러 모델을 호출할 수 있어 Standard보다 AI 크레딧을 더 쓸 수 있습니다. Enterprise 관리자는 Fusion에서만 특정 모델을 끌 수 있으며, Max에 필요한 모델을 비활성화하면 모델 선택기에서 Max가 사라집니다.

GitHub는 Microsoft AI for Good Lab과의 협업 결과로 Fusion의 비용이 Opus 5.5 Max와 Claude Code 조합보다 58% 낮고 에너지 사용량은 41% 낮았다고 밝혔습니다. 원문에는 이 비교의 세부 시험 조건이 제시되지 않았습니다.

## 코드 리뷰의 노력 수준과 비용

일반 제공되는 Adaptive 리뷰는 풀 리퀘스트의 복잡도와 위험도를 고려해 Lite, Balanced, Max 중 하나를 선택합니다. 기업·조직·저장소에 설정된 최대 노력 수준을 넘지 않으며, 선택된 수준은 각 리뷰에 표시됩니다. Max는 서로 다른 제공업체의 모델로 독립적인 검토를 수행한 뒤 결과를 하나로 합칩니다.

GitHub가 제시한 리뷰당 평균 추정 AI 크레딧 사용액은 Lite **0.25달러**, Balanced 1.50달러, Max 10달러입니다. 별도 설정이 없는 곳에서는 2027년 1월 14일부터 Adaptive가 기본 리뷰 방식이 됩니다. 비밀정보 AI 스캔, 의존성 취약점, 라이선스 준수 기능도 일반 제공되지만 기본적으로 꺼져 있으며, 각각 리뷰의 크레딧 사용량을 늘립니다.

## 클라우드 에이전트와 자동화 관리

Copilot 자동화는 유료 요금제의 비공개·내부 저장소에서 사용할 수 있습니다. 자동화를 다른 저장소에 복사하거나 링크로 공유하면 트리거와 도구, 프롬프트가 함께 유지됩니다. 공유 링크는 생성 시점의 스냅샷이므로 자동화를 수정한 뒤에는 새 링크가 필요합니다. 자동화는 부여받은 도구만 사용하며, 별도 도구를 추가하지 않으면 자체 브랜치에서 실행됩니다.

클라우드 샌드박스는 세션마다 생성되는 격리된 단기 Linux 환경입니다. 파일 탐색, 터미널, 포트 포워딩과 Tailscale 연결이 일반 제공됩니다. Tailscale 연결 시에는 저장소 또는 조직 수준의 Agents 비밀정보로 인증 키를 설정하고, Tailscale grants로 에이전트가 접근할 내부 자원을 제한할 수 있습니다.

Copilot SDK로 만든 서비스와 에이전트는 일반 제공되는 서버 간 인증을 통해 로그인한 사용자의 자격 증명 대신 단기 GitHub App 설치 토큰을 사용할 수 있습니다. 이때 사용량은 조직에 귀속되고 조직의 모델 정책과 예산이 적용되며, 소유자는 앱을 일시 중단하거나 제거해 접근을 차단할 수 있습니다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)

