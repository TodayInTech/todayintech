---
title: "Advancing the Model Hardware Standard with Arm"
sidebar_label: "Advancing the Model Hardware Standard with Arm"
description: "Anthropic이 Arm, HHMI Janelia와 함께 AI 에이전트의 물리 장비 제어 규격인 MHS를 센서와 로봇 등으로 확대하고 있다. 네트워크상 다수 장비 제어와 저전력 기기 지원을 추진하며 표준의 오픈소스화도 준비 중이다."
---

# Advancing the Model Hardware Standard with Arm

> Anthropic Blog · 2026-12-16 · AI

---

Anthropic이 Arm, HHMI Janelia Research Campus와 함께 AI 에이전트가 센서부터 로봇까지 다양한 물리 장비를 제어할 수 있도록 **Model Hardware Standard(MHS)**를 확장하고 있습니다. 현재 연구 프리뷰 단계인 MHS는 장비별 안전 한계를 설정하면서 여러 장치를 단일 인터페이스로 제어하도록 설계된 규격입니다.

## 단일 장치에서 네트워크 장비군으로

Anthropic에 따르면 MHS 공동 개발에 참여한 Arm은 네트워크 기능을 구축해 권한이 있는 에이전트가 네트워크상 여러 장치를 찾아 작동할 수 있도록 지원했습니다. 공장에서는 서로 다른 제조사의 로봇과 카메라를 한 에이전트가 조율하는 식의 활용을 예로 들었습니다.

메모리와 전력이 제한된 장치도 대상입니다. Anthropic은 MHS가 온도 센서 내부 칩에서 실행되면 별도 중계 컴퓨터 없이 에이전트가 측정값을 읽을 수 있다고 설명했습니다. 장비 한 대를 연결하는 데 그치지 않고 네트워크 장비군과 소형 센서까지 같은 규격의 적용 범위를 넓히려는 접근입니다.

## 칩·로봇·클라우드 지원은 단계별로 추진

파트너들의 적용 단계는 서로 다릅니다. Infineon은 자사 칩의 MHS 호환성을 확보하고 있으며, NXP Semiconductors는 장치 제조사에 제공하는 AI 소프트웨어에 이 규격을 통합하는 방안을 검토 중입니다.

협동 로봇 제조사 Universal Robots는 각 로봇의 안전 한계를 유지하면서 AI 에이전트가 로봇을 프로그래밍하도록 MHS를 사용했습니다. 고객이 로봇을 운용하는 소프트웨어에도 MHS를 제공하는 것을 목표로 하고 있습니다.

AWS는 오픈소스 에이전트 구축 도구인 Strands Agents에 MHS 지원을 추가하고 있습니다. Oracle은 자사 클라우드에서 실행되는 에이전트가 데이터센터와 자동화 실험실의 로봇을 조율하는 데 MHS를 활용할 방안을 탐색하고 있습니다.

Anthropic은 연구 프리뷰 기간에 파트너와 MHS를 시험·개선하고 있으며, Arm 및 HHMI Janelia와 함께 표준의 **오픈소스화**를 준비 중이라고 밝혔습니다. 공개 시점은 제시하지 않았습니다.

[Anthropic Blog에서 원문 읽기 →](https://www.anthropic.com/news/model-hardware-standard-arm)

