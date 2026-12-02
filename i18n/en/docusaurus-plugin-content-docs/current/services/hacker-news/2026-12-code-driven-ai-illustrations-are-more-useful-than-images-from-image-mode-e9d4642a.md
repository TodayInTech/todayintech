---
title: "Code-driven AI illustrations are more useful than images from image models"
sidebar_label: "Code-driven AI illustrations are more useful than images from image models"
description: "Simon Willison은 2026년 하반기 공개된 최첨단 LLM들이 SVG·Blender 스크립트·HTML/CSS 등 코드를 생성해 이미지 요소를 직접 제어함으로써 포스터·다이어그램·게임 에셋 등에서 전통 이미지 모델보다 편집·재사용 측면에서 실무적 우위를 갖게 됐다고 분석했다."
---

# Code-driven AI illustrations are more useful than images from image models

> Hacker News · 2026-12-02 · AI / 생성형미디어

---

**코드로 그리는 이미지가 실무에서 더 쓸모있다**

Simon Willison은 28일자 글에서 2026년 하반기 등장한 최신 텍스트 출력 LLM들이 단순한 비트맵 생성보다 **코드 기반 이미지 생성(예: SVG, Blender 스크립트, HTML/CSS, WebGPU 셰이더, PDF 출력)**에 강점을 보여 디자인·편집·재사용 측면에서 실무적 이점을 제공한다고 분석했다.

## 코드 기반 이미지: 무엇이 달라졌나

저자는 Gemini 4 Neon을 AI Studio에서 테스트해 SVG 포스터를 생성한 과정을 예로 든다. 모델이 생성한 출력은 텍스트·그래픽 요소를 벡터·코드 형태로 제공하므로 Inkscape·Illustrator로 바로 열어 편집할 수 있고, 모델 또는 사용자가 코드만 수정해 요소를 세밀하게 조정할 수 있다. AI Studio는 SVG를 자체적으로 렌더링하지 못해 반복 과정에서 사람이 시각적 오류를 확인해야 했지만, 생성된 아웃풋 자체는 '편집 가능성'을 확보했다는 점이 핵심이다 (원문: AI Studio 세션 및 전사).

또한 작성자는 LLM이 코드를 실행할 수 있는 에이전트 환경에 연결되면 이미지 파일·HTML 캔버스·Blender 스크립트·WebGPU 셰이더 등 디스크에 쓸 수 있는 어떤 산출물이든 목표로 삼을 수 있다고 설명한다. Claude Opus 5.5, GPT-6 Astra, Gemini 4 Neon 같은 모델들이 게임 에셋(3D 모델·텍스처·스프라이트)을 코드로 생성할 수 있어 '비브(ride) 게임 개발' 확산에 기여했다고 지적한다.

## 전통적 이미지 모델과의 차이

전통적 이미지 생성 모델(Stable Diffusion, DALL·E, Midjourney, 그리고 LLM 기반 변형인 Nano Banana·ChatGPT Images)은 비트맵 직접 출력 방식이라 확대 시 글리치가 보이거나 텍스트 요소가 실제 폰트가 아닌 픽셀 형태로 출력되는 문제 등이 남는다. 이런 모델은 대화형 반복 편집에서 개선됐지만, 개별 요소(레이어·텍스트 객체)를 직접 제어할 수 없다는 한계가 있다. 반면 코드 기반 생성물은 요소 단위 제어와 거의 실수 없는 타이포그래피·정확한 레이어 조작을 가능하게 한다. 원문은 업데이트로 Ideogram 4.0의 'bounding-box layout control' 같은 구조화된 JSON 프롬프트 혁신도 언급한다.

## 실무적 의미

원문은 포스터·설명 다이어그램·UI 컴포넌트·게임 에셋처럼 '수정·재사용·정밀 제어'가 중요한 작업군에서 **코드 기반 이미지 생성이 더 유리**하다고 결론지었다. 또한 Anthropic(Claude)도 코드 기반 디자인 툴(Claude Design 등)을 통해 이러한 흐름을 좇고 있어 단일 이미지 모델만으로 충분하다는 전제는 약화되고 있다고 분석한다. 단, 사진 수준의 정밀한 포토리얼리스틱 작업에서는 전통적 이미지 모델이 여전히 쓰임새가 있다고 저자는 밝힌다.

## 독자 관점에서 확인할 점

원문 근거는 특정 모델·환경(예: Gemini 4 Neon + AI Studio)에서의 사례와 저자의 관찰을 바탕으로 하며, AI Studio의 SVG 렌더링 제약 등 도구별 차이가 언급되어 있다. 따라서 적용을 검토할 때는 출력 포맷(벡터 vs 비트맵), 편집 워크플로우(코드 편집 도구·디자인 툴 호환성), 그리고 사진급 품질 요구 여부를 기준으로 삼아야 한다는 점이 원문 근거와 맞닿아 있다.

(근거: Simon Willison, "Code-driven AI illustrations are more useful than images from dedicated image models", 28 Nov 2026)

[Hacker News에서 원문 읽기 →](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/)

