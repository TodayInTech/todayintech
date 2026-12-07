---
title: "Cracking the cryptogram in a Zürich law firm's window"
sidebar_label: "Cracking the cryptogram in a Zürich law firm's window"
description: "취리히 Höschgasse의 법무법인 사무실 창문에 새겨진 암호문이 해독되어 오비드 'Metamorphoses' I권(89–150절) 일부임이 확인되었고, 설치자·발주자(법률가 명칭의 라틴화)와 작가가 Urs Beat Roth로 특정되었습니다. 해독은 기호 전사·빈도 분석과 쿼드그램 기반 시뮬레이티드 어닐링으로 이뤄졌습니다."
---

# Cracking the cryptogram in a Zürich law firm's window

> Hacker News · 2026-12-06 · Art · Cryptography

---

창문에 새겨진 기묘한 기호들이 단순 장식이 아니라 암호문이라는 사실과, 그것이 실제로 해독되어 **오비드(Ovid)의 Metamorphoses I권(시 89–150절)을 암호화한 것**이라는 결론이 도출됐다. 위치는 취리히 Höschgasse 정류장 옆 사무실 건물의 6개 패널이며, 패널 6이 시작이고 패널 1은 꼴러폰(작품 연기·설명)에 해당한다.

## 기호 전사와 구조
저자는 사진에서 기호를 읽어내기 위해 각 기호를 '왼쪽 높이-오른쪽 높이-모서리' 조합으로 전사했다. 관찰 결과 각 기호는 서로 다른 두 수평선(항상 서로 다른 높이)과 네 가지 높이 수준, 그리고 네 모서리 중 하나에서 내려오거나 올라가는 굵은 세로선으로 구성된다. 이 조합으로 이론상 **4 × 4 × 3 = 48개의 잠재 기호**가 가능하고, 실제 전사로 충분한 기호가 확보됐다.

## 해독 방법: 통계·최적화 접근
처음에는 독일어 가설로 쿼드그램(4-그램) 통계를 사용한 시뮬레이티드 어닐링을 여러 초기값으로 실행했으나 일관된 독일어 텍스트는 얻지 못했다. 다만 그 출력에서 보인 어미들(예: -orum, -us, -as)과 전반적 분위기가 라틴어를 시사해, 같은 알고리즘에 라틴어 쿼드그램을 적용하자 모든 시도에서 동일한 참해(正解)에 수렴해 패널의 암호가 풀렸다. 이 결과는 단일치환(substitution) 방식으로 암호화된 전형적 암호문이라는 판단과 일치한다.

## 패널 구성과 내용적 발견
패널 1은 꼴러폰으로, 라틴 원문(발췌)은 다음과 같이 수록된다:

Silvani et Albani Turicensium iuris consultorum iussu illas fabulosas quattuor mundi aetates ex primo P. Ovidii Nasonis Metamorphoseon libro hauriens scriptura cryptographica magna cum sagacitate effinxit Ursus Beatus Ruber. Anno Domini MMXV

해석(문서에서 인용한 번역)은 ‘취리히 법률가인 Silvanus와 Albanus의 명령으로, Ursus Beatus Ruber가 Ovidius Naso의 Metamorphoses 1권을 바탕으로 사상(四世) 이야기를 암호문으로 기발하게 형상화했다. 연도는 **Anno Domini MMXV (2015)**’라는 내용이다. 저자는 Silvanus와 Albanus를 각각 Walder·Wyss(법무법인 Walder Wyss의 창립자 이름에서 유래)와 연결하고, Ursus Beatus Ruber를 스위스 건축가·예술가 Urs Beat Roth로 특정했다.

나머지 패널(6→2)은 Metamorphoseon I의 ‘네 시대(황금·은·청동·철)의 시구’(verses 89–150)를 대체로 정확히 암호화한 것으로 판명되었다. 패널 2~6의 세로 막대(|)는 시(verses) 끝을 표시하는 장치였고, 일부 오탈자·문자 대소문자 혼동·누락된 막대 등 작은 편집 오류가 관찰된다.

## 기호 체계의 규칙성
전사한 기호와 복호를 통해 기호-문자 대응에 체계가 있음을 확인했다. 외부에서 볼 때 알파벳 순서대로 기호의 굵은선이 특정 모서리 그룹(D→C→A→B)으로 정렬되고, 각 그룹 내부에서도 높이 쌍에 따라 정렬된다. 이 규칙으로 J, K, W처럼 패널에 등장하지 않은 문자들의 기호 형태도 추정 가능하다.

## 의미와 주목점
사적인 장식처럼 보이던 공공 예술물이 문학·고전 텍스트와 연결되어 있고, 설치자·발주자·작가가 암호문 자체에 코멘트(꼴러폰) 형태로 남겨져 있다는 점이 흥미롭다. 해독은 전적으로 시각적 전사·빈도 분석·쿼드그램 점수 기반의 탐색적 최적화(시뮬레이티드 어닐링)를 결합해 이루어졌으며, 이 과정과 규칙성 발견은 유사 공개 예술물 해독에도 적용 가능한 방법론적 사례를 제공한다.

근거: 제공된 전사와 알고리즘 설명 및 복호 결과(패널 1의 꼴러폰, 패널 6→2의 Metamorphoses 발췌), 기호 체계 분석과 작품 관련 정보(작품명 Jali, 작가 Urs Beat Roth, 연도 MMXV)는 근거 문서에 명시되어 있다.

[Hacker News에서 원문 읽기 →](https://www.dogatekin.com/blog/zurich-cryptogram/)

