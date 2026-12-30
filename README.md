# Hai for Claude and Cursor

Hai by NINE30 is a quant research platform. It provides point-in-time market data for equities, futures and crypto, server-side analytics, and a strategy platform for backtests, parameter studies and paper trading. This plugin connects Claude to your Hai workspace so you can research an idea, backtest it, and follow it as a paper trade, all from a conversation.

Hai is a research and simulation platform. Nothing it returns is investment advice.

## What's included

| Component | What it does |
|---|---|
| Hai connector | A remote MCP server at `https://hai.nine30.com/api/mcp`. You sign in on Hai's own page with your Hai account. |
| `connect` skill | Checks the connection with an identity read, names the connected workspace and permissions, and helps recover a missing or expired sign-in. |
| `research` skill | The starting point for trading ideas, including "I want to trade ..." requests that don't name Hai. It searches Hai's own instruments and coverage first, confirms the rules in plain words, then builds and backtests the model and links its report and order history. |
| `explain-run` skill | Explains a backtest, study or paper trade from Hai's own records, keeping recorded facts apart from interpretation, and links the report or order history. |
| `live` skill | Checks your existing Live trades and brokerage accounts (status, holdings, orders), read-only. It can also prepare a new Live sleeve as a review link. You check it and start it yourself in Hai. |
| `paper-trade` skill | Starts, checks, reschedules, pauses and stops paper trades. Paper trades use simulated money and never place real orders. |

## Getting started

Add Hai from the plugin directory in Claude or Cursor, then sign in with your Hai account when asked. To check the connection, ask "Connect to Hai and tell me which workspace this is".

You need a Hai account. Sign up at [hai.nine30.com](https://hai.nine30.com). The step-by-step guide for each app is at [hai.nine30.com/connectors](https://hai.nine30.com/connectors).

## What the plugin sends and fetches

- Every tool call goes to `https://hai.nine30.com/api/mcp`, under the access you approve when you sign in. The permissions you choose decide what Claude can do, and you can withdraw them at any time on the [Agent connections](https://hai.nine30.com/agents) page in Hai.
- Read tools (market data, runs, results and orders) run without changing anything. Tools that can overwrite, cancel or stop something that already exists (such as saving a model, cancelling a run, changing when a paper trade decides, stopping a paper trade, changing preferences and the general write tool) are marked destructive. Tools that only add or start something, such as running a backtest or a study and starting, pausing or resuming a paper trade, are not marked destructive.
- Live trading in your own broker account is human-only. The plugin reads Live trades and can prepare a review link, but it never creates, changes, starts or approves anything there.
- The plugin is text only. It runs nothing on your computer.

## Hai's own promotion in results

Hai is made by NINE30, Inc. and has a free plan and paid plans. Some results mention Hai's own paid plans or features:

- When your plan does not include something you asked for, or an allowance is used up, the refusal says so. It can name the paid plan that includes it and link to Hai's plans page.
- When you read a backtest or a paper trade, the result can suggest the next step in Hai, such as a paper trade or a Live setup page.
- Tool descriptions say which features need a paid plan.

There are no affiliate links and no promotion of other companies' products.

## Links

- Setup and usage: [hai.nine30.com/connectors](https://hai.nine30.com/connectors)
- Privacy policy: [hai.nine30.com/privacy](https://hai.nine30.com/privacy)
- Terms: [hai.nine30.com/terms](https://hai.nine30.com/terms)
- Support: use the **Feedback** button in Hai, or ask Claude to file feedback through the connector.
