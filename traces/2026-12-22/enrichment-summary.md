# Enrichment Trace - 2026-12-22

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 702 ms
- Candidates: 20
- Usable candidates: 20 (100.0%)
- Writer-ready candidates: 18 (90.0%)
- Status counts: enriched: 18, fallback: 2
- Input strategies: chunk_selection: 1, evidence_selection: 1, feed_metadata_only: 2, full_content: 16
- Failure reasons: thin_content: 1, title_mismatch: 1
- Extracted tokens: p50 2114, p90 3771, max 10492

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 4 | 4 | 4 | 0 | 0 | 1792 |
| github-blog | 4 | 4 | 4 | 0 | 0 | 2694 |
| google-blog | 4 | 4 | 3 | 1 | 0 | 207 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 711 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 2402 |
