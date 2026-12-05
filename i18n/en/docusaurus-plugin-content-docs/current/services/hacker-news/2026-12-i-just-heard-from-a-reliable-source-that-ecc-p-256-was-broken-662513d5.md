---
title: "I just heard from a reliable source that ECC P-256 was broken"
sidebar_label: "I just heard from a reliable source that ECC P-256 was broken"
description: "NSA는 '즉시 포스트양자암호로 전환'을 권고하면서 P-256·Ed25519 등 256비트급 ECC를 우회적으로 지목했고, CISA와 주요 IT 기업들은 신속한 마이그레이션 필요성을 강조했습니다. 한편 P-256이 '깨졌다'는 비공식 주장도 제기되었습니다."
---

# I just heard from a reliable source that ECC P-256 was broken

> Hacker News · 2026-12-04 · 보안·암호학

---

**NSA 권고와 지목 대상**
NSA는 보도자료 제목으로 “NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems”를 공개하고, 민감 시스템 보호를 위해 **즉각적인 PQC 전환**을 권고했습니다(chunk-0001). 보도자료와 연결된 문서에는 CNSA 2.0/1.0에 승인되지 않은 알고리즘(예: DSA, P-256 제외 곡선, EdDSA 등)을 기록·점검하라는 지시가 포함되어 있어 **P-256 계열과 Ed25519/X25519 등 256비트급 타원곡선이 우려 대상**으로 읽힙니다(chunk-0001).

## 업계·정부의 반응과 권고 실무
CISA는 현재 평가로는 "즉각적·광범위한 위협"은 아니라고 밝혔지만, SI(Frontier SI) 기업들의 고급 발견과 SI 역량 발전을 이유로 신속한 인프라 업그레이드를 촉구했습니다(chunk-0001). 주요 클라우드·AI 기업(Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle)은 NIST PQC 표준으로의 전환을 지원하고 가속화하겠다고 공동성명으로 밝혔습니다(chunk-0002).

NSA 권고에는 실무적 조치가 포함됩니다. 문서에는 시스템별로 키 교환·서명·인증서에서 쓰이는 알고리즘을 기록하라 하고, 하이브리드 키 교환이 필요하면 IETF RFC 10024에 따라 구성하라는 지침과 함께 이전 권고와 달리 **X25519MLKEM768 하이브리드**를 예시로 허용한 점이 언급됩니다(chunk-0001).

## P-256 'broken' 주장과 한계
저자는 후속 수정에서 "신뢰할 만한 소식통으로부터 ECC P-256이 깨졌다는 얘기를 들었다"고 덧붙였습니다(chunk-0002). 원문은 암호학자들이 말하는 '깨짐(broken)'이 일반인의 의미와 다를 수 있으며, 세부 기술적 내용(어떤 취약성·공격 벡터·실행가능성 등)은 확인되지 않았다고 명시합니다. 따라서 현 시점에서 실무적 해석은 **(1) NSA가 특정 256비트 ECC 계열을 우려한다는 사실**, **(2) 즉시 PQC 전환과 하이브리드 구성 권고**로 귀결됩니다. P-256의 '완전한 실무적 붕괴' 여부는 추가 기술 세부정보 공개 전까지 확정할 수 없습니다.

## 실무적 의미
- 단기: 자산별 사용 알고리즘 목록화와 우선순위 평가가 필요합니다. 문서가 명시한 항목(키 교환·서명·인증서)을 기록하세요(chunk-0001).  
- 마이그레이션: NIST PQC 표준 구현과, 필요시 RFC 10024 방식의 하이브리드 구성(X25519MLKEM768 등) 검토가 권고됩니다(chunk-0001, chunk-0002).  
- 리스크 판단: CISA는 즉시 대규모 위협은 아니라고 했으므로(chunk-0001), 조직은 자산별 위험도에 따라 우선 전환 대상을 정해야 합니다.

근거는 NSA 보도자료 전문과 저자의 요지, CISA·업계 공동성명으로 한정됩니다(chunk-0001, chunk-0002). P-256의 '깨짐' 주장과 그 기술적 상세는 원문에서 확인되지 않아 추가 기술적 검증이 필요합니다.

[Hacker News에서 원문 읽기 →](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)

