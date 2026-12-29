---
title: "Re-architecting GitHub’s DNS: Building a simpler, more resilient stack"
sidebar_label: "Re-architecting GitHub’s DNS: Building a simpler, more resilient stack"
description: "GitHub가 내부 DNS를 PowerDNS 기반 Excelsior로 재구성하고, Azure Blob Storage를 통한 상태 복제와 호스트별 로컬 응답 방식을 도입했습니다. 전환 전에는 실제 DNS 질의를 복제해 기존 시스템과 응답 및 성능을 비교했습니다."
---

# Re-architecting GitHub’s DNS: Building a simpler, more resilient stack

> GitHub Blog · 2026-12-28 · 인프라

---

GitHub가 내부 DNS를 PowerDNS 기반 플랫폼 **Excelsior**로 재구성했습니다. 기존에는 재귀 리졸버와 권한 서버, 레코드 동기화 경로 가운데 어느 곳에서 문제가 생겨도 비슷한 조회 실패가 나타나 원인 파악이 어려웠습니다. 새 구조는 각 호스트가 로컬에 보유한 레코드로 질의에 응답하도록 설계해 구성 요소 간 의존성을 줄였습니다.

기존 내부 DNS는 Unbound가 재귀 조회와 캐싱을, NSD가 중간 권한 서버 역할을 맡았습니다. 권한 있는 원본 데이터는 별도의 PowerDNS 히든 프라이머리에 있었습니다. GitHub의 인프라가 베어메탈 데이터센터에서 Azure까지 확장되면서 독립적으로 운영되는 시스템 사이의 연결과 변경 관리도 복잡해졌습니다.

Excelsior에서는 PowerDNS Recursor가 Unbound를 대체하고, PowerDNS Authoritative Server가 NSD와 기존 권한 서버 계층을 대신합니다. GitHub는 이를 통해 배포에 필요한 구성을 머신 한 대로 줄였다고 설명합니다. DNS 트래픽 관리 계층인 dnsdist도 같은 제품군에서 사용할 수 있게 됐습니다. 한편 인터넷에 공개되는 영역에는 별도로 Amazon Route 53과 NS1을 외부 권한 DNS 제공자로 사용합니다.

## 영역 전송 대신 객체 스토리지로 상태 복제

GitHub는 새 내부 시스템의 동기화 기반으로 DNS 영역 전송인 AXFR·IXFR을 채택하지 않았습니다. 프라이머리와 세컨더리 계층을 유지하면 전송 권한과 알림, 일련번호, 영역별 서버 관계를 계속 관리해야 하고, 상태 배포도 지정된 권한 서버의 가용성과 연결에 묶이기 때문입니다.

대신 오픈소스 도구 Lightning Stream으로 PowerDNS Authoritative의 LMDB 데이터베이스를 공유 객체 스토리지를 통해 동기화합니다. 각 호스트가 변경을 게시할 수 있는 다중 쓰기 모델이며, 인스턴스들은 **최종적으로 일관된 상태**로 수렴합니다. DNSSEC 키를 포함한 권한 서버 상태도 데이터베이스와 함께 복제됩니다.

이를 Azure에서 사용하기 위해 GitHub는 객체 스토리지 공통 인터페이스를 제공하는 PowerDNS의 Go 라이브러리 Simpleblob에 Azure 백엔드를 기여하고 Lightning Stream에 통합했습니다. 각 호스트의 데이터베이스 변경은 공유 Blob Storage 컨테이너의 스냅샷으로 저장되고, 다른 호스트가 이를 가져와 병합합니다. Blob Storage는 질의 경로에 있지 않으므로 일시적인 스토리지 중단 중에도 호스트는 로컬 데이터로 응답할 수 있습니다. 다만 복제 모델은 즉각적인 전체 호스트 간 일치가 아니라 최종 일관성을 전제로 합니다.

## 로컬 영역 연결과 전환 전 검증

권한 데이터가 복제되더라도 리졸버가 어떤 영역을 로컬 권한 서버로 전달할지 알아야 합니다. GitHub가 만든 Zone Updater는 PowerDNS Authoritative REST API를 주기적으로 조회하고 리졸버 설정과 비교해 영역의 추가·삭제를 감지합니다. 변경이 있으면 `forward-zones` 설정을 다시 작성해 해당 질의를 로컬 권한 서버로 보내고, 리졸버는 관련 설정을 다시 불러옵니다. Lightning Stream이 데이터를 옮기고 Zone Updater가 질의 경로를 맞추는 식으로 책임을 나눈 것입니다.

운영 트래픽을 전환하기 전에는 dnstap의 섀도잉 기능으로 실제 DNS 질의를 복제해 새 스택에 보냈습니다. 기존 스택이 계속 클라이언트에 응답하는 동안 Excelsior의 응답 차이와 지연 시간, 자원 사용량을 비교한 방식입니다. GitHub는 이를 통해 실제 워크로드에서 새 구성이 정상 동작하고 운영 수요를 처리할 수 있는지 확인했다고 밝혔습니다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)

