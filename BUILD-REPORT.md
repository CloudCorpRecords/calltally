# BUILD REPORT — calltally

Clean-room rebuild of `com.koalcheck/koalcheck` v1.0.0
(remote-only MCP server at `https://mcp.koalcheck.com/mcp`),
built 2026-10-28 as a forwarding client. Package: `@reneturcios/calltally`
0.1.0, registry name `io.github.CloudCorpRecords/calltally`.

## Surface built

**LABELLED SUBSET: 21 of the 22 captured tools built**,
one omission recorded below, **AND FLAGGED for
re-triage before any publish wave** (see the
distinctions).

| Tool | Required fields as served |
|------|---------------------------|
| `analyst_views` | `handles` |
| `analyst_debate` | `handles`, `ticker` |
| `search_x` | `query` |
| `ticker_social_sentiment` | `ticker` |
| `stocktwits_symbol` | `ticker` |
| `trending_tickers` | *(none — no `required` key in the capture, served verbatim)* |
| `reddit_attention` | `ticker` |
| `score_ticker` | `ticker` |
| `screen_stocks` | *(none — no `required` key in the capture, served verbatim)* |
| `material_events` | `ticker` |
| `short_volume` | `ticker` |
| `fundamentals` | `ticker` |
| `insider_activity` | `ticker` |
| `wsb_trending` | *(none — no `required` key in the capture, served verbatim)* |
| `analyst_track_record` | `handle` |
| `analyst_recent_calls` | `handle` |
| `ticker_call_history` | `ticker` |
| `tweet_store_stats` | *(none — no `required` key in the capture, served verbatim)* |
| `quote` | `ticker` |
| `leaderboard` | *(none — no `required` key in the capture, served verbatim)* |
| `my_account` | *(none — no `required` key in the capture, served verbatim)* |

Each served tool carries exactly the keys `name`,
`title`, `description`, `inputSchema` — the capture
carries a `title` key per tool, so the fixture carries
it and it is served verbatim. Every `inputSchema`
carries `type: "object"` and `additionalProperties:
false` exactly as captured. Property shapes are served
verbatim, including `analyst_views`' optional `ticker`
(`anyOf` string/null, default `null`) and
`limit_per_analyst` (default 25), `score_ticker`'s
optional `as_of` / `audience` (both default `null`),
`screen_stocks`' defaults (`source` "analysts", `mode`
"bullish", `universe` [], `min_coverage` 0.3, `limit`
25), and `leaderboard`'s defaults (`view` "proven",
`horizon` "21d", `limit` 15). The tool literals were
generated programmatically from
`harness/fixtures/koalcheck-tools-original.json` by the
script at `/tmp/laneb9-calltally-scratch/gen.py`
(parse + re-serialise, spliced into `src/forward.ts`
between the TOOL_DEFS_GENERATED markers) — never
retyped — and the generator's round-trip check
confirmed the spliced block parses back deep-equal to
the fixture's 21 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

The kept surface is read-only analytics over PUBLIC
data: stored public posts by named public analysts,
SEC EDGAR material events (8-K), Form 4 insider
activity, XBRL fundamentals, FINRA short volume,
StockTwits/Reddit retail attention, a market quote,
and descriptive statistics over that public record —
including measured track records of analysts' past
public calls against SPY and a composite ticker score
blending those public components. Nothing is written,
sent, ordered or traded by any tool.

**DISTINCTIONS + FLAG (recorded for the publish gate;
the build is FLAGGED for re-triage before any publish
wave — it joins awardsignal, recallpulse, safesignal,
grantpulse, sitedossier, popreach on the flag list):**
(1) The track-record, leaderboard, composite-score and
stock-screen tools are descriptive measurements over
public data about public securities and public posters'
published calls; they gate nothing, check no exclusion
list, and decide no eligibility — the awardsignal /
popreach distinction. `screen_stocks` ranks public
tickers by that composite; it does not screen people.
(2) `my_account` reads the CALLER's OWN connection
state (membership tier and today's shared live-fetch
quota usage): per-call metering against the caller's
own pre-existing allowance, and the surface carries NO
purchase, top-up or upgrade tool — the tracktrace
pattern. KEPT whole under these distinctions AND
flagged for re-triage before any publish wave.

**OMITTED (asserted absent at registry, MCP-layer and
CLI level in tests):**

- `analyst_profile` — returns an authenticity /
  credibility verdict (a 0–100 credibility score plus
  a high/medium/low "possible-impostor" label) on a
  caller-NAMED person's account: a trust verdict on a
  named person, the legit-check family. The measured
  track record of a poster's public calls is a
  statistic; an impostor label is an identity verdict.
  That line is why this one tool is omitted while the
  descriptive measurements are kept — and why the
  build carries the re-triage flag above.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names and order, the `title` key carried per tool, the
descriptions, the `required` arrays (`handles`;
`handles`, `ticker`; `query`; `ticker` on
`ticker_social_sentiment`, `stocktwits_symbol`,
`reddit_attention`, `score_ticker`, `material_events`,
`short_volume`, `fundamentals`, `insider_activity`,
`ticker_call_history` and `quote`; `handle` on
`analyst_track_record` and `analyst_recent_calls`; and
none for `trending_tickers`, `screen_stocks`,
`wsb_trending`, `tweet_store_stats`, `leaderboard`
and `my_account`), and the property shapes. The
fixture already excludes the omitted tool
(`analyst_profile`), exactly as the spec records.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://mcp.koalcheck.com/mcp`.
- Env override `KOALCHECK_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent, under any environment. Tests assert that no
  `Authorization` header (and no `X-API-Key` header) is sent with an
  empty environment, with a `KOALCHECK_API_KEY`-style variable
  present, and with `AUTHORIZATION` / `API_KEY` /
  `KOALCHECK_TOKEN` variables present.
- Error rendering `calltally error:` text for upstream failures
  — labelled reconstruction.
- Upstream results pass through verbatim, including `isError` and
  extra fields. tools/call is forwarded as streamable-HTTP JSON-RPC:
  initialize (protocolVersion `2025-03-26`) →
  notifications/initialized → tools/call, honouring `Mcp-Session-Id`
  when issued; plain-JSON and SSE replies are both parsed. The
  forwarding core takes an injectable fetch; tests stub the
  upstream — no live network calls in tests, and no live call is
  claimed beyond the coordinator's tools/list capture.

## Deviations

**None.** No write-guard workaround was needed in this session:
the lockfile, `npm ci`, `tsc` build and test suite all ran
through the normal routes (direct `node_modules/.bin/tsc` /
`tsx` binaries), and `dist/` is the direct output of
`tsc` on the validated sources.

## Lockfile

Generated clean from birth (Route 3, clean dir, no
`node_modules`, no pre-existing lockfile):
`npm install --package-lock-only --ignore-scripts --offline`
→ success. Parses as JSON; `name` == `@reneturcios/calltally`;
exactly **128** package entries; sha256
`b3c4ed628315b6d0f1a517d9695801a9cebaef8f73c03a5a25400815191a1b2a`.
`npm ci --ignore-scripts --offline` then succeeded and the
lockfile sha256 was re-verified **unchanged** afterwards.

## server.json

- Description exactly: "Finfluencer track records vs SPY: analyst calls, SEC filings, sentiment and quotes." — **83 characters** (measured from the written file).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/calltally:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio. Dockerfile
  (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/calltally"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/calltally`
  and its smoke test asserts the server name `calltally`.

## Verification (run 2026-10-28, builder session)

1. `npm install --package-lock-only --ignore-scripts --offline`
   → success; lockfile parses, name `@reneturcios/calltally`,
   128 package entries (see Lockfile).
2. `npm ci --ignore-scripts --offline` → success; lockfile
   sha256 unchanged.
3. `tsc --noEmit` (direct `node_modules/.bin/tsc`) → exit 0.
4. `tsc` build → exit 0; `node dist/cli.js --version` → `0.1.0`.
5. Full suite (`tsx --test test/*.test.ts`, direct
   `node_modules/.bin/tsx`) → **87 tests,
   87 pass, 0 fail** (registration-integrity suite deep-equals
   the served tools/list against the fixture's 21 tools, in
   order, at both the registry level and through an
   in-memory-transport MCP `tools/list`, including the
   per-tool `title` keys; per-tool required-field and
   schema-detail assertions; omission-absence assertions
   for `analyst_profile` at registry, MCP-layer and CLI
   level; session handling/reuse, env override, the
   no-Authorization-header assertions under every
   environment, verbatim argument forwarding for all 21
   tools and result pass-through including upstream
   isError, SSE parsing, error rendering as
   `calltally error:` text, MCP-layer validation, and
   CLI behaviour including `--version` printing `0.1.0`
   and unknown commands exiting 2 with usage).
6. Parity (harness, tools-file mode):
   `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/koalcheck-tools-original.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/calltally/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/calltally/parity-out/`
   → **verdict PASS, parity 100.0** (21/21 identical, 0 missing,
   0 extra, no schema diffs). Output in `parity-out/`.
