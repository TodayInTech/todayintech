# Enrichment Trace - 2026-12-08

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 1119 ms
- Candidates: 7
- Usable candidates: 7 (100.0%)
- Writer-ready candidates: 7 (100.0%)
- Status counts: enriched: 6, fallback: 1
- Input strategies: feed_metadata_only: 1, full_content: 6
- Failure reasons: title_mismatch: 1
- Extracted tokens: p50 602, p90 1698, max 2405

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 1 | 1 | 1 | 0 | 0 | 2405 |
| google-blog | 2 | 2 | 2 | 0 | 0 | 219 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 820 |
