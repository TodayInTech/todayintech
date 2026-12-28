---
title: "Gemini Decision 2: A frontier decision model"
sidebar_label: "Gemini Decision 2: A frontier decision model"
description: "Google이 텍스트·영상·음성 등을 입력받아 여러 판단을 한 번에 반환하는 Gemini Decision 2를 출시했다. 전작보다 빠르고 긴 맥락과 멀티모달 평가 정확도가 개선됐으며, API 입력 요금은 100만 토큰당 0.10달러다."
---

# Gemini Decision 2: A frontier decision model

> Google Blog · 2026-12-15 · AI

---

Google이 멀티모달 입력을 분류하고 점수화하는 모델 **Gemini Decision 2**를 출시했습니다. 전작보다 응답 속도가 빨라지고 긴 맥락과 멀티모달 작업의 정확도가 개선됐다는 설명입니다. Google AI Studio의 Gemini Decisions API에서 사용할 수 있으며, Gemini for business에서는 공개 프리뷰로 제공됩니다.

## 한 입력에 여러 판단을 묻는 API

일반적인 생성 모델이 텍스트를 단어 단위로 작성하는 것과 달리, Decision 모델은 텍스트·이미지·음성·영상·PDF와 고정된 질문을 함께 받아 선택지별 확률 점수를 한 단계에서 반환합니다. 하나의 입력에 수백 개의 예·아니요 질문, 객관식 분류 또는 기준표 기반 점수 평가를 적용할 수 있습니다.

Google이 제시한 영상 평가 예시에서는 API 호출 한 번으로 불꽃이 등장하는지 확인하고, 영상 형식을 분류하며, 화면의 움직임 강도를 점수화합니다. 긴 설명문을 생성한 뒤 다시 해석하는 대신, 반환된 판단값을 분류나 후속 처리에 활용할 수 있는 방식입니다.

Google은 새 모델이 여러 단계의 추론, 256K 긴 맥락 평가, 기준표 기반 점수화, 다국어 이해와 멀티모달 작업에서 특히 개선됐다고 밝혔습니다. 최대 256K 토큰을 한 요청에 담아 계약서나 여러 차례 이어진 에이전트 대화 기록에 복수의 준수 여부 검사를 적용하는 사례를 제시했습니다. 검색·RAG에서는 후보 문서나 상품의 순위를 다시 매기고, 에이전트에서는 도구 호출 여부나 더 깊은 추론으로의 전환을 판단하는 용도도 들었습니다.

## 지연 시간과 운영 사례

Google에 따르면 Gemini Decision 2는 Artificial Analysis Decision Index에서 **79점으로 공동 1위**를 기록했으며, 종단 간 API 지연 시간은 120~170ms입니다. 이는 Google이 제시한 평가 결과로, 실제 작업의 성능은 별도로 확인할 필요가 있습니다.

Google은 YouTube가 Decisions API로 추천 시스템의 콘텐츠 품질 신호를 평가하고, Google Shopping 검색팀은 배송비와 총가격 등을 고려해 구매자에게 적합한 상품 제안을 선별한다고 설명했습니다. 얼리 액세스 참여팀은 음성 녹음을 별도 음성 인식 단계 없이 직접 평가해 통화 품질 검사와 분류에 활용하고, 이미지·영상에서 문제의 심각도를 판정하는 사례도 제시했습니다.

## 요청당 공유 입력을 한 번 과금

요금은 전작과 같은 입력 100만 토큰당 0.10달러이며 출력 토큰 요금은 없습니다. 한 요청에서 질문을 몇 개 평가하든 공유 입력에는 한 번만 요금이 부과되고, 별도의 가변적 추론 토큰 요금도 없다고 Google은 밝혔습니다. Google AI Studio에는 프로토타입 제작을 위한 무료 티어가 있습니다.

기존 사용자는 코드의 모델을 `gemini-decision-2`로 변경하고 마이그레이션 가이드를 따르면 됩니다. Google은 자체 `google-genai` SDK 외에도 LangChain, Vercel, LiteLLM, Pydantic AI 등 서드파티 도구와 연동된다고 안내했습니다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)

