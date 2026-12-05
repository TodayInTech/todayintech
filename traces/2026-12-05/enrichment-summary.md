# Enrichment Trace - 2026-12-05

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 809 ms
- Candidates: 7
- Usable candidates: 7 (100.0%)
- Writer-ready candidates: 7 (100.0%)
- Status counts: enriched: 5, fallback: 2
- Input strategies: feed_metadata_only: 2, full_content: 5
- Failure reasons: thin_content: 2
- Extracted tokens: p50 955, p90 1302, max 1452

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 1076 |
| openai-blog | 3 | 3 | 2 | 1 | 0 | 700 |
