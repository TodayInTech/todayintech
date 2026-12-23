# Enrichment Trace - 2026-12-23

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 400 ms
- Candidates: 20
- Usable candidates: 20 (100.0%)
- Writer-ready candidates: 18 (90.0%)
- Status counts: enriched: 19, fallback: 1
- Input strategies: chunk_selection: 2, feed_metadata_only: 1, full_content: 17
- Failure reasons: thin_content: 1
- Extracted tokens: p50 1671, p90 3969, max 6043

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 4 | 4 | 4 | 0 | 0 | 1792 |
| github-blog | 4 | 4 | 4 | 0 | 0 | 2394 |
| google-blog | 4 | 4 | 3 | 1 | 0 | 207 |
| hacker-news | 4 | 4 | 4 | 0 | 0 | 1987 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 1361 |
