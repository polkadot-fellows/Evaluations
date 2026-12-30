# Argument-0011: Retention at Rank II

|                 |                                 |
| --------------- |---------------------------------|
| **Report Date** | Date of submission (2026/12/31) |
| **Submitted by**| Branislav Kontur                |
| **Sponsored by**| N/A (no active Fellowship salary drawn) |


## Member details

- Matrix username: @branislav_kontur:parity.io
- Polkadot address: 1HFq3DbX4tqanTLAx2CAToWnHXg6LRLMzSD4JzYCzCQpw5E
- Current rank: 2
- Date of initial induction: 2024/05/03
- Date of last report: 2026/09/24
- Link to last report: [Argument-0010 (PR #350)](https://github.com/polkadot-fellows/Evaluations/pull/350) ([referendum 628](https://collectives.subsquare.io/fellowship/referenda/628))
- [Subsystems](../../subsystems.md) developed/maintained: System chains (Levity/Bulletin, Capacity/Web3 Storage), Trustless bridges (Polkadot<>Kusama), Runtimes (FRAME, APIs, integrations)


## Reporting period

- Start date: 2026/09/24
- End date: 2026/12/31

## Argument

This summary outlines my work during the reporting period (October–December 2026). I was mainly active in two areas: driving the storage work (**Capacity** and **Levity**), and **reviewing** across the Polkadot SDK, the Fellows runtimes and the storage repositories.

### Storage: Capacity (a.k.a Web3 Storage) and Levity (a.k.a Bulletin)

Most of my time went into pushing Capacity forward, the staked-provider storage system designed by Robert Klotzner ([@eskimor](https://github.com/eskimor)). I help to manage the implementation by creating and triaging issues [[1]](https://github.com/paritytech/web3-storage/issues?q=is%3Aissue+author%3Abkontur+created%3A2026-09-24..2026-12-31), reviewing the team's PRs and doing my share of the code [[2]](https://github.com/paritytech/web3-storage/pulls?q=is%3Apr+author%3Abkontur+created%3A2026-09-24..2026-12-31). I also prepared the security audit scope for the pallet [[3]](https://github.com/paritytech/web3-storage/pull/459) and the provider node [[4]](https://github.com/paritytech/web3-storage/pull/546), and fixed a good part of the security findings.

Levity is live on Polkadot, and I watch over it: the SDK bumps, the releases and bringing the new pallet versions into the Fellows runtimes [[5]](https://github.com/paritytech/polkadot-bulletin-chain/pulls?q=is%3Apr+author%3Abkontur+created%3A2026-09-24..2026-12-31) [[6]](https://github.com/polkadot-fellows/runtimes/pull/1392). I opened the tracking issue with the initial plan for migrating its pallets and the Westend runtime to the Polkadot SDK [[7]](https://github.com/paritytech/polkadot-bulletin-chain/issues/867), and Karol ([@karolk91](https://github.com/karolk91)) did the migration, with my reviews [[8]](https://github.com/paritytech/polkadot-sdk/pull/14232).

Levity is also becoming part of the Metanode, where validators will also collate on the system chains. I helped to prepare Bulletin for it: I reviewed the validator collation work by Paolo ([@sigurpol](https://github.com/sigurpol)) in the Polkadot SDK [[9]](https://github.com/paritytech/polkadot-sdk/pull/13332) and on Bulletin Westend [[10]](https://github.com/paritytech/polkadot-bulletin-chain/pull/856), and tracked the changes needed from the production Bulletin collators [[11]](https://github.com/paritytech/polkadot-bulletin-chain/issues/894).

Looking ahead, together with Cisco ([@franciscoaguirre](https://github.com/franciscoaguirre)) I am preparing the high-level issues and concepts for how Capacity and Levity should work together in the long term [[12]](https://github.com/paritytech/technical-design/issues/13), and how Capacity should integrate with TrUAPI and the Products platform [[13]](https://github.com/paritytech/technical-design/issues/15), with a TrUAPI PoC by Cisco [[14]](https://github.com/paritytech/web3-storage/pull/636).

### Reviews, Fellows runtimes and Polkadot SDK

I was very active in reviewing, mostly in Capacity, Levity, the Polkadot SDK [[15]](https://github.com/paritytech/polkadot-sdk/pulls?q=is%3Apr+reviewed-by%3Abkontur+updated%3A2026-09-24..2026-12-31) and the Fellows runtimes [[16]](https://github.com/polkadot-fellows/runtimes/pulls?q=is%3Apr+reviewed-by%3Abkontur+updated%3A2026-09-24..2026-12-31). I focused on security and hardening fixes, for example in XCM, and on helping external contributors to get their PRs in, from the removal of deprecated code to the Snowbridge updates.

Investigating a benchmarking/weights issue with Sebastian Kunert ([@skunert](https://github.com/skunert)) led us to an on-chain state cleanup. We found that about 3.86 million of the 3.95 million `Balances::Holds` entries on Asset Hub Polkadot were empty [[17]](https://github.com/paritytech/polkadot-sdk/pull/13717#issuecomment-6635580372). The cleanup is already done on Asset Hub Westend [[18]](https://github.com/paritytech/polkadot-sdk/pull/14296), where it made the storage proofs smaller. For the Polkadot and Kusama Asset Hubs I added a permissionless call [[19]](https://github.com/polkadot-fellows/runtimes/pull/1424), which was released in v2.8.0, and the cleanup there is about to be run in the next days.

In the Polkadot SDK I also analysed the XCM asset traps affected by the XCMv3 removal [[20]](https://github.com/paritytech/polkadot-sdk/issues/13915) and proposed extending the try-runtime checks to storage map keys [[21]](https://github.com/paritytech/polkadot-sdk/pull/13713).

### Polkadot<>Kusama bridge relayer

Together with Rohit ([@rosarp](https://github.com/rosarp)) I did the regular maintenance: bumps and relayer releases for the runtime upgrades. I also added a simple [bridge status page](https://paritytech.github.io/parity-bridges-common/).

## Voting record
*Provide your voting record in relation to required thresholds for your rank.*

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
|---|---|---|---|---|
|I  |90%   |N/A   |   |  |
|II |80%   |N/A   | I have voted on 0 out of 0 referenda in which I was eligible to vote (i.e 0 % voting activity).  | There were no referenda I could vote on during the reporting period. |
|III|70%   |100%  |   |  |
|IV |60%   |90%   |   |  |
|V  |50%   |80%   |   |  |
|VI |40%   |70%   |   |  |


## Misc

- [ ] Question(s): 

- [ ] Concern(s): 

- [ ] Comment(s): 
