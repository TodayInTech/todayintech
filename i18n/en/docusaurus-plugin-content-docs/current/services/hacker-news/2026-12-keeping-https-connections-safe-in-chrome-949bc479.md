---
title: "Keeping HTTPS Connections Safe in Chrome"
sidebar_label: "Keeping HTTPS Connections Safe in Chrome"
description: "Chrome은 2027-03-15부터 ECDSA P-256(CNSA 권장 대상 제외) CA 키를 신뢰하지 않으며, 이를 사용하는 사이트는 P-256이 아닌 CA에서 발급한 새 인증서를 설치해야 하고 Chrome은 해당 사이트 방문자에게 전면 인터스티셜을 표시합니다. 사이트와 CA는 혼합 ML-KEM(X25519MLKEM768)으로 키 교환을 옮기도록 권장됩니다."
---

# Keeping HTTPS Connections Safe in Chrome

> Hacker News · 2026-12-04 · 웹 보안

---

**Chrome이 2027년 3월 15일부로 ECDSA P-256(secp256r1) CA 키 신뢰를 중단**한다고 발표했습니다. 이 결정은 인증서 체인상에 P-256 CA 키가 포함된 웹사이트를 기본적으로 신뢰하지 않게 만들며, 해당 사이트를 방문하면 Chrome은 전면(interstitial) 경고 페이지를 표시합니다.

## 무엇이 바뀌나
원문 근거에 따르면, **2027-03-15** 이후 Chrome은 ECDSA P-256을 사용하는 인증기관(CA) 키를 신뢰하지 않습니다. 따라서 인증서 체인이 P-256 CA로 연결되는 사이트는 **P-256을 사용하지 않는 CA가 발행한 새 인증서**를 받아 설치해야 기본 신뢰를 유지합니다. Google은 영향 받는 모든 CA에 이미 연락을 취했다고 밝혔습니다.

## 권장 이행과 기술적 권고
Chrome은 사이트 운영자에게 다음을 권고합니다(원문):
- 인증서 체인에 ECDSA P-256 CA 키가 포함돼 있는지 확인할 것.
- 포함돼 있다면 2027-03-15 이전에 CA 또는 호스팅 제공자와 협력해 대체 인증서를 발급·설치할 것.
- **서버의 자체 키도 ECDSA P-256에서 탈피**하고, 트래픽을 신흥 공격으로부터 보호하기 위해 **하이브리드 ML‑KEM 키 교환(X25519MLKEM768)** 채택을 강력히 권장합니다.

이 권고는 단순히 서명 알고리즘 교체를 넘어 키 교환 프로토콜에 대한 이행을 포함합니다. Chrome은 MTC(Merkle Tree Certificates)를 통한 포스트퀀텀 인증(Post‑Quantum authentication)도 지원할 예정이며, MTC 가용성은 **매우 이른 다음 해**로 예정돼 있고 상호운용성 테스트가 진행 중이라고 밝혔습니다. 주요 다른 브라우저들도 MTC 지원을 발표한 상태라고 언급됩니다.

## 실무적 영향
- 인증서·CA 운영자: P-256 키 사용 여부를 점검하고, P-256 CA 키에 의존하는 발급 경로가 있다면 대체 CA/키로 전환 계획을 수립해야 합니다. Chrome의 전면 인터스티셜은 사용자 경험과 트래픽에 즉각적 영향을 줍니다.
- 서버·호스팅 제공자: 서버 개인 키와 TLS 설정에서 ECDSA P-256 사용을 재검토하고, 가능하면 하이브리드 ML‑KEM(X25519MLKEM768) 적용을 준비해야 합니다. 원문은 ML‑KEM을 통해

[Hacker News에서 원문 읽기 →](https://blog.google/security/keeping-https-connections-safe-in-chrome/)

