# Argument-0007: Retention at Rank 3

|                 |                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------- |
| **Report Date** | Date of submission (2026/12/14)                                                             |
| **Submitted by**| Andrei Sandu                                                                                |
| **Sponsored by**| N/A                                                                                         |

## Member details

- Matrix username: @sandreim:parity.io
- Polkadot address: 13QdJvnJgfoitjrxESwrCWTaLMN8KvXxufDUucXM6EWGuxqh
- Current rank: 3
- Date of initial induction: 2023/07/18
- Date of last report: 2026/06/04
- Link to last report: [link](0006-sandreim-retain-2026.md)
- [Subsystems](../../subsystems.md) developed/maintained: Parachains (Consensus, PVF, disputes,
  collator protocol), Scalability (Agile Coretime, Async backing, Elastic scaling), JAM (Polkajam)

## Reporting period

- Start date: 2026/06/05
- End date: 2026/12/14

## Argument

In the first part of this period I wrapped up the block confidence work from my previous report and
started working on the release QA automation I proposed earlier this year. Since the end of August
most of my time has gone into JAM. I first took over the remaining work in the guaranteeing
subsystem and then ramped up on the auditing subsystem, where I reviewed the new tranche design and
its implementation. I also contributed significantly to auditing with GP compliance fixes,
refactorings, optimizations and stress testing.

### Parachains and scalability

The parachain authority discovery I started in the previous period got merged
([#11954](https://github.com/paritytech/polkadot-sdk/pull/11954)), and I then enabled it on
Westend Asset Hub, People Chain and our YAP test parachains
([#12489](https://github.com/paritytech/polkadot-sdk/pull/12489)). Block authors now connect
directly to each other, so a new block reaches the next author in 1 hop instead of travelling
through random sync peers.

Other work:

- Hardened the core index checks on both the node and the runtime side
  ([#14116](https://github.com/paritytech/polkadot-sdk/pull/14116)).
- A collator protocol fix ([#14284](https://github.com/paritytech/polkadot-sdk/pull/14284)),
  currently in review.
- Fixed the decoding of UMP signals and made the inherent weight calculation more accurate
  ([#14311](https://github.com/paritytech/polkadot-sdk/pull/14311))

I reviewed 41 merged PRs. Most of them were about the collator protocol revamp and the v4
validator side, approval voting cleanups, v3 candidates and elastic scaling tests, slot based
collator fixes, and a few in backing, approval distribution and PVF.

### JAM: polkajam guaranteeing and auditing

I started with the remaining work in the guaranteeing subsystem, where I improved the guarantor
checks, and also delivered a small block import fix.

Next, I focused on auditing. I reviewed the auditing tranche rework in the Gray Paper
([graypaper#552](https://github.com/gavofyork/graypaper/pull/552)) and updated the networking
protocol spec for announcements and judgements (CE 144 and CE 145) to match it
([jam-np#23](https://github.com/zdave-parity/jam-np/pull/23)), then implemented the changes in
polkajam.

In November and December I went through the auditing subsystem against the GP and fixed the
differences. This work is still ongoing, with more testing and a few things left to implement.

Overall, I authored 21 PRs in polkajam (18 merged, 3 in review) and reviewed 14 others, mostly the
tranche redesign series and a few guaranteeing changes. I also reviewed the GP changes related to
auditing.

### Testing infrastructure

In my previous report I proposed automating the Polkadot SDK release QA
([#12054](https://github.com/paritytech/polkadot-sdk/issues/12054)). I started working on it with
the team and led the effort towards an MVP that allows CI to spin up ephemeral Zombienet forks.
These will soon be used in the PoP CI, and later will become the foundation for release QA
testing.

Note: the polkajam and testing infrastructure repositories are private at the moment, so I did
not include links to them.

## Voting record

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
|---|---|---|---|---|
|III|70%   |100%  | 72.9% | Voted on 70 out of the 96 referenda |

## Misc

- [ ] Question(s):

- [ ] Concern(s):

- [ ] Comment(s):
