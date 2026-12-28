---
title: "Accurate, robust transcription for real-world audio"
sidebar_label: "Accurate, robust transcription for real-world audio"
description: "Google이 실시간 통화용 Gemini Transcribe Live 1과 최대 8시간 녹음용 Gemini Transcribe 1을 공개했다. 두 모델은 최대 1,000개 사용자 지정 용어를 지원하며 Gemini API와 Google AI Studio에서 제공된다."
---

# Accurate, robust transcription for real-world audio

> Google Blog · 2026-12-10 · AI

---

Google이 실시간 음성 인식용 **Gemini Transcribe Live 1**과 녹음 파일 전사용 **Gemini Transcribe 1**을 공개했습니다. 두 모델 모두 요청당 최대 1,000개의 사용자 지정 용어를 받을 수 있으며, 각각 전화 통화와 장시간 녹음이라는 서로 다른 작업에 초점을 맞췄습니다.

## 전화 음성과 긴 녹음에 나뉜 모델

Gemini Transcribe Live 1은 실시간 스트리밍 음성 에이전트와 8kHz 전화 통화를 위한 모델입니다. Google은 배경 소음 속의 짧은 대답이나 영문자와 숫자가 섞인 계정 코드의 인식 성능을 강화했다고 설명했습니다. 실시간 대화에서 발화가 끝나기 전에 상대방을 끊지 않고 빠르게 순서를 주고받는 용도도 겨냥합니다.

Gemini Transcribe 1은 최대 **8시간의 오디오**를 일괄 전사하고 단어별 타임스탬프를 제공합니다. Google에 따르면 녹음 파일 처리 속도는 이전 Gemini 3.5 Transcribe보다 약 30% 빠릅니다. 단어 단위 시간 정보는 자막을 오디오에 맞추거나 특정 발언을 찾아 검토하는 도구에 활용할 수 있습니다.

화자 구분에는 별도 제한이 있습니다. 최대 8명을 구분할 수 있지만, 이 기능은 15분 미만 녹음에 적용됩니다. 따라서 8시간까지 전사할 수 있다는 점과 긴 녹음 전체에서 화자 8명을 구분할 수 있다는 주장은 구별해서 봐야 합니다.

## 정확도와 도메인 용어 지원

Google이 인용한 Artificial Analysis 평가에서 Live 1의 스트리밍 단어 오류율(WER)은 2.6%로 전체 3위였고, Transcribe 1의 비스트리밍 WER은 이전 모델의 2.6%에서 2.2%로 낮아졌습니다. Voice Arena에서는 Live 1이 스트리밍 WER과 개체 인식 정확도에서 각각 1위, 사전 녹음 오디오에서는 3위를 기록했다고 밝혔습니다. 이는 해당 벤치마크의 결과로, 실제 정확도는 입력 조건에 따라 달라질 수 있습니다.

지원 언어는 Live 1이 88개, Transcribe 1이 93개입니다. 두 모델은 음성 언어를 자동 식별해 언어 태그도 반환합니다. Google은 이를 수동 언어 선택 없이 통화를 분기하거나 지역별 형식을 적용하는 데 활용할 수 있다고 설명했습니다.

사용자 지정 어휘는 약품명, 종목 코드, 법률 인용처럼 일반적인 발음 인식만으로 표기를 맞추기 어려운 용어에 쓸 수 있습니다. Google은 전달된 용어가 실제로 발화됐을 때 인식을 돕고, 말하지 않은 용어는 전사에 넣지 않도록 한다고 설명합니다.

두 모델은 Gemini API와 Google AI Studio를 통해 제공되며, 기업용으로는 Gemini for business의 API와 콘솔에서 정식 제공됩니다. Google은 Gemini 앱과 YouTube 자동 자막에도 적용됐으며 Chrome과 Google Antigravity에도 순차 배포한다고 밝혔습니다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

