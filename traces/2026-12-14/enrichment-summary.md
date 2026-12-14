# Enrichment Trace - 2026-12-14

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 159 ms
- Candidates: 10
- Usable candidates: 10 (100.0%)
- Writer-ready candidates: 10 (100.0%)
- Status counts: enriched: 9, fallback: 1
- Input strategies: feed_metadata_only: 1, full_content: 9
- Failure reasons: extraction_failed: 1
- Extracted tokens: p50 1247, p90 1968, max 2082

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| google-blog | 4 | 4 | 4 | 0 | 0 | 1261 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 1247 |
| openai-blog | 2 | 2 | 2 | 0 | 0 | 1435 |
