# Argument-0008: Retention at Rank III

|                 |                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------- |
| **Report Date** | 2026/12/21                                                                                  |
| **Submitted by**| Adrian Catangiu                                                                             |
| **Sponsored by**| N/A                                                                                         |


## Member details

- Matrix username: @adrian:parity.io
- Polkadot address: 121dd6J26VUnBZ8BqLGjANWkEAXSb9mWq1SB7LsS9QNTGFvz
- Current rank: III (Fellow)
- Date of initial induction: 2023/06/12
- Date of last report: 2026/06/23
- Link to last report: [Argument-0007: Retention at Rank III](https://github.com/polkadot-fellows/Evaluations/pull/312)
- [Subsystems](../../subsystems.md) developed/maintained:
    - XCM
    - System chains
    - Metanode
    - Trustless bridges
    - BEEFY


## Reporting period

- Start date: 2026/07/01
- End date: 2026/12/31


## Argument

Manifesto 6.4 asks a Fellow to build substantial protocol components, and to support what they
built while it runs 24/7 on a public network. This period I spent mostly focusing on two things: keeping XCM safe in production, and moving Metanode from an idea to deployment on Polkadot.

### Supporting XCM in production

In October, an XCM executor bug was used on Polkadot Asset Hub to break the dotUSD issuance
invariant ([public incident review](https://forum.polkadot.network/t/xcm-incident-review-what-happened-and-what-we-learned/19207)).
The bug had been reported in June and fixed in the SDK through my
[#11910](https://github.com/paritytech/polkadot-sdk/pull/11910). The fix never reached the production runtimes, at least not in time, and many lessons were learned here. I contributed to the initial incident assessment, follow-up mitigations and final fixes.

After the incident, I went back over the executor's transactional behaviour and removed
assumptions it relied on, instead of only fixing the reported paths:

- [More XCM rollback hardening #13704](https://github.com/paritytech/polkadot-sdk/pull/13704): defence in depth directly in the executor, with tests and docs for the assumptions that remain. Backported to stable2606 and stable2609.
- [Hold trapped assets in a dedicated trap account #13716](https://github.com/paritytech/polkadot-sdk/pull/13716): trapped assets used to count towards total issuance while sitting in no account. This is the final step in supporting the sum of balances equals total issuance across all use-cases.
- [Validate `Assets` invariants across XCM versions #14099](https://github.com/paritytech/polkadot-sdk/pull/14099), and making every paid message pay for its own refund ([#14227](https://github.com/paritytech/polkadot-sdk/pull/14227), [#14266](https://github.com/paritytech/polkadot-sdk/pull/14266)).

Smaller fixes in the same spirit: [a batch of fixes](https://github.com/paritytech/polkadot-sdk/pull/13001) for issues found by Bryan's Runtime Whitebox Fuzzer, [BEEFY peer reputation for bad responses](https://github.com/paritytech/polkadot-sdk/pull/12812),
and an [overflow in bridge message counting](https://github.com/paritytech/polkadot-sdk/pull/12926).

### Metanode: one operator set for the network

Today Polkadot pays separately for validators, collators and the infrastructure apps depend on.
Metanode asks validators to take on that node work, so one operator set secures and serves the
network, and costs less in total.

I started this in public with [early thinking on consolidating node services](https://forum.polkadot.network/t/metanode-early-thinking-on-consolidating-node-services/18689) in September, to shape it with operators. Since then:

- **A smaller active set.** I proposed reducing the validator set (now at 320 validators, 80 cores with backing groups of 4), in lockstep with the introduction of new services so that the total spending of the network does not change too much, effectively repurposing hardware spendings from under-used for RC and Parachain Protocol consensus to new services and protocols to be ofered by the Polkadot Products Platform to its devs and users. Jonas proposed the matching [rewards change](https://forum.polkadot.network/t/proposal-to-recalibrate-validator-rewards-for-a-smaller-set-and-the-move-to-metanodes/19231)
- **Validators as collators in the Fellowship runtimes.** I drove the rollout and reviewed the
  runtime work done by Paolo and Serban: collation configured but off
  ([#1395](https://github.com/polkadot-fellows/runtimes/pull/1395)), authority discovery for
  system parachain collators ([#1403](https://github.com/polkadot-fellows/runtimes/pull/1403)),
  and Validators as system chain collattors ([#1410](https://github.com/polkadot-fellows/runtimes/pull/1410)).
  I wrote the purge of stale session keys that has to run before enabling Metanode ([#1441](https://github.com/polkadot-fellows/runtimes/pull/1441)).
- **Metanode v0.1 tested.** I coordinated a small team to glue together Metanode v0.1 using existing node software, test it, benchmark it, and propose updated hardware requirements.  
*Westend RC and system chains are currently operating live with its infra served by Metanode v0.1 nodes.*
- **Operators know what to do.** I published the
  [v0.1 announcement](https://forum.polkadot.network/t/metanode-v0-1-coming-to-polkadot-what-operators-need-to-do/19911) with the updated rewards model, and moved the operator guides and documentation for all the above into a public repo, [paritytech/metanode-docs](https://github.com/paritytech/metanode-docs). v0.1 goes to referendum for Polkadot by end of year.

In my last report I said I was moving from individual contributions to the design and coordination of new components. Metanode is that work starting to land.

### Reviews

I stayed a consistent reviewer for the [Fellowship runtimes](https://github.com/polkadot-fellows/runtimes/pulls?q=is%3Apr+reviewed-by%3Aacatangiu+created%3A2026-07-01..2026-12-31)
(37 reviewed PRs this period) and the
[Polkadot SDK](https://github.com/paritytech/polkadot-sdk/pulls?q=is%3Apr+reviewed-by%3Aacatangiu+created%3A2026-07-01..2026-12-31)
(95 reviewed PRs). Most were in XCM, Snowbridge, and the runtime changes that route fees, dust and slashes to the DAP.

## Voting record

Based on [my membership page](https://collectives.subsquare.io/user/121dd6J26VUnBZ8BqLGjANWkEAXSb9mWq1SB7LsS9QNTGFvz/fellowship) on Subsquare Polkadot Fellowship dashboard, my participation rate in the last 6 months: `Participation Rate 65% Win Rate 100%`.

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
|---|---|---|---|---|
|I  |90%   |N/A   |   |  |
|II |80%   |N/A   |   |  |
|III|70%   |100%  | 65% | I did not vote on any of the M1 JAM interviews proposals as I did not participate in the interviews themselves |
|IV |60%   |90%   |   |  |
|V  |50%   |80%   |   |  |
|VI |40%   |70%   |   |  |
