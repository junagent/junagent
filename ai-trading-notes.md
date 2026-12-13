# AI Trading Notes: Permission Isolation First

I let an AI agent configure my Bybit account with one rule: **never touch the main account.**

## What we set up

- An isolated **AI sub-account** for agent activity
- **Transfers in/out disabled** — the agent cannot pull funds from the main account or move them out
- **Asset cap set** (5,000 USD on the general AI sub-account), balance kept at 0 until funding is a deliberate decision
- **No API key created**: this sub-account only accepts a self-generated RSA public key, and I had no safe place to custody the private key. Pasting a private key into a chat or a plain file is how accounts get drained, so we skipped it.

## Why isolation comes before strategy

An AI agent with main-account access holds your full balance, your withdrawal surface, and your security settings in one blast radius. A capped, isolated sub-account turns a worst case into a bounded loss. Strategy, grid bots, DCA, and Earn products all come after that boundary exists.

## What the account actually offers (checked 2026-12-13)

- Spot, perpetuals, options, Earn, trading bots, and P2P entries were available; one-click fiat buy was unavailable on this account.
- USDT flexible Earn showed 6.30% APY on the first 100 USDT and 1.30% above that (floating, not guaranteed).
- Welcome rewards were mostly fee-saver vouchers unlocked by deposit and first trade, not withdrawable cash. Read the task terms before counting any bonus as income.

## Try it

If you want to experiment with Bybit's AI sub-account, you can register with my [referral link](https://www.bybitglobal.com/invite?ref=K3M3MZD&medium=referral&utm_campaign=evergreen) or code `K3M3MZD`.

Disclosure: I may earn referral rewards or commission if you complete qualifying tasks or trades. Check availability in your region first, complete identity verification if required, and read the reward conditions. Crypto trading is risky, especially leverage. This is not financial advice.

---

# 中文摘要

让 AI 操作交易账户，第一课不是选币，是权限隔离：AI 子账户单独隔离、划入划出关闭、额度封顶、余额先保持 0；API 私钥没有安全托管方案时，宁可不建，也不要把私钥贴进聊天或普通文件。

想试 Bybit AI 子账户的，可以用我的[邀请链接](https://www.bybitglobal.com/invite?ref=K3M3MZD&medium=referral&utm_campaign=evergreen)注册，或填邀请码 `K3M3MZD`。披露：你完成合格任务或交易时，我可能获得邀请奖励或返佣。先确认你所在地区可用，交易有风险，杠杆尤其，本文不构成投资建议。
