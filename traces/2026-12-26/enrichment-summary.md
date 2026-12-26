# Enrichment Trace - 2026-12-26

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 480 ms
- Candidates: 20
- Usable candidates: 20 (100.0%)
- Writer-ready candidates: 18 (90.0%)
- Status counts: enriched: 18, fallback: 2
- Input strategies: chunk_selection: 1, evidence_selection: 1, feed_metadata_only: 2, full_content: 16
- Failure reasons: thin_content: 2
- Extracted tokens: p50 1648, p90 4279, max 25166

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 4 | 4 | 4 | 0 | 0 | 1792 |
| github-blog | 4 | 4 | 4 | 0 | 0 | 2394 |
| google-blog | 4 | 4 | 3 | 1 | 0 | 1579 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 614 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 2128 |
