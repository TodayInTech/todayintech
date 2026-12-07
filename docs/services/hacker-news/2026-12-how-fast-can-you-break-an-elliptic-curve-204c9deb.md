---
title: "How fast can you break an elliptic curve?"
sidebar_label: "How fast can you break an elliptic curve?"
description: "ecdlp.live는 RFC 9380 근거와 함께 주요 타원곡선의 실제 파괴 비용을 일일 추적합니다. 예컨대 secp256k1·P-256은 2^128, Ed25519는 2^126, BLS12-381은 약 2^124 작업으로 표기되어 실무적 보안 기준 판단에 참고가 됩니다."
---

# How fast can you break an elliptic curve?

> Hacker News · 2026-12-06 · cryptography

---

ecdlp.live는 'How fast can you break an elliptic curve?'라는 페이지에서 **주요 소수 곡선과 페어링 친화(curve) 곡선의 실제 파괴 비용**을 일일 단위로 추적하는 공개 프로젝트다. 사이트는 각 곡선에 대해 RFC 9380에 연결된 인용과 함께 공격 비용(주로 Pollard's rho 기준 연산 수) 또는 페어링 곡선에 적용되는 NFS/TFNS 계열 추정치를 표시한다. 빌더는 cryptography.consulting이며 오픈소스 Rust CLI( github.com/grittygrease/ecdlp.live )도 공개되어 있다.

## 측정 방식과 표시 항목
사이트 표는 'Work (Pollard's rho)' 또는 페어링 곡선을 위한 NFS/TFNS 추정치를 곡선별로 나열한다. 표에 직접 기재된 항목 예시는 다음과 같다: ECDLP-36(브라우저 워밍업) **2^18** ops, ECDLP-64 **2^32**, Ed25519(Production canary) **2^126**, secp256k1(Production canary) **2^128**, P-256(Production canary) **2^128**, P-384 **2^192**. 페어링 곡선 쪽은 SS-36/SS-52 같은 소규모 테스트 포인트(2^18, 2^26)부터 BN-128(약 **2^100**, exTNFS), **BLS12-381(약 2^124, SexTNFS)** 등으로 구분되어 있다. 각 항목에는 RFC 9380의 관련 절(예: §6.6.2, §8.8.1 등)이 함께 표기되어 근거를 연결한다.

## 무엇이 달라지는가, 그리고 실무적 의미
사이트는 단순한 이론적 안전도표를 넘어 '실시간'과 '실용적 공격 비용' 관점에서 곡선을 비교한다는 점이 핵심이다. 예컨대 secp256k1·P-256·Ed25519에 대해 **2^126–2^128** 수준의 연산량을 표시함으로써 운영자는 이들 곡선이 여전히 높은 계산적 보호를 가진 생산용 캐너리로 분류되는 방식을 확인할 수 있다. 페어링 곡선의 경우에는 Pollard의 rho가 아닌 NFS/TFNS 계열의 알고리즘 한계가 실제 안전도 판단을 좌우하며, BLS12-381에 대해 **약 2^124 (SexTNFS)** 로 표기된 점은 페어링 기반 시스템 설계에서 다른 공격 복잡도 계층을 고려해야 함을 시사한다(표의 표기 자체가 근거임).

## 참고와 한계
표에 사용된 수치와 분류는 사이트에 직접 기재된 값과 RFC 9380의 항목에 의존한다. 수치들은 '연산량(ops)' 또는 NFS/TFNS 추정치 기준으로 제시되어 있으며, 실제 공격비용은 하드웨어, 병렬화, 최신 알고리즘 개선에 따라 달라질 수 있다는 점은 본문 근거에서 명시적으로 다루고 있다. 더 자세한 실험 방법론과 코드·데이터는 해당 프로젝트의 GitHub 저장소에서 확인할 수 있다.

[Hacker News에서 원문 읽기 →](https://ecdlp.live/)

