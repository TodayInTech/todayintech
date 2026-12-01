# Enrichment Trace - 2026-12-01

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 777 ms
- Candidates: 11
- Usable candidates: 11 (100.0%)
- Writer-ready candidates: 11 (100.0%)
- Status counts: enriched: 9, fallback: 2
- Input strategies: feed_metadata_only: 2, full_content: 9
- Failure reasons: policy_rejected: 1, thin_content: 1
- Extracted tokens: p50 917, p90 2297, max 3234

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 2 | 2 | 2 | 0 | 0 | 2648 |
| google-blog | 2 | 2 | 1 | 1 | 0 | 1416 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 750 |
| openai-blog | 3 | 3 | 3 | 0 | 0 | 824 |
