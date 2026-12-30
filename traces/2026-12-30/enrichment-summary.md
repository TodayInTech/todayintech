# Enrichment Trace - 2026-12-30

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 196 ms
- Candidates: 13
- Usable candidates: 13 (100.0%)
- Writer-ready candidates: 12 (92.3%)
- Status counts: enriched: 12, fallback: 1
- Input strategies: chunk_selection: 1, feed_metadata_only: 1, full_content: 11
- Failure reasons: thin_content: 1
- Extracted tokens: p50 1385, p90 3684, max 7630

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 1 | 1 | 1 | 0 | 0 | 2876 |
| google-blog | 4 | 4 | 4 | 0 | 0 | 1098 |
| hacker-news | 4 | 4 | 4 | 0 | 0 | 3394 |
| openai-blog | 4 | 4 | 3 | 1 | 0 | 540 |
