# Argument-0003: Retention at Rank II

|                  |                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------- |
| **Report Date**  | 2026/12/18                                                                                  |
| **Submitted by** | Karol Kokoszka                                                                              |
| **Sponsored by** | N/A (no active Fellowship salary drawn)                                                     |


## Member details

- Matrix username: @karol:parity.io
- Polkadot address: 1556APd4jcMDRod9SUxfTwGLasqFy3y3QFMGokkBwTdk2tev
- Current rank: II
- Date of initial induction: 2025/05/21
- Date of last report: 2026/09/21
- Link to last report: [Argument-0002: Retention at Rank II](0002-rank-2-retention-2026-09.md), approved by [referendum 626](https://collectives.subsquare.io/fellowship/referenda/626) on 2026/10/07
- [Subsystems](../../subsystems.md) developed/maintained: System chains (Bulletin Polkadot); Runtimes (FRAME, APIs, integrations)
- Salary status: **Passive**. I work full-time at Parity, so per the [Accountability](../../README.md#accountability) rules I do not draw an active salary. In this period I claimed one passive payout, for salary cycle 33.

## Reporting period

- Start date: 2026/09/21
- End date: 2026/12/18


## Argument

My main work in this period was the design of Bulletin data renewal for Polkadot Products, in a TrUAPI RFC with an initial implementation. I also moved the Bulletin pallets into the Polkadot SDK, switched Bulletin Polkadot to slot-based authoring in the Fellowship runtimes, and added tests for collator operators. In governance, I worked on the return of over 7M USD in USDT and USDC to the treasury, of which 3.4M returned through a Whitelisted Caller referendum that I prepared, and I maintained the referendum testing tools.

Section 6.3 of the [Manifesto](https://github.com/polkadot-fellows/manifesto/blob/main/manifesto.pdf) expects a Rank II member to be "a core part of the team", to become "deeply familiar with at least one major area of the protocol" and "increasingly familiar with design considerations typical in protocol development", and to demonstrate "a readiness to be a network maintainer through increased levels of availability". Bulletin is my major area, and I am one of the main contributors to its repository. The data renewal RFC is my design work, and the return of treasury stablecoins shows the availability: I investigated a fault on the live network and fixed it through a whitelisted referendum. Section 6.3.1 requires primary responsibility for the formalisation or implementation of a major component, with review, and a published long-form article. I own the RFC, which is in public review. I was responsible for the move of the Bulletin pallets into the Polkadot SDK and for slot-based authoring in the Fellowship runtimes. I also published a long-form [document](https://hackmd.io/@karolk/HkEGWXBFfl) on the treasury referendum.

### Bulletin Chain

**Bulletin data renewal integration with TrUAPI.** Polkadot Products store their data on Bulletin through TrUAPI. The Bulletin runtime supports data renewal, but Products cannot use it yet. I designed the integration in a TrUAPI RFC and wrote an initial implementation for the Host and the Account Holder ([trinity-user-agents#1833](https://github.com/paritytech/trinity-user-agents/pull/1833)), and I drive the integration work in TrUAPI. The RFC is a draft in review.

**Pallets in the Polkadot SDK.** I moved the Bulletin pallets and the Bulletin Westend runtime into the Polkadot SDK without logic changes ([polkadot-sdk#14232](https://github.com/paritytech/polkadot-sdk/pull/14232)), as phase 1 of [bulletin-chain#867](https://github.com/paritytech/polkadot-bulletin-chain/issues/867). I then regenerated the runtime weights ([polkadot-sdk#14316](https://github.com/paritytech/polkadot-sdk/pull/14316)) and removed the moved code from the Bulletin repository ([bulletin-chain#893](https://github.com/paritytech/polkadot-bulletin-chain/pull/893)). The Bulletin pallets now go through the same review, CI and release process as the other pallets in the SDK.

**Runtime changes.** I switched Bulletin Polkadot to slot-based authoring with `RelayParentOffset = 1`, which reduces parachain forks ([runtimes#1408](https://github.com/polkadot-fellows/runtimes/pull/1408)).

**Tests for collator operators.** In stable2609, the `--blocks-pruning` value of a Bulletin node must be at least the retention period. I moved the Bulletin CI to stable2609, adapted the sync and pruning tests to the new rules, and added tests for the HOP metrics ([bulletin-chain#773](https://github.com/paritytech/polkadot-bulletin-chain/pull/773)).

**Stress testing.** I started the Bulletin stress-testing tool and I maintain it. I added HOP acknowledgements, improved metrics for transactions, and fixes for the HOP fill loops ([bulletin-chain#797](https://github.com/paritytech/polkadot-bulletin-chain/pull/797), merged in December).

### Governance

**Return of treasury stablecoins.** I investigated why USDT and USDC that the treasury acquired on Hydration did not arrive in the treasury. I found the causes and prepared a technical plan to return over 7M USD to the treasury: about 4M from the acquisition of [referendum 1501](https://polkadot.subsquare.io/referenda/1501), and 3.4M through a new referendum. I built and dry-run tested the fix ([document](https://hackmd.io/@karolk/HkEGWXBFfl), [code](https://github.com/karolk91/opengov-hydration-treasury-sweep)) and submitted it as [referendum 1953](https://polkadot.subsquare.io/referenda/1953), which the Fellowship whitelisted in [referendum 627](https://collectives.subsquare.io/fellowship/referenda/627). It stopped the old transfer tasks, added missing proxy delegations, and scheduled the transfer of 1,695,694 USDT and 1,692,612 USDC to the treasury. It was executed on 2026/10/12 and the funds arrived in the treasury.

**Referendum tooling.** I published the [referendum tester](https://github.com/karolk91/polkadot-referenda-tester) on [npm](https://www.npmjs.com/package/polkadot-referenda-tester). I added support for approved and queued referenda ([#74](https://github.com/karolk91/polkadot-referenda-tester/pull/74)) and for pre-calls from a signed origin ([#102](https://github.com/karolk91/polkadot-referenda-tester/pull/102)). Other work includes Bulletin Polkadot support in opengov-cli ([#59](https://github.com/joepetrowski/opengov-cli/pull/59)).


## Voting record

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
|---|---|---|---|---|
|I  |90%   |N/A   |   |  |
|II |80%   |N/A   | I have voted on 0 out of 0 referenda in which I was eligible to vote. | There were no valid referenda I was eligible to vote on |
|III|70%   |100%  |   |  |
|IV |60%   |90%   |   |  |
|V  |50%   |80%   |   |  |
|VI |40%   |70%   |   |  |


## Misc

- [ ] Question(s): 

- [ ] Concern(s): 

- [ ] Comment(s): 
