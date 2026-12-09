# Enrichment Trace - 2026-12-09

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 1547 ms
- Candidates: 12
- Usable candidates: 12 (100.0%)
- Writer-ready candidates: 12 (100.0%)
- Status counts: enriched: 10, fallback: 2
- Input strategies: feed_metadata_only: 2, full_content: 10
- Failure reasons: access_denied: 1, rate_limited: 1
- Extracted tokens: p50 554, p90 1237, max 1256

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 1 | 1 | 1 | 0 | 0 | 1235 |
| google-blog | 4 | 4 | 4 | 0 | 0 | 264 |
| hacker-news | 4 | 4 | 2 | 2 | 0 | 887 |
| openai-blog | 3 | 3 | 3 | 0 | 0 | 591 |
