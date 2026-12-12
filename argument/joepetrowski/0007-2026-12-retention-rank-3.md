# Argument-0007: Retention at Rank 3

|                  |            |
| ---------------- | ---------- |
| **Report Date**  | 2026/12/12 |
| **Submitted by** | Joe        |

## Member details

- Matrix username: @joe:parity.io
- Polkadot address: 15DCWHQknBjc5YPFoVj8Pn2KoqrqYywJJ95BYNYJ4Fj3NLqz
- Current rank: 3
- Date of initial induction: Seeding
- Date of last report: 16 Jun 2026
- Area(s) of Expertise/Interest: Polkadot Runtime

## Reporting period

- Start date: 2026/06/01
- End date: 2026/11/30

## Argument

In my last report, I said that I would turn my attention toward the economics of securing Polkadot.
For the first part of this period, that meant planning work rather than code. In the second part, I
focused on getting code from the SDK onto Polkadot faster.

Most of my planning work in this period went into the roadmap for Metanode, which aims to reduce
the cost of securing Polkadot. This included changes to staking, such as reducing the active
validator set, and how dotUSD and Individuality fit into the system. The Fellowship runtime changes
that route dust, slashes, and treasury burns to the DAP and give the Fellowship control over some
technical parameters are related steps that I reviewed.

Shipping a feature in the SDK does not help users until it reaches a Fellowship runtime release and
gets enacted on-chain. Because our goal is to enable application development on Polkadot, I have
spent most of my recent time shortening that path, both in the SDK and in the Fellowship.

In the Fellowship runtimes, this meant catching up on several months of SDK releases. I started by
updating the SDK dependency to 2609
([#1355](https://github.com/polkadot-fellows/runtimes/pull/1355)) and then to `stable2611`
([#1384](https://github.com/polkadot-fellows/runtimes/pull/1384)). Along the way, I managed
releases [2.5.3](https://github.com/polkadot-fellows/runtimes/pull/1351),
[2.6.0](https://github.com/polkadot-fellows/runtimes/pull/1378), and
[2.7.0](https://github.com/polkadot-fellows/runtimes/pull/1396). Since the end of the period, I have
also released patches [2.7.1](https://github.com/polkadot-fellows/runtimes/pull/1407) and
[2.7.2](https://github.com/polkadot-fellows/runtimes/pull/1413). The shorter time from SDK release
to runtime release means less backport tracking and smaller diffs when changing dependencies.

Each release exposed friction in our CI, which I fixed or helped others fix as it came up. Release
builds no longer break on runtimes with different features, runtime checks no longer fail when a
single RPC endpoint goes down, integration tests work again after a breaking change in zombienet,
and hung jobs no longer tie up our self-hosted runners. I also removed migrations that had already
run on-chain, so they no longer slow down every build and runtime check. Together, these changes
mean that CI fails less often for reasons unrelated to the code, and releases need less manual
attention.

The last step is getting a release enacted on-chain. For that, I made an open source
[governance portal](https://github.com/joepetrowski/governance-portal) for creating and following
the referenda that the Fellowship is involved in:
[polkadot.petrow.ski](https://polkadot.petrow.ski/). It builds system upgrade proposals directly
from a Fellowship release, checks each runtime against the hashes in the release notes, and links
each Fellowship whitelist referendum to the public referendum that it whitelists so that all the
information for an upgrade is in one place. It also shows what a proposal does in plain terms,
such as "System upgrade to version 2.6.0." Other sites show only "Referendum N" until someone edits
the title by hand, and with a whitelist and a public referendum on each of two networks, every
upgrade needs four such edits. The portal reads only from live chain state, so it does not depend
on a third-party indexer.

Looking forward, I plan to continue to improve the release process and runtime logic that will
support application development on Polkadot.

## Voting record

|  Ranks | Activity thresholds | Agreement thresholds | Member's voting activities | Comments |
|---|---|---|---|---|
|I  |90%   |N/A   |   |  |
|II |80%   |N/A   |   |  |
|III|70%   |100%  | 40% | 100% agreement, low activity due to abstention from JAM prize referenda |
|IV |60%   |90%   |   |  |
|V  |50%   |80%   |   |  |
|VI |40%   |70%   |   |  |

## Misc

- [ ] Question(s):

- [ ] Concern(s):

- [ ] Comment(s):
