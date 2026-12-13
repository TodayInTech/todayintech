# Enrichment Trace - 2026-12-13

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 959 ms
- Candidates: 10
- Usable candidates: 10 (100.0%)
- Writer-ready candidates: 8 (80.0%)
- Status counts: enriched: 9, fallback: 1
- Input strategies: chunk_selection: 1, evidence_selection: 1, feed_metadata_only: 1, full_content: 7
- Failure reasons: title_mismatch: 1
- Extracted tokens: p50 1285, p90 6520, max 8985

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| google-blog | 4 | 4 | 4 | 0 | 0 | 1261 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 5904 |
| openai-blog | 2 | 2 | 2 | 0 | 0 | 1435 |
