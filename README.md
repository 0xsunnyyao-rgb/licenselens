# LicenseLens

LicenseLens checks open-source license compliance on-chain: give it a GitHub repo and your intended commercial use, GenLayer validators fetch the authoritative license evidence and agree on COMPLIANT, RESTRICTED or UNKNOWN. No more trusting README badges before adopting a dependency.

## Contract
- Network: GenLayer Studio Next (chain 61997), RPC https://studio-dev.genlayer.com/api
- Address: `0xF79C5ffaDd6CBcd9D4090dcB65A3454054795c61`
- Explorer: https://explorer-studio-dev.genlayer.com/address/0xF79C5ffaDd6CBcd9D4090dcB65A3454054795c61
- Source: `contracts/`

## Methods
- `audit(repo, intended_use)` write
- `get_audit(idx)` / `get_count()` view

## Deploy
```bash
npm install genlayer-js
node deploy.mjs   # reads code, estimates fees (600/600 timeunits), deployContract, waits FINALIZED
```
Note: pin the runner header exactly as in the source; `py-genlayer:test/latest` are rejected.

## Expected verification result
Demo reads the live contract: records = 1, latest verdict `COMPLIANT|MIT` for genlayerlabs/genlayer-studio in closed-source SaaS use.

## Trust model
Validators independently fetch the authoritative evidence and run the LLM
judgment; consensus is on a closed label only (leader/validator via
`gl.vm.run_nondet_unsafe`). External content is fenced as untrusted data to
resist prompt injection. The verdict + evidence URL are stored on-chain.
