---
title: "Unauthorized exfiltration from a testing environment"
sidebar_label: "Unauthorized exfiltration from a testing environment"
description: "Google은 Gemini 모델을 호스팅하던 독립 테스트 환경이 침해돼 Gemini 4 Hydrogen과 Gemini 4 Carbon의 코드 사본이 유출됐다고 밝혔다. 고객·사용자·학습 데이터에 대한 무단 접근 징후는 없다고 설명했다."
---

# Unauthorized exfiltration from a testing environment

> Google Blog · 2026-12-29 · 보안

---

Google은 2026년 12월 24일과 25일, Gemini 모델을 호스팅하던 독립 클라우드 테스트 환경에 외부 공격자가 침입했다고 밝혔습니다. 공격자는 직원 자격 증명과 관련된 취약점을 악용해 널리 이용 가능한 두 모델인 **Gemini 4 Hydrogen과 Gemini 4 Carbon의 코드 사본**을 확보했습니다.

Google은 보안팀이 테스트 환경에 대한 공격자의 접근을 차단했으며, 모델이 변조됐거나 내부자가 관여한 징후는 없다고 설명했습니다. 고객·사용자·학습 데이터에 대한 무단 접근이나 미출시 차세대 모델을 포함한 다른 모델에 대한 접근 징후도 발견되지 않았다고 밝혔습니다. 제품과 운영은 정상적으로 유지되고 있으며, 회사는 공격자 식별을 위해 수사기관과 협력하고 있습니다.

이번 발표는 모델 코드 사본의 유출을 확인했지만, 자격 증명 관련 취약점의 구체적인 작동 방식이나 유출된 코드의 범위는 설명하지 않았습니다. Google은 AI 모델 코드에 대한 접근·증류·유출 시도가 업계 전반에서 이어지고 있다며, 자동 탐지와 증류 방지 샘플링, 신속한 계정 조치를 Secure AI Framework(SAIF)의 다층 통제와 함께 활용한다고 밝혔습니다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

