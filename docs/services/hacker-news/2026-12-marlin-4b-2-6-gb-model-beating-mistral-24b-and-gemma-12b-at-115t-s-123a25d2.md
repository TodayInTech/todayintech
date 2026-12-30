---
title: "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s"
sidebar_label: "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s"
description: "Simeron Technologies가 반복형 언어 모델의 중간 상태를 KV 메모리에 저장하는 Marlin과 공개 가중치 모델을 선보였습니다. Marlin-4B는 자체 평가에서 6개 시험 평균 66.0%를 기록했지만 Gemma 4 12B보다는 낮았습니다."
---

# Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s

> Hacker News · 2026-12-29 · AI 모델

---

Simeron Technologies가 반복형 언어 모델의 중간 상태를 별도 KV 메모리에 담는 PyTorch 라이브러리와 공개 가중치 모델 제품군 Marlin을 선보였습니다. Qwen3.5-4B를 바탕으로 학습한 Marlin-4B는 4비트 Q4_K_M 기준 2.6GB이며, 개발사 평가에서 6개 시험 평균 **66.0%**를 기록했습니다. Apple M4 Max에서의 생성 속도는 초당 114.9토큰으로 제시됐습니다.

## 중간 상태를 입력 임베딩과 KV 슬롯으로 연결

개발사는 반복형 언어 모델이 중간 은닉 상태를 같은 토큰 위치에 덮어쓰는 과정에서 해당 상태가 입력 임베딩 공간에서 벗어나는 문제를 지적합니다. Marlin은 먼저 중간 상태를 top-k 소프트 디코딩과 RMS 크기 보정으로 입력 임베딩에 대응시킵니다. 이어 생성된 잠재 슬롯을 문장 시작 토큰인 BOS 뒤의 전용 KV 메모리에 기록합니다. 이 방식에 추가되는 아키텍처 파라미터는 없다고 설명합니다.

공개된 실험에서는 이 메모리 방식의 효과도 따로 측정했습니다. 예를 들어 Ouro-1.4B의 미학습 2홉 연결 시험에서 기본 방식과 보조 기법을 사용한 결과는 0.0%, Marlin을 적용한 결과는 98.8%였습니다. 이는 특정 실험에서 여러 단계의 정보를 연결하는 능력을 비교한 결과이며, 일반적인 작업 전반에서 같은 개선 폭을 뜻하지는 않습니다.

## 성능 비교는 모델 크기와 평가 조건을 함께 봐야

Marlin-4B의 6개 시험 평균은 Devstral 2 24B의 65.1%, Gemma 4 E2B의 61.7%보다 높았습니다. 반면 **Gemma 4 12B의 78.0%와 Qwen3.5-9B의 68.8%보다는 낮았습니다.** 따라서 제시된 표는 Marlin-4B가 Gemma 4 12B를 능가한다는 주장을 뒷받침하지 않습니다. 더 큰 모델은 해당 표의 4비트 크기에서도 각각 7.5GB와 5.3GB로, 성능과 메모리 사용량을 함께 비교해야 합니다.

평가는 GPQA Diamond, MATH-500, HumanEval, MBPP, IFEval, LiveCodeBench v6에서 제로샷·그리디 방식으로 진행됐습니다. 온도는 0.0, 최대 출력은 2,048토큰으로 설정했고, 비교 모델에서는 사고 모드를 껐습니다. 개발사는 Marlin에 B=512 제한 슬롯을 적용했으며 원시 JSON 결과를 저장소에 공개했다고 밝혔습니다. MATH-500은 채점 방식에 따라 Marlin-4B 점수가 표의 71.8%와 별도로 82.8%로도 제시돼, 숫자를 비교할 때 채점 조건을 확인할 필요가 있습니다.

## 로컬 실행과 모델별 라이선스

Marlin-4B는 Ollama와 llama.cpp에서 실행하는 방법이 공개됐고 vLLM 예시도 제공됩니다. llama.cpp로 Qwen3.5 GGUF를 실행하려면 융합된 ssm_beta_alpha 텐서를 지원하는 **1.2.0 이상, 빌드 13368 이상**이 필요합니다. 공개된 llama.cpp 예시는 Flash Attention, 8비트 KV 캐시, 사고 예산 제한과 n-gram 추측 디코딩을 함께 사용합니다.

제품군에는 Qwen3.5-9B 기반 Marlin-9B와 NVIDIA Dory 2.0-4B 기반 Marlin-4B-Dory도 포함됩니다. 개발사는 Dory 변형을 외부 교사 없이 자기 증류했으며, K=2 고속 모드의 6개 시험 평균이 초기 모델의 51.8%에서 61.1%로 올랐다고 보고했습니다. Marlin 라이브러리와 4B·9B 모델은 Apache-2.0을, Dory 변형은 원본의 OpenMDW-1.1 라이선스를 따릅니다.

[Hacker News에서 원문 읽기 →](https://github.com/simeronAI/marlin)

