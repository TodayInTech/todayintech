# Enrichment Trace - 2027-01-02

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 317 ms
- Candidates: 8
- Usable candidates: 8 (100.0%)
- Writer-ready candidates: 7 (87.5%)
- Status counts: enriched: 6, fallback: 2
- Input strategies: chunk_selection: 1, feed_metadata_only: 2, full_content: 5
- Failure reasons: thin_content: 1, title_mismatch: 1
- Extracted tokens: p50 642, p90 3099, max 5413

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| github-blog | 1 | 1 | 1 | 0 | 0 | 785 |
| google-blog | 1 | 1 | 1 | 0 | 0 | 743 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 255 |
| openai-blog | 2 | 2 | 1 | 1 | 0 | 540 |
