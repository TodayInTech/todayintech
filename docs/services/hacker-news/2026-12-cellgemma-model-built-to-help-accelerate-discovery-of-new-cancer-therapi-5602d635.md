---
title: "CellGemma – Model built to help accelerate discovery of new cancer therapies"
sidebar_label: "CellGemma – Model built to help accelerate discovery of new cancer therapies"
description: "DeepMind의 CellGemma는 Gemma 4 E4B 기반의 소형 모델로, 약 2만 개 유전자 전용 토큰으로 각 세포를 'cell sentence'로 표현하고 약물 구조·단백질 네트워크를 결합해 치료 특이적 유전자 변화를 추출한다. 단일 워크스테이션 GPU에서 대규모 가상 스크리닝이 가능하며 32개 벤치마크에서 인구 평균을 능가했다고 보고됐다."
---

# CellGemma – Model built to help accelerate discovery of new cancer therapies

> Hacker News · 2026-12-02 · AI &amp; 바이오/신약개발

---

DeepMind는 인간 세포의 약물 반응을 예측해 신약 후보 탐색을 가속하려는 모델 **CellGemma**를 공개했다. 제공된 설명에 따르면 CellGemma는 Gemma 4 E4B 아키텍처를 기반으로 하는 **소형 모델**로 설계되어 단일 현대 워크스테이션 GPU에서 대규모 가상 스크리닝을 실행할 수 있도록 경량화된 것이 핵심이다.

## 유전체 단위 토큰화와 'cell sentence' 표현
CellGemma는 인간 유전자를 개별적으로 보존하기 위해 거의 **20,000개의 전용 토큰**을 도입했다. 일반적인 AI 언어모델은 낯선 유전자명을 작은 조각으로 분해하지만, 전용 토큰을 사용하면 각 유전자의 정체성이 유지되고 입력 시퀀스가 압축되어 모델 메모리에 더 풍부한 생물학적 정보를 담을 수 있다. DeepMind는 이를 통해 어떤 세포든 활성 유전자의 순서열로 나타내는 "cell sentence" 표현을 구성한다고 설명한다.

## 약물 구조·단백질 네트워크 결합과 치료 특이적 변화 포착
세포 표현은 약물의 분자 구조와 표적 단백질 네트워크 같은 생물학적 맥락과 함께 처리된다. 특히 CellGemma는 수천 개의 변하지 않는 배경 유전자나 일반적 스트레스 반응을 예측하는 대신, **평균 기대 반응 대비 위아래로 이동하는 유전자 목록만을 압축해 생성**한다. 이 접근은 특정 세포가 치료에 어떻게 저항하거나 보완적 생존 경로를 활성화하는지 포착하는 데 초점을 맞추며, DeepMind는 이 방식이 연구에서 유일하게 모든 32개 벤치마크 평가에서 인구 평균을 능가했다고 보고했다.

## 소형 아키텍처의 실무적 의미
Gemma 4 E4B 기반의 소형화는 연구자가 대규모 클라우드 자원 없이도 로컬 워크스테이션 GPU에서 여러 치료 전략을 빠르고 비용 효율적으로 가상으로 테스트할 수 있게 한다는 점에서 실무적 의미가 크다. 제공된 근거는 CellGemma가 **물리적 실험에 앞서 유망한 후보를 걸러내는 초기 스크리닝 단계**에서 사용될 수 있음을 시사한다.

제공된 근거는 모델의 구조적 설계(전용 유전자 토큰, cell sentence, 약물·네트워크 결합), 경량화(E4B 소형) 및 벤치마크 결과(32개 평가에서 인구 평균 초과)를 분명히 전달한다. 다만 근거에는 공개된 데이터셋 세부, 학습·평가 프로토콜, 공개 여부(코드·체크포인트 배포) 및 추가 실험적 검증 결과는 포함되어 있지 않으므로, 이러한 항목의 유무와 상세 수치는 원문 또는 추가 발표를 통해 확인해야 한다.

[Hacker News에서 원문 읽기 →](https://deepmind.google/models/gemma/cellgemma/)

