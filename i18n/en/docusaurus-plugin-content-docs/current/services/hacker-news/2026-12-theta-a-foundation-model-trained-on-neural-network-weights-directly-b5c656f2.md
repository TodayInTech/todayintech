---
title: "Theta – A foundation model trained on neural network weights directly"
sidebar_label: "Theta – A foundation model trained on neural network weights directly"
description: "Weight Space Labs는 신경망 가중치를 직접 다루는 파운데이션 모델 'Theta'(3B 파라미터, 50,000개 모델로 사전학습)를 공개했다. 2× 압축·복원 실험에서 ResNet-50을 디코딩 후 10단계 잠재 정제로 ImageNet top-1 67.4%를 얻었고, 잠재공간 최적화는 가중치 공간의 Adam보다 최대 2.8× 빠른 학습을 보고합니다."
---

# Theta – A foundation model trained on neural network weights directly

> Hacker News · 2026-12-09 · AI/ML

---

Weight Space Labs는 신경망의 **가중치 자체를 데이터로 취급하는 파운데이션 모델 'Theta'**를 공개했다. 연구진은 Hugging Face 스냅샷(약 3.2M 모델)에서 safetensors 형식과 메타데이터 기준으로 선별한 **50,000개 공개 모델**을 학습 데이터로 사용했고, Theta-3B(3억이 아닌 30억 파라미터) 등 여러 크기의 cVAE 변형을 훈련했다.

## 가중치 토크나이제이션과 잠재표현
Theta는 각 모델의 파라미터를 행렬 형태로 재구성해 한 행을 최대 256개 값의 토큰으로 쪼갠다(결과적으로 모든 모델이 N × 256 시퀀스로 변환). 각 윈도우는 인코더에서 잠재 임베딩으로 바뀌며, 모델 단위로 평균(pool)한 **128차원 벡터**는 모델 서명(fingerprint)처럼 검색·클러스터링에 쓸 수 있다. 연구진은 토큰 크기 256이 계산-학습 측면의 절충으로 적절하다고 보고한다.

## 복원·정제·학습 가속 실험
Theta는 네트워크를 **2× 압축**한 뒤 다시 디코딩해 복원 성능을 평가한다. 예컨대 ResNet-50을 윈도우 단위로 인코딩·디코딩하면, **10단계의 잠재공간 정제(latent refinement)** 후 ImageNet top-1이 **67.4%**를 기록했다(원본 76.3%). 인코더 잠재는 바로 사용 가능한 시작점이며, 디코더가 미분 가능하므로 고정된 디코더를 통해 잠재를 Adam으로 미세조정해 복원 오류를 줄인다.

또 다른 실험에서는 잠재공간 자체에서 모델을 학습(가중치 대신 잠재에 대해 Adam 적용)해 초기화 w0에서 출발하는 방식으로, 소형 CNN에서 **동일한 정확도(66%)에 도달하는 데 가중치 공간의 Adam보다 2.8× 적은 단계**를 보고했다. 이는 Theta의 잠재공간이 학습 신호를 보다 압축해 전달할 수 있음을 시사한다.

## 설계 선택과 제약
Theta는 변분 오토인코더(vAE/cVAE)로 훈련되며 KL 항목이 잠재 공간의 '부드러움'을 넓혀 노이즈에 대한 복원 가능 구간을 키운다고 보고한다(예: KL 유무 비교에서 노이즈 수준 a에 따른 복원성 차이). 훈련은 약 **170B 토큰**으로 '무한 데이터'급(컬렉션 1회분 정도)을 사용해 각 윈도우를 거의 매번 새로운 데이터로 본다.

실험은 Theta-200M, Theta-1B, Theta-3B 등 여러 규모를 포함하고, 시각·언어·오디오 등 여러 도메인에서 기본 복원과 R² 평가를 제시하지만, 도메인별 포괄적 분석은 향후 과제로 남긴다.

## 공개와 활용 가능성
모델과 예제 코드는 Hugging Face와 GitHub에 공개되어 있어 재현과 후속 연구가 가능하다. 연구진은 Theta를 이용한 모델 생성(데이터셋에 맞춘 가중치 생성), 대형 모델의 즉석 증류·특화, 훈련 과정의 nowcasting·가속화, 허브 상 모델의 지문화(fingerprinting) 등 응용 가능성을 제시했다.

이상은 Weight Space Labs의 블로그·실험 결과를 근거로 정리한 내용이며, 각 수치(파라미터 수, 모델 수, 복원 정확도, 속도 향상 등)는 원문 실험 결과를 그대로 인용했습니다.

[Hacker News에서 원문 읽기 →](https://weightspacelabs.ai/theta/)

