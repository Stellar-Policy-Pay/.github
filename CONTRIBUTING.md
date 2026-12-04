# Contributing to Stellar Policy Pay

Choose the repository that owns your change. Follow its setup and test instructions, or use its issue chooser to open a bug report or feature request.

- For the Soroban vault and GenLayer reviewer, see the [contracts contribution guide](https://github.com/Stellar-Policy-Pay/contracts/blob/main/CONTRIBUTING.md). [Open a contracts issue](https://github.com/Stellar-Policy-Pay/contracts/issues/new/choose)
- For the payment API, worker, or MCP server, see the [backend setup](https://github.com/Stellar-Policy-Pay/backend#local-setup). [Open a backend issue](https://github.com/Stellar-Policy-Pay/backend/issues/new/choose)
- For the dashboard or developer docs, see the [frontend setup](https://github.com/Stellar-Policy-Pay/frontend#run-locally). [Open a frontend issue](https://github.com/Stellar-Policy-Pay/frontend/issues/new/choose)

## Changes that affect spending

Describe which authority the change affects, such as the owner wallet, the agent’s vault key, or the Stellar executor. Include a test or reproducible Testnet record that shows the expected decision, whether a transfer occurred, and how the caller can verify the outcome. For recovery changes, exercise the original request ID so reviewers can check the result of a retry. [Payment lifecycle](https://stellar-policy-pay.vercel.app/docs#lifecycle) · [Verify a transfer](https://stellar-policy-pay.vercel.app/docs#verification)

## Issues and pull requests

For a bug report, include your environment, steps to reproduce the issue, and what you expected to happen. Share public Stellar Testnet transaction links or redacted logs when they help reproduce the issue.

For a feature request, describe the workflow you're trying to support and what a successful outcome would look like. Link any related issue so the discussion can continue in one place.

Use the template in the pull request description to explain what changed and why, link the issue if there is one, and record the checks you ran and their results.
