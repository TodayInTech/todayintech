---
title: "Gemini Live 1 and Gemini Live Duplex 1"
sidebar_label: "Gemini Live 1 and Gemini Live Duplex 1"
description: "Google이 실시간 대화 모델 Gemini Live 1과 음성·영상을 동시에 처리하는 Gemini Live Duplex 1을 공개했다. 두 모델은 Live Interactions API로 제공되며, 캐시된 입력 토큰에 95% 할인이 적용된다."
---

# Gemini Live 1 and Gemini Live Duplex 1

> Hacker News · 2026-12-16 · AI

---

Google이 실시간 음성 대화를 위한 Gemini Live 1과 전이중 오디오·비디오 모델 Gemini Live Duplex 1을 공개했다. 두 모델은 Gemini 4 Live를 기반으로 음성과 실시간 영상·화면 이해 기능을 개선했지만, 쓰임새는 다르다. Live 1은 다국어 음성 에이전트 운영에, Duplex 1은 보고 듣고 말하는 동시 상호작용에 초점을 맞췄다.

## 말하는 동안에도 이어지는 듣기와 화면 인식

**Gemini Live Duplex 1은 모델이 말하는 중에도 사용자의 음성과 영상을 계속 처리**한다. Google은 입력 음성, 실시간 영상, 모델의 음성을 하나의 연속적인 흐름으로 엮어 세 흐름이 차례를 기다리지 않고 병렬로 진행된다고 설명했다.

이 방식에서는 사용자가 대답 중간에 짧게 맞장구를 치거나 말을 멈춰 생각하더라도 대화를 이어갈 수 있다. 반대로 모델도 듣고 있다는 짧은 신호를 보내거나 대화에 끼어들 수 있으며, 사용자는 다시 방향을 바꿀 수 있다. 카메라나 화면 접근을 허용하면 모델이 답변하는 동안에도 화면 변화를 살피는 것이 특징이다. Duplex 1은 주로 영어에 최적화됐으며 2,000개 이상의 음성을 지원한다.

Google에 따르면 Duplex 1은 사용자 개입, 듣기 신호, 배경 발화, 곁대화 등 네 과제를 평가하는 Full-Duplex-Bench v1.5에서 **평균 88.4%**를 기록했다. 회사는 실시간 영상이 흐르는 동안의 대화 순서와 끼어들기, 시각 질의응답, 화면 이해 및 장면 변화에 따른 시각 환각을 평가하는 새 벤치마크 LiveAV-Bench도 소개했다. 기존 전이중 평가가 주로 오디오에 집중하는 한계를 보완하려는 목적이다.

## 다국어 에이전트와 개발 경로

Gemini Live 1은 70개 이상의 언어와 2,000개 이상의 음성을 지원한다. Google은 여러 단계의 함수 호출을 수행하면서도 반복적인 대기 문구를 줄이고 자연스럽게 대화를 이어가도록 개선했다고 밝혔다. 다국어 작업 완료율은 Tau-Bench 3.0 Voice에서 이전 모델의 79.2%에서 **88.0%**로 올랐다.

두 모델 모두 암묵적 컨텍스트 캐싱을 지원하며 캐시된 입력 토큰에는 95% 할인이 적용된다. 긴 다회차 음성 에이전트 세션의 입력 비용과 관련된 변화다. 개발자는 Google AI Studio에서 모델을 시험하고 Live Interactions API로 구축할 수 있다. Duplex 1은 `gemini-live-duplex-1` ID로 WebRTC와 WebSocket을 통해 사용할 수 있으며 비동기 도구 호출과 Google 검색 그라운딩을 지원한다. Live 1의 모델 ID는 `gemini-live-1`이다. 모바일 Gemini 앱의 Gemini Live에도 Live 1이 적용되고 있다.

Google은 연속적인 음성·영상 상호작용에 맞춰 안전성 평가와 보호 장치를 조정했다고 밝혔다. 특히 짧은 맞장구가 유해한 내용을 의도치 않게 긍정하는 상황을 고려했으며, 두 모델이 생성하는 모든 오디오 스트림에는 감지 가능한 SynthID 워터마크가 삽입된다고 설명했다.

[Hacker News에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)

