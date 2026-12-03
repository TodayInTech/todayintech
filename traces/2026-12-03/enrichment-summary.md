# Enrichment Trace - 2026-12-03

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 152 ms
- Candidates: 14
- Usable candidates: 14 (100.0%)
- Writer-ready candidates: 14 (100.0%)
- Status counts: enriched: 13, fallback: 1
- Input strategies: feed_metadata_only: 1, full_content: 13
- Failure reasons: thin_content: 1
- Extracted tokens: p50 763, p90 1524, max 1728

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 1 | 1 | 0 | 1 | 0 | 0 |
| github-blog | 1 | 1 | 1 | 0 | 0 | 1540 |
| google-blog | 4 | 4 | 4 | 0 | 0 | 776 |
| hacker-news | 4 | 4 | 4 | 0 | 0 | 567 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 944 |
