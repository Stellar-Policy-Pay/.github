# Stellar Policy Pay

Stellar Policy Pay gives AI agents a USDC budget on Stellar with rules the owner can enforce. An agent can request a payment for a data API or a compute job, and the owner can see exactly what moved on-chain.

## Agents can already pay on Stellar

Stellar supports x402 payments today. An agent can encounter a priced API, authorize a stablecoin payment, and receive the resource after settlement. The engineering problem is deciding how much signing authority that agent should have when it reads untrusted instructions or gets an amount wrong. [Stellar’s x402 announcement](https://stellar.org/blog/foundation-news/x402-on-stellar) · [Stellar payment facilitator](https://developers.stellar.org/docs/build/agentic-payments/x402/built-on-stellar)

In February 2026, the Lobstar Wilde trading agent reportedly made a mistaken transfer on Solana of tokens estimated to be worth roughly $250,000. An agent can hallucinate an amount or select the wrong recipient. If it holds a wallet key with spending authority, that output can become a signed transaction. [Cryptonews reporting](https://cryptonews.com/news/lobstar-ai-crypto-agent-error-rally/) · [Coverage indexed by Google News](https://news.google.com/rss/search?q=Lobstar+AI+250000+after%3A2026-02-01+before%3A2026-04-01&hl=en-US&gl=US&ceid=US:en)

## How controlled spending works

1. **The owner sets the rules.** The owner’s Stellar wallet creates and funds a separate Soroban vault, chooses permitted recipients, sets per-payment and budget limits, and gives the policy an expiry.
2. **The agent requests a payment.** The agent uses a vault-scoped API key over REST or MCP. GenLayer evaluates eligible requests against the owner’s written mandate. The vault key grants request and history access for one vault.
3. **Soroban enforces the rules at payout.** The backend checks the finalized review and signs as the configured executor. The vault checks the signer, recipient, caps, expiry, policy version, and request ID before moving USDC. The backend verifies the transfer before reporting settlement. [Authority and response guide](https://stellar-policy-pay.vercel.app/docs#why-policy)

## Try the Stellar Testnet demo

- Create and fund a vault, set its spending policy, and issue an agent key. [Vault quickstart](https://stellar-policy-pay.vercel.app/docs#quickstart) · [Wallet workspace](https://stellar-policy-pay.vercel.app/workspace)
- Set up an agent with the REST API or MCP server using the [developer docs](https://stellar-policy-pay.vercel.app/docs).
- Follow our first verified payout from a finalized GenLayer approval to a **0.01 Circle Testnet USDC** transfer. The same hosted run recorded a rejected request, asked for more evidence on another, and returned the original receipt on retry. [First Stellar payment](https://stellar.expert/explorer/testnet/tx/4656e117e325f5cf1c5bcc7669af477182f8707533ed225b8916b42eac254013) · [Hosted run record](https://github.com/Stellar-Policy-Pay/backend/blob/main/docs/deployments/hosted-testnet.json)

## Planned: Stellar smart accounts

We plan to pilot passkey-controlled Stellar smart accounts as owners of new Testnet vaults. Soroban custom accounts use C-addresses and programmable authorization. The pilot would cover creating and funding vaults, setting policies, pausing payouts, and withdrawing USDC. Team approvals with multiple signers and optional fee sponsorship are follow-on plans.

Agents would continue to request payments through vault-scoped REST or MCP keys. Soroban would continue to enforce recipient and spending limits, and the backend executor would remain responsible for verifying GenLayer approval. [Stellar custom account example](https://developers.stellar.org/docs/build/smart-contracts/example-contracts/complex-account) · [Stellar Smart Account Kit](https://github.com/stellar/smart-account-kit)

## Repositories

| Repository | What's inside |
| --- | --- |
| [contracts](https://github.com/Stellar-Policy-Pay/contracts) | The Soroban USDC vault and GenLayer mandate reviewer |
| [backend](https://github.com/Stellar-Policy-Pay/backend) | The payment API, review and settlement worker, and MCP server |
| [frontend](https://github.com/Stellar-Policy-Pay/frontend) | The operator dashboard for funding vaults, setting policies, and viewing receipts |

See the [contribution guide](https://github.com/Stellar-Policy-Pay/.github/blob/main/CONTRIBUTING.md) for setup and review guidance.
