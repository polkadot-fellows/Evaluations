# Argument-0002: Retention at Rank I

|                 |                    |
| --------------- | ------------------ |
| **Report Date** | 2026/12/29         |
| **Submitted by**| Stephen Lawrence   |
| **Sponsored by**| Adrian Catangiu (XCM, Trustless bridges) |


## Member details

- Matrix username: `@stevenlawrence:matrix.org`
- Polkadot address: `16Xj1rSgNBtzHch3Jb9SfW7dK749s9WbCqKcwmZCFkR2pnai`
- GitHub: [`Stephenlawrence00`](https://github.com/Stephenlawrence00)
- Current rank: I
- Date of initial induction: 2026/09/16 as a Candidate, promoted to Rank I on 2026/10/06 ([referendum 620](https://collectives.subsquare.io/fellowship/referenda/620))
- Date of last report: 2026/09/17
- Link to last report: [Argument-0001: Promotion to Rank I](https://github.com/polkadot-fellows/Evaluations/blob/main/argument/Stephenlawrence00/0001-Stephenlawrence00-2026-09-promote-to-rank-I.md) ([#345](https://github.com/polkadot-fellows/Evaluations/pull/345))
- [Subsystems](../../subsystems.md) developed/maintained:
    - Economics (Issuance, DAP): most of my time
    - System chains
    - Runtimes (FRAME, APIs, integrations)
    - XCM


## Reporting period

- Start date: 2026/09/17
- End date: 2026/12/29


## Argument

In my last argument I said I wanted to carry the issuance work through to completion, and that is where most of this period went. The goal, set out by [@sigurpol](https://github.com/sigurpol) in [runtimes#1283](https://github.com/polkadot-fellows/runtimes/issues/1283), is that only Asset Hub mints and burns, so its `TotalIssuance` can be trusted as the figure for the whole network. Every other chain has to stop burning locally and send those tokens to Asset Hub: into the DAP on Polkadot, to be burned there on Kusama.

The rest of my time went into cleaning up old session key state on the relay chains, and into PRs from my last argument that still needed work. Where a PR was already listed there, I only describe what has changed since.

### Issuance: sending the remaining fees and burns to Asset Hub

**Polkadot fees, slashes and the old treasury accounts ([runtimes#1380](https://github.com/polkadot-fellows/runtimes/pull/1380), merged, released in 2.8.0).** This is my biggest change of the period. On the relay, slashes, staking reward remainders and XCM delivery fees now go to the DAP, along with 80% of transaction and XCM execution fees. The block author keeps the other 20% and all tips. On Bridge Hub, Bulletin, Collectives, Coretime and People, all of these fees go to the DAP and collators keep the tips.

It also drains the legacy treasury accounts. Since the Asset Hub Migration nothing can spend from them, and the relay's still held 3,065.56 DOT when I checked. Before draining it I confirmed on chain that no approved proposals or bounties were waiting to be paid from it, and added a `pre_upgrade` check for the same thing.

The PR started smaller. [@acatangiu](https://github.com/acatangiu) asked for the migrations, the execution fees and Bulletin to be covered too, and it is a better change for it.

**A fee handler that burned what it was meant to split ([#14256](https://github.com/paritytech/polkadot-sdk/pull/14256), merged).** While reviewing runtimes#1380, @sigurpol suspected that XCM execution fees would be burned instead of reaching the DAP. That turned out to be right. `DealWithFeesSplit` handled a batch of payments correctly, but the XCM trader passes a single one, and that fell through to a default that drops it. I fixed the runtimes and added a test on each chain that buys weight through the real trader, which fails with the old handler. Then I reported it upstream ([#14255](https://github.com/paritytech/polkadot-sdk/issues/14255)) and fixed it in the SDK, so other runtimes using the pallet don't hit the same thing.

**Bulletin Polkadot ([runtimes#1319](https://github.com/polkadot-fellows/runtimes/pull/1319), merged, released in 2.5.1).** Bulletin was the last Polkadot system chain still burning dust, and its XCM delivery fees were going to a treasury account that nothing on the chain can spend. Both now go to the DAP. The accumulation account can't come into existence on its own here, because dust and delivery fees are each below the existential deposit. @sigurpol funded it, and I added a check that fails `try-runtime` if it is ever missing. I scoped this work in [runtimes#1318](https://github.com/polkadot-fellows/runtimes/issues/1318).

Review on this PR also led me to scope [runtimes#1327](https://github.com/polkadot-fellows/runtimes/issues/1327). Six chains, Bulletin included, were timing their transfers to Asset Hub by their own blocks instead of relay chain blocks, so the interval depended on how fast each chain was producing them. I listed the chains to switch and flagged three where keeping the same constant would have halved the interval to 30 minutes. @sigurpol implemented it in [runtimes#1369](https://github.com/polkadot-fellows/runtimes/pull/1369).

**Coretime Kusama ([runtimes#1301](https://github.com/polkadot-fellows/runtimes/pull/1301), merged, released in 2.5.1).** This closes [runtimes#1290](https://github.com/polkadot-fellows/runtimes/issues/1290), which I scoped, and was approved but not merged when I last reported. Coretime revenue now takes the same route to Asset Hub as dust, and a migration retires the old `py/ctbrn` account. During review I replaced an end-to-end test that minted its own revenue with one that teleports KSM in, runs a real coretime sale and checks the exact amount burned. With this in, the Kusama system chain part of runtimes#1283 is done.

**One shared forwarder for Kusama ([#13466](https://github.com/paritytech/polkadot-sdk/pull/13466), merged).** The Kusama runtimes carry their own code to teleport tokens to Asset Hub and burn them. I added `TeleportAndBurnForwarderForAccountId32` to `xcm-builder` so that copy can be dropped. Review turned up a trap: if the runtimes switch before Asset Hub Kusama allows these accounts unpaid execution, the source chain burns the funds, Asset Hub rejects the message, and issuance drifts again. That requirement is now written into the docs and the prdoc.

### Relay chains: stale session key owners

[@xlc](https://github.com/xlc) found 666 entries in Polkadot's `Session::KeyOwner` that point to a validator that no longer holds the key ([runtimes#1425](https://github.com/polkadot-fellows/runtimes/issues/1425)). Nothing in the runtime can clean them up: `purge_keys` only clears keys an owner holds now, and `set_keys` refuses a key that is recorded under someone else.

[runtimes#1433](https://github.com/polkadot-fellows/runtimes/pull/1433) (open, approved by [@bkchr](https://github.com/bkchr)) removes them. Each entry is checked again against live state first, and kept if its owner has changed or any validator holds the key. I ran it with `try-runtime` against a snapshot of live Polkadot state.

Polkadot also has 157 leftover `imon` entries from the old `im-online` pallet, which I wrote up in [runtimes#1434](https://github.com/polkadot-fellows/runtimes/issues/1434). Kusama turned out to have 166 of its own. [runtimes#1438](https://github.com/polkadot-fellows/runtimes/pull/1438) (in review) removes both sets. @sigurpol has asked whether one rule should replace the fixed lists in the two PRs. I posted the weight cost of each option, and I'm happy to merge them into one if reviewers prefer that.

### Earlier PRs I kept working on

**`pallet-proxy` ([#12710](https://github.com/paritytech/polkadot-sdk/pull/12710), approved, waiting to merge).** This began as a set of `try_state` checks, and the checks found a real problem: some proxy lists on the Polkadot, Kusama and Westend Asset Hubs are stored out of order. The pallet looks delegates up with a binary search, so it can miss one that is there. The owner then can't remove that proxy or get the deposit back.

The PR also carries the migration that sorts those lists. Since my last argument I have rewritten it as a multi-block migration, after @bkchr pointed out that a single-block one could read too much at once (Polkadot Asset Hub alone has 4,455 entries). It now repairs one entry per step with a benchmarked weight. [@rockbmb](https://github.com/rockbmb) has helped a lot throughout, and both have approved the new version. I also scoped the two follow-ups that wait on this PR: bringing the migration to the Polkadot and Kusama Asset Hubs ([runtimes#1298](https://github.com/polkadot-fellows/runtimes/issues/1298)), and removing it from the Westend runtimes once it has run ([#13244](https://github.com/paritytech/polkadot-sdk/issues/13244)).

**Spam protection for operational transactions ([#12549](https://github.com/paritytech/polkadot-sdk/pull/12549), approved by @xlc, needs further review).** I didn't cover this one last time. It adds an optional surcharge on `Operational` transactions that is refunded when the call succeeds, so spamming calls that fail gets expensive while honest users pay the same as today. In October I closed a loophole: wrapping a failing call in `batch` or `proxy` reports success, which would have won the refund back. The wrappers now record the inner failure.

**Staking ledger safety ([#12773](https://github.com/paritytech/polkadot-sdk/pull/12773), in review).** This rolls back any staking ledger change that would leave the ledger inconsistent. Review from @sigurpol and [@Ank4n](https://github.com/Ank4n) showed that an already broken ledger could have escaped slashing. I fixed that and added tests for it. A payout that meets a broken ledger still goes through, and now emits an event so the problem is visible.

**`pallet-whitelist` ([#12425](https://github.com/paritytech/polkadot-sdk/pull/12425), in review).** I addressed a round of review on this `try_state` hook in December. It now logs the failing call hash and documents that a preimage can also be unrequested from outside the pallet.

Three more SDK PRs listed as approved last time were merged on 2026/09/18: [#11080](https://github.com/paritytech/polkadot-sdk/pull/11080) (coretime benchmarks), [#11758](https://github.com/paritytech/polkadot-sdk/pull/11758) (benchmarking backend refactor) and [#12900](https://github.com/paritytech/polkadot-sdk/pull/12900) (removing `FreezeIdentifier` and `MaxFreezes` from `pallet-balances`).

### What didn't move

I also said I would expand `try_state` coverage and take on more review. I fell short on both. Apart from `pallet-proxy` and `pallet-whitelist`, my other `try_state` PRs haven't moved, and I did very little reviewing. I have a lot of open PRs, and I'd rather finish those than keep adding to the pile.

Full record since my last report: [runtimes PRs](https://github.com/polkadot-fellows/runtimes/pulls?q=is%3Apr+author%3AStephenlawrence00+updated%3A%3E%3D2026-09-17) · [SDK PRs](https://github.com/paritytech/polkadot-sdk/pulls?q=is%3Apr+author%3AStephenlawrence00+updated%3A%3E%3D2026-09-17)


## Voting record

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
|---|---|---|---|---|
|I  |90%   |N/A   |I have voted on 0 out of 0 referenda in which I was eligible to vote.  |There were no referenda on the Members track, the only track open to Rank I, between my promotion on 2026/10/06 and this report.  |
|II |80%   |N/A   |   |  |
|III|70%   |100%  |   |  |
|IV |60%   |90%   |   |  |
|V  |50%   |80%   |   |  |
|VI |40%   |70%   |   |  |


## Misc

- [ ] Question(s):

- [ ] Concern(s):

- [ ] Comment(s):
