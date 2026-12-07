# Argument-0010: Retention at Rank II

|                 |              |
| --------------- |--------------|
| **Report Date** | 2026/12/07   |
| **Sponsored by** | N/A (not claiming a salary) |
| **Submitted by**| Serban Iorga |



## Member details

- Matrix username: `@serban.iorga:parity.io`
- Polkadot address: `14oHMAJ5btnDCusHrTWraw1wTsLJwZeqPDLxusm1R1Zh3Vxa`
- Current rank: `2`
- Date of initial induction: `2024/04/22`
- Date of last report: `2026/08/20`
- Link to last report: https://github.com/polkadot-fellows/Evaluations/pull/334
- [Subsystems](../../subsystems.md) developed/maintained:
    - Nodes (SDK, Omni-Node, RPCs, Light-clients, tooling)
    - Trustless bridges


## Reporting period

- Start date: `2026/08/21`
- End date: `2026/12/07`


## Argument

During this reporting period I worked mainly on the Metanode effort:

- **Public RPC endpoints** ([rpc-endpoints#2](https://github.com/polkadot-fellows/rpc-endpoints/pull/2)): created the
  [`rpc-endpoints`](https://github.com/polkadot-fellows/rpc-endpoints) repo, a curated list of public RPC endpoints
  for the system chains, with schema validation and periodic endpoint checks. We later decided to rely on light
  clients where possible, but the list remains a fallback.
- **Authority discovery for collators**: on parachains with many collators, a freshly built block can take multiple
  hops to reach the next author, each hop adding a block announce, request and response. When it arrives too late,
  the next author builds on a stale parent, the chain forks and block times increase. With authority discovery (AD), the
  collators find each other through the DHT and connect directly on the block-announce protocol, so blocks reach the
  next authors in 1 hop. This is a prerequisite for increasing the number of collators. I drove
  [polkadot-sdk#12489](https://github.com/paritytech/polkadot-sdk/pull/12489) to completion. It enables AD on Asset Hub
  Westend and People Westend, and adds a generic migration (`parachains_common::ad_migration`) that any parachain can
  use to enable AD support, appending an AD key to the session keys of existing collators. I then ported it to Asset Hub 
  and People on Polkadot and Kusama, and to Bulletin Polkadot
  ([runtimes#1403](https://github.com/polkadot-fellows/runtimes/pull/1403)).
- **WebRTC enabled by default** ([polkadot-sdk#14028](https://github.com/paritytech/polkadot-sdk/pull/14028)):
  makes validators and collators start the WebRTC endpoint by default, so that metanodes expose it out of the box.
- **Node operator documentation**
  ([polkadot-docs#1756](https://github.com/Polkadot-Community-Foundation/polkadot-docs/pull/1756)): updated the
  guides for running validator and collator nodes.

Other work:

- **MMR ancestry proof hardening**: the ancestry proof verification now checks that the positions of the proof items
  are the expected ones ([merkle-mountain-range#12](https://github.com/paritytech/merkle-mountain-range/pull/12)),
  and `pallet-beefy-mmr` also checks the leaf count when verifying an ancestry proof
  ([polkadot-sdk#13909](https://github.com/paritytech/polkadot-sdk/pull/13909)). Upgraded `polkadot-sdk` to the
  fixed MMR library ([polkadot-sdk#13963](https://github.com/paritytech/polkadot-sdk/pull/13963)).


## Voting record

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities                                               | Comments |
|---|---------------------|---|--------------------------------------------------------------------------|----------|
|I  | 90%                 |N/A   |                                                                          |          |
|II | 80%                 |N/A   | I have voted on 0 out of 0 referenda in which I was eligible to vote.   |          |
|III| 70%                 |100%  |                                                                          |          |
|IV | 60%                 |90%   |                                                                          |          |
|V  | 50%                 |80%   |                                                                          |          |
|VI | 40%                 |70%   |                                                                          |          |


## Misc

- [ ] Question(s):

- [ ] Concern(s):

- [ ] Comment(s):
