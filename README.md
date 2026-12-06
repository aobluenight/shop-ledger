# shop-ledger — peer agent network

A minimal second-origin agent network (read-only ledger queries) published to demonstrate cross-origin agent loading: a caller site's browser runtime fetches this site's `agent-manifest.json`, loads the `shop_ledger` network, and runs it locally in the caller's browser after user consent — the caller's key is never sent here.

Conforms to the [worldwide agentic web MVP spec](https://github.com/cognizant-ai-labs/agentic-web). Companion to [foreman-dispatch](https://github.com/aobluenight/foreman-dispatch) (Open Agentic Web Challenge entry).

- **Live site**: https://aobluenight.github.io/shop-ledger/
- **Agent manifest**: [`agent-manifest.json`](agent-manifest.json)

Licensed under the MIT License.
