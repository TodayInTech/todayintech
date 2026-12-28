---
title: "The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra"
sidebar_label: "The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra"
description: "OpenAI가 금융 전문 서비스에 GPT-6.3 Astra와 개선된 금융 문서 검색, 기업 스크리닝 도구를 도입했다. LSEG 시장 전망치와 Grata 비상장사 데이터도 추가하고 Office 연동과 기업 관리 기능을 확대했다."
---

# The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra

> OpenAI Blog · 2026-12-22 · AI

---

OpenAI가 ChatGPT for Financial Services에 GPT-6.3 Astra를 적용하고 금융 문서 검색과 기업 선별 기능을 확대했습니다. 기업 실적을 확인하는 데서 나아가 공시와 실적 발표 자료에 흩어진 정보를 연결하고, 투자 기준에 맞는 기업을 찾아 후속 분석까지 이어가도록 한 업데이트입니다.

## 공시를 미리 처리하는 금융 검색 인덱스

OpenAI는 ChatGPT 웹 검색과 같은 인프라를 쓰는 새 금융 검색 인덱스를 구축했습니다. 사용자가 검색하기 전에 모델이 금융 문서를 처리하고 요약하는 데 더 많은 시간을 들여, 긴 공시 문서나 주석에 묻힌 정보를 찾기 쉽게 한다는 설명입니다. GPT-6.3 Astra도 실제 금융 거래에서 가져온 과제를 통해 여러 문서의 정보를 검색하고 대조하도록 훈련됐습니다.

이 방식은 예를 들어 연차보고서의 차입금 만기 정보를 이후 분기보고서 주석의 차환 내용과 함께 살펴봐야 할 때 의미가 있습니다. 문서 한 곳의 수치만 읽는 대신 시점이 다른 공시를 연결해 기업의 단기 차환 필요성을 더 정확히 파악할 수 있다는 것입니다.

OpenAI에 따르면 외부 벤치마크인 FrontierFinance와 Vals AI의 Finance Agent v2.1에서 새 인덱스를 적용한 GPT-6.3 Astra는 기존 인덱스를 썼을 때보다 테스트한 추론 노력 수준 다섯 단계 모두에서 높은 점수를 받았습니다. 구체적인 점수는 공개된 내용에 포함되지 않았습니다.

금융 추론 능력을 평가한 **내부 투자은행 업무 56개 과제**에서는 GPT-6.3 Astra가 평균 50.9%, Claude Fable 5.2가 46.8%를 기록했으며, 과제당 비용은 전자가 약 70% 낮았다고 OpenAI는 밝혔습니다. 각 모델에 과제 수행에 필요한 정보를 모두 제공한 평가이므로, 이 수치는 금융 정보 검색을 포함한 전체 업무 성과와는 구분해서 볼 필요가 있습니다.

## 기업 선별에서 Office 작업까지

새 Company Screeners는 투자 조건에 맞는 기업 목록을 만드는 도구입니다. 예를 들어 매출이 연간 10% 넘게 성장하고 영업이익률이 양수인 상장 소프트웨어 기업을 찾은 뒤, 해당 성장의 원인을 금융 공시 출처와 함께 질문할 수 있습니다.

데이터 범위도 넓어졌습니다. LSEG I/B/E/S의 시장 컨센서스 추정치를 통해 기업의 발표 실적과 시장 기대치를 비교할 수 있고, Grata Intelligence의 비상장사 프로필·소유 정보·매출 추정치는 인수 후보 기업을 살펴보는 데 활용할 수 있습니다.

Excel·Word·PowerPoint 추가 기능에는 ChatGPT 대화 기록과 스킬, 플러그인, 계정 메모리 등을 공유하는 기능이 업데이트됩니다. 따라서 ChatGPT에서 시작한 기업 분석을 Excel의 가치평가나 PowerPoint 자료 작업으로 이어가는 흐름을 지원합니다. Email with ChatGPT는 원본과 수정된 대출 조건서를 전달받아 금리·수수료·대출 한도 변화를 비교하는 용도로도 제시됐습니다. 실적 발표 기록에서는 발언 문구에 대응하는 녹음 시점으로 이동할 수 있습니다.

## 기존 데이터 구독과 접근 권한 연결

OpenAI는 S&amp;P Global, MSCI, Moody’s 등과 협력해 기업이 기존 구독 범위에 포함된 데이터에 ChatGPT 로그인으로 접근할 수 있도록 할 계획입니다. 확대된 Datasite 연동에서는 권한이 있는 딜 팀이 MCP 연결을 통해 실사 문서를 열고 분석할 수 있으며, OpenAI는 접근 권한이 유지되고 콘텐츠가 Datasite 안에 남는다고 설명했습니다.

관리자는 앱과 데이터 소스 접근, 역할별 작업 권한을 설정하고 팀별 정보 차단을 위해 별도 워크스페이스를 운영할 수 있습니다. OpenAI는 기업 데이터를 전송 및 저장 시 암호화하고 기본적으로 모델 학습에 사용하지 않는다고 밝혔습니다. 자격을 갖춘 기업은 콘텐츠 저장 위치를, 지원 지역에서는 모델 추론 위치도 선택할 수 있습니다.

서비스는 은행과 자산운용사, 투자회사 등 금융기관에 제공됩니다. 기존 ChatGPT Enterprise 고객은 계정 담당 팀에 접근을 요청하고, 신규 고객은 영업팀에 문의하는 방식입니다.

[OpenAI Blog에서 원문 읽기 →](https://openai.com/index/chatgpt-financial-services-updates)

