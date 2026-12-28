---
title: "New versions of CockroachDB are going to be closed source"
sidebar_label: "New versions of CockroachDB are going to be closed source"
description: "Cockroach Labs가 CockroachDB와 스토리지 엔진 Pebble의 신규 버전 소스코드 공개를 중단한다. 기존 저장소는 유지하지만 업데이트하지 않으며, CockroachDB 라이선스 조건은 바뀌지 않는다."
---

# New versions of CockroachDB are going to be closed source

> Hacker News · 2026-12-18 · 데이터베이스

---

Cockroach Labs가 앞으로 출시할 CockroachDB의 소스코드를 공개 저장소에 게시하지 않기로 했습니다. 고성능 스토리지 엔진 **Pebble도 비공개 개발**로 전환합니다. 기존 공개 저장소는 현재 상태로 남지만 더 이상 유지보수하거나 업데이트하지 않습니다.

이번 결정은 라이선스 변경과 구분할 필요가 있습니다. 회사는 CockroachDB에 적용되는 CockroachDB Software License의 조건은 그대로라고 밝혔습니다. 달라지는 것은 신규 릴리스의 소스코드를 일반에 공개하느냐는 점입니다. 기존 저장소가 남더라도 이후 버전의 구현을 그곳에서 확인할 수는 없게 됩니다.

CockroachDB는 처음에 오픈소스 프로젝트로 공개됐고, 2019년 Business Source License로 전환한 뒤 2024년 CockroachDB Software License 중심으로 라이선스 체계를 정리했습니다. 그동안에는 소스코드 공개를 유지해 왔으나, 이번 조치로 신규 버전에 대한 공개가 중단됩니다.

회사는 결정의 배경으로 AI를 이용한 코드 분석과 복제의 위험을 들었습니다. 대규모 언어 모델로 구현 세부사항과 구조를 빠르게 분석할 수 있어 공개 코드의 취약점이 수정 전에 악용될 수 있다는 것이 회사의 설명입니다. 저작권 등 기존 법적 보호를 둘러싼 불확실성과 보호된 소프트웨어의 기능적 복제 가능성도 이유로 제시했습니다.

코드를 참고해 내부 동작을 이해하거나 이슈를 제출하고 구현 세부사항을 확인하던 사용자에게는 변화가 있습니다. 앞으로는 **공개 저장소에서 신규 릴리스의 구현을 직접 살펴볼 수 없기 때문**입니다. 회사는 이런 작업을 앞으로 어떻게 지원할지 FAQ를 준비했다고 밝혔지만, 발표문에는 구체적인 대안이 담기지 않았습니다.

한편 Cockroach Labs는 `errors`, `apd`, `redact`, `datadriven` 등 다른 오픈소스 Go 라이브러리는 계속 유지보수하고, Go와 gRPC, Bazel 생태계에도 기여할 계획이라고 밝혔습니다.

[Hacker News에서 원문 읽기 →](https://www.cockroachlabs.com/blog/source-code-protection/)

