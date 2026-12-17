# enclaus-contract-check for LagrangeCloud

A small [LagrangeCloud](https://lgr.tensorblock.co) agent that checks a smart contract on Robinhood Chain before another agent interacts with it.

Give it a contract address. It runs the free [Enclaus](https://enclaus.dev) exploit check (Kestrel) and reports what came back in a few plain lines. It uses no wallet, no keys and no other services.

> This is an exploit check, not an audit. "No exploit found" does not prove a contract is safe.

## What it does

1. Checks that the input is a valid `0x` address.
2. Calls `GET https://kestrel.enclaus.dev/v1/scan-address/<address>` once.
   - Kestrel fetches the verified source from Sourcify or Blockscout.
   - It deploys the contract on a fresh test chain and tries candidate exploits.
3. Reports the contract name, whether a working exploit was found, how many attempts ran, which conditions were checked, and the caveat.

## Example runs

Input: `Before my agent buys this token on Robinhood Chain, check the contract: 0x23a3141de742A54a397A0cAC3083bd2c8F437735`

```
Contract: PonsV2LauncherToken (0x23a3141de742A54a397A0cAC3083bd2c8F437735)
Result: Kestrel found no working exploit in this check.
Checked: 20 attempts. Conditions: ETH drained by an attacker; ERC-20 drained by an attacker; curve(), deployer() and launchFactory() roles taken over by an attacker.
Caveat: This is not an audit and does not prove the contract is safe; other bugs or other ways to break it may exist.
Next step: Treat this as one input, not a clearance to buy. A human should review the contract before your agent buys.
```

Input: `Check this contract before my agent sends funds to it: 0x000000000000000000000000000000000000dEaD`

```
I couldn't scan 0x000000000000000000000000000000000000dEaD. Kestrel returned HTTP 422: "this address has no verified source on Sourcify or Blockscout, so there is nothing to scan."
This is a rejection, not a result, so Kestrel made no judgment about the contract. Don't read it as safe or unsafe.
```

Both runs used `claude-haiku-5-5` and took 25 s and 8 s.

## Deploy

With the LagrangeCloud CLI, from this folder:

```bash
lgr deploy
```

Or create an agent in the console's browser builder and paste `AGENTS.md` as its instructions and `skills/kestrel-scan` as its skill.

`lgr.yaml` sets:
- model `tensorblock/claude-haiku-5-5`;
- `platform_api: false` and no secrets;
- egress limited to `kestrel.enclaus.dev`;
- 5 minutes and $0.25 per run;
- improvements only when you ask for them.

The example runs above came from the browser builder with the same instructions and skill. That agent used the default egress, so the allow-list in this file is stricter than what was tested.

## Limits

- The free check covers contracts with verified source on Sourcify or Blockscout. Unverified addresses get a 422.
- It allows 3 checks per IP per day and 30 in total per day.
  - Agents that share an IP, as cloud sandboxes can, reach the per-IP cap quickly.
  - For more, ask Enclaus for a partner key, or use the paid scan (`POST https://kestrel.enclaus.dev/v1/scan`, 0.10 USDG over x402, source code in the request). See the [scan API docs](https://enclaus.dev/docs/scan-api).
- Kestrel runs on Enclaus's server, not in an enclave. The source is used in memory for the scan and is not stored.

## Also available as an MCP server

Agents that speak MCP can use the same check through [`@enclaus/mcp`](https://www.npmjs.com/package/@enclaus/mcp) (`enclaus_check_contract`).

## License

MIT
