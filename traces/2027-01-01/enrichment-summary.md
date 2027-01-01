# Enrichment Trace - 2027-01-01

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 315 ms
- Candidates: 9
- Usable candidates: 9 (100.0%)
- Writer-ready candidates: 9 (100.0%)
- Status counts: enriched: 7, fallback: 2
- Input strategies: feed_metadata_only: 2, full_content: 7
- Failure reasons: access_denied: 1, thin_content: 1
- Extracted tokens: p50 785, p90 1586, max 1989

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 1 | 1 | 1 | 0 | 0 | 785 |
| google-blog | 1 | 1 | 1 | 0 | 0 | 743 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 940 |
| openai-blog | 3 | 3 | 2 | 1 | 0 | 928 |
