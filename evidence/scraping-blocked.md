# "Demonstrate scraping success" — RESOLVED, see README.md

**Status: demonstrated.** A Firecrawl key became available after this was written — real
scraping evidence is now in [README.md](README.md) and [demo-transcript.txt](demo-transcript.txt).
This file is kept as-is for the record of why it was initially missing.

---

`scrape_websites` needs a real Firecrawl API key (`FIRECRAWL_API_KEY`); none was available
for this resubmission. This is a missing external credential, not an implementation issue —
the tool's own code path is exercised in [demo-transcript.txt](demo-transcript.txt) (lines
27, 81, 102: `scrape_websites` is actually called, multiple times, across different
queries) and fails at exactly the point the code says it should:

```python
if api_key is None:
    api_key = os.getenv('FIRECRAWL_API_KEY')
    if not api_key:
        raise ValueError("API key must be provided or set as FIRECRAWL_API_KEY environment variable")
```

Once a key is available, set it in `.env` and re-run:

```bash
uv run starter_client.py
```

then send the assignment's own suggested prompt — `"How much does cloudrift ai
(https://www.cloudrift.ai/inference) charge for deepseek v3?"` — and capture the resulting
`Successfully scraped N out of N websites` line from the server log alongside the model's
answer.
