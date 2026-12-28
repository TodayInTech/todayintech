---
title: "Don't Pay Claude API Rates"
sidebar_label: "Don't Pay Claude API Rates"
description: "한 개발자가 Artificial Analysis의 Intelligence Index를 분석해 Claude API의 작업당 비용이 경쟁 모델보다 높다고 주장했습니다. 토큰 단가가 같아도 작업에 쓰는 토큰 수에 따라 실제 비용이 크게 달라질 수 있다는 분석입니다."
---

# Don't Pay Claude API Rates

> Hacker News · 2026-12-19 · AI

---

개발자 lukasschwab이 Anthropic의 Claude API를 벤치마크에 사용한 경험을 바탕으로, 모델 선택 시 토큰 단가보다 **작업당 비용과 성능을 함께 비교해야 한다**고 주장했습니다. 그는 자체 벤치마크에서 Claude의 비용 대비 결과가 경쟁력이 낮았다고 보고, Artificial Analysis의 Intelligence Index를 이용해 모델별 비용과 점수를 비교했습니다.

## 같은 토큰 단가, 다른 작업 비용

작성자는 여러 세부 벤치마크를 집계한 Intelligence Index의 평가 비용을 작업당 비용으로 표현하고, 원래 그래프의 로그 축을 선형 축으로 바꿔 비교했습니다. 로그 축은 저렴한 모델들을 같은 그래프에서 구분하기 쉽지만, 가격 차이가 의사결정자에게 직관적으로 보이지 않을 수 있다는 설명입니다.

그의 분석에서는 작업당 예산이 $0.25~$25.00인 구간에서 OpenAI 모델들이 비용 대비 가장 높은 지수 점수를 제공했습니다. 그보다 높은 가격대에서는 Claude Fable 5.2가 GPT-6.3 Astra보다 지수 점수는 0.74점 높았지만, 작업 비용은 **4.3배**였습니다.

작성자는 두 모델의 토큰 단가가 입력 100만 개당 $40, 출력 100만 개당 $8로 같다고 설명했습니다. 그럼에도 같은 작업을 수행하는 데 사용하는 토큰 수가 달라 작업당 비용에 차이가 났다는 분석입니다. 따라서 단가표만 비교하면 실제 워크로드의 비용 차이를 놓칠 수 있습니다.

## 지수 선택에 따라 달라지는 비교

이 결과는 해당 지수와 평가 작업을 기준으로 한 분석이지, 모든 업무에서 Claude의 비용 대비 성능이 낮다는 증명은 아닙니다. 작성자도 벤치마크의 한계를 인정하며, 다른 지수인 Vals Index에서는 Claude의 순위가 더 경쟁력 있다고 밝혔습니다. 모델과 가격도 바뀔 수 있으므로, 실제 선택에는 사용하려는 작업에서의 성능과 비용을 별도로 비교할 필요가 있습니다.

[Hacker News에서 원문 읽기 →](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)

