---
title: "Introducing mid-conversation instructions in the Gemini API"
sidebar_label: "Introducing mid-conversation instructions in the Gemini API"
description: "Google은 Gemini API의 Interactions API에 미리보기로 'system_input'을 통한 mid-conversation 명령·도구 변경을 도입했다. 이전 대화 기록을 재처리하지 않고 규칙·도구를 추가·제거해 캐시 재사용과 비용·지연 절감이 가능하다."
---

# Introducing mid-conversation instructions in the Gemini API

> Google Blog · 2026-12-03 · AI 개발자 도구

---

Google은 Gemini API의 Interactions API(v1beta)를 통해 대화 도중에 시스템 지시와 도구 구성을 바꿀 수 있는 **mid-conversation 기능(system_input, added_tools, removed_tools)**을 공개 미리보기로 제공한다고 밝혔다. 이 변화는 장기 세션에서 규칙·권한·사용 가능한 도구가 바뀔 때 전체 대화 기록을 재처리(프롬프트 캐시 무효화)하지 않고도 새로운 지시를 적용할 수 있게 해, 비용과 지연을 낮추는 것을 목표로 한다.

## system_input의 동작

새로운 turn에서 이전 상호작용 ID(previous_interaction_id)를 넘기고 입력 배열에서 user_input 바로 앞에 `system_input` 스텝을 넣으면 된다. `system_input`은 최상위 `system_instruction`과 동일한 권한을 가지며 사용자 메시지보다 우선한다. 각 `system_input`은 대화 기록에 별도 스텝으로 추가되어 이력 조회 시 순서대로 보이므로 감사(trace)와 디버그가 쉬워진다. 문서에 있는 예시는 다음과 같다:

```
turn2 = client.interactions.create(
  model="gemini-4-neon",
  previous_interaction_id=turn1.id,
  system_instruction=system_instruction,
  input=[
    { "type": "system_input", "content": [{"type":"text","text":"A production deployment freeze is now active. Recommend read-only diagnostics..."}] },
    { "type": "user_input", "content": [{"type":"text","text":"Give me the command to deploy a new release."}] },
  ],
)
```

가장 최근의 `system_input`이 충돌할 경우 모델은 최신 지시를 따르며, 앞선 토큰들은 동일하게 유지되어 프롬프트 캐시를 재사용할 수 있다.

## 도구 업데이트: added_tools와 removed_tools

도구 선언은 프롬프트 앞부분에 위치하기 때문에 턴마다 최상위 도구 목록을 바꾸면 캐시가 깨진다. Google은 매 턴 동일한 최상위 도구 목록을 유지하되 `system_input` 안에서 `added_tools`와 `removed_tools`로 호출 가능한 함수(=function tools)를 업데이트할 것을 권한다. 현재는 함수형 도구(function tools)만 지원되며 MCP 서버 도구는 지원 대상이 아니다. API는 한 스텝 내에서 `removed_tools`를 먼저 처리한 뒤 `added_tools`를 적용하므로 도구를 대체하는 방식으로 정의를 교체할 수 있다. 예시:

```
tools = [get_store_hours, issue_refund]
# turn2에서
{ "type": "system_input",
  "content": [...],
  "removed_tools": [{"type":"function","name":"issue_refund"}],
  "added_tools": [{"type":"function","name":"create_escalation_ticket", ...}]
}
```

문서에는 도구를 제거할 때 짧은 설명을 함께 제공하면 모델이 해당 행동을 왜 불가로 설명할지 이해하는 데 도움이 된다고 명시되어 있다.

## 과금·지원 범위와 운영 지침

미드컨버세이션 시스템 지시는 별도 요금이 없고, 해당 스텝의 토큰은 호출한 모델의 표준 입력 토큰 요율로 청구된다. 규칙·도구 변경 시 이전 턴은 캐시-토큰 요율(eligible for cached-token rates)을 유지할 수 있다. 기능은 Gemini 4 모델 전반에서 Interactions API(v1beta)로 공개 미리보기에 제공되며, **Gemini Enterprise Agent Platform에 대한 지원은 추후 제공 예정**이라고 밝혔다.

또한 문서에서는 `system_input`, `added_tools`, `removed_tools`가 모델 행동을 유도하고 오케스트레이션 제어 역할을 하지만, 애플리케이션은 백엔드에서 각 함수 호출을 반드시 권한 검증(authorization)해야 하고 신뢰할 수 없는 외부 입력을 `system_input`에 넣지 말 것을 권고한다.

## 실무적 의미

근거 문서에 따르면 이 변경은 장기/다중턴 에이전트를 운용할 때 캐시를 유지하면서 세션 중 정책·권한·도구의 변화를 반영할 수 있어, 이전처럼 전체 대화 재처리로 인한 추가 비용과 지연을 피할 수 있다. 실무적으로는 세션 종속 제약(계정 상태, 권한, 결제 검토 등)을 대화 중에 적용하거나, 인증 후 쓰기 권한 도구를 추가·제거하는 동적 권한 전환, 장애 발생 시 특정 도구를 즉시 비활성화하는 운영 대응 등이 가능해진다. 다만 문서에 명시된 제한(함수형 도구만 업데이트 가능, MCP 서버 도구 제외)과 백엔드 권한 검증 요구는 구현상 반드시 고려해야 한다.

출시는 공개 미리보기이며, 개발자는 문서와 예제를 참고해 Interactions API(v1beta)에서 기능을 시험해볼 수 있다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)

