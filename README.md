# 1inch Aqua Liquidity Observation Lab

Independent MIT-licensed educational proof of concept by LuxeDigitalNest. Aqua allows makers to allocate virtual balances to multiple strategies while assets remain in the maker wallet. This local tool contrasts supplied virtual allocations against wallet balance and Aqua registry allowance for one maker/token/block snapshot. It uses exact integer arithmetic, flags inconsistent block observations and duplicate strategy identities, and reports a shared upper bound rather than treating virtual amounts as independent spendable assets.

## Run
Node.js 22+: `node test.mjs` (17 deterministic logic checks passed before publication). Import `inspect(snapshot)` from `observe.mjs`; see test fixtures for the schema.

This is not a strategy, security audit, price quote, guaranteed liquidity calculation or executable trade. Overlap can be intentional in Aqua. Input is supplied, not authenticated; a partial inventory cannot prove complete exposure. No wallet access, transaction signing, asset movement, token approvals, or claim of adoption. No official code copied. The source of this educational tool is MIT; upstream Aqua/SwapVM retain their own licenses.

## Proposed public-good scope
Add read-only RPC adapters using documented registry views and ERC-20 balance/allowance checks pinned to one block; label incomplete enumeration and unsupported tokens; add reproducible public fixtures, accessible HTML output and developer documentation. Publish tests and limitations, not trading advice.

References: https://github.com/1inch/aqua and https://github.com/1inch/swap-vm. Registry address from official Aqua deployment documentation. Aqua Incubator new intake paused 17 September 2026 per governance update https://gov.1inch.network/t/1ip-xx-aqua-incubator-reallocate-uncommitted-grant-funds-to-a-security-audit-pool/1025. This tool is proposed under the separate Foundation education/tooling route, not a revenue-sharing strategy.
