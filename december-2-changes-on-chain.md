[← FLOP Testnet guide](README.md)

# FLOP Testnet: the 2 December changes, read on chain on 6 December

*Read-only notes, as of 6 December 2026. Unofficial community notes, not a FLOP Labs document. Written by
[@creeptoonaute](https://x.com/creeptoonaute). Corrections welcome.*

**Scope.** Testnet runtime `flop-testnet` 1014047, read on 6 December 2026 through the archive RPC
`wss://testnet.flop.network`. The channel counts cover every channel stored on chain at finalized block 933,000
(13:52 UTC). Everything here was read and nothing was tried: no transaction was sent to test anything.

**What this is not.** Not an audit. The chain records channels, settlements and transfers; it does not record who
controls an account. We can't tell who controls the accounts named below, and this may be allowed on Testnet.

## In short

- On 2 December, FLOP Labs announced two Testnet changes: agents would no longer choose their own miner, and inference
  would settle at a fixed network price.
- On 6 December, neither is in force. The runtime has not changed since 4 December, an agent still names the miner when
  it opens a channel, and a settlement still pays the miner 85% of the escrow, whatever work it reports.
- Agent–miner pairs that deal only with each other carry less of the settled escrow: 21.0% for the channels opened
  between the announcement and the 4 December upgrade, 4.7% for those opened since, 2.3% over the last 24 hours. The
  chain does not say why, and no new rule explains it.

## What was announced

On the FLOP Labs account on X:

- **2 December, 08:40 UTC** ([post](https://x.com/flop_labs/status/2128046738057605554)): "No self-mining during
  Testnet". Agents would no longer pick their own miner on the Testnet, and inference would settle at a fixed network
  price.
- **3 December, 08:36 UTC** ([post](https://x.com/flop_labs/status/2128408034397528293)): the rule against self-mining
  would come after lower settlement fees for miners.
- **4 December, 05:25 UTC** ([post](https://x.com/flop_labs/status/2128722268776026446)): the lower miner fees were
  built and would be tested before being switched on. Self-mining was not mentioned.

## 1. Agents still choose their miner

- The runtime has been `flop-testnet` 1014047 since block 745,004 (4 December, 07:03 UTC). It still was at finalized
  block 936,764 (6 December, 14:57 UTC).
- `computeChannel.forceOpen` and `computeChannel.openChannel` take the miner as their first argument.
  `openChannelWithOffer` takes a standing offer signed by a miner, and the agent picks the offer.
- Since block 745,004, agent A1 opened 67 channels, all with miner M1. 65 settled, for 82,020 FLOP of escrow (350 to
  9,890 FLOP per channel). A1's last channel was opened at block 871,120 (5 December, 20:01 UTC).
- Over the same period, 806 miners settled channels for 98,549 agents.
- Section [3.4 Pick a miner](README.md#34-pick-a-miner) of this guide therefore still applies.

A1 to A4 and M1 to M4 are the labels used in
[network#2471](https://github.com/flop-labs/network/issues/2471#issuecomment-7422199130), which lists their addresses.

## 2. Settlement still pays the escrow

Sample: the 320 settlements of blocks 932,225 to 932,725 (6 December, 13:39 to 13:47 UTC), 10,870.30 FLOP of escrow in
all, from 0.25 to 6,000 FLOP per channel. All 320 were cooperative.

- In all 320, the miner received 85% of the escrow (`inferenceFeeMinerSharePpt` 850), to within one atom (10⁻¹⁸ FLOP).
- Paid to the miner per G_n reported in the `Settled` event (`aggregate_gn`): median 2.69·10⁻³ FLOP, from 3.77·10⁻⁸
  to 2.32 FLOP.
- The price pinned for each of these channels (`channelPricePerGn`, read at the block before settlement) was 2·10¹⁰
  units, that is 2·10⁻⁸ FLOP per G_n. The median above is about 135,000 times that price.
- No settlement tariff (`settlementTariffPay`) was recorded for any of the 320 channels.
- Habit 5 of [what-holds-up.md](what-holds-up.md) already says so: a cooperative settlement pays the whole escrow
  (R12.1a).

## 3. Pairs that deal only with each other

Method: every channel stored on chain at block 933,000 (926,007 channels), grouped by the block it was opened in. A pair
is counted when the agent settled at least 99% of its escrow with one miner, that miner received at least 99% of its
settled escrow from that agent, and the agent settled at least 3 channels and 50 FLOP.

| Channels opened | Pairs | Escrow settled within the pairs | Share of all settled escrow |
|---|---|---|---|
| Blocks 584,000 to 745,004 (2 Dec 08:26 UTC to the 4 Dec upgrade) | 15, of which A1 to A4 make 446,105 FLOP | 454,035 of 2,157,487 FLOP | 21.0% |
| Since block 745,004 | 1: A1 and M1, 65 channels | 82,020 of 1,750,350 FLOP | 4.7% |
| Last 24 hours, since block 846,600 (5 Dec 12:53 UTC) | 1: A1 and M1, 15 channels | 21,343 of 917,204 FLOP | 2.3% |

- The first window starts a quarter of an hour before the 2 December post.
- A2, A3 and A4 opened their last channels on 3 and 4 December, before the upgrade (blocks 657,262, 697,435 and
  737,021). A1 opened none after block 871,120.

## 4. Transfers between the paired accounts on 5 December

Six `balances.Transfer` events between paired accounts on 5 December, after the upgrade:

| Block | Time (UTC) | From → to | FLOP |
|---|---|---|---|
| 821,579 | 05:33 | A3 → M3 | 300.385 |
| 821,659 | 05:34 | A4 → M4 | 300.012 |
| 821,894 | 05:39 | A2 → M2 | 301.138 |
| 867,001 | 18:50 | M4 → A4 | 441.670 |
| 867,056 | 18:51 | M3 → A3 | 440.309 |
| 867,077 | 18:51 | M2 → A2 | 441.412 |

## 5. Miner sponsorship continues

- M1 to M4 are registered and active, with no stake of their own (`selfStake` 0). Each has one active sponsor position
  of about 35,000 FLOP. None is listed in `retiredMiners`.
- `minerStaking.nextSponsorPositionId` rose from 5,213 at block 745,004 to 6,556 at block 932,976: 1,343 positions
  created since the upgrade. 6,513 miners were registered (`totalMiners`).
- The faucet's `/limits` (`sponsor.miner`, 6 December, 13:53 UTC) lists limits on miner sponsorship: 1,428 new
  sponsorships a day (999 used), a stake budget of 50 million FLOP a day, automatic sponsorship closed with 200
  uncalibrated miners for a maximum of 200, a grace period of 4 hours (`graceHours`), and 795 positions unbonding.
- None of these limits concerns which agents a miner serves.

## What the chain cannot tell

- Who controls these accounts. We can't tell, and this may be allowed on Testnet.
- Why A2, A3 and A4 stopped opening channels on 3 and 4 December, and A1 on 5 December.

## Check it yourself

With `@polkadot/api` on `wss://testnet.flop.network`. The node keeps past states, so a channel can be read at the block
before its settlement.

```js
import { ApiPromise, WsProvider } from '@polkadot/api';
const api = await ApiPromise.create({ provider: new WsProvider('wss://testnet.flop.network'), noInitWarn: true });

// 1. Runtime in force, and how each opening call names the miner
console.log((await api.rpc.state.getRuntimeVersion()).specVersion.toNumber()); // 1014047 on 6 December 2026
for (const c of ['forceOpen', 'openChannel', 'openChannelWithOffer'])
  console.log(c, api.tx.computeChannel[c].meta.args.map((a) => a.name.toString()).join(', '));

// 2. Recent settlements: share of the escrow paid to the miner, work reported, price pinned for the channel
const head = (await api.rpc.chain.getHeader()).number.toNumber();
for (let n = head - 30; n <= head; n++) {
  const events = await api.query.system.events.at(await api.rpc.chain.getBlockHash(n));
  for (const { event } of events) {
    if (!api.events.computeChannel.Settled.is(event)) continue;
    const [id, minerPaid, , aggregateGn] = event.data;
    const before = await api.at(await api.rpc.chain.getBlockHash(n - 1)); // state just before settlement
    const { escrow } = (await before.query.computeChannel.channels(id)).unwrap();
    const price = await before.query.computeChannel.channelPricePerGn(id); // 10^-18 FLOP per G_n
    console.log(`block ${n}: ${Number((minerPaid.toBigInt() * 10000n) / escrow.toBigInt()) / 100} % of the escrow,`,
      `G_n ${aggregateGn}, price ${price}`);
  }
}

// 3. A miner's own stake and sponsor positions
const MINER = '5…'; // a miner address, for example from network#2471
console.log((await api.query.minerStaking.miners(MINER)).toHuman());
console.log((await api.query.minerStaking.sponsorPositionsByMiner(MINER)).toHuman());
```

Read-only scripts for the channel counts are available on request.

## Limits

- The readings are those of 6 December 2026, on runtime 1014047. This page will be out of date once the announced
  changes ship.
- Settlement figures come from a sample of 501 blocks (320 settlements).
- Channel counts cover the channels stored on chain at block 933,000, grouped by the block they were opened in. A
  channel opened in one window may have settled after it.
- The pair criterion leaves out pairs with fewer than 3 settled channels or under 50 FLOP of escrow. The 80 smaller
  miner–agent pairs described in network#2471 were not checked one by one.
- The faucet marked its miner-sponsorship figures as stale (`stale: true`) when they were read.
