# Syndicate

Read-only public market data from [Syndicate](https://syndicate.trade) in your assistant: token, stock-token and perp prices, Polymarket odds, cross-venue views, daily briefs and public trader records.

The plugin connects to the Syndicate MCP server at <https://gateway.syndicate.trade/mcp> over Streamable HTTP. It needs no account and no key. The server returns public data only: it cannot trade, place orders, connect a wallet or see your account, and it sees exactly what a signed-out visitor to syndicate.trade sees. Results are information, not investment advice.

## Skills

| Skill | What it does |
| --- | --- |
| first-run-tour | A short live demo of what the plugin can show |
| asset-lookup | Price, chart and stats for one token, stock token or perp; a perp's order book depth; who traded a token's move and who holds it |
| market-screener | Top movers, volume, newest and ending-soon markets, by category |
| cross-venue-lens | One view of a perp, its Polymarket strike odds and the stock token; where the two disagree |
| funding-carry | Perps where funding pays longs or shorts, how steady it has been and how deep the book is |
| polymarket-ladder | Strike ladders and bracket events checked for odds that contradict each other or are too thin |
| prediction-markets | Polymarket events, odds, history, order book depth, top holders and who traded a window |
| morning-brief | Majors, BTC's week, gainers, losers and the busiest predictions |
| trader-records | Top traders and a public trader's record, holdings and activity |
| trader-story | A profile of one public trader's style and recent moves |
| top-traders-holdings | What the top traders on Hyperliquid, Polymarket or Syndicate hold |

## Support

<https://syndicate.trade/support> · [Privacy](https://syndicate.trade/privacy) · [Terms](https://syndicate.trade/terms)

See [LICENSE](LICENSE): all rights reserved; no license is granted at this time.
