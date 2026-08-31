# Evidence

Real, live, unassisted run against `starter_client.py` — full raw transcript in
[demo-transcript.txt](demo-transcript.txt), real scraped content saved in
[scraped-samples/](scraped-samples/). All four rubric items are demonstrated.

## Line-by-line mapping to the reviewer's 4 requested items

Each maps to a specific line range in [demo-transcript.txt](demo-transcript.txt):

1. **"Screenshot showing the scrape these sites query and output confirming success count"**
   — lines 98–103: `Calling tool scrape_websites with args {'websites': {'cloudrift':
   'https://cloudrift.ai', 'deepinfra': 'https://deepinfra.com'}}` (one call, two sites),
   immediately followed by `Successfully scraped 2 out of 2 websites`.
2. **"Client connected simultaneously to the custom scraper, SQLite, and filesystem MCP
   servers... natural-language queries delegated... successful scraping, analysis, and
   storage... follow-up queries answered using stored data rather than re-scraping"** —
   lines 12–13: `Connected to 3 server(s)` with all three servers' tools listed together.
   Lines 19–33: one query drives `scrape_websites` → `extract_scraped_info` → `write_query`
   end to end (`Stored 1 pricing plans`). Lines 171–182 (the `show data` command) is the
   read-only, no-re-scrape path: a plain `read_query` against data already stored earlier in
   the same session.
3. **"Data from DB: show_stored_data executes read_query, prints headers, bullet lines
   including company/plan/token pricing, then closing separator"** — lines 171–182 exactly:
   `Recently Stored Data:`, a `====...` header rule, `Pricing Plans:`, five `•`-prefixed rows
   each showing company, plan, and both token prices, then a closing `====...` rule.
4. **"Screenshot showing the comparison query and a full natural-language answer"** — line
   126 is the literal response opening to `"Compare cloudrift ai and deepinfra's costs for
   deepseek v3"` (piped in verbatim, the assignment's own suggested prompt); the full answer
   runs lines 126–167.

## What's demonstrated

- **Demonstrate scraping success** — `scrape_websites` really called Firecrawl three times
  across the run, each logging the exact success line the rubric asks for:
  `Successfully scraped 1 out of 1 websites` (lines with timestamps `14:22:06` and
  `14:22:23`) and `Successfully scraped 2 out of 2 websites` (`14:22:52`, both sites in one
  call). The real markdown Firecrawl returned is saved in `scraped-samples/` —
  `cloudrift_markdown.txt`, `deepinfra_markdown.txt`, and `scraped_metadata.json` (note its
  `"success": true` fields).
- **Orchestrate a functional multi-agent MCP workflow** — the client connects to all three
  configured MCP servers in one session (`demo-transcript.txt` lines 1–14: `llm_inference`,
  `sqlite`, `filesystem` all initialize) and natural-language queries get delegated across
  all of them in a real scrape → extract → store → query pipeline: `scrape_websites` →
  `extract_scraped_info` → `write_query` → (later) `read_query`.
- **Display recently stored data from DB** — the `show data` command
  (`ChatSession.show_stored_data`) prints 5 real rows from a real `read_query` call against
  data that was actually scraped and extracted in this same session, formatted as the
  assignment specifies (end of `demo-transcript.txt`).
- **Demonstrate comparison Q&A** — `"Compare cloudrift ai and deepinfra's costs for deepseek
  v3"` gets a full natural-language answer grounded in the real scraped data. Notably, the
  model is honest rather than fabricating: CloudRift's page doesn't expose per-token DeepSeek
  V3 pricing directly (it's dynamically loaded), and the model says so plainly instead of
  inventing a number — "I didn't find DeepSeek models specifically mentioned in the Cloudrift
  AI website content" — while still giving complete, real numbers for DeepInfra's several
  DeepSeek V3/V4 variants.

## Two real bugs found and fixed while producing this evidence

Both are described in more detail in the root README's implementation notes; summarized
here since this is where they were actually caught:

1. **`process_query`'s tool-use loop dropped tool_results when a single response contained
   more than one `tool_use` block** (`API Error 400: tool_use ids were found without
   tool_result blocks immediately after`) — reassigning `response` mid-iteration over the
   old response's content list. Fixed by processing an entire response's blocks together
   before making the next API call.
2. **`show_stored_data` parsed `read_query`'s result with `json.loads()`, but
   `mcp-server-sqlite` actually returns Python `repr()`-style output** (single-quoted, e.g.
   `"[{'company_name': 'x', ...}]"`), which `json.loads()` rejects outright
   (`Expecting property name enclosed in double quotes`). Fixed with `ast.literal_eval()`,
   which parses the format actually being sent.

Neither would have been caught without an actual live run — both were invisible in code
review and in the (mocked) offline verification done before credentials were available.
`extract_and_store_data`'s SQL insert loop also hit its already-documented, per-spec
unparameterized-query tradeoff a few times in this run (`Database error executing query:
near "s": syntax error`, from an apostrophe in extracted text) — expected, not a new bug,
and it fails gracefully without interrupting the session (see the comment on that loop in
`starter_client.py`).

See [scraping-blocked.md](scraping-blocked.md) for the earlier state of this evidence, from
before a Firecrawl key was available — kept for the record.
