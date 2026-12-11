---
title: "Reconstructing molecular structures with AI"
sidebar_label: "Reconstructing molecular structures with AI"
description: "OpenAI와 Ligo가 만든 CryoAnalysisBench에서 GPT‑6.2 Astra는 원시 cryo-EM 영화로부터 밀도 지도 재구성과 단백질 원자 모델 구축을 수행해 일부 표준 표본에서 전문가와 동등한 성능(예: apoferritin 1.50 Å, β‑galactosidase 1.76 Å)을 보였습니다. Astra는 자체 GPU 네이티브 처리 코드를 작성해 몇몇 데이터셋을 몇 시간 내에 처리했고, 100개 과업 벤치에서 광범위한 복합체를 평가했습니다."
---

# Reconstructing molecular structures with AI

> OpenAI Blog · 2026-12-10 · Research

---

**CryoAnalysisBench와 GPT‑6.2 Astra의 핵심 변화**
OpenAI와 Ligo Biosciences가 공동으로 구성한 **CryoAnalysisBench**는 GPT‑6.2 Astra가 원시 cryo‑EM 데이터로부터 밀도 지도(map)를 재구성하고 단백질 서열을 기반으로 원자 모델을 구축하는 역량을 체계적으로 평가합니다. 벤치는 지도 재구성, 모델 빌딩, 국소 해상도 개선, 원시 영화(raw movies)부터 원자 모델까지의 엔드투엔드 워크플로를 포함한 **100개의 과업**으로 구성되며, 40 kDa에서 3.4 MDa(전체 아데노바이러스 포함)에 이르는 매우 다양한 분자 복합체와 모든 점군 대칭을 포괄합니다.

## Astra의 처리 방식과 실행 환경
Astra는 격리된 컨테이너(인터넷 접근 없음)에서, 주어진 지시·데이터·과학용 도구 세트를 사용해 자율 수행했습니다. 특기할 점은 **RELION 또는 Coot 같은 기존 전문 소프트웨어에 의존하지 않은 실행 경로**입니다. Astra는 중간 결과를 바탕으로 입자 선택, 대칭 적용, 정제(refinement) 등의 결정을 내리고, 필요한 경우 자체적으로 GPU‑네이티브의 모션 보정·분류·재구성 소프트웨어를 작성하여 수천 편의 원시 영상을 처리했습니다. 이런 경우 일부 데이터셋은 **몇 시간 내**에 분석을 끝냈고, 전문 도구 접근이 없을 때 평균적으로 처리 시간이 **절반**가량 단축되기도 했습니다.

## 성능 수치와 품질 지표
OpenAI가 제시한 대표 결과는 다음과 같습니다. Astra의 수정된 half‑map 해상도는 표준 표본에서 전문가 제출값과 **0.1 Å 이내**로 근접했습니다: **apoferritin 1.50 Å, β‑galactosidase 1.76 Å, 20S proteasome 2.03 Å**. 더 어려운 표적도 일부 성공하여 **150 kDa influenza hemagglutinin trimer 3.17 Å, 110 kDa nitrite reductase 3.09 Å**를 기록했습니다.

원자 모델링 측면에서는 Astra가 백본 트레이싱과 잔기 배치에 일관되게 강한 모습을 보였습니다. **전체 복합체의 80% 이상**에서 백본이 기탁 구조와 밀접하게 일치했고(측정 기준: **Cα lDDT ≥ 0.85**), huntingtin–HAP40 및 SPT–ORM1 같은 경우에는 전문가 제출 구조보다 충돌(steric clashes)이 적고 MolProbity 점수가 더 우수했습니다.

## 성능 한계와 개선 필요 지점
보고서는 Astra가 주로 **쉬운 복합체**에서 전문가 수준 성능을 보였다고 명시합니다. 일부 실패 사례에서는 초기 결정(예: 입자 선택)의 잘못이 이후 전체 분석을 저해했으며, 중간 결과를 재평가하고 초기 결정을 되돌리는 능력이 **신뢰성 향상에 중요하다**고 지적합니다.

## 기술적·실무적 의미
이 결과는 두 가지 실무적 암시를 제공합니다. 첫째, 고성능 언어·에이전트 모델이 **원시 과학 데이터에 대해 직접 추론하고 자체 도구를 생성해 처리할 수 있음**을 보여주며, 이는 처리 파이프라인 자동화와 인력 부담 경감 가능성을 시사합니다. 둘째, Astra가 자체적으로 GPU‑가속 처리 코드를 작성해 일부 과업을 전문가보다 빠르게 끝냈다는 점은 데이터 처리 병목을 줄여 더 많은 실험 데이터를 구조 지식으로 전환할 수 있는 잠재력을 뜻합니다. 다만, 이러한 해석은 결과 문서에 제시된 수치와 관찰을 바탕으로 한 해석이며, Astra의 신뢰성과 범용성은 복합체 난이도에 따라 달라집니다.

Astra와 CryoAnalysisBench는 cryo‑EM 처리 자동화 연구에서 의미 있는 전진을 보여줍니다. 향후에는 에이전트가 중간 결정 재검토와 실패 회복 전략을 더 잘 수행하도록 개선하는 작업이 실용성 확대의 핵심 과제가 될 것입니다.

[OpenAI Blog에서 원문 읽기 →](https://openai.com/index/reconstructing-molecular-structures-with-ai)

