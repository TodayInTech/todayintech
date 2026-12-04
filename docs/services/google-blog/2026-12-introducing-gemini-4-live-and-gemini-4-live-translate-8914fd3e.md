---
title: "Introducing Gemini 4 Live and Gemini 4 Live Translate"
sidebar_label: "Introducing Gemini 4 Live and Gemini 4 Live Translate"
description: "Google이 Gemini 4 Live와 Gemini 4 Live Translate를 발표했다. Gemini 4 Live는 초기 오디오 지연을 3배 이상 단축(0.39초)하고 고사고력 옵션을 제공하며, Live Translate는 초기 번역 시작 시간을 거의 절반으로 줄여 70개 이상 언어의 실시간 번역을 개선한다."
---

# Introducing Gemini 4 Live and Gemini 4 Live Translate

> Google Blog · 2026-12-02 · AI 모델·제품

---

**Gemini 4 Live와 Gemini 4 Live Translate: 실시간 음성·번역 대화의 속도와 품질을 함께 끌어올리다**

Google은 Gemini 4 Live와 Gemini 4 Live Translate를 공개했다. 이번 세대는 이전의 Gemini 3.8 Live와 3.5 Live Translate를 계승하면서 실시간 대화에서 체감 지연을 크게 줄이고 번역과 음성 품질을 높인 점이 핵심이다. 두 모델은 Google AI Studio와 Gemini Live API를 통해 개발자에게 제공되며, 일부 소비자 제품과 Google 서비스에 즉시 또는 단계적으로 배포된다.

## 초저지연과 조정 가능한 'thinking' 수준

Gemini 4 Live는 초기 오디오 도달 시간을 **0.39초**로 단축해 이전 세대(1초 이상)보다 **3배 이상 빠른** 응답을 제공한다. 동시에 'high thinking' 옵션을 통해 다단계 추론·툴 호출이 필요한 작업에서 더 신뢰할 수 있는 완료를 도모하며, 개발자는 대화 상황에 맞춰 사고 수준을 조절할 수 있다. 벤치마크상 Tau Voice v2 점수는 **79.6%**로, Gemini 3.8 Live의 **65.1%**에서 상승해 속도와 추론 품질의 트레이드오프를 개선한 것으로 보고됐다.

## 실시간 번역: 시작 시간과 음성 품질 동시 향상

Gemini 4 Live Translate는 초기 번역 시작 시간을 **3초 이상에서 2초 미만**으로 단축해 실시간 회화의 리듬을 유지하도록 설계됐다. FLORAS, ACL 60/60, MCIF 등 12개 언어쌍 1,500개 음성 세그먼트 자동 벤치마크에서 지연-품질 관점의 파레토 전선에 서는 성과를 보였다고 Google은 밝혔다. 영어↔힌디어처럼 어순 차이가 큰 언어쌍에서 정확도가 개선되었고, 자동 에코 감쇠 기능으로 스피커·웨어러블에서의 재생 음성 재인식을 줄였다.

## 2,000개가 넘는 음성과 맞춤 음성 복제(제한적 제공)

AI Studio와 Gemini Live API에서 **2,000개 이상의 프리셋 음성**을 제공해 개발자가 분위기와 톤에 맞춰 선택할 수 있다. 브랜드용 맞춤 음성 복제는 Gemini API의 Tier 3 프로젝트에 한해 제공되며, **구두 동의 확인**과 안전 장치가 적용된다.

## 프로액티브 비디오: 장면 변화에 맞춰 발언하는 에이전트

Gemini 4 Live는 실시간 카메라·스크린 피드를 분석해 장면 변화가 발생하면 자동으로 발언하는 'proactive video' 기능을 제공한다(개발자 토글·API 프리뷰). OmniInteract와 ProactiveVideoQA 같은 공개 벤치마크에서 스트리밍 환경에서 언제 개입할지 판단하는 점수로 선도적 성능을 보였다고 보고했다. 실사용 사례로는 시각 장애인을 지원하는 Aira의 테스트가 소개됐다.

## 배포 경로와 이용 가능성

배포는 단계적이다. Gemini 4 Live는 Gemini 앱의 Gemini Live(일반 대상), Antigravity(개발자 프리뷰), Search(글로벌 롤아웃 중), Google AI Studio와 Gemini Live API(개발자 프리뷰)에 배포된다. Gemini 4 Live Translate는 Google Translate 앱(안드로이드·iOS, 70개 이상 언어 지원), Google Meet(자격 대상 AI·Workspace 고객) 및 Gemini Live API/AI Studio로 제공된다. 또한 Gemini 통합 지능형 안경은 **12월 10일** 출시 일정이 명시되어 있다.

## 보안·안전 장치

모든 Gemini 4 Live 오디오 스트림에는 **감지 가능한(투명한) SynthID 워터마크**가 포함되어 AI 생성 음성의 출처 추적성을 확보한다. 맞춤 음성 복제는 구두 동의 확인 및 안전 가드레일 하에 제공되며, 자세한 평가와 안전 테스트 내용은 모델 카드에서 확인하라고 Google은 안내했다.

실무적 의미: 지연 개선과 사고 수준 조절은 콜센터·음성 에이전트·개발자 툴에서 '중간 복잡도 요청'을 더 자연스럽게 처리할 수 있게 한다. 실시간 번역의 지연 감소와 에코 제거는 국제 회의·모바일·웨어러블 환경에서 대화 흐름 유지에 직접적 영향을 미친다. 다만 맞춤 음성 복제는 Tier 3 제한과 구두 동의 요구 등 절차적 제약이 있으므로 상용 도입 시 접근 권한과 규정 준수를 확인해야 한다.

(근거: Google 블로그 'Introducing Gemini 4 Live and Gemini 4 Live Translate', published 2026-12-02)

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)

