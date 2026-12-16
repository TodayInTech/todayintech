# Enrichment Trace - 2026-12-16

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 86 ms
- Candidates: 15
- Usable candidates: 15 (100.0%)
- Writer-ready candidates: 14 (93.3%)
- Status counts: enriched: 13, fallback: 2
- Input strategies: chunk_selection: 1, feed_metadata_only: 2, full_content: 12
- Failure reasons: access_denied: 1, extraction_failed: 1
- Extracted tokens: p50 2204, p90 3321, max 6958

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 2 | 2 | 2 | 0 | 0 | 5182 |
| github-blog | 1 | 1 | 1 | 0 | 0 | 2983 |
| google-blog | 4 | 4 | 4 | 0 | 0 | 1144 |
| hacker-news | 4 | 4 | 2 | 2 | 0 | 1772 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 2126 |
