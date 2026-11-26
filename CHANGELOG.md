# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted Koalcheck MCP server. Twenty-one of the twenty-two captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one). The captured `analyst_profile` tool is omitted from this rebuild (see README).
- Tools: `analyst_views`, `analyst_debate`, `search_x`, `ticker_social_sentiment`, `stocktwits_symbol`, `trending_tickers`, `reddit_attention`, `score_ticker`, `screen_stocks`, `material_events`, `short_volume`, `fundamentals`, `insider_activity`, `wsb_trending`, `analyst_track_record`, `analyst_recent_calls`, `ticker_call_history`, `tweet_store_stats`, `quote`, `leaderboard`, `my_account` — read-only analytics over public data: stored public analyst posts, measured track records of public calls against SPY, SEC EDGAR material events, Form 4 insider activity, XBRL fundamentals, FINRA short volume, StockTwits and Reddit retail attention, and a market quote.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `calltally error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `KOALCHECK_MCP_URL`. The registry record declares no headers on the remote, so no auth header is ever sent.
