---
title: "Prelude 9B open European model"
sidebar_label: "Prelude 9B open European model"
description: "OpenEuroLLM이 **Prelude 9B** 베이스 모델과 사전/사후 애닐링 체크포인트, 학습 데이터·코드·로그·평가 결과를 Apache 2.0으로 공개했다. 1,024 GPUs로 약 **10조 토큰**을 학습했고, 4K에서 **256k 토큰**까지 컨텍스트를 확장했다."
---

# Prelude 9B open European model

> Hacker News · 2026-12-03 · AI 모델

---

OpenEuroLLM은 **Prelude 9B**를 첫 공식 공개 모델로 발표했다. 이 릴리스는 베이스 모델과 **pre-anneal / post-anneal 체크포인트**, 중간체크포인트, 학습 데이터, 학습 구성·코드, W&amp;B 학습 로그 및 평가 결과 등을 **Apache 2.0** 라이선스로 전부 공개한다고 밝혔다. 모델은 연구용 기초(base)로 제공되며, 향후 지시어 튜닝(post-trained / instruct) 버전도 곧 공개될 예정이라고 명시되어 있다.

## 아키텍처와 학습 규모

OpenEuroLLM은 Prelude가 Qwen 3 계열을 밀접하게 따르는 구조라고 설명했다: **36 layers**, dense decoder-only, untied embeddings, RoPE, WSD 등 구체적 설계 요소가 포함된다. 학습은 유럽 슈퍼컴퓨터 레오나르도(CINECA)에서 **1,024 GPUs**로 수행됐으며, 전체 학습 코퍼스 규모는 약 **10조 토큰**으로 보고됐다. 토크나이저는 유럽어 중심으로 직접 학습한 **256k SentencePiece BPE**를 사용하고(128k 변형도 제공), 초기 컨텍스트 길이 **4K**에서 **256k 토큰**을 지원하도록 확장했다고 밝혔다.

## 데이터 구성과 평가

학습 데이터는 35개 언어를 포함하는 유럽 성향의 혼합으로 제시되며, 상위 믹스는 **80% 영어·수학·코드**, 나머지 20%는 기타 언어에 분포한다고 명시한다. 공개된 평가 결과에서 Prelude는 Belebele, Global MMLU, INCLUDE, MultiBLiMP, xHellaSwag 등을 포함한 다국어 벤치마크에서 오픈 모델 가운데 지속적으로 강한 성능을 보였고, 비오염(decontaminated) 영어 벤치마크에서도 유사 규모의 다른 완전 공개 모델과 대체로 경쟁력이 있다고 보고되었다. 또한 독일어, 노르웨이어, 핀란드어에 대한 심층 평가도 함께 제공된다.

## 배포 범위와 사용성

공개 패키지는 모델(예: prelude-base, prelude-pre-anneal, prelude-post-anneal, prelude-instruct(WIP)), 코드(oellm-autoexp), W&amp;B 프로젝트(9B run), 학습 데이터 카탈로그·수집·패커, 평가 대시보드 및 스코어 등을 포함한다. 기술적 호환성으로는 transformers, vLLM, SGLang에서 즉시 사용 가능하다고 안내하고 있다.

## 제한사항 및 권고

공개문서는 Prelude가 **지시어 튜닝·정렬·안전 필터링을 거치지 않은 베이스 모델**임을 분명히 한다. 따라서 본 모델은 다음-토큰 예측기이며 거절 동작이나 대화형 능력이 없고, 실시간 접근 또는 툴 사용 기능이 없다. 지식 컷오프는 **2025년 말**로 표기되어 있으며, 고위험 상황에서의 직접 사용은 권장되지 않는다. OpenEuroLLM은 후속으로 'post-trained' 버전을 몇 주 내에 공개할 예정이라고 덧붙였다.

## 실무적 의미

공개 범위가 넓다는 점(모델·체크포인트·학습 데이터·코드·로그·평가)은 재현성과 파생 연구에 중요한 자산이다. **1,024 GPUs·약 10조 토큰** 규모의 학습과 **256k 토큰** 컨텍스트 확장은 장문 문서 처리, 수식·코드 포함 입력, 언어별 미세조정 연구 등에서 실험 가능한 기회를 확장한다는 점에서 의미가 있다. 다만 문서에 명시된 것처럼 본 모델은 안전 조정과 지시어 튜닝이 되어 있지 않아, 대화형 서비스나 고위험 적용 전에 별도 정렬·안전화 작업이 필요하다.

OpenEuroLLM은 이 프로젝트가 유럽 디지털 프로그램(Grant Agreement No **101195233**)의 공동 자금 지원을 받았다고 밝혔다.

[Hacker News에서 원문 읽기 →](https://openeurollm.eu/blog/prelude-announcement)

