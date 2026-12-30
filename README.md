# AI Trading Agents: How They Work and How to Judge One

A **trading agent** is an AI that gathers market information, reasons about it, and decides what to buy, sell or hold. Many projects now use several agents that argue with each other before deciding.

> **On iPhone?** Search **Charlie AI** in the App Store, or [open it here](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-trading-agents-guide&mt=8). Charlie is our AI app that puts investing first.

## The usual team

| Role | Its job |
|---|---|
| Fundamental analyst | Reads sales, profit and debt |
| News and sentiment analyst | Looks for events and mood |
| Technical analyst | Looks at prices and volume |
| Bull and bear researchers | Argue for and against |
| Trader | Turns the argument into a decision |
| Risk manager | Limits the size, or says no |

This is the design described in the [TradingAgents paper](https://arxiv.org/abs/2412.20138), which modelled its agents on a real trading firm.

## Main open-source projects

Star counts were read on December 30, 2026.

| Project | Stars | Good to know |
|---|---|---|
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | 127,892 | The best-known multi-agent framework |
| [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) | 65,331 | Says it is for education only and makes no real trades |
| [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | 44,898 | A personal trading agent you talk to |
| [hsliuping/TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) | 33,510 | A Chinese version of the TradingAgents idea |
| [AI4Finance-Foundation/FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | 8,663 | An agent platform for financial work |
| [Polymarket/agents](https://github.com/Polymarket/agents) | 3,819 | For prediction markets, not stocks |
| [pipiku915/FinMem-LLM-StockTrading](https://github.com/pipiku915/FinMem-LLM-StockTrading) | 978 | A research agent with layered memory |

For a longer list, see [awesome-trading-agents](https://github.com/LLMQuant/awesome-trading-agents).

## Why agents look better in a demo

- **They may remember the answer.** A model trained on last year's news already knows what happened last year.
- **Short tests flatter.** A few good months in a rising market prove little.
- **Winners get picked.** Testing only today's famous companies leaves out the ones that failed.
- **Costs go missing.** Fees, spreads and taxes can eat a small advantage.

[FINSABER](https://arxiv.org/abs/2505.07078) tested this over two decades and more than 100 stocks, and found that the advantages reported earlier shrank a lot.

## Checklist: ten questions for any trading agent

1. Was it tested on dates **after** the model was trained?
2. Over how many years, and through a falling market?
3. On how many companies, including ones that failed?
4. Are fees, spreads and slippage counted?
5. Does it beat buying and holding an index?
6. What was the biggest drop along the way?
7. Do you get the same answer if you run it twice?
8. Can you read the reasons for each decision?
9. Who can place an order: the agent, or only you?
10. What stops it when something goes wrong?

If the project can't answer the first five, treat its results as a demo.

## Agents that trade, and agents that help you think

Not every investing AI should place orders. An agent that helps you understand a business leaves the decision with you. If that is what you want, see [value investing agents](https://github.com/tradingtransformer/value-investing-agents).

**Read next:** [Best AI investing tools](https://www.tradingtransformer.com/blog/best-ai-investing-tools.html) · [How agents are measured](https://github.com/tradingtransformer/trading-benchmark)

## Try Charlie on your iPhone

Search for **Charlie AI** in the App Store, or open it here:

**[Get Charlie AI on the App Store](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-trading-agents-guide&mt=8)**

Then ask about a company you already know. You'll see how it makes money, what could go wrong, and whether the price makes sense. No sign-in needed.

## Who wrote this

We are TradingTransformer Technologies. It began with an idea in New York City in 2019, and we started by scaling transformers on trading. Now we are scaling RSI (recursive self-improvement, AI that helps improve itself) on trading and investing. To us, they are two sides of the same coin: trading is about the price, investing is about the business, and good decisions need both.

We make [Charlie](https://apps.apple.com/us/app/apple-store/id6747843100?pt=127942485&ct=github-trading-agents-guide&mt=8), an iPhone AI app that puts investing first. You ask about a company, and Charlie gives you the case for it, the case against it, and a score out of 100 with the reasons. So we have a side, and we have tried to be fair to everyone else on this page. Nobody paid to be here.

Found a mistake, or a project we should add? Please open an issue.

*For education, not financial advice. Investing involves risk, and AI can make mistakes.*

**More from us:** [Vibe trading](https://github.com/tradingtransformer/vibe-trading-guide) · [Value investing agents](https://github.com/tradingtransformer/value-investing-agents) · [Investing benchmark](https://github.com/tradingtransformer/investing-benchmark) · [Trading benchmark](https://github.com/tradingtransformer/trading-benchmark) · [AI stocks 2027](https://github.com/tradingtransformer/ai-stocks-2027) · [Cybersecurity stocks 2027](https://github.com/tradingtransformer/cybersecurity-stocks-2027) · [Our blog](https://www.tradingtransformer.com/blog/)
