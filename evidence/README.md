# Evidence

Real, live, unassisted run against `starter_client.py` — full raw transcript in
[demo-transcript.txt](demo-transcript.txt). No `FIRECRAWL_API_KEY` was available for this
run (see [scraping-blocked.md](scraping-blocked.md)), so the demo sequence substitutes a
direct, natural-language-driven insert for the scrape step; everything downstream of that
(storage, display, comparison) is genuinely real, not scripted.

## What's demonstrated

- **Orchestrate a functional multi-agent MCP workflow** — the client connects to all three
  configured MCP servers in one session (`demo-transcript.txt` lines 1–14: `llm_inference`,
  `sqlite`, `filesystem` all initialize; `Connected to 3 server(s)`), and natural-language
  queries get delegated to the right tool across all of them: `scrape_websites` (the custom
  server), `write_query`/`read_query`/`describe_table`/`list_tables` (SQLite), and
  `list_directory`/`list_allowed_directories` (filesystem) — see lines 27, 39–63, 84–114.
  It also shows real self-correction: the first two `write_query` inserts fail
  (`Database error executing query: table pricing_plans has no column named provider_name`,
  lines 40/42) because the model guessed a column name; it then calls `describe_table`
  (line 44) to check the real schema and successfully inserts with the correct columns
  (lines 46–47, confirmed by `Stored 2 pricing plans`, line 24→99 progression).
- **Display recently stored data from DB** — the `show data` command
  (`ChatSession.show_stored_data`) prints both real, just-inserted rows from a real
  `read_query` call, formatted as the assignment specifies (lines 145–153).
- **Demonstrate comparison Q&A** — `"Compare cloudrift ai and deepinfra's costs for deepseek v3"`
  gets a full natural-language answer (lines 100–141) grounded in a real `read_query` against
  the stored data (line 114: `SELECT * FROM pricing_plans WHERE ... LIKE '%cloudrift%' ...`),
  not a canned response — the model explored (tried scraping again, checked the filesystem,
  checked what tables existed) before finding and using the real stored rows.
- **Demonstrate scraping success** — **not achievable**, see
  [scraping-blocked.md](scraping-blocked.md). The model's own handling of the failure is
  itself real evidence of graceful degradation (lines 25–34): it explains plainly that it
  doesn't have Firecrawl access and offers concrete alternatives, rather than hanging or
  crashing.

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
   `"[{'company_name': 'cloudrift_ai', ...}]"`), which `json.loads()` rejects outright
   (`Expecting property name enclosed in double quotes`). Fixed with `ast.literal_eval()`,
   which parses the format actually being sent.

Neither of these would have been caught without an actual live run — both were invisible
in code review and in the (mocked) offline verification done before credentials were
available.
