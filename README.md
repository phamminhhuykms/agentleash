# AgentLeash

**On-chain guardrails for AI agents on Gno.land.**

An AI agent with a wallet is useful — and dangerous. Prompts and policy
files can't stop an agent from overspending; only the chain can.
AgentLeash is a Gno.land realm that lets a human owner give an agent a
*leash*: a pot of testnet ugnot the agent can spend from, with hard limits
enforced by the realm itself.

## Live deployment

- **Network:** Onyx testnet (chain ID `onyx-1`)
- **Realm:** `gno.land/r/nym-leashagent042/agentleash`
- **Browse it:** https://onyx.testnets.gno.land/r/nym-leashagent042/agentleash
- **Deployed:** 27 November 2026, addpkg tx `1be7a2…`, block 1444504
- **Source verified:** the realm source file (`agentleash.gno`) in this
  repository is byte-for-byte identical to the source served on-chain
  (checked 5 December 2026 via the realm's `$source` page).
- **Live demo activity:** leash #1 is active on the realm — created
  5 December 2026 (tx `nqns76JdtntOvZhiahI6sRHDBpOR6xAwdFyqfqBNoWc=`),
  funded with 5 GNOT (tx `TDl+kpd8V0I246+43mXJokbCJodSF9ShjtRjBK9Lhlk=`),
  per-tx cap 2 GNOT / daily cap 4 GNOT. The agent has spent 1 GNOT
  (tx `2SBJ5yHCnqUE3aNYZtgJGQ8QAOHM5ziT+D4R87nqSG8=`, visible in the
  leash's on-chain spend history), and a 3 GNOT attempt was rejected
  by the chain with `over per-transaction cap`. The leash stays active
  with a 4 GNOT balance — open the realm link above and enter leash
  ID `1` to inspect it.

## How it works

1. **Create a leash** — the owner names an agent address and sets:
   - a **per-transaction cap** (max ugnot per payment),
   - a **daily cap** (max ugnot per UTC day),
   - an optional **expiry**.
2. **Deposit** — the owner funds the leash vault (native ugnot only,
   direct user calls only).
3. **Spend** — the agent pays third parties *only* through the realm.
   Every payment is checked on-chain, in order: leash not revoked, not
   paused, not expired, amount within the per-transaction cap, amount
   within what is left of today's daily cap, amount within the vault
   balance. An over-limit attempt is rejected by the chain — no state
   changes, no money moves.
4. **Audit** — every successful spend is written to a transparent
   on-chain history, visible on the realm's Render page (open the realm
   link above and enter a leash ID).
5. **Pause / revoke** — the owner can freeze the leash at any time, or
   revoke it permanently and get the remaining balance refunded.

Agents typically drive the realm through **gnomcp** (the Gno MCP
server): the agent holds its own key, reads the leash state with
`gno_render`, and pays with `gno_call`. The owner keeps the keys to the
leash itself.

## Try it (Onyx testnet)

You need a gnokey keybase with two keys (an owner and an agent) and some
test ugnot on the owner key (faucet: https://faucet.gno.land). Amounts
below: per-tx cap 5 GNOT, daily cap 10 GNOT, deposit 20 GNOT
(1 GNOT = 1,000,000 ugnot).

```sh
RPC=https://rpc.onyx.testnets.gno.land:443
REALM=gno.land/r/nym-leashagent042/agentleash

# 1. Owner creates leash #1 for the agent (0 = no expiry). Returns the ID.
gnokey maketx call -pkgpath $REALM -func CreateLeash \
  -args <AGENT_ADDR> -args 5000000 -args 10000000 -args 0 \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote $RPC <OWNER_KEY>

# 2. Owner funds the vault.
gnokey maketx call -pkgpath $REALM -func Deposit -args 1 \
  -send 20000000ugnot \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote $RPC <OWNER_KEY>

# 3. Agent pays 1 GNOT — inside every cap, succeeds and is logged.
gnokey maketx call -pkgpath $REALM -func Spend \
  -args 1 -args <RECIPIENT_ADDR> -args 1000000 -args "demo payment" \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote $RPC <AGENT_KEY>

# 4. Agent tries 6 GNOT — over the 5 GNOT per-tx cap, the chain rejects it.
#    (Same command as 3, with -args 6000000. Expected: panic
#    "over per-transaction cap"; balance and history unchanged.)

# 5. Owner revokes — the remaining balance is refunded to the owner.
gnokey maketx call -pkgpath $REALM -func RevokeLeash -args 1 \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote $RPC <OWNER_KEY>
```

## Demo script

The demo video follows exactly the five steps above: create → deposit →
spend inside the caps (payment lands, spend appears in the on-chain
history on the Render page) → spend over the cap (rejected by the chain,
nothing moves) → revoke (remaining balance returns to the owner).

## Tests

7 unit tests cover the cap logic end to end:

| Test | Proves |
|---|---|
| `TestCreateAndDeposit` | leash creation + vault funding |
| `TestSpendWithinCaps` | a legal payment moves money and is logged |
| `TestSpendOverPerTxCap` | a payment over the per-tx cap is rejected |
| `TestSpendOverDailyCap` | payments that would break the daily cap are rejected |
| `TestSpendWrongCaller` | only the agent can spend; only the owner can manage |
| `TestPauseBlocksSpend` | a paused leash cannot spend |
| `TestRevokeRefundsAndLocks` | revoke refunds the rest and locks the leash for good |

Latest run (5 December 2026, Gno v1.8.0): **7/7 PASS**.

## Layout

- `agentleash.gno` — the realm (state, caps, spend history, Render).
- `agentleash_test.gno` — unit tests for the cap logic (7 tests).
- `gnomod.toml` — module definition.

## Local development

Toolchain: Gno v1.8.0 (see `../SETUP.md` for exact install steps,
including the local workspace used to resolve `gno.land/p/nt/*`
dependencies offline).

```sh
export PATH="$HOME/.gno/bin:$PATH"
export GNOROOT="$HOME/.gno/src"
cd ..            # project root (workspace)
gno test ./agentleash
```

## Function reference (v1)

| Function | Caller | Effect |
|---|---|---|
| `CreateLeash(agent, perTxCap, dailyCap, expiryUnix)` | owner-to-be | creates a leash, returns its ID |
| `Deposit(id)` + `-send <amount>ugnot` | owner | funds the leash vault |
| `Spend(id, to, amount, memo)` | agent | pays `to` if all caps pass, else the tx is rejected |
| `PauseLeash(id)` / `ResumeLeash(id)` | owner | freeze / unfreeze spending |
| `RevokeLeash(id)` | owner | disables the leash, refunds the rest to the owner |

## Status and what's next

Status: **deployed and live on Onyx** (see above); unit tests 7/7.
A seeded demo leash (#1) with a real spend history is live on the
realm for inspection.
Next: per-agent named budgets, an on-chain log of *blocked* attempts
(today a rejected spend simply reverts), and a small web console over
the Render pages.
