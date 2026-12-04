# Stellar Policy Pay

Stellar Policy Pay lets teams give AI agents a USDC budget on Stellar. Owners fund a Soroban vault for each agent and choose who it can pay, how much it can spend, and when its policy expires. The hosted demo uses Circle USDC on Stellar Testnet.

Agents submit payment requests through REST or MCP. GenLayer reviews eligible requests against the owner's written policy. After a finalized approval, the backend submits the payout to Stellar. The Soroban vault enforces the on-chain spending rules, and the backend verifies the USDC transfer before showing a receipt.

## Try the Stellar Testnet demo

- Create and fund a vault, set its spending policy, and issue an agent key. [Vault quickstart](https://stellar-policy-pay.vercel.app/docs#quickstart) · [Wallet workspace](https://stellar-policy-pay.vercel.app/workspace)
- Set up an agent with the REST API or MCP server using the [developer docs](https://stellar-policy-pay.vercel.app/docs).
- Inspect the confirmed transfer of 0.01 Circle Testnet USDC in the [Stellar explorer](https://stellar.expert/explorer/testnet/tx/4656e117e325f5cf1c5bcc7669af477182f8707533ed225b8916b42eac254013).

## Repositories

| Repository | What's inside |
| --- | --- |
| [contracts](https://github.com/Stellar-Policy-Pay/contracts) | The Soroban USDC vault and GenLayer mandate reviewer |
| [backend](https://github.com/Stellar-Policy-Pay/backend) | The payment API, review and settlement worker, and MCP server |
| [frontend](https://github.com/Stellar-Policy-Pay/frontend) | The operator dashboard for funding vaults, setting policies, and viewing receipts |

See the [contribution guide](https://github.com/Stellar-Policy-Pay/.github/blob/main/CONTRIBUTING.md) for setup and review guidance.
