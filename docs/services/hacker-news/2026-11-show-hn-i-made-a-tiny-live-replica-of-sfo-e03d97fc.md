---
title: "Show HN: I made a tiny live replica of SFO"
sidebar_label: "Show HN: I made a tiny live replica of SFO"
description: "브라우저에서 실행되는 샌프란시스코 공항(SFO) 소형 라이브 모델이 공개됐다. 실시간 항공기, 타워·지상(ATC), AirTrain·BART 연동과 OpenStreetMap·adsb.fi·flysfo.com 등 공개 피드 통합이 핵심이다."
---

# Show HN: I made a tiny live replica of SFO

> Hacker News · 2026-11-28 · 인터랙티브 데모

---

Eliot Hertenstein가 브라우저에서 동작하는 샌프란시스코 공항(SFO)의 소형 ‘라이브’ 복제 모델을 공개했습니다. 지도 위에 **실시간 항공기, 타워·지상(ATC), AirTrain, BART** 등이 표시되고 다수의 이스터 에그가 포함되어 있어 탐색형 데모로 설계된 점이 특징입니다.

이 데모는 OpenStreetMap 기반 지도에 ADS‑B(adsb.fi), flysfo.com의 항공편 정보, atis.info의 ATIS, FAA NASR의 활주로 조명 정보, BART API, Caltrain의 GTFS(실시간 추적은 아니며 예상 위치를 제공) 등 여러 공개 소스 피드를 조합해 브라우저에서 시각화합니다. 근거 자료에는 Millbrae 정류장이 맵 밖으로 처리되어 있다는 언급과, 지도에 보이는 항공사 도장(livery) 정보가 별도 수집 위치에 정리되어 있다는 점이 포함되어 있습니다.

실무적 의미는 공개 피드들을 클라이언트 측 웹 인터페이스에서 실시간처럼 결합해 보여주는 방법과 데이터 출처별 제약(예: Caltrain은 GTFS 기반 예상 위치 제공으로 실시간 트래킹이 아님)을 확인할 수 있다는 점입니다. 저자는 피드백을 환영한다고 밝혔습니다.

[Hacker News에서 원문 읽기 →](https://tinysfo.com/)

