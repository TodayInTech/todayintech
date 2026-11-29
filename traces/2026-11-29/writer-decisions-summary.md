# Writer Decision Trace - 2026-11-29

## Summary

- Status: `success`
- Agent: `openai`
- Decisions: 4
- Decision counts: published: 3, skipped: 1

## Decisions

| Service | Decision | Score | Confidence | Title | Reason |
| --- | --- | ---: | ---: | --- | --- |
| hacker-news | `published` | 65.7 | 0.9 | PocketBase has moved off GitHub | 원저장소가 소유자에 의해 2026-10-26에 아카이브되어 읽기 전용이 되었고, 새 호스트(ganigeorgiev.com/pocketbase)로 이동했다는 명확한 변경이 근거로 있어 개발자 대상 공지가 필요합니다. |
| hacker-news | `skipped` | 65.0 | 0.8 | Silently degrading the model's capabilities is sabotage | 피드 메타데이터에 트윗 원문 문맥이나 추가 인용·증거가 없어 기사화할 충분한 정보가 없습니다. 제공된 정보만으로는 주장의 배경·대상·영향을 확인할 수 없어 Today in Tech의 기술 기사 기준을 충족하지 않습니다. |
| hacker-news | `published` | 65.0 | 0.9 | GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims | 원문 스캔과 분석에 근거한 구체적 악성 캠페인 식별(파일명, 다운로드 수, 동작) 및 탐지·복구 도구(gguf-radar) 공개로 기술 독자에게 실무적 대응 가치가 높음. |
| hacker-news | `published` | 61.0 | 0.95 | Show HN: I made a tiny live replica of SFO | 브라우저에서 동작하는 소형 SFO 라이브 복제 프로젝트가 여러 공개 실시간 피드(항공기 ADS‑B, ATIS, 항공편, BART 등)를 조합해 시각화하며 기술적 흥미와 참고 가치가 있어 Today in Tech 독자에게 유용합니다. |
