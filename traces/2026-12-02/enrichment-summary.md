# Enrichment Trace - 2026-12-02

## Summary

- Status: `partial`
- Policy: `adaptive-token-budget@1:min=100:full=4000:select=8000`
- Duration: 51 ms
- Candidates: 10
- Usable candidates: 10 (100.0%)
- Writer-ready candidates: 10 (100.0%)
- Status counts: enriched: 9, fallback: 1
- Input strategies: feed_metadata_only: 1, full_content: 9
- Failure reasons: access_denied: 1
- Extracted tokens: p50 722, p90 1725, max 2299

## Services

| Service | Candidates | Usable | Enriched | Fallback | Failed | Tokens p50 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| google-blog | 4 | 4 | 4 | 0 | 0 | 545 |
| hacker-news | 4 | 4 | 3 | 1 | 0 | 1342 |
| openai-blog | 2 | 2 | 2 | 0 | 0 | 1510 |
