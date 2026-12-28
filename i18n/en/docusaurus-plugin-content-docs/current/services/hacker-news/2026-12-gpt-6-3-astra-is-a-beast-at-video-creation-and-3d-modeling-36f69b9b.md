---
title: "GPT-6.3 Astra is a beast at video creation and 3D modeling"
sidebar_label: "GPT-6.3 Astra is a beast at video creation and 3D modeling"
description: "Simon Willison이 GPT-6.3 Astra Ultra로 정지 이미지와 생성 코드를 조합해 30초 애니메이션을 만들었다. Blender를 이용한 3D 실험에서는 정지 화면과 달리 움직임에 한계도 드러났다."
---

# GPT-6.3 Astra is a beast at video creation and 3D modeling

> Hacker News · 2026-12-15 · AI

---

Simon Willison이 OpenAI의 GPT-6.3 Astra Ultra를 시험한 결과, 모델은 별도의 영상 생성 모델 대신 **정지 이미지와 직접 작성한 코드를 조합해** 30초짜리 애니메이션을 만들었다. Blender를 활용한 3D 영상과 게임 그래픽 개선도 시도했지만, 결과물의 완성도에는 작업별로 차이가 있었다.

## 이미지 여섯 장을 움직이는 코드로

Willison은 ChatGPT iOS 앱의 새 Work 세션에서 가능한 한 전형적인 ‘AI 슬롭’ 영상을 만들어 달라고 요청했다. Astra는 먼저 `image_gen`으로 세 개의 패널로 구성된 이미지 여섯 장을 생성한 뒤, 이를 움직이기 위한 맞춤형 C++ 애니메이션 엔진을 작성했다고 설명했다. 사용된 이미지 모델의 정확한 버전은 도구에 표시되지 않았다.

공개된 빌드 스크립트에는 C++ 1,635줄, Python 660줄, JavaScript 158줄이 포함됐다. C++ 코드는 눈물을 유체처럼 표현하고, 동전과 지폐를 생성하며, 펠리컨 이미지의 다리 부분을 추출해 변형하는 식으로 장면을 구성했다. 영상 내 자막은 Node 스크립트로 렌더링했다.

모델이 제작 과정을 설명하기 위해 만든 별도의 영상에도 여러 도구가 쓰였다. 내레이션에는 CMU Flite 음성 합성 엔진을, 음악에는 FluidSynth와 TimGM6mb.sf2 음원을 Python의 `ctypes`로 연결했다. 이 사례는 하나의 영상 모델이 연속 프레임을 생성한 결과라기보다, **모델이 이미지·코드·기존 오디오 도구를 조합한 제작 과정**으로 보는 편이 정확하다.

결과에 영향을 준 개인화 요소도 있었다. 영상에 자전거를 타는 펠리컨이 등장한 이유를 확인하자, Willison은 ChatGPT의 메모리 기능이 과거 대화의 관련 정보를 요청 없이 주입한 것을 발견했다고 밝혔다. 같은 프롬프트라도 대화에 적용된 개인 맥락이 결과에 영향을 줄 수 있는 사례다.

## Blender의 인상적인 첫 프레임과 어색한 동작

Willison은 Codex에서 온라인 참고 이미지를 찾아 Blender로 사실적인 카카포 앵무새 영상을 만들도록 요청했다. 첫 프레임의 깃털 표현은 인상적이었지만, 재생하자 얼굴 움직임이 몸과 자연스럽게 연결되지 않았다고 평가했다. 생성된 Blender 파일은 130MB였고, 촬영 화면에 보이는 부위만 모델링돼 있었다. 정지 화면의 품질만으로 애니메이션 전체나 화면 밖 모델의 완성도를 판단하기는 어려운 셈이다.

기존 Battle Drones 게임을 개선하는 실험에서는 개별 Goliath를 조종하는 아케이드 모드와 탱크의 궤적 등 그래픽 변경이 추가됐다. Willison은 당시 해당 작업 브랜치를 메인에 병합하지는 않았다고 밝혔다.

[Hacker News에서 원문 읽기 →](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)

