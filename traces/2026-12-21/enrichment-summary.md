# Enrichment Trace - 2026-12-21

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 248 ms
- Candidates: 20
- Usable candidates: 20 (100.0%)
- Writer-ready candidates: 19 (95.0%)
- Status counts: enriched: 19, fallback: 1
- Input strategies: chunk_selection: 1, feed_metadata_only: 1, full_content: 18
- Failure reasons: thin_content: 1
- Extracted tokens: p50 2327, p90 3432, max 6958

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 4 | 4 | 4 | 0 | 0 | 2709 |
| github-blog | 4 | 4 | 4 | 0 | 0 | 2995 |
| google-blog | 4 | 4 | 3 | 1 | 0 | 207 |
| hacker-news | 4 | 4 | 4 | 0 | 0 | 1042 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 2476 |
