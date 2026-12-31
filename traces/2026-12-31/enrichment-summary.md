# Enrichment Trace - 2026-12-31

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 493 ms
- Candidates: 11
- Usable candidates: 11 (100.0%)
- Writer-ready candidates: 11 (100.0%)
- Status counts: enriched: 9, fallback: 2
- Input strategies: feed_metadata_only: 2, full_content: 9
- Failure reasons: thin_content: 2
- Extracted tokens: p50 743, p90 1233, max 1317

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 1 | 1 | 1 | 0 | 0 | 785 |
| google-blog | 2 | 2 | 1 | 1 | 0 | 743 |
| hacker-news | 4 | 4 | 4 | 0 | 0 | 708 |
| openai-blog | 4 | 4 | 3 | 1 | 0 | 540 |
