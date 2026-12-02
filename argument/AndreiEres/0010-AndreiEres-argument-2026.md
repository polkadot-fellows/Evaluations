# Argument-0010: Retention at Rank II

|                  |                             |
| ---------------- | --------------------------- |
| **Report Date**  | 2026/11/30                  |
| **Submitted by** | Andrei Eres                 |
| **Sponsored by** | N/A (not claiming a salary) |

## Member details

- Matrix username: @andrei:parity.io
- Polkadot address: 1436xp47dm3w1yTvSncsf4cgVLH5dVsgBzMqtHkSx1XjG1Wb
- Current rank: 2
- Date of initial induction: 2024/07/19
- Date of last report: 2026/08/28
- Link to last report: [Argument-0009: Retention at Rank II](https://github.com/polkadot-fellows/Evaluations/blob/main/argument/AndreiEres/0009-AndreiEres-argument-2026.md)
- [Subsystems](../../subsystems.md) developed/maintained:
    - Individuality (Proof-of-Personhood, Statement store)
    - Nodes (SDK, Omni-Node, RPCs, Light-clients, tooling)
    - Parachains (Consensus, PVF execution, disputes, collator protocol)


## Reporting period

- Start date: 2026/08/28
- End date: 2026/11/30


## Argument

During this reporting period, my main focus was bringing the statement-store DHT distribution to a release.

The statement-store is a substrate component that lets web3 applications exchange signed statements across the network. Its original design, where every node stores all statements, cannot scale to large networks. In the previous period we built a proof of concept of the DHT-affinity distribution. In this period we finished the implementation and landed it in stable2611, gated and off by default.

As a team we worked on peer scoring, statement propagation, store limits, and delivery to light clients. Along with it we tested the network at scale and under load, found several problems, and fixed them (see [issue#11932](https://github.com/paritytech/polkadot-sdk/issues/11932)). Now we are working on the next stage, optimization. The first step reduces the bandwidth and the load on a node after a restart (see [issue#13588](https://github.com/paritytech/polkadot-sdk/issues/13588)).

Browsers and mobile apps reach the statement-store through light clients based on smoldot. In the previous periods I added the statement-store support there. In this period I implemented the DHT path and tested it under load (see [issue#11288](https://github.com/paritytech/polkadot-sdk/issues/11288)).

To help developers start building on the statement-store, I wrote three articles for the Parity blog: [what the statement-store is](https://www.parity.io/blog/what-is-polkadot-statement-store), [how to get started with it](https://www.parity.io/blog/how-to-get-started-with-the-polkadot-statement-store), and [how it protects the metadata of encrypted messages](https://www.parity.io/blog/encrypted-messages-metadata-privacy-polkadot).

I also maintain polkadot-introspector, the monitoring tool behind the alerts of our on-call rotation for Polkadot and Kusama. It used to break when a runtime upgrade changed the metadata. I built a proof of concept that decodes chain data without metadata, proved it on Westend, and together with the team we migrated the whole tool (see [issue#970](https://github.com/paritytech/polkadot-introspector/issues/970)).

### Further development

In the next period, I'll continue working on the statement-store optimization.


## Voting record

| Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
| ----- | ------------------- | -------------------- | -------------------------- | -------- |
| I     | 90%                 | N/A                  |                                                                                                 |                                                                                   |
| II    | 80%                 | N/A                  | I have voted on 0 out of 0 referenda in which I was eligible to vote (i.e 0 % voting activity). | There were no referenda during the current period in which I was allowed to vote. |
| III   | 70%                 | 100%                 |                                                                                                 |                                                                                   |
| IV    | 60%                 | 90%                  |                                                                                                 |                                                                                   |
| V     | 50%                 | 80%                  |                                                                                                 |                                                                                   |
| VI    | 40%                 | 70%                  |                                                                                                 |                                                                                   |


## Misc

- [ ] Question(s):

- [ ] Concern(s):

- [ ] Comment(s):
