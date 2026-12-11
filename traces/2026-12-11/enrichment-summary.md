# Enrichment Trace - 2026-12-11

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 264 ms
- Candidates: 14
- Usable candidates: 14 (100.0%)
- Writer-ready candidates: 12 (85.7%)
- Status counts: enriched: 13, fallback: 1
- Input strategies: chunk_selection: 1, evidence_selection: 1, feed_metadata_only: 1, full_content: 11
- Failure reasons: thin_content: 1
- Extracted tokens: p50 819, p90 4613, max 12418

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| anthropic-blog | 1 | 1 | 1 | 0 | 0 | 965 |
| github-blog | 1 | 1 | 1 | 0 | 0 | 2275 |
| google-blog | 4 | 4 | 3 | 1 | 0 | 209 |
| hacker-news | 4 | 4 | 4 | 0 | 0 | 3008 |
| openai-blog | 4 | 4 | 4 | 0 | 0 | 714 |
