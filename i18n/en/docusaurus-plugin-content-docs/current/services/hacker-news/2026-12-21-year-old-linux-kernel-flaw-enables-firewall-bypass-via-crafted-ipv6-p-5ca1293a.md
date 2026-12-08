---
title: "21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets"
sidebar_label: "21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets"
description: "Linux 커널 IPv6 연결 추적의 21년된 취약점(CVE-2026-139281, CVSS 9.1)이 확장 헤더 오프셋이 u8로 래핑되며 상태형 방화벽을 우회할 수 있어 즉시 패치(예: 5.10.275, 7.3.6 등)를 권고합니다."
---

# 21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets

> Hacker News · 2026-12-07 · 보안

---

Netfilter의 IPv6 연결 추적 코드에서 발생한 **CVE-2026-139281 (CVSS 9.1)**은 확장 헤더를 이용한 오프셋 계산이 8비트(u8) 변수에 저장되면서 255 바이트를 넘을 경우 값이 래핑(0으로 돌아감)되는 버그로, 상태형 방화벽 규칙을 우회할 수 있다. 이 문제는 2006년 커널 2.6.15에서 도입되어 **21년간** 존재했고, 프랑스 ANSSI 연구진이 발견했다.

## 취약점 작동 방식(핵심 메커니즘)
find_prev_fhdr() 함수가 Next Header 바이트 오프셋을 u8에 저장한다. 긴 확장 헤더 체인이 오프셋을 255를 넘기면 값이 래핑되어 잘못된 오프셋이 기록된다. 그 결과 conntrack은 실제 전달되는 전송계층 튜플과 다른 정보를 기록할 수 있다. 예시로는 패킷이 실제로는 UDP 포트 9999로 전달되는데 conntrack에는 UDP 포트 53(DNS)으로 기록되어, 상태 기반 iptables 또는 nftables 규칙에서 차단되어야 할 트래픽이 통과할 수 있다. 공격자는 확장 헤더 체인 구성을 제어하므로 인증 없이 결정론적으로(경합 조건 없음) 이 동작을 유발할 수 있다.

## 영향을 받는 구성과 범위
영향 대상은 nf_conntrack_reasm.c 모듈이 있는 Linux 커널로, **Kernel 2.6.15부터 7.3.x(IPv6 conntrack 활성화 시)**까지의 버전에 존재한다. 해당 모듈(nf_defrag_ipv6)은 IPv6 연결 추적 또는 필터링을 설정하면 자동으로 로드된다. 따라서 IPv6와 상태형 방화벽을 함께 사용하는 대부분의 서버, VM, 컨테이너가 잠재적 영향 대상이다.

배포판별 상태(근거): RHEL 8은 RHSA-2026:107608로 수정되었고 RHEL 9·RHEL 10·OpenShift RHCOS용 수정은 대기 중이다. Debian Bookworm(12)과 Trixie(13)는 취약, Sid와 Forky는 7.3.6-1로 수정 적용 상태다. Ubuntu의 모든 지원 커널 패키지는 취약하다고 표기되며 평가 중인 수정이 있다. AlmaLinux는 ALSA-2026:107608으로 수정되었다.

## 완화책과 패치
공식 권고는 즉시 커널 업그레이드로, 근거에서 제시한 패치 버전은 다음과 같다: **5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65, 7.3.6, mainline 7.4-rc1**. 임시 완화책으로는 IPv6를 사용하지 않는 시스템에서 IPv6를 비활성화하거나 네트워크 경계에서 IPv6 프래그먼트를 차단(드롭)하여 공격 경로를 제거하는 방법이 제시되어 있다.

## 실무적 시사점
근거에 따르면 공개된 PoC나 악용 사례는 보고되지 않았으나, 취약성의 특성(인증 불필요·결정론적·상태형 방화벽 우회)은 인터넷 노출 환경에서 높은 위험을 의미한다. 특히 IPv6와 상태 추적을 조합해 내부 서비스 접근을 제한하는 환경에서는 방화벽 규칙이 무력화될 수 있으므로, 패치 적용 우선순위를 높여야 한다. nf_defrag_ipv6 모듈이 자동 로드되는 구성도 많으므로 영향 범위 판단 시 해당 모듈의 로드 여부를 확인하는 것이 실무적 출발점이다.

근거 범위: 본 브리핑은 Orca Security가 제공한 분석(근거 문서)에 기반해 작성되었으며, 공개 PoC나 추가 배포판별 세부 수정 일정 등은 근거 문서에 따라 다르다.

[Hacker News에서 원문 읽기 →](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/)

