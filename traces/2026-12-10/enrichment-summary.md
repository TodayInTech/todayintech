# Enrichment Trace - 2026-12-10

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 97 ms
- Candidates: 14
- Usable candidates: 14 (100.0%)
- Writer-ready candidates: 12 (85.7%)
- Status counts: enriched: 13, fallback: 1
- Input strategies: chunk_selection: 2, feed_metadata_only: 1, full_content: 11
- Failure reasons: policy_rejected: 1
- Extracted tokens: p50 1581, p90 4221, max 5836

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 3 | 3 | 3 | 0 | 0 | 1581 |
| google-blog | 4 | 4 | 4 | 0 | 0 | 493 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 4590 |
| openai-blog | 3 | 3 | 3 | 0 | 0 | 1884 |
