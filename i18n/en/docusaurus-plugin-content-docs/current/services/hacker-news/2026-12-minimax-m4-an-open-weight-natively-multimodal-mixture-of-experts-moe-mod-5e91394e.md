---
title: "MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model"
sidebar_label: "MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model"
description: "MiniMax는 **2.74T** 파라미터의 오픈 웨이트 멀티모달 MoE 모델 'MiniMax‑M4'를 공개하며, **66B** 활성 파라미터·**1M** 토큰 컨텍스트와 MSA2·MFlashKV 기반 KV SSD 오프로드, RL용 scale-out-then-scale-in 및 MOPD를 소개했다."
---

# MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model

> Hacker News · 2026-12-03 · 인공지능/모델

---

MiniMax-AI가 공개한 MiniMax‑M4는 **2.74T** 총 파라미터, 토큰당 **66B**의 활성 파라미터와 **1M** 토큰 컨텍스트 윈도우를 갖춘 '네이티브 멀티모달' Mixture‑of‑Experts(MoE) 모델이라고 프로젝트 설명에 명시되어 있습니다. 개발팀은 곧 가중치 공개(release the weights soon)를 예고했습니다.

## 하드웨어 인지 MoE 설계와 계산 효율
프로젝트 문서에 따르면 MiniMax는 모델·시스템의 심층 공동 설계(model–system co‑design)를 통해 계산 효율을 극대화하고 여러 가속기 계열에서 사용 가능한 컴퓨트 용량을 확장하려고 했습니다. 문구는 학습·추론 워크로드를 '하드웨어 전력 한계(power wall)'까지 밀어붙여 높은 계산 활용률을 달성했다고 주장합니다. 이는 특정 하드웨어 제약을 고려해 모델 구조와 실행 전략을 조정한 접근임을 의미합니다(근거 문장 인용).

## MSA2와 MFlashKV: KV 캐시의 SSD 직접 오프로드
용량이 제한적인 HBM 환경을 완화하기 위해 MiniMax는 **MiniMax Sparse Attention 2(MSA2)**와 **MFlashKV**를 도입했다고 밝혔습니다. 문서상 이 조합은 런타임 KV(키·값) 캐시를 지연 없이 SSD로 직접 오프로드할 수 있게 해 **지연(latency)을 손상시키지 않으면서** HBM 제약을 완화한다고 설명합니다. 제공된 근거만으로는 구현 세부(예: 오프로드 정책, 동시성·IO 처리 방식, SSD 종류)나 성능 계측값은 제시되어 있지 않으나, 핵심 변화는 'KV 캐시를 SSD로 이전하면서 레이턴시 영향 최소화'라는 점입니다.

## RL 확장 전략: scale‑out‑then‑scale‑in과 MOPD
강화학습에 할당되는 컴퓨트를 확대하기 위해 MiniMax는 **scale‑out‑then‑scale‑in** 전략을 사용한다고 합니다. 구체적으로 여러 클러스터에 걸쳐 확장(scale‑out)해 도메인 전문가들과 병렬로 특화 모델을 학습시키고, 그 다음 **multi‑teacher on‑policy distillation(MOPD)**로 이들 역량을 통합(scale‑in)한다고 문서에 서술되어 있습니다. 이는 병렬로 전문 모델을 훈련한 뒤 온‑폴리시 증류로 통합 역량을 모으는 방식임을 뜻합니다(문서 근거).

## 실사용 성능 비교(근거 기반 주장)
문서는 Ascend 950DT 가속기에서 M4가 GB300에서 동작하는 여러 더 작은 오픈 웨이트 모델들에 비해 **높은 처리량(throughput)**과 **낮은 지연(latency)**을 달성했다고 주장합니다. 근거 텍스트는 이 비교 결과를 직접적으로 언급하지만, 구체적 수치와 벤치마크 설정(입력 크기, 배치, 정밀도 등)은 제공되지 않았습니다.

## 실무적 의미
사실 근거에 기반하면 MiniMax‑M4는 대용량 문맥(1M 토큰)을 다루는 멀티모달·MoE 모델을 목표로 하며, HBM 한계를 극복하기 위해 KV 캐시의 SSD 오프로드를 설계적 해결책으로 제시한 점이 핵심입니다. 실무적으로는 대용량 컨텍스트와 제한된 HBM 자원을 가진 환경에서 모델 운용을 고려할 때 주목할 만합니다. 다만 제공된 근거에는 MSA2·MFlashKV의 정확한 동작 방식, SSD IO 요구량, 성능 계측의 조건과 수치가 포함돼 있지 않으므로 운영·배포·비용 측면의 판단은 추가 정보가 필요합니다.

가중치 공개 시점은 "곧(soon)"으로 표기되어 있고, 모델 관련 문의는 model@minimax.io로 받는다고 명시되어 있습니다.

[Hacker News에서 원문 읽기 →](https://github.com/MiniMax-AI/MiniMax-M4)

