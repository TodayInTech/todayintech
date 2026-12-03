---
title: "How GoDaddy brings OpenAI Daybreak into everyday security work"
sidebar_label: "How GoDaddy brings OpenAI Daybreak into everyday security work"
description: "GoDaddy는 OpenAI Daybreak의 Blue·Red 모델을 기반으로 AI 지원 침투테스트 플랫폼을 구축해 코드리뷰·취약점 분류·레드팀 테스트를 자동화하고 제품 출시 파이프라인에 보안 검사를 통합한다."
---

# How GoDaddy brings OpenAI Daybreak into everyday security work

> OpenAI Blog · 2026-12-02 · 보안·DevSecOps

---

GoDaddy는 OpenAI의 **Daybreak** 모델(Blue와 Red)을 핵심으로 하는 AI 지원 침투테스트 플랫폼을 도입해 보안 검사를 제품 전달 과정에 자동으로 포함시키고 있다. 이 플랫폼은 신제품이나 주요 개선사항이 나올 때마다 보안 테스트를 자동으로 실행하도록 설계돼, 개발 속도와 보안 검증 사이의 균형을 맞추는 것이 목표다.

## Daybreak Blue와 Red의 역할
Daybreak Blue는 코드 리뷰와 취약점 분류(트리아지)를 지원해 개발자가 잠재적 보안 문제를 식별하고 우선순위를 정하도록 돕는다. 반면 Daybreak Red는 공격자 관점의 테스트(레드팀 역할)를 수행해 실제로 어떤 약점이 악용될 수 있는지를 점검한다. GoDaddy는 이 두 모델을 조합해 코드 수준의 약점부터 공격 시나리오까지 더 넓은 범위의 보안 위험을 파악한다고 밝혔다.

## 제품 전달 파이프라인에 통합된 자동화
GoDaddy는 이 플랫폼을 제품 개발 초기 단계의 설계 검토와 위협 모델링, 코드 리뷰와 연계해 사용한다. 문건에서는 AI가 보안 검사를 ‘일상적인’ 개발 흐름의 일부로 만들어, 수동 검토만으로는 따라가기 어려운 개발 속도를 보완한다고 설명한다. 또한 팀은 자동화가 가능한 결정과 인간 판단이 필요한 결정을 구분해 적용하고 있다.

## 유산 시스템과 종속성 검사 적용
GoDaddy는 Daybreak 기반 기능을 레거시(유산) 시스템으로도 확장하려 시도하고 있다. 문건에 따르면 오래된 시스템에 쌓인 미해결 취약점을 식별·해결해 인프라를 보호하려는 목적이며, 네트워크·시스템 간 의존관계를 파악해 공격 확산 가능성도 평가한다고 서술되어 있다.

## 실무적 시사점(해석)
문건의 직접적 근거에 따르면 GoDaddy의 변화는 보안 검사의 자동화·조기 통합을 통해 개발 속도와 보안 검증을 동시에 관리하려는 실무적 시도다. 이는 보안팀이 모든 변경을 수동으로 검토하기 어려운 대형 조직에서 특히 의미가 크다. 다만 문건은 플랫폼의 내부 구현 세부(예: 통합 방식, 정확도 수치, 검증 절차)는 제공하지 않으므로 도입을 검토하는 조직은 자동화 범위와 사람 개입 지점을 직접 평가해야 한다.

출처: GoDaddy와 OpenAI가 공개한 사례 설명(문건 근거).

[OpenAI Blog에서 원문 읽기 →](https://openai.com/business/customer-stories/godaddy)

