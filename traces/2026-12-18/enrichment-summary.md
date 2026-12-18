# Enrichment Trace - 2026-12-18

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 632 ms
- Candidates: 18
- Usable candidates: 18 (100.0%)
- Writer-ready candidates: 17 (94.4%)
- Status counts: enriched: 16, fallback: 2
- Input strategies: chunk_selection: 1, feed_metadata_only: 2, full_content: 15
- Failure reasons: extraction_failed: 1, thin_content: 1
- Extracted tokens: p50 1564, p90 3532, max 6958

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 3 | 3 | 3 | 0 | 0 | 3409 |
| github-blog | 3 | 3 | 3 | 0 | 0 | 2983 |
| google-blog | 4 | 4 | 3 | 1 | 0 | 207 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 1019 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 1838 |
