---
title: "The bitter lesson for agent memory"
sidebar_label: "The bitter lesson for agent memory"
description: "Hatchery 연구는 **에이전트가 자신의 불변 이벤트 로그에 대해 SQL 쿼리와 SQLite FTS5로 직접 검색할 때**, 기존에 설계된 전문 메모리 시스템을 모든 주요 메모리 벤치마크에서 능가하거나 동등하게 따라잡는다고 보고하며, 이를 위해 L0(핫 캐시)–L1(인덱스)–L2(이벤트 로그) 계층 설계를 제안합니다."
---

# The bitter lesson for agent memory

> Hacker News · 2026-12-06 · AI / 에이전트 메모리

---

Hatchery의 분석은 ‘메모리 시스템에 얼마나 많은 엔지니어링이 필요한가’라는 질문에 답을 제시한다. 핵심 발견은 **에이전트가 자신의 불변 이벤트 로그에 대해 SQL 질의와 SQLite FTS5 전문 검색을 수행하는(이른바 에이전트형 검색)** 방식이, 기존의 임베딩·요약·압축 기반 전문 메모리 시스템을 주요 벤치마크에서 능가하거나 적어도 동등한 성능을 보였다는 것이다. 연구는 이 접근법이 모델 지능이 증가함에 따라 잘 확장된다고 주장한다.

## 실험 구성과 도구

연구진은 두 가지 변형을 사용했다. 세션 간 맥락을 필요로 하는 벤치마크에서는 Tardigrade 라이브러리를 통해 세션 목록(sessions_list), FTS5 전역검색(sessions_search), 세션 단위 원문 읽기(sessions_read), 전체 세션 인덱스에 대한 SQL 조회(sessions_query)를 노출했다. 단일 세션 내 장기 회귀 테스트에는 로그 라이브러리를 사용해 describe/search/query 툴을 제공했다. 모든 검색은 불변(event log, append-only) 원본 위에서 이뤄졌다.

## 제안된 메모리 계층: L0–L2

저자들은 메모리를 '불변 이벤트 로그 위의 유도 뷰 계층'으로 설계할 것을 제안한다.

- L0 (Hot Cache): 빈번히 접근되는 결과의 물리화(제로 홉)
- L1 (Index): 이벤트 로그로의 고정보조 포인터(원홉)
- L2 (Event Log): 손실 없는 진본(무제한 용량)

이 설계는 정보 냄새(information scent)를 높이고, 자주 쓰이는 항목은 캐시로 제거해서 검색 비용을 줄이려는 목적이다.

## 벤치마크와 범위

검증은 DolphinBench, LongMemEval V1/V2, BEAM, Continual Learning Bench 등 서로 다른 히스토리·크기·테스트 유형을 포함한 다섯 가지 벤치마크에서 이루어졌다. 모델 축은 OpenAI의 GPT-6.1 계열(GPT-6.1 Sol/Terra/Luna)과 Anthropic의 Opus/Sonnet/Haiku 5.5 계열을 포함했다. 실험은 회상(recall)과 전이(transfer) 문제를 모두 고려해 설계되었다.

## 왜 중요한가, 그리고 한계

저자 논지는 압축 과정에서 중요한 과업 관련 정보가 손실될 수 있으니, 가능한 한 압축을 미루고 질의 시점에 검색·정렬하는 편이 낫다는 것이다. 이는 컴퓨터의 '무제한에 가까운' 저장을 활용하는 관점으로, 기존의 생물학적 제약을 그대로 따를 필요가 없다는 주장으로 이어진다. 다만 글은 제안된 계층적 설계의 구현 성능 상세(실행 비용·지연·대규모 운영 사례 등)는 후속 글에서 다루겠다고 밝히고 있어, 실제 운영 환경에서의 비용·지연·일관성 문제는 본문 근거 범위에서는 확정할 수 없다.

근거 기반 요지는 명확하다: 이벤트 로그에 대한 에이전트 주도 검색(SQL + FTS5)을 우선 고려하면, 엔지니어링 복잡도를 줄이면서도 여러 벤치마크에서 경쟁력 있는 메모리 성능을 기대할 수 있다는 점이다.

[Hacker News에서 원문 읽기 →](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

