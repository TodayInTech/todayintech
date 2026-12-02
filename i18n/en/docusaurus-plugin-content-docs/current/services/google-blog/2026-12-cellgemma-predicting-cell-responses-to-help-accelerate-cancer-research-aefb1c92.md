---
title: "CellGemma: Predicting cell responses to help accelerate cancer research"
sidebar_label: "CellGemma: Predicting cell responses to help accelerate cancer research"
description: "Google DeepMind가 세포의 약물·유전자 반응을 예측하는 오픈 모델 CellGemma을 발표했다. **5.64억** 개 세포 상태로 학습했고, 소형화 설계로 단일 워크스테이션 GPU에서 대규모 가상 스크리닝과 실험실 검증(암세포의 GPNMB 증가 및 CAR T 감작)을 지원한다."
---

# CellGemma: Predicting cell responses to help accelerate cancer research

> Google Blog · 2026-12-01 · AI &amp; Life Sciences

---

Google DeepMind가 발표한 **CellGemma**는 세포의 전사 반응을 예측하는 차세대 오픈 파운데이션 모델이다. 원문 근거에 따르면 이 모델은 **5억6400만(564 million)** 개 이상의 세포 상태로 학습되었고, 약물(소분자), 사이토카인, CRISPR 유전적 교란, 환자 치료 데이터 등 네 가지 주요 개입 유형을 단일 모델로 다룬다. 모델은 실험실 검증을 거쳐, 소분자 약물 선행 처리로 항원 발현(GPNMB)을 높여 CAR T 치료에 감작시키는 후보 물질을 찾아낸 사례를 제시했다.

## 모델 구조와 핵심 설계

CellGemma는 Gemma 4 E4B 아키텍처를 기반으로 설계됐고, 작년의 27B 모델 크기의 **1/6** 수준으로 경량화되어 있다는 점을 원문에서 밝히고 있다. 설계상의 주요 변화는 세 가지로 제시된다: (1) 인간 유전자를 거의 **20,000**개의 전용 토큰으로 취급해 각 유전자를 한 단위로 보존, (2) 화학약물의 분자구조와 단백질 네트워크 같은 생물학적 문맥을 입력으로 병합, (3) 전체 유전자 발현 대신 **치료에 의해 유의미하게 변하는(상향/하향) 소수의 유전자** 변동만 생성해 모델 용량을 치료 특이적 신호에 집중시킨다. 이러한 설계로 기존 단순 평균 통계 모델보다 **약 50% 더 많은 실제 생물학적 신호**를 포착했다고 보고서는 주장한다.

## 성능·검증·실무적 의미

원문은 CellGemma가 32개 벤치마크 평가에서 인구 평균(population average)을 전 분야에서 능가했다고 밝혔다. 실험 검증에서는 유전체 전체(약 20,000 유전자)와 15,000개 약물에 대한 가상 스크리닝(백만 건 이상 시뮬레이션)을 수행해, GPNMB 발현을 증가시키는 후보 약물을 우선순위화했다. 이후 연구진이 해당 약물로 전처리한 갑상선 암 세포주에서 GPNMB 단백질 발현이 증가했으며, 전처리된 상태에서 GPNMB 표적 CAR T 세포가 종양세포를 제거하는 결과를 얻었다.

이는 근거 문서에 기반한 사실이며, 해석하자면 CellGemma의 경량화·문맥 통합 설계는 대규모 가상 스크리닝을 '현장(bench-side) 가까이'에서 수행할 수 있게 해, 초기 후보 탐색 과정의 우선순위 결정에 직접적으로 기여할 잠재력이 있다. 다만 이 해석은 원문의 주장을 바탕으로 한 영향 평가이며, 임상 적용 가능성·안전성·규모 확장성 등은 추가 검증이 필요하다.

## 배포·접근성

CellGemma는 **Apache 2.0** 라이선스로 공개되며, 모델 가중치와 도구는 Hugging Face에 공개되어 있다. 또한 Google Colab과 Google AI Studio에서 이용 가능하다고 명시되어 있어, 원문 기준으로는 단일 현대식 워크스테이션 GPU에서도 대규모 가상 스크리닝을 실행할 수 있도록 설계되었다. 연구 협업 의사표명을 위한 신청 양식도 제공된다고 한다.

이 기사는 Google DeepMind의 보도자료와 실험 결과 설명을 바탕으로 작성되었으며, 제시된 수치·검증 사례·배포 경로는 원문에 근거한 사실이다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

