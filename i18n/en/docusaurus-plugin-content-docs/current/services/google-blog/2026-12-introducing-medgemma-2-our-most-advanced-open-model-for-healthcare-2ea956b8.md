---
title: "Introducing MedGemma 2: our most advanced open model for healthcare"
sidebar_label: "Introducing MedGemma 2: our most advanced open model for healthcare"
description: "Google은 Gemma 4 기반의 의료용 오픈 모델 **MedGemma 2**를 공개했다. FHIR 연동·임상 점수 코드 생성·근거 인용 등 임상 워크플로 기능과 **26B(MoE, 추론 시 4B 활성화)**·**E4B(온디바이스)** 배포 옵션을 제공한다."
---

# Introducing MedGemma 2: our most advanced open model for healthcare

> Google Blog · 2026-12-03 · AI·헬스케어

---

Google이 Gemma 4를 기반으로 한 의료 특화 오픈 모델 **MedGemma 2**를 공개했다. 이번 버전은 단순 질의응답을 넘어 실제 임상 워크플로에서 쓸 수 있도록 설계된 네이티브 기능을 포함한다. 개발자는 환자 기록을 FHIR로 질의·추론하고, 기관 지침·문헌(PubMed 등)에서 출처 구절을 찾아 인용하며, **임상 점수 계산을 위한 코드 생성** 기능을 자체 보안 환경에서 실행해 점수를 평가할 수 있다. Google은 이 모든 기능이 **임상 감시(clinician oversight)**와 검증을 전제로 한다고 명시했다.

## 임상 워크플로 통합 메커니즘
MedGemma 2는 ‘더 많은 정보가 필요할 때 이를 인지하고 적절한 도구를 호출해 결과를 종합하는’ 기능을 내장했다는 점을 핵심 변경으로 제시한다. 구체적으로 FHIR 연동으로 전자의무기록(EHR) 데이터를 질의·참조할 수 있고, 문헌·내부 프로토콜 검색으로 응답 근거를 제시해 임상의가 답변을 검증할 수 있다. 또한 개발자가 생성한 코드를 자체 환경에서 실행해 임상 점수를 계산하도록 설계돼, 민감한 환자 데이터는 개발자·기관이 통제하는 환경에 머물게 된다.

## 모델 크기와 배포 옵션이 주는 실무적 의미
Google은 두 가지 주요 변형을 내놨다. **MedGemma 2 26B (MoE)**는 추론 시 **4B 파라미터만 활성화**해 서버나 로컬 호스팅에서 비용·속도 측면에서 유리하도록 설계됐다. 반면 **MedGemma 2 E4B**는 휴대폰·태블릿·노트북에서 완전 오프라인으로 동작할 수 있게 메모리 발자국을 낮춰 온디바이스 배포에 최적화됐다. 이 구조는 환자 데이터가 머무는 지점에서 모델을 실행해 개인정보 제어를 쉽게 하려는 의도로 해석될 수 있다(원문은 개발자가 통제권을 유지한다고 명시).

## 현장 적용 사례와 배포 경로
Google은 2025년 출시된 초기 MedGemma가 1,000개 이상의 특화 파생 모델과 **10 million** 다운로드를 기록했다고 밝혔다(연구는 Nature Medicine에 게재). 실제 적용 사례로 탄자니아의 Jacaranda Health는 현지 언어 기반 모성 건강 플랫폼에 미세조정해 SMS 기반 상호작용을 구현했고, 인도 AIIMS는 외래 선별·피부과 스크리닝용 응용을 개발 중이다. 배포는 Hugging Face, LiteRT-LM, llama.cpp, Ollama, Unsloth, MLX 등 여러 생태계와 제3자 플랫폼에서 가능하며, Google Cloud 고객은 Gemini 플랫폼을 통해 배포할 수 있다. E4B의 온디바이스 실험용 체크포인트는 Hugging Face의 LiteRT-LM을 통해 제공된다.

## 기술적·실무적 함의(근거 기반 해석)
MedGemma 2는 임상 환경 특유의 데이터 분산성·규정·로컬화 문제를 해결하려는 방향으로 설계되었다는 점이 중요한 변화다. **FHIR 지원과 코드 생성**은 전자의무기록과의 통합·검증 가능한 점수 계산을 현실화해, 개발자가 각 기관의 프로세스·지침에 맞춰 도구를 구축할 수 있게 한다. **MoE와 E4B의 배포 분화**는 중앙 서버 기반 처리와 현장(온디바이스) 처리를 선택하게 해 데이터 거버넌스와 지연(latency) 요구를 동시에 다룰 수 있도록 한다. 다만 Google은 임상 감시와 검증을 강조하고 있어, 실제 임상 사용에서는 기관별 검증·검토 과정이 필요하다는 점이 원문 근거에 명시되어 있다.

더 자세한 기술적 세부사항은 Google의 동시 발표와 연구 게시물을 통해 확인할 수 있다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)

