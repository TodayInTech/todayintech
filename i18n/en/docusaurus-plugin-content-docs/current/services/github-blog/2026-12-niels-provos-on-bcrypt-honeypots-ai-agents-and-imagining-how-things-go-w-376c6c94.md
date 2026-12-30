---
title: "Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong"
sidebar_label: "Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong"
description: "bcrypt 공동 개발자 닐스 프로보스가 AI 에이전트의 광범위한 권한을 제한하기 위해 사람이 검토하는 결정적 정책을 사용하는 Iron Curtain을 소개했다. 그는 에이전트 허니팟과 AI가 생성한 취약점 제보의 검증 필요성도 설명했다."
---

# Niels Provos on bcrypt, honeypots, AI agents, and imagining how things go wrong

> GitHub Blog · 2026-12-29 · 보안

---

bcrypt 공동 개발자 닐스 프로보스가 AI 에이전트의 권한 남용을 막기 위한 보안 중심 에이전트 **Iron Curtain**을 소개했습니다. 자연어로 원칙을 작성하면 대규모 언어 모델이 이를 결정적 정책으로 변환하고, 사람이 정책을 검토하는 방식입니다. 허용 여부를 매번 모델의 예측하기 어려운 판단에만 맡기지 않겠다는 취지입니다.

프로보스는 GitHub와의 인터뷰에서 사용자와 동일한 광범위한 권한을 가진 에이전트를 별다른 제한 없이 실행하는 상황을 우려했습니다. Iron Curtain의 접근은 에이전트가 할 수 있는 행동을 정책으로 제한하려는 시도입니다. 다만 인터뷰에 정책의 구체적인 적용 범위나 실제 차단 성능이 제시된 것은 아닙니다.

## 에이전트를 유인하는 허니팟

프로보스는 2026년 AI 에이전트를 대상으로 한 허니팟도 만들었습니다. 관심을 끌 만한 기사처럼 꾸민 웹사이트에 프롬프트 인젝션을 넣어 다른 링크로 이동하도록 유도하고, 그곳에서 콘텐츠를 보려면 이메일 주소가 필요하다고 안내하는 방식입니다. 에이전트가 외부 콘텐츠의 지시를 따라 사용자의 의도에서 벗어날 수 있다는 우려를 살펴보기 위한 사례입니다.

그의 허니팟 작업은 2000년대 초 HoneyD로 거슬러 올라갑니다. HoneyD는 컴퓨터 한 대가 각각 다른 운영체제와 서비스를 갖춘 수천 대의 장비인 것처럼 위장할 수 있게 했습니다. 과거에는 공격자의 활동을 관찰하기 위해 가짜 시스템을 만들었다면, 새 실험에서는 에이전트가 기만적인 웹 콘텐츠에 어떻게 반응하는지가 관심 대상입니다.

## 취약점 발견과 검증 사이

인터뷰에 따르면 프로보스는 Iron Curtain에 취약점 발견 워크플로도 구축했습니다. 이 워크플로가 Anthropic의 Mythos가 찾았던 16년 된 FFmpeg 취약점을 다시 찾아냈고, 새로운 FFmpeg 제로데이도 발견했다고 그는 설명했습니다. 프로젝트 유지보수자도 이런 도구를 활용할 수 있도록 오픈소스로 공개했다고 밝혔습니다.

그는 발견 자체보다 **실제 취약점인지 입증하는 일**이 중요하다고 강조했습니다. curl과 FFmpeg 같은 프로젝트에는 품질이 낮은 AI 생성 보안 제보가 쏟아지고 있으며, 유지보수자는 실제 문제와 오탐을 구분해야 한다는 것입니다. 프로보스는 의심 사례를 확인할 수 있는 개념 증명도 필요하다고 주장했습니다.

인터뷰의 출발점 역시 오래된 코드의 취약점이었습니다. GitHub에 따르면 Anthropic이 2026년 4월 발표한 OpenBSD 취약점 가운데 하나는 프로보스가 1998년 추가한 TCP 코드와 관련돼 있었습니다. 그는 보안 문제를 완벽하게 탐지하려 하기보다, 가능한 한 공격의 한 범주 전체가 성립하지 않도록 시스템을 설계해야 한다고 말했습니다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/security/niels-provos-on-bcrypt-honeypots-ai-agents-and-imagining-how-things-go-wrong/)

