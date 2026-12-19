# Enrichment Trace - 2026-12-19

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 254 ms
- Candidates: 19
- Usable candidates: 19 (100.0%)
- Writer-ready candidates: 18 (94.7%)
- Status counts: enriched: 18, fallback: 1
- Input strategies: chunk_selection: 1, feed_metadata_only: 1, full_content: 17
- Failure reasons: thin_content: 1
- Extracted tokens: p50 2268, p90 3443, max 6958

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 3 | 3 | 3 | 0 | 0 | 3409 |
| github-blog | 4 | 4 | 4 | 0 | 0 | 2995 |
| google-blog | 4 | 4 | 3 | 1 | 0 | 207 |
| hacker-news | 4 | 4 | 4 | 0 | 0 | 860 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 2476 |
