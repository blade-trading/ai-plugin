# Syndicate

Market data from [Syndicate](https://syndicate.trade) in your assistant: memecoins and other spot tokens with their holders and risk flags, stock-token and perp prices, Polymarket odds, cross-venue views, daily briefs and public trader records.

The plugin connects to the Syndicate MCP server at <https://gateway.syndicate.trade/mcp> over Streamable HTTP. It needs no account: the market data is what a signed-out visitor to syndicate.trade sees. It cannot trade, place orders, connect a wallet or move funds, signed in or not. Results are information, not investment advice.

## Optional sign-in

If you have a Syndicate account, you can sign in to ask about your own profile, portfolio and activity, and to publish a post, a reply or a new bio. You are asked to sign in the first time you ask for one of those, and nothing is published unless you ask for it. Reading your account and posting as you are separate permissions. Disconnect at any time in Syndicate's Settings.

## What it can send or change

Every other tool only reads. These four tools write, and only when you ask or agree:

| Tool | What it does | Who sees it | Needs sign-in |
| --- | --- | --- | --- |
| create_post | Publishes a post on Syndicate under your name | Everyone | Yes |
| reply_to_post | Publishes a reply to a Syndicate post under your name | Everyone | Yes |
| update_bio | Replaces the bio on your Syndicate profile, or clears it | Everyone | Yes |
| send_feedback | Sends a bug report or feature request about these tools to the Syndicate team, linked to your account if you are signed in | The Syndicate team | No |

It has no tool that deletes a post, pays, trades, moves funds or changes who can access your account.

## Skills

| Skill | What it does |
| --- | --- |
| first-run-tour | A short live demo of what the plugin can show |
| asset-lookup | Price, chart and stats for one token, stock token or perp; a perp's order book depth |
| memecoin-scanner | Trending, newly graduated and brand-new coins, filtered by liquidity, age, holders and concentration |
| token-check | One coin's holders, concentration, mint and freeze authority and risk flags, with what is unknown |
| pump-forensics | Who bought and sold during a token's move, who took profit and who still holds |
| wallet-lookup | What a public wallet address holds and its realized record |
| market-screener | Top movers, volume and ending-soon markets across perps, stock tokens and predictions, by category |
| cross-venue-lens | One view of a perp, its Polymarket strike odds and the stock token; where the two disagree |
| funding-carry | Perps where funding pays longs or shorts, how steady it has been and how deep the book is |
| polymarket-ladder | Strike ladders and bracket events checked for odds that contradict each other or are too thin |
| prediction-markets | Polymarket events, odds, history, order book depth, top holders and who traded a window |
| morning-brief | Majors, BTC's week, gainers, losers and the busiest predictions |
| my-account | Your own Syndicate portfolio, activity and profile, and posting as you, after you sign in |
| trader-records | Top traders and a public trader's record, holdings and activity |
| trader-story | A profile of one public trader's style and recent moves |
| top-traders-holdings | What the top traders on Hyperliquid, Polymarket or Syndicate hold |

## Support

[Guide](https://syndicate.trade/mcp) · <https://syndicate.trade/support> · [Privacy](https://syndicate.trade/privacy) · [Terms](https://syndicate.trade/terms)

See [LICENSE](LICENSE): all rights reserved; no license is granted at this time.
