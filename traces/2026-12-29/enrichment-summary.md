# Enrichment Trace - 2026-12-29

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 405 ms
- Candidates: 12
- Usable candidates: 12 (100.0%)
- Writer-ready candidates: 11 (91.7%)
- Status counts: enriched: 10, fallback: 2
- Input strategies: chunk_selection: 1, feed_metadata_only: 2, full_content: 9
- Failure reasons: extraction_failed: 1, thin_content: 1
- Extracted tokens: p50 1456, p90 2882, max 5252

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 1 | 1 | 1 | 0 | 0 | 1595 |
| google-blog | 3 | 3 | 2 | 1 | 0 | 466 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 1990 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 928 |
