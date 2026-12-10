---
title: "Meta's Universal Brain Model: one encoder for five brain devices, 113k hours"
sidebar_label: "Meta's Universal Brain Model: one encoder for five brain devices, 113k hours"
description: "facebookresearch의 Universal Brain은 EEG·MEG·iEEG·fMRI·fNIRS 다섯 장치용 단일 인코더로 **113k 시간**을 사전학습해 NeuralBench 74과제에서 모든 장치 최상위를 기록했고, 코드(MIT)와 가중치(CC BY‑NC 4.0)·예제가 공개됐다."
---

# Meta's Universal Brain Model: one encoder for five brain devices, 113k hours

> Hacker News · 2026-12-10 · AI·신경과학

---

facebookresearch가 공개한 'Universal Brain' 저장소는 **한 개의 인코더로 다섯 종류의 뇌 신호 장치(EEG, MEG, iEEG, fMRI, fNIRS)를 처리**하도록 설계된 통합 아키텍처와 사전학습 자원·도구를 담고 있습니다. 핵심은 서로 다른 장치의 시계열/볼륨 데이터를 공통 토큰 표현으로 읽어들여 74개 과제(NeuralBench)에 적응시키는 방식입니다.

## 무엇이 바뀌었나: 단일 인코더·대규모 사전학습

- 사전학습 데이터 규모는 **113k 시간**의 녹음으로, 마스킹된 뇌 신호 복원과 자극(텍스트·음성·이미지·비디오) 예측을 목표로 학습했습니다. 저장소의 벤치마크에서 **NeuralBench의 모든 장치에서 74개 과제 중 최상위를 기록**했다고 명시되어 있습니다. 모델 성능은 모델 크기와 계산량에 따라 확장됩니다.
- 공개된 모델 크기(체크포인트 v0.1 포함)는 xtiny/tiny/small/base(각각 1.6M/5.3M/21M/85M 파라미터, 입력 프로젝션 포함 시 46M/50M/66M/130M)이며, **large(308M/354M)** 모델은 추후 공개 예정입니다. 단, v0.1 체크포인트는 사전학습 스터디의 일부만으로 훈련되었다고 명시되어 있습니다.

## 입력·토큰화 규격과 실무적 영향

- 장치별 샘플링·전처리·토큰 길이가 명세되어 있어 실제 데이터 파이프라인에 바로 적용할 수 있습니다. 예: EEG/MEG/iEEG는 8초 창(토큰 길이 0.5초), fMRI와 fNIRS는 자극 후 16초 창(토큰 길이 2초). 샘플링·필터·스케일링 규격(EEG 200Hz, band-pass 0.1–75Hz 등)이 상세히 제시됩니다.
- 토큰에 포함되는 메타정보 예시는 채널의 3D 위치(MNI305, 미터 단위), 센서 방향·유형, 뇌영역(region)·타입 등입니다. fMRI는 91k fs_LR CIFTI 그레이오디네이트 표준 순서를 사용합니다. 이 명세는 서로 다른 연구·데이터셋을 통합해 사전처리 파이프라인을 표준화하는 데 유용합니다.

## 설치·실험 재현성

- pip install universal-brain으로 설치하면 Python 3.12 이상 환경에서 예제와 함께 허깅페이스 허브에서 가중치를 로그인 없이 내려받아 사용 가능합니다. 작은 모델로 CPU에서 몇 분 내 실행 가능한 노트북(EEG/MEG/IEEG/fNIRS/fMRI 예제)이 제공되어 초기 탐색과 프로토타이핑이 쉽습니다.
- 코드 라이선스는 MIT, 가중치는 CC BY‑NC 4.0(비상업적 사용)으로 배포됩니다. 구성 파일(universal_brain/configs/)은 공개된 체크포인트에 포함된 데이터셋 목록을 나열하며, launch.py는 Slurm을 이용한 대규모 실험 실행을 지원합니다. 환경변수로 NEURALSET_STUDY_FOLDER, UNIVERSAL_BRAIN_DIR, SLURM 관련 설정, W&amp;B 호스트 등을 제어합니다.

## 실무적 시사점

- 여러 장치 데이터를 하나의 인코더에 정규화해 입력하는 접근은 연구자·엔지니어가 멀티모달 뇌 데이터에서 공통 표현을 실험하고 전이학습을 평가하는 진입 장벽을 낮춥니다. 모델이 NeuralBench 전체에서 상위 성능을 보였다는 점은 통합 표현이 실용적 성능 이점을 줄 수 있음을 시사합니다(근거: 저장소 벤치마크 기술).
- 다만 공개된 체크포인트가 전체 사전학습 스터디의 일부로 훈련된 점과 large 모델이 미공개 상태라는 사실은, 대규모 성능·일반화 검증은 향후 업데이트가 필요함을 의미합니다.

## 개발자·연구자에게 필요한 실무 정보

- 예제 코드(저장소 포함)를 통해 load_processor/ load_encoder API로 전처리와 인코더 호출이 가능하며, 반환된 토큰을 평균해 선형 프로브 등의 다운스트림 실험을 바로 수행할 수 있습니다. 또한 데이터셋이 설치되지 않은 경우 해당 스터디는 스킵되며 NeuralBench의 테스트 데이터는 사전학습에서 제외됩니다.

제공된 자료는 모델 설계·입력 규격·학습 규모·라이선스·재현 도구를 포함해 실무 적용에 필요한 핵심 정보를 담고 있습니다. 대형 체크포인트와 업데이트된 가중치가 공개되면 추가 검증과 성능 비교가 가능한 수준입니다.

[Hacker News에서 원문 읽기 →](https://github.com/facebookresearch/universal-brain)

