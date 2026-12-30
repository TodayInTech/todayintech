---
title: "The latest AI news we announced in December 2026"
sidebar_label: "The latest AI news we announced in December 2026"
description: "Google이 2026년 12월 AI 소식을 정리하며 Gemini Helium의 출력 토큰 절감과 보안 특화 Gemini Titanium을 소개했습니다. 음성 인식·확률 점수 산출 모델과 이미지·음악 편집 도구도 함께 공개했습니다."
---

# The latest AI news we announced in December 2026

> Google Blog · 2026-12-29 · AI

---

Google이 2026년 12월 AI 발표를 정리하면서 범용 모델의 효율 개선과 보안·음성·콘텐츠 제작 등 작업별 모델 확장을 소개했습니다. 중심에는 기존 최상위 모델과 같은 지능 점수를 더 적은 출력 토큰으로 달성했다고 밝힌 Gemini Helium이 있습니다.

## 출력 토큰을 줄인 Helium과 보안 특화 Titanium

Google에 따르면 Gemini Helium은 Gemini Hydrogen의 최고 지능 점수에 도달하면서 **출력 토큰을 40% 넘게 적게 사용**합니다. 내부 테스트에서는 실시간 코딩 추정 비용도 20~30% 낮췄다고 밝혔습니다. 출력량과 지연시간을 줄이면서 성능을 유지하려는 변화로, 여러 단계의 작업을 처리할 때 비용과 응답 속도에 영향을 줄 수 있습니다. 다만 수치는 Google이 제시한 평가 결과입니다.

Helium은 Gemini API, Google AI Studio, Google Antigravity, 기업용 Gemini에 순차 적용됩니다. Gemini 앱에서는 Auto를 통해 전체 사용자에게 제공되고, 검색의 AI Mode에서는 Google AI Pro와 Ultra 구독자를 대상으로 배포됩니다.

보안 특화 모델 Gemini Titanium에 대해서는 Chrome 팀의 CodeMender 에이전트와 진행한 테스트에서 동급 경쟁 모델보다 검증된 취약점을 5배 더 많이 발견했다고 Google은 설명했습니다. Wiz의 Red Agent를 이용한 실제 환경 테스트에서는 이전에 에이전트가 총 370시간 동안 찾지 못한 심각한 비인증 접근 우회 취약점을 15분 만에 발견했다고도 밝혔습니다. Titanium은 새로운 Fairwind Beacon 티어를 통해 승인된 파트너에게 제공됩니다.

## 응답 생성 대신 점수를 내는 Decision 2

Gemini Decision 2는 답변을 단어별로 생성하는 대신 텍스트·이미지·오디오·비디오·PDF를 입력받아 예·아니요, 객관식, 루브릭 질문에 대한 보정된 확률 점수를 한 단계로 출력합니다. 자연어 답변보다 정해진 선택지의 평가 점수가 필요한 작업에 맞춘 방식입니다. Google은 Artificial Analysis Decision Index에서 이전 모델보다 13점 상승했으며, 입력 토큰 100만 개당 가격은 $0.10이고 출력 토큰 요금은 없다고 밝혔습니다.

음성 분야에서는 Gemini Transcribe Live 1이 88개 언어의 실시간 스트리밍을, Gemini Transcribe 1이 93개 언어의 최대 8시간짜리 녹음 처리를 지원합니다. 후자는 타임스탬프와 화자 분리 기능도 제공합니다. Gemini Live Duplex 1은 영상과 음성을 받아들이면서 동시에 말할 수 있는 Google의 첫 전이중 모델입니다.

## 이미지 객체와 음악 구간을 따로 편집

Nano Banana 3는 장면의 나머지 부분을 유지하면서 개별 객체를 편집하고, 이미지를 편집 가능한 레이어로 나누거나 투명 배경을 생성할 수 있습니다. 여러 차례 수정하는 동안 피사체의 일관성을 유지하고 최대 8K 업스케일링도 지원한다고 Google은 설명했습니다.

Lyria 4는 곡을 만들기 전 타임스탬프가 붙은 구간과 악기를 구분해, 전체를 다시 생성하지 않고 특정 절이나 스템을 수정하도록 설계됐습니다. Google Flow Music, Gemini API, AI Studio, 기업용 Gemini, Gemini 앱과 YouTube에서 제공됩니다.

의료 AI 개발자를 위한 공개 모델 MedGemma 2도 소개됐습니다. Gemma 4 기반으로 완전히 오프라인에서 실행할 수 있으며, 환자 이력 조회와 임상 점수 계산, 누락 정보 표시, 병원 지침 인용을 돕는 **의료진 감독하의 도구** 제작을 지원한다고 Google은 밝혔습니다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)

