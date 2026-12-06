# Enrichment Trace - 2026-12-06

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 379 ms
- Candidates: 6
- Usable candidates: 6 (100.0%)
- Writer-ready candidates: 4 (66.7%)
- Status counts: enriched: 5, fallback: 1
- Input strategies: chunk_selection: 2, feed_metadata_only: 1, full_content: 3
- Failure reasons: thin_content: 1
- Extracted tokens: p50 2366, p90 5155, max 5703

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 1 | 1 | 1 | 0 | 0 | 370 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 4332 |
| openai-blog | 1 | 1 | 1 | 0 | 0 | 394 |
