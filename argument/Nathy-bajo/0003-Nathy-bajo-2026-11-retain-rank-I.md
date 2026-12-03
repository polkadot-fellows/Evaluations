# Argument-0003: Retention at Rank I

|                 |                                    |
| --------------- | ---------------------------------- |
| **Report Date** | 2026/11/30                         |
| **Submitted by**| Nathaniel Bajo                     |
| **Sponsored by**| Alexander Theißen (Revive)         |


## Member details

- Matrix username: @nathanielbajo:matrix.org
- Polkadot address: 1HXh7kCk2Z9Er4TpqF7TPX6ivSnJTECesp44RP7jnP7RCeL
- Current rank: I
- Date of initial induction: 2026/03/12 ([extrinsic](https://collectives.statescan.io/#/extrinsics/8415862-2))
- Date of last report: 2026/08/31
- Link to last report: [Argument-0002: Retention at Rank I](https://github.com/polkadot-fellows/Evaluations/blob/main/argument/Nathy-bajo/0002-Nathy-bajo-2026-08-retain-rank-I.md) ([#339](https://github.com/polkadot-fellows/Evaluations/pull/339)), approved by [referendum 614](https://collectives.subsquare.io/fellowship/referenda/614) and executed on 2026/09/16
- [Subsystems](../../subsystems.md) developed/maintained:
    - Revive (Smart Contracts, EVM precompiles, compatibility): most of my time
    - Runtimes (Engineering, Security, Benchmarking): fellowship runtimes upkeep
    - Nodes (SDK, Omni-Node, RPCs, Light-clients, tooling): ETH RPC in the omni node, JSON-RPC spec


## Reporting period

- Start date: 2026/09/01
- End date: 2026/11/30


## Argument

Same story as last time, really. Almost all of my time this period went into `pallet-revive`. I like digging into how it actually executes a contract, comparing that with what Ethereum clients do, and fixing the places where the two drift apart. A lot of the issues I worked on were filed by Alex ([@athei](https://github.com/athei)) as the Revive assignee, so most of this period was spent clearing items from the Revive backlog rather than picking my own. Outside revive I kept a couple of fellowship runtime PRs going.

Section 6.2 of the [Manifesto](https://github.com/polkadot-fellows/manifesto/blob/main/manifesto.pdf) asks a Rank I member for modest but substantial protocol contributions, giving "identifying and correcting a non-trivial issue in protocol code" as an example, along with active maintenance and knowledge sharing. The work below is mostly that: correctness issues in revive that I found, wrote up, and fixed or have in review.

### Merged in `pallet-revive`

**modexp charged nothing for a zero length modulus.** The modexp precompile returned early with an empty output when `mod_len == 0`, before charging its EIP-2565 cost. So a caller could hand it a huge base and exponent and pay nothing for parsing them. Fixed in [#13203](https://github.com/paritytech/polkadot-sdk/pull/13203) (merged 2026/11/26). It now reads base and exponent like the normal path does, charges the full formula, and only then returns empty, which is what geth and revm do. I left out the even modulus surcharge for this case since the slow `modpow` never runs.

**Storage deposit refunds could come back one unit short.** Refunds were computed through a `FixedU128` ratio, which rounds badly on small numbers (3 bytes stored with a deposit of 3, remove one byte, you got 0 back instead of 1). [#13204](https://github.com/paritytech/polkadot-sdk/pull/13204) (merged 2026/11/03) does it as `deposit * removed / stored` in plain integer math, rounded down. While in there I documented how netting works on `Diff::update_contract` because it took me a while to work it out from the code.

**Production builds accepted a benchmark only syscall.** `list_syscalls()` ignored each host function's `#[cfg]`, so the upload allowlist still contained the `noop` syscall that only exists under `runtime-benchmarks`. Code importing it uploaded fine and then trapped with `InvalidSyscall` when called. Fixed in [#13395](https://github.com/paritytech/polkadot-sdk/pull/13395) (merged 2026/10/26), issue [#13392](https://github.com/paritytech/polkadot-sdk/issues/13392) from Alex.

### Open in `pallet-revive`, all in review

- **EIP-684 collision check** ([#13202](https://github.com/paritytech/polkadot-sdk/pull/13202), approved by @0xRVE). CREATE and CREATE2 used to decide "is this address taken?" by account type, so deploying onto an EIP-7702 delegated EOA went through. Now any address with a nonce, code or a delegation is rejected, and `SELFDESTRUCT` no longer schedules a delegated EOA for deletion. Follows on from the re-entrant CREATE2 fix in my last report. While adding the nonce reset Alex asked for, I found a separate bug: a CREATE2 redeploy fails on master too because the account is left with zero providers. I've flagged it on the PR rather than fold it in.
- **CREATE1 address derivation** ([#13351](https://github.com/paritytech/polkadot-sdk/pull/13351), for [#13294](https://github.com/paritytech/polkadot-sdk/issues/13294)). An origin that never signed anything (fallback accounts, proxies, multisigs, XCM sovereigns) derived CREATE1 from a nonce `CheckNonce` never bumped, so its second deploy collided with `DuplicateContract`, and signers got their nonce bumped twice per deploy. Only the actual signer's first top level instantiation now uses the transaction nonce.
- **Shadowed fallback accounts** ([#13352](https://github.com/paritytech/polkadot-sdk/pull/13352), part of [#13295](https://github.com/paritytech/polkadot-sdk/issues/13295)). A mapped account could still call or deploy as its own fallback account. `call`, `instantiate` and the dry runs now reject a signed origin that isn't the account behind its own address.
- **Issuance drift on terminate** ([#12648](https://github.com/paritytech/polkadot-sdk/pull/12648), approved by @0xRVE and @0xOmarA). Carried over from last period. If someone had already funded an address before a contract was deployed there, terminating the contract reclaimed an ED the pallet never minted and `active_issuance` drifted.
- **prestateTracer diffMode** ([#13749](https://github.com/paritytech/polkadot-sdk/pull/13749), approved by @0xRVE). A constructor writing the same value to a slot twice made the slot disappear from `post`. It now compares against the slot's original empty value. Fixes [#13663](https://github.com/paritytech/polkadot-sdk/issues/13663).
- **eth-rpc reorgs during downtime** ([#13830](https://github.com/paritytech/polkadot-sdk/pull/13830)). If a block got reorged out while the RPC server was stopped, its receipts, transactions and logs survived the restart. The indexer now seeds its fork detection from the database on startup and drops every other block at a height once that height is finalized. Fixes [#13775](https://github.com/paritytech/polkadot-sdk/issues/13775).

### ETH RPC inside the node

This was the "in progress" item last time and it has moved a fair bit. [#12760](https://github.com/paritytech/polkadot-sdk/pull/12760) lets `polkadot-omni-node` serve the Ethereum JSON-RPC itself, talking to the node's in-memory `RpcModule` instead of running a separate `eth-rpc` process over a loopback WebSocket.

Most of this period's work there was review rounds with Alex and Omar. The feature is now properly additive (`experimental-eth-rpc-in-node` compiles it in, `--eth-rpc` turns it on), the feature blocks that were upsetting zepter are gone, metadata is checked in and tested by hashing only `Revive`, `System` and `ReviveApi`, and the tests run in CI with the feature enabled. Alex approved it, and it's waiting on final review to merge.

### Finding a transaction over the JSON-RPC spec

There is still no standard RPC that tells you which block a transaction landed in, so wallets and explorers end up downloading block bodies to find out. I raised this in [json-rpc-interface-spec#181](https://github.com/paritytech/json-rpc-interface-spec/issues/181) and have been working the spec change in [#182](https://github.com/paritytech/json-rpc-interface-spec/pull/182).

The PR had been sitting since May. In November @josepot reviewed it and suggested a much smaller shape, and I reworked it the next day. It is now `archive_unstable_findTransaction`: it takes a `transactionHash` and a required `from` block hash, returns the first block on the best chain that includes the transaction, and returns a well known error (`-32820`) when `from` is unknown or off the best chain. Nodes can index only recent blocks and say so, without having to keep a full index. I also added a short trust section: inclusion can be checked against the header's `extrinsics_root`, while a `null` answer can't be verified trustlessly. Whether nodes should carry the extra index at all is still under discussion with @bkchr and josepot.

### Fellowship runtimes and other bits

- [runtimes#1348](https://github.com/polkadot-fellows/runtimes/pull/1348): replaces every pallet wide wildcard in the proxy filters of all 12 runtimes with explicit call lists, so a call added in a future pallet upgrade stays denied until someone adds it on purpose. Nothing that can be dispatched today changes. Asked for by @bkchr in [runtimes#1347](https://github.com/polkadot-fellows/runtimes/issues/1347).
- [runtimes#1353](https://github.com/polkadot-fellows/runtimes/pull/1353): keeps the `GenesisBuilder` API and presets out of the Asset Hub Polkadot `on-chain-release-build`, which makes the production runtime smaller. For [runtimes#1333](https://github.com/polkadot-fellows/runtimes/issues/1333).
- [#13737](https://github.com/paritytech/polkadot-sdk/pull/13737): the Asset Hub Westend asset conversion benchmarks only ever built foreign asset pairs, so the `AssetsHolder` read for trust backed assets was never measured. Added a `TrustBackedAssetPairFactory` for it. Issue [#13726](https://github.com/paritytech/polkadot-sdk/issues/13726) from Alex.
- Reviewed [#12850](https://github.com/paritytech/polkadot-sdk/pull/12850) (rolling back receipt logs on frame revert in revive).

Older PRs I still have open are listed [here](https://github.com/paritytech/polkadot-sdk/pulls?q=is%3Apr+is%3Aopen+author%3ANathy-bajo), and the revive ones [here](https://github.com/paritytech/polkadot-sdk/pulls?q=is%3Apr+state%3Aopen+label%3AT7-smart_contracts+author%3ANathy-bajo).

### Issues I found and scoped

Most of the fixes above started as issues I dug up and wrote up myself, with a repro, the exact location, and what geth or revm do instead.

Closed this period:

- [#12691](https://github.com/paritytech/polkadot-sdk/issues/12691): modexp charged no weight when `mod_len == 0`.
- [#12692](https://github.com/paritytech/polkadot-sdk/issues/12692): storage deposit refunds and netting.

Still open, with a PR of mine against each:

- [#12641](https://github.com/paritytech/polkadot-sdk/issues/12641): terminating a contract at a pre-funded address inflates active issuance.
- [#11221](https://github.com/paritytech/polkadot-sdk/issues/11221): serving the ETH RPC from inside the node without `subxt`.
- [runtimes#1198](https://github.com/polkadot-fellows/runtimes/issues/1198): removing the Asset Hub migrated pallets from the relays, which today are only call filtered ([runtimes#1208](https://github.com/polkadot-fellows/runtimes/pull/1208), [#1209](https://github.com/polkadot-fellows/runtimes/pull/1209), [#1210](https://github.com/polkadot-fellows/runtimes/pull/1210)).
- [#12330](https://github.com/paritytech/polkadot-sdk/issues/12330) and [#12329](https://github.com/paritytech/polkadot-sdk/issues/12329): deprecated well-known keys and XCM config boilerplate ([#12445](https://github.com/paritytech/polkadot-sdk/pull/12445), [#12352](https://github.com/paritytech/polkadot-sdk/pull/12352)).
All my open issues: [`polkadot-sdk`](https://github.com/paritytech/polkadot-sdk/issues?q=is%3Aissue+state%3Aopen+author%3ANathy-bajo), [`runtimes`](https://github.com/polkadot-fellows/runtimes/issues?q=is%3Aissue+state%3Aopen+author%3ANathy-bajo).

### Next period

Get #12760 merged and help plan how the standalone `eth-rpc` binary gets retired, land the open fixes above, and keep working through the revive issue list with Alex.


## Voting record

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
|---|---|---|---|---|
|I  |90%   |N/A   |I have voted on 0 out of 0 referenda in which I was eligible to vote.  |   |
|II |80%   |N/A   |   |  |
|III|70%   |100%  |   |  |
|IV |60%   |90%   |   |  |
|V  |50%   |80%   |   |  |
|VI |40%   |70%   |   |  |


## Misc

- [ ] Question(s):

- [ ] Concern(s):

- [ ] Comment(s):
