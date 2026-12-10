# Argument-0011: Promotion to Rank III

|                  |                             |
| ---------------- | --------------------------- |
| **Report Date**  | 2026/12/01                  |
| **Submitted by** | Andrei Eres                 |
| **Sponsored by** | N/A (not claiming a salary) |

## Member details

- Matrix username: @andrei:parity.io
- Polkadot address: 1436xp47dm3w1yTvSncsf4cgVLH5dVsgBzMqtHkSx1XjG1Wb
- Current rank: 2
- Date of initial induction: 2024/07/19
- Date of last report: 2026/11/30
- Link to last report: [Argument-0010: Retention at Rank II](https://github.com/polkadot-fellows/Evaluations/pull/375)
- [Subsystems](../../subsystems.md) developed/maintained:
    - Individuality (Proof-of-Personhood, Statement store)
    - Nodes (SDK, Omni-Node, RPCs, Light-clients, tooling)
    - Parachains (Consensus, PVF execution, disputes, collator protocol)


## Reporting period

- Start date: 2024/07/19
- End date: 2026/12/01


## Argument

I joined the Fellowship in July 2024 and became a Rank II member in 2025. In these years I worked across the stack: validator node scalability and PVF execution, subsystem and networking benchmarks, the launch of smart contracts on Asset Hub, and network observability with on-call. In the last year my main work has been the statement-store: I took it from an unused substrate component to a protocol that scales to large networks, on full nodes and on light nodes. Below I map this work to the Rank III requirements of the Manifesto.


### Major protocol component

*"…a supporting role in the code-design and a primary role in the implementation of a major protocol component."*

The statement-store lets web3 applications exchange signed statements across the network without storing them on a chain or on a central server. It is designed for short-lived messages, such as a chat or the signaling for a video call. When I started, the component had existed for years, but nobody used it in production.

I played the primary role in its implementation over four steps:
1. **Benchmarks.** I wrote [benchmarks](https://github.com/paritytech/polkadot-sdk/pull/9763) and [tests](https://github.com/paritytech/polkadot-sdk/pull/9884), and found that a node could not serve more than 300 clients. After I fixed a [deadlock](https://github.com/paritytech/polkadot-sdk/pull/9868) in gossiping and optimized the [propagation protocol](https://github.com/paritytech/polkadot-sdk/pull/9912), nodes handled the exchange among 50K clients within one minute.  
2. **Small networks.** I removed the [runtime dependency](https://github.com/paritytech/polkadot-sdk/pull/10787) from statement validation, parallelized [statement processing](https://github.com/paritytech/polkadot-sdk/pull/10617), and added [rate limiting](https://github.com/paritytech/polkadot-sdk/pull/11051). Then we defined a [testing strategy](https://github.com/paritytech/polkadot-sdk/issues/11472), and I implemented it, with an on-call dashboard, a runbook, and recurring load tests. In June 2026 this version ran at Web3 Summit as one of the protocols behind Trinity, where concepts such as a decentralized chat, a payment system, and a PoP game were presented.  
3. **Large networks.** The original design, where every node stores all statements, cannot scale to large networks. With the team we designed the [DHT-affinity distribution](https://github.com/paritytech/polkadot-sdk/issues/11932), where a node stores and receives only the statements close to it or the ones it subscribed to. We built a proof of concept, and then worked on the main parts: affinity filters that peers exchange, peer steering that connects a node to the peers with matching interests, peer scoring, statement propagation, retention and limits of the store, delivery to light nodes, and the rollout in a network with older nodes. I wrote most of the implementation and coordinated the rest. Along with it we tested the network at scale and under load, found several problems, and fixed them. The DHT path landed in [stable2611](https://github.com/paritytech/polkadot-sdk/releases/tag/polkadot-stable2611), gated and off by default.  
4. **Optimization.** After the main part was released, we started the optimization stage. As a small example: after a restart a node now restores the [retention state](https://github.com/paritytech/polkadot-sdk/pull/13868) to drop the statements that it should not keep. A larger problem is still open: a restart of several nodes together slows the delivery of statements to users. I run experiments with a proof of concept and prepare the design of [set reconciliation](https://github.com/paritytech/polkadot-sdk/issues/13588) to solve it.


### A substantial component built alone

*"…enough knowledge and skill to build substantial protocol components alone and with high expectations that they will be completed correctly and to a high standard."*

Browsers and mobile apps reach the statement-store through light nodes. I designed and implemented the statement-store in smoldot from scratch. The [first stage](https://github.com/paritytech/polkadot-sdk/issues/11286) was the basic support and explicit affinity. The goal was a drop-in replacement: an application works through a light node in the same way as through the RPC of a full node. The limits of a light node remain: for example, it skips the CPU-heavy cryptographic checks of a statement, a deliberate choice to keep the client light. To keep the standard high, I also added the first [browser-based tests](https://github.com/paritytech/smoldot/pull/3244) and [zombienet tests](https://github.com/paritytech/smoldot/pull/3191) of the repository, with the CI to run them. The smoldot team now uses them for its own work.

For the [DHT distribution](https://github.com/paritytech/polkadot-sdk/issues/11288) I added a peer topology, peer steering, and routing of statements by topic. Then I ran load tests, and they confirmed that full and light nodes work together. The tests also exposed a few problems: for example, a light node did not try [another replica](https://github.com/paritytech/smoldot/pull/3477) when the first one refused. One problem was in smoldot itself: light nodes kept their connections to the [bootnodes](https://github.com/paritytech/smoldot/issues/3471) and overloaded them. The smoldot team has opened a [fix](https://github.com/paritytech/smoldot/pull/3480) for it.

### Security-conscious design

*"…must function adequately even with a modest minority of malicious users."*

Any peer on a public network can connect to a node of the statement-store, so a node must stay healthy when some peers try to exhaust it. Here are a few examples of this work:

- A node kept up to 320 MiB of known statements for one peer, so many peers together could exhaust its memory. I removed the [per-peer cache](https://github.com/paritytech/polkadot-sdk/pull/12873), moved initial sync to a [resumable cursor](https://github.com/paritytech/polkadot-sdk/pull/12890), and bounded the [outbound](https://github.com/paritytech/polkadot-sdk/pull/12878) and [inbound](https://github.com/paritytech/polkadot-sdk/pull/12991) sends. A peer now costs a node at most 2 MiB.
- Each peer has a limit for statements, for [affinity updates](https://github.com/paritytech/polkadot-sdk/pull/13196), and for [initial sync](https://github.com/paritytech/polkadot-sdk/pull/13298), so one peer cannot take the capacity of a node.
- In the DHT distribution a node [scores](https://github.com/paritytech/polkadot-sdk/pull/12580) its peers by behavior, drops the ones that misbehave, and keeps the useful ones.

### Priorities and tradeoffs

*"…comprehensive knowledge of the overall priorities and tradeoffs in the development and design of a global, decentralised and unstoppable network."*

The statement-store favors privacy, scalability, and decentralization, and in return it relaxes delivery and latency. Here are a few decisions that I made by this rule:

- A full track of the store [rejects](https://github.com/paritytech/polkadot-sdk/pull/13278) a new statement. The first proposal let tracks borrow room from each other. I kept one rule, so the store has a single order of eviction.
- A light node does not [verify signatures](https://github.com/paritytech/smoldot/pull/3344), because the check costs too much CPU for a browser. An application on a light node treats an accepted statement as sent, not as stored.
- Right before the first release I moved the DHT distribution to its own [protocol version](https://github.com/paritytech/polkadot-sdk/pull/13923). No release had shipped it yet, so it was the last moment to split the protocols without supporting both layouts.
- A node turns the DHT distribution on with its own [flag](https://github.com/paritytech/polkadot-sdk/pull/13498). The first plan was to switch all nodes at once. With the flag, old and new nodes work in one [mixed network](https://github.com/paritytech/polkadot-sdk/pull/13497).

### Support of the running network

*"They should be able and willing to support that which they built given that it is running 24/7 on a public network."*

I have been in the on-call rotation for Polkadot and Kusama since 2024. Here are two examples. I was on duty during the [Polkadot incident](https://github.com/paritytech/polkadot-sdk/issues/8414) of May 2025: I communicated with node operators and the community, and took part in the investigation. In October 2026 I traced the [block confidence drop](https://github.com/paritytech/polkadot-sdk/issues/13499) on Asset Hub Kusama to its root cause in the collator logs, and the fix went out in a patch release.

I maintain polkadot-introspector, the monitoring tool behind the alerts of this rotation. Recently with the team we made it more stable: it no longer [depends](https://github.com/paritytech/polkadot-introspector/issues/970) on the metadata, so a runtime upgrade cannot break it.

### Other contributions

Besides the statement-store I worked on other parts of the Polkadot stack.

- **PVF execution.** I made new validators prepare PVF artifacts [one session](https://github.com/paritytech/polkadot-sdk/pull/4791) in advance, which stabilized finality at session boundaries. I added [priority](https://github.com/paritytech/polkadot-sdk/pull/4837) of disputes and approvals over backing to keep finality under high load, and [integrity checks](https://github.com/paritytech/polkadot-sdk/pull/8833) for PVF artifacts after an incident caused by disk corruption on one validator.
- **Benchmarks.** I wrote subsystem benchmarks for [statement-distribution](https://github.com/paritytech/polkadot-sdk/pull/3863) and the [dispute subsystems](https://github.com/paritytech/polkadot-sdk/pull/8828), and benchmarks that compare the network backends on [libp2p](https://github.com/paritytech/polkadot-sdk/pull/6077) and [litep2p](https://github.com/paritytech/polkadot-sdk/pull/6455). They found the payload sizes where litep2p was slower than libp2p, and the networking team [fixed](https://github.com/paritytech/polkadot-sdk/issues/7183) them.
- **Smart contracts launch.** For the launch of Ethereum-compatible smart contracts on Asset Hub I benchmarked the [throughput](https://github.com/paritytech/polkadot-sdk/pull/7979) of contract calls, worked on the trie database, and in foundry-polkadot translated [state changes](https://github.com/paritytech/foundry-polkadot/pull/246) between REVM and PVM and implemented the [CREATE opcode](https://github.com/paritytech/foundry-polkadot/pull/254).

### Advocacy outside the ecosystem

*"…at least three published long-form semi-technical articles concerning Polkadot."*

I wrote three articles for the Parity blog:

- [What is the Polkadot statement store](https://www.parity.io/blog/what-is-polkadot-statement-store)
- [How to get started with the Polkadot statement store](https://www.parity.io/blog/how-to-get-started-with-the-polkadot-statement-store)
- [Metadata privacy of encrypted messages on Polkadot](https://www.parity.io/blog/encrypted-messages-metadata-privacy-polkadot)

### Knowledge sharing within the ecosystem

*"The medium is not important; the impact is everything."*

- [Introduction to subsystem benchmarks](https://forum.polkadot.network/t/what-are-subsystem-benchmarks/8212/) on the Polkadot Forum.
- After I reviewed the possible leaks of statement metadata at a company-wide design review and published an [article](https://www.parity.io/blog/encrypted-messages-metadata-privacy-polkadot) based on it, I became the person that the teams with products on the statement-store come to for advice.
- I onboarded and mentored two engineers:
    - DenzelPenzel took over the testing of the statement-store, from [load tests](https://github.com/paritytech/polkadot-sdk/issues/11535) to the [validation](https://github.com/paritytech/polkadot-sdk/issues/13162) of the DHT distribution, and built its peer topology. The first testing strategy was written under my guidance: I set the direction, reviewed each version, and polished the document. For the validation I defined the goals and tasks, reviewed the work, and finished the last tests myself after DenzelPenzel left the team.
    - For playX18 I prepared a large [first task](https://github.com/paritytech/polkadot-introspector/issues/970) in polkadot-introspector, split into steps that teach how Polkadot stores and exposes its data. The task was finished under my reviews. playX18 then made a node [disconnect](https://github.com/paritytech/polkadot-sdk/pull/13863) a peer that reads statements too slowly, and now works on the optimization of the statement-store. A recent example is the review of a fix for a [flooding peer](https://github.com/paritytech/polkadot-sdk/pull/13896), where my comments changed the design.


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
