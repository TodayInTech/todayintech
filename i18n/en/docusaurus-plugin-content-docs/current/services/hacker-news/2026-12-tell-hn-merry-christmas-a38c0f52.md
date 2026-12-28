---
title: "Tell HN: Merry Christmas"
sidebar_label: "Tell HN: Merry Christmas"
description: "Hacker News에 1980년대 멜로디 칩 UM66T의 가상 ROM 재구성 자료가 공개됐습니다. 6비트 음표 인코딩과 LFSR 시프트 횟수를 이용한 음계 주파수 계산을 보여줍니다."
---

# Tell HN: Merry Christmas

> Hacker News · 2026-12-24 · 하드웨어

---

1980년대 크리스마스 멜로디 칩 UM66T를 가상으로 재구성한 ROM 데이터가 Hacker News에 공개됐습니다. Ken Shirriff의 칩 역분석을 출처로 제시한 자료로, 원본 칩에서 추출한 덤프가 아니라 **재구성된 데이터**입니다.

멜로디 ROM의 한 워드는 6비트입니다. 앞의 4비트는 음높이 코드, 뒤의 2비트는 음표 길이를 나타내며, 길이 코드 `00`, `01`, `10`은 각각 8분음표, 4분음표, 2분음표로 표시됩니다. 예를 들어 `011100`은 E5 8분음표이고 `011101`은 같은 음의 4분음표입니다. 같은 음높이에 길이만 달리 기록하는 방식입니다.

제시된 64개 워드에는 ‘Jingle Bells’, ‘Santa Claus Is Coming to Town’, ‘We Wish You a Merry Christmas’의 멜로디가 차례로 담겨 있습니다. 첫 워드와 마지막 워드의 `000100`은 시작·반복 코드로 표기됐습니다.

별도로 재구성한 음계 ROM은 음표마다 선형 피드백 시프트 레지스터(LFSR)의 시작값과 시프트 횟수 N을 제시하고, 출력 주파수를 `32768/N`으로 계산합니다. 예를 들어 E5는 N=50일 때 655.4Hz, C6는 N=31일 때 1057.0Hz로 기록됐습니다. C6는 기준 음높이보다 17.3센트 높아, 정수 시프트 횟수로 음계를 표현할 때 생기는 주파수 차이도 확인할 수 있습니다.

[Hacker News에서 원문 읽기 →](https://news.ycombinator.com/item?id=51039205)

