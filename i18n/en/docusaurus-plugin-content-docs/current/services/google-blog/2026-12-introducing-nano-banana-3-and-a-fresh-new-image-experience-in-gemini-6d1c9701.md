---
title: "Introducing Nano Banana 3 and a fresh new image experience in Gemini"
sidebar_label: "Introducing Nano Banana 3 and a fresh new image experience in Gemini"
description: "Google은 Gemini에 새 이미지 환경과 이미지 모델 'Nano Banana 3'를 발표했다. 객체 단위 편집·투명 배경·스타일 저장·최대 4장(유료 최대 10장) 동시 생성 등 정밀 편집과 워크플로우 개선이 핵심이다."
---

# Introducing Nano Banana 3 and a fresh new image experience in Gemini

> Google Blog · 2026-12-08 · AI 이미지/생성형 AI

---

**Nano Banana 3와 재설계된 이미지 경험 — Gemini에서의 편집 흐름 변화**

Google은 Gemini에 새 이미지 모델 **Nano Banana 3**와 재설계된 이미지 경험을 도입했다. 블로그 설명에 따르면 Nano Banana 3은 이미지에 대한 이해도, 반복적(iterative) 창작 제어, 객체 수준 편집, 투명 배경 출력, 그리고 전반적인 출력 품질 향상에 초점을 맞춘 모델이다.

## 객체 단위 편집과 정밀 제어

Gemini 편집기는 캔버스 내 개별 객체를 식별해 선택·편집할 수 있다. 이는 전체 이미지를 다시 생성하지 않고 특정 요소(예: 인물, 소품, 텍스트 블록)를 독립적으로 조정할 수 있게 해 실무에서 '부분적 수정'이 필요한 작업 시간을 줄여준다. 블로그는 이 기능을 통해 사용자가 세부 요소를 보존하며 나머지 비전을 유지할 수 있다고 설명한다.

## 스타일 저장·재사용과 대량 비교 생성

사용자는 레퍼런스 이미지 몇 장을 업로드하거나 색상·폰트 같은 선호 요소를 저장해 **사용자 맞춤 스타일(@stylename)** 을 만들 수 있다. 해당 스타일은 @태그로 호출해 다양한 이미지 생성·편집에 일관되게 적용할 수 있으며, 스타일 공유도 지원된다. 또한 기본 생성은 한 번에 최대 **4장**, **Google AI Pro·Ultra** 구독자는 최대 **10장**을 동시에 만들어 레이아웃·구도·창작 방향을 빠르게 비교할 수 있다.

## 투명 배경과 디자인 자산 생산

Nano Banana 3은 투명 배경 이미지를 기본으로 생성할 수 있어 스티커·아이콘·디자인 자산 제작에 바로 활용 가능하다. 블로그는 이 기능을 ‘out of the box’ 지원한다고 명시한다.

## 출력 검증: SynthID와 C2PA

Gemini에서 생성·편집된 모든 이미지는 눈에 띄지 않는 **SynthID 워터마크**와 **C2PA Content Credentials**가 함께 포함되어 제공된다. Google은 이를 통해 이미지가 어떻게 만들어졌는지 확인할 수 있다고 밝혔다.

## 접근성과 배포

모든 Gemini 사용자(만 18세 이상)는 Nano Banana 3에 접근할 수 있으며, 이용 한도는 구독 유형에 따라 달라진다. 블로그는 이 새 이미지 경험이 ‘오늘부터 Gemini에 배포(rolling out)’된다고 설명한다.

## 실무적 의미(분석)

소스 근거 범위 내에서 확인되는 핵심 변화는 '정밀 편집'(객체 수준 조작)과 '작업 재사용성'(스타일 저장·호출), 그리고 대량 비교 생성 지원이다. 이 조합은 소셜 콘텐츠·마케팅 자산·간단한 디자인 작업에서 재생산성과 반복 수정 비용을 낮출 가능성이 높다. 투명 배경 출력과 즉시 사용 가능한 디자인 자산 기능은 별도 추출·후처리 단계가 줄어드는 점에서 실무 적용성을 높인다. SynthID와 C2PA의 포함은 생성 이미지의 출처·제작 방식 검증을 용이하게 해, 내부 워크플로우에서 메타데이터 기반의 책임 추적성을 지원한다.

근거는 Google 블로그 문서(공식 발표) 하나로 제한되므로 내부 기술 세부 구현(아키텍처, 학습 데이터, 지연시간, 품질 수치 등)은 공개되지 않았다. 제공된 정보 안에서 핵심 변화와 바로 적용 가능한 작업흐름 개선만을 중심으로 정리했다.

[Google Blog에서 원문 읽기 →](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)

