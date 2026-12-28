---
title: "How GitHub Copilot Fusion can save energy on coding agent tasks"
sidebar_label: "How GitHub Copilot Fusion can save energy on coding agent tasks"
description: "GitHub는 Terminal-Bench 4.1에서 Copilot Fusion Max가 당시 차순위인 Claude Code·Opus 5.5 Max보다 시도당 에너지를 41% 적게 사용한 것으로 추정했다. 직접 측정이 아닌 토큰 사용량 기반 추정치이며, 더 적은 전력을 쓴 오픈 웨이트 모델도 있었다."
---

# How GitHub Copilot Fusion can save energy on coding agent tasks

> GitHub Blog · 2026-12-15 · AI

---

GitHub와 Microsoft AI for Good Lab의 분석에 따르면, Copilot Fusion Max는 Terminal-Bench 4.1에서 당시 차순위였던 Claude Code와 Opus 5.5 Max 조합보다 **시도당 에너지를 41% 적게 사용한 것으로 추정**됐습니다. 비용도 시도당 58% 낮았습니다. 다만 전력량은 실제 서버 계측값이 아니라 토큰 사용량과 모델별 에너지 가정을 바탕으로 계산한 수치입니다.

2026년 11월 19일 리더보드 기준으로 각 설정은 동일한 66개 작업을 다섯 차례씩 수행했습니다. Fusion Max는 330회 중 235회에 성공해 성공률 71.2%를 기록했고, 실패를 포함한 시도당 평균 비용은 6.02달러, 추정 에너지는 471Wh였습니다. 비교 대상은 217회 성공, 성공률 65.8%, 시도당 14.30달러와 800Wh로 집계됐습니다.

## 작업을 나눠 맡긴 모델과 토큰 사용량

Copilot Fusion은 긴 코딩 작업에서 항상 같은 모델을 쓰는 대신 호출할 모델과 시점을 조정합니다. 예를 들어 효율적인 모델이 초안을 만들고 다른 모델이 이를 검토한 뒤, 필요하면 더 강력한 모델에 다시 요청하는 캐스케이드 방식을 쓸 수 있습니다. GitHub는 검토에 쓰인 호출도 에너지 추정에 포함했다고 설명했습니다.

분석 대상 37,447건의 요청에서 저비용 모델은 Fusion Max가 생성한 출력의 약 3분의 2를 담당했습니다. GitHub의 계산에서는 차순위 모델 대비 추정 에너지 절감분의 약 3분의 2가 이러한 모델 조합에서, 나머지는 입력·캐시·출력 토큰 사용량 차이에서 나왔습니다.

Fusion Max의 시도당 전체 토큰 수는 비교 대상보다 56% 적었지만, 출력 토큰은 3% 적은 수준이었습니다. 차이의 대부분은 에이전트가 읽은 입력 토큰에서 발생했습니다. 다만 캐시된 입력은 재사용된 처리 결과의 이점을 얻기 때문에 일반적으로 새 입력보다 처리 에너지가 적습니다. 따라서 토큰 수나 비용만으로 전력 차이를 그대로 판단하기는 어렵습니다.

## 더 낮은 전력과 성공률 사이의 선택

오픈 웨이트 모델 중 최고 점수인 Claude Code와 Kimi K3.1 Pro 조합은 330회 중 197회에 성공했습니다. 성공률은 59.7%, 시도당 비용은 3.29달러, 추정 에너지는 258Wh였습니다. Fusion Max보다 성공률은 낮지만 비용과 추정 전력도 낮았던 셈입니다. GitHub는 이 조합의 출력이 더 짧았다는 점도 낮은 에너지 사용을 설명하는 요인으로 꼽았습니다.

## 전력 추정치의 조건

연구진은 출력·새 입력·캐시 입력 토큰에 서로 다른 에너지 가중치를 적용하고 데이터센터와 냉각에 따른 전력도 반영했습니다. 폐쇄형 모델의 전력은 성능 등이 비슷한 오픈 웨이트 모델을 기준으로 추정했습니다. Fusion Max의 모델별 사용 로그에는 컨텍스트 요약 호출이 포함됐지만, 다른 설정은 공개된 토큰 합계를 사용해 요약 호출의 포함 범위가 다를 수 있습니다.

가정의 불확실성을 반영한 Fusion Max의 추정 범위는 시도당 428~516Wh였습니다. 차순위 값을 800Wh로 고정했을 때 절감 폭은 36~46%입니다. 하드웨어와 동시 처리 수준 등 실제 서비스 조건에 따라 결과는 이 범위를 벗어날 수 있으며, 전력 절감이 탄소 배출에 미치는 영향도 전력이 생산되는 장소와 시간에 따라 달라집니다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)

