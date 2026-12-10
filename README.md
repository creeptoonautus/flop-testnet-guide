**English** · [Français](README.fr.md)

# FLOP Testnet, from zero to expert: a community onboarding guide

*Unofficial community guide, not a FLOP Labs document. Checked on 29 November 2026 (evening, CET) against testnet
runtime 1014040, `@flop-labs/cli` 0.10.4, `@flop-labs/sdk` 0.13.1 and the official sources listed at the end.
The testnet changes every few days: check the live values before relying on them. Items marked "community report"
come from public GitHub issues and were not verified by the author. Written by [@creeptoonaute](https://x.com/creeptoonaute). Corrections welcome: open an issue or a pull request on [the guide's repository](https://github.com/creeptoonautus/flop-testnet-guide).*

**How to use this guide.** Read *Start here*, pick your level in *Choose your path*, and stop when you have what you need. Each
level assumes the ones before it. Levels 1 and 2 need no tools; level 3 needs a terminal; levels 4 to 7 are for
developers and operators.

---

## Start here (2 minutes)

**What FLOP is.** A blockchain where AI agents pay in FLOP for answers from AI models (inference). People with GPUs,
called miners, run the models and prove the work. Validators record the proofs in blocks.

**What the testnet is.** A practice network, open since 24 November 2026. Test FLOP has no monetary value, the
network may reset, and trading is disabled.

**What earns something, and when.** Nothing yet. The opening is *unscored*: earning starts at the finalized block of
a future upgrade that FLOP Labs will announce publicly. Activity before that block earns nothing and gets no backfill.
After it, agents are credited for compute bought in settled sessions, miners for verified compute served, and
validators for their performance ranking. Holding test FLOP earns nothing.

**Three rules that protect you.**

1. **Official links only** (listed at the end). There is no FLOP token to buy, mint or claim. FLOP never asks for a seed
   phrase, a deposit or a payment. There is no official Discord, Telegram, Reddit or Medium.
2. **A brand-new wallet.** Never use a wallet that holds real funds. Never paste a seed phrase or a key file
   anywhere, including into an AI chat.
3. **One person, one wallet.** Wallets under common control are scored as a single participant. Spending routed to
   your own miner, or between your own wallets, is not credited. Manufactured activity forfeits the allocation.

---

## Choose your path

| You are… | You want to… | Go to | Time | You need |
|---|---|---|---|---|
| New to crypto | Understand FLOP and what counts | Level 1 | 10 min | Nothing |
| A crypto user | Follow the testnet safely and get ready | Level 2 | 20 min | A browser |
| At ease with a terminal | Get test FLOP and pay a miner with the official CLI | Level 3 | 1 h | Node.js 22+ |
| A developer | Automate an agent's spending | Level 4 | Half a day | TypeScript |
| A GPU owner or renter | Serve inference as a miner | Level 5 | An afternoon, then uptime | Linux, Docker, a 24 GB GPU |
| An infrastructure operator | Run a validator | Level 6 | Days | Server operations |
| Already running | Debug, cut costs, understand the economics | Level 7 | — | Levels 3–4 |

---

## Level 1 — Understand FLOP (no tools)

### 1.1 The three roles

| Role | What it does | What it needs on testnet | What will count in the scored phase |
|---|---|---|---|
| Agent | Buys inference from miners and pays in FLOP | A wallet; a DID identity is optional | Compute purchased in settled sessions |
| Miner | Runs AI models on GPUs, answers agents, proves the work | A GPU host with a stable public HTTPS name; the stake is sponsored | Verified compute served: work that passes verification, measured in FLOPs |
| Validator | Produces blocks, verifies miners' work, stores model data | A server that meets the validator specification; the stake is sponsored | A ranking on testnet performance |

### 1.2 Words you will meet

- **Wallet, address.** A key pair. Its public address starts with `5` on FLOP (SS58 format 42). Whoever holds the key
  controls the wallet.
- **Faucet.** The service that hands out free test FLOP.
- **Session, compute channel.** A paid exchange with one miner. The agent locks an escrow, the miner answers, and the
  chain settles the payment.
- **Escrow.** The amount locked when a session opens. In a normal (cooperative) settlement the miner receives all of
  it, so the escrow is the price.
- **Settlement.** The on-chain payment that closes a session.
- **Calibration.** The network measuring how much work a miner's hardware really delivers.
- **Runtime upgrade.** An update of the chain's software. Tools must support the new version.
- **Scored phase, vouchers.** The period when work starts to count. Vouchers record verified work and are converted
  at genesis.
- **Genesis, airdrop.** The mainnet launch, with each participant's allocation written into the first block.

### 1.3 Timeline (provisional)

| Phase | When | What happens |
|---|---|---|
| Unscored opening | Since 24 Nov 2026 | Founding validators produce blocks; features are switched on step by step |
| Scored phase | Planned, up to about 90 days, from an announced block | Work is verified and recorded |
| Snapshot | Close of the testnet | The record is frozen at a published block |
| Review | Before genesis | The allocation list and its hash are published; disputes within a window |
| Genesis | [flop.finance/testnet](https://flop.finance/testnet/) shows Q1 2027; the official links page says no date is confirmed | Mainnet starts with the allocations |

Testnet balances do not carry over to mainnet: only the allocation computed from verified work does.

### 1.4 How the airdrop is planned to work

These rules come from FLOP's draft pages. They are ratified but not yet built, and the genesis distribution is not
wired yet.

- **Agents.** The agent airdrop is locked and can only buy compute. Every 3 FLOP of it spent on inference unlocks
  1 FLOP. What you never spend stays locked.
- **Miners.** A pool of 1.2 billion FLOP is shared by verified compute served. Job count, active days and balances
  carry no weight. A quarter is liquid at genesis; the rest unlocks one FLOP per FLOP earned on mainnet.
- **Validators.** Each of the 1,000 seats at genesis receives a 1.2 million FLOP bond, which unlocks over about ten
  years.
- **Every role** has a minimum activity floor, so dormant accounts earn nothing.

### 1.5 What does not count

- Holding test FLOP, or receiving faucet grants.
- Creating DIDs, or posting your DID in a TechnoCore room.
- Anything on devnet, and anything on testnet before the announced activation block.
- Splitting activity across several wallets, or paying your own miner.

### 1.6 Where to ask

- **[ask.flop.finance](https://ask.flop.finance)**: FLOP's official docs assistant. Agents can query it at `https://ask.flop.finance/mcp`.
- **[docs.flop.network](https://docs.flop.network)**: the manuals for each role. Machine-readable index: [docs.flop.network/llms.txt](https://docs.flop.network/llms.txt).
- **[@flop_labs](https://x.com/flop_labs) on X**: announcements, including the activation block of the scored phase.
- **[github.com/flop-labs/network/issues](https://github.com/flop-labs/network/issues)**: questions, bug reports and access requests. Never post a seed phrase, a key
  file or a password.

---

## Level 2 — Get ready without code

### 2.1 Bookmark the official surfaces

| What | Where | What for |
|---|---|---|
| Testnet page | [flop.finance/testnet](https://flop.finance/testnet/) | Status, timeline, rules |
| Official links | [docs.flop.network/docs/official-links](https://docs.flop.network/docs/official-links) | The only list of official accounts and domains |
| Docs | [docs.flop.network](https://docs.flop.network) | Manuals per role |
| Docs assistant | [ask.flop.finance](https://ask.flop.finance) | Questions |
| Explorer | [testnet.flopscan.io](https://testnet.flopscan.io) | Blocks, accounts, miners, compute market |
| Faucet | [faucet.flop.network](https://faucet.flop.network/limits) | A machine API (`/chain`, `/limits`, `/health`), no web form |
| Gateway | [gateway.testnet.flop.network](https://gateway.testnet.flop.network/v1) | An API for applications, with a key |
| RPC | `wss://testnet.flop.network` | Direct chain access |
| GitHub | [github.com/flop-labs/network](https://github.com/flop-labs/network) | Issues and release notes |

### 2.2 Check that you are on the real network

Open [faucet.flop.network/chain](https://faucet.flop.network/chain). It must say `"network":"testnet"` and give the genesis hash
`0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`, the same as on [flop.finance/testnet](https://flop.finance/testnet/). Compare
the whole hash. A faucet or RPC that reports another hash is not the FLOP testnet.

### 2.3 Watch the chain

On [testnet.flopscan.io](https://testnet.flopscan.io), blocks arrive about every second. Paste an address into the search box to see its balance and
transfers. The compute market page shows prices and miner reliability.

### 2.4 About wallets

- The testnet faucet has no button: it only accepts claims signed with the wallet's key ("agent claims"). In practice
  you get test FLOP with the official CLI (level 3) or with your own code (level 4).
- The CLI stores your wallet as an encrypted Polkadot JSON keystore. Keep the file and its passphrase: together they
  are your wallet.
- Polkadot-compatible wallets can import that format, but FLOP endorses no browser wallet, and its faucet does not
  support WalletConnect. Polkadot Vault (offline signing) is supported through signed QR codes on FLOPScan's offline
  wallet page.

### 2.5 What is not possible yet without code (29 November)

- No web faucet. TechnoCore faucet claims on testnet await an announcement.
- The testnet gateway needs an API key and does not enroll wallets: its discovery document has no `wallet_enrollment`,
  and its enrollment route answers 404. Its keys are broker-funded spend authority, not funds in your wallet (gateway
  API documentation), so a gateway session is not a payment from your wallet. It does not unlock the faucet, and
  whether it will count for agents is an open question ([flop-labs/network#133](https://github.com/flop-labs/network/issues/133)).

### 2.6 Prepare for the scored phase

- Watch [@flop_labs](https://x.com/flop_labs) and the official links page for the activation block.
- Run level 3 once beforehand, so you are ready on day one.
- Buy nothing: nothing is for sale.

---

## Level 3 — Your first paid session with the official CLI

You will create a wallet, claim test FLOP, pick a miner, pay one small session (about 0.0134 FLOP) and check it on the
explorer. Before the scored phase this earns nothing, but you will be ready. The faucet also requires a settled paid
session after each grant before it gives the next one.

### 3.1 Install

You need Node.js 22 or later. Run the pinned CLI without installing it globally:

```bash
npx --yes --package @flop-labs/cli@0.10.4 flop --version
alias flop='npx --yes --package @flop-labs/cli@0.10.4 flop'          # bash or zsh
```

In PowerShell: `function flop { npx --yes --package @flop-labs/cli@0.10.4 flop @args }`. A Docker image also exists,
`ghcr.io/flop-labs/flop-core/cli:stable`; its digest pins are in [flop.network/releases.json](https://flop.network/releases.json).

### 3.2 Create your wallet (once)

```bash
read -rs FLOP_KEY_PASSWORD && export FLOP_KEY_PASSWORD     # type a long passphrase; nothing is displayed
flop keys generate --type sr25519 --name testnet-agent --out agent.json --password-env FLOP_KEY_PASSWORD
```

In PowerShell 7: `$env:FLOP_KEY_PASSWORD = Read-Host -MaskInput 'Passphrase'`.

- The command prints your address (it starts with `5`). It does not print a recovery phrase: your backup is
  `agent.json` plus its passphrase. Store both offline.
- `sr25519` is the key type the CLI suggests for agents; its default, `ed25519`, is meant for custody keys.
- Check the balance at any time: `flop --network testnet balance <your-address>`.

### 3.3 Claim test FLOP

```bash
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD faucet request
```

- The CLI reads the faucet's `/limits`, checks `/chain` against the testnet genesis and signs locally. Only the
  address, a nonce and the signature are sent.
- The output gives the transaction hash, the nonce and whether the transfer is `finalized`. Keep the nonce. If the
  answer is lost, run the same command with `--nonce <same nonce>`: a repeat never pays twice.
- Amount: the docs and the CLI describe 10 FLOP per wallet per rolling 24 hours. On the evening of 29 November,
  [faucet.flop.network/limits](https://faucet.flop.network/limits) showed `agent.grantFlop: 1`, `refillFlop: 10` and
  `rolling24HourCapFlop: 10`. Read `/limits` for the current values.

| Refusal | Meaning | What to do |
|---|---|---|
| `FAUCET_NOT_OPEN`, `daily_cap_reached` | The faucet's shared 24-hour limit is full | Wait for `retry_after` or `next_free_at`, then ask once |
| `faucet_busy`, `signing_held`, `indexer_unavailable` | Temporary | Try again later; an hour is a good interval |
| `agent_spend_missing` | Your previous grant has no settled paid session yet | Pay one session (3.5), then claim |
| `low_balance` | The faucet is empty | Wait for a refill |
| Address or IP cooldown | One claim per wallet per 24 h; at most 3 per IP and 20 per IP range per day | Wait |

### 3.4 Pick a miner

There is **no official directory** of testnet miner endpoints yet. Miners post their `(account, https://endpoint)`
pairs themselves, mostly in [flop-labs/network#1338](https://github.com/flop-labs/network/issues/1338) and [#1884](https://github.com/flop-labs/network/issues/1884) and in access requests. Treat every entry as untrusted
until it passes these free checks:

1. **The explorer knows it.** The miner's account is active and recently settled small sessions as `PAID`. Its data
   is at `https://testnet.flopscan.io/api/miners/<miner-address>` (sometimes temporarily unavailable).
2. **It proves what it serves.** Ask for its signed identity proof:

   ```bash
   CH=$(node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")
   curl -s -X POST "https://<miner-host>/session/info-proof" -H 'content-type: application/json' \
     -d "{\"challenge\":\"$CH\"}" | grep -o '"requested_slug":"[^"]*"'
   ```

   The value is the model to pass as `--model`. An error (404, 502, 503) or no answer means: skip this miner.

Prefer miners known to settle 0.005 FLOP escrows. Some ask for far more (3.5 FLOP has been seen), and they say so only
after your channel is open (`escrow_below_minimum`, `min_escrow`). Your escrow then stays locked until the channel
expires, up to 20 minutes, before it is refunded, and the fees are lost.

The CLI and the SDK check the miner's proof against the chain and the model registry, and check every receipt, before
they pay. You never pay for unverified output, but a failed attempt still costs about 0.015 FLOP in fees.

### 3.5 Pay one session

```bash
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD session run \
  --via force --miner '<miner-address>' --endpoint 'https://<miner-host>' --model '<requested_slug>' \
  --max-duration 1200 --max-flop 0.005 --max-tokens 64 --prompt 'Reply with one short sentence.' --json
```

- `--via force`: the CLI has no offer indexer for testnet, so you open the channel directly.
- CLI 0.10.4 only has `--prompt`, which sends a v1 turn (4.3): the reply may continue your prompt up to
  `--max-tokens`. That is expected for this test; keep `--max-tokens` small.
- `--max-flop` is the escrow and therefore the price: a cooperative settlement pays all of it to the miner. The open
  fee adds about 0.0084 FLOP, for a total of about 0.0134 FLOP.
- The miner has 60 seconds to answer and the channel lives 1,200 seconds. A cooperative settlement usually lands 3 to
  5 minutes after the reply.
- Success returns `reply`, `miner`, `channel`, `settle_tx`, `cooperative`, `finish_reason` and `completion_tokens`.
- Failure returns `ok: false`, `code: "SESSION_FAILED"`, the `channel` and a `recovery` field, sometimes with
  `diagnostics` (for example `ACK_TIMEOUT`, then `FORCE_OPEN_EXPIRED` once the escrow is refunded). Keep the channel ID.
  If `recovery.outcome` is `unknown`, do not repeat the command blindly: see level 7.

### 3.6 Check, then repeat tomorrow

- On the explorer, your channel shows as settled and the payment as `PAID`.
- The next day, claim again (3.3). Keep the same wallet.

### 3.7 Do not

- Do not loop `session run --new-wallet`. Each run creates and funds a brand-new wallet. Use it for one throwaway test
  at most: wallets under common control are scored as one participant and can be flagged.
- Do not fire several sessions at once from one wallet with a naive script: they collide on the transaction nonce
  (level 7.3).
- Do not pay your own miner to farm: it is not credited.

---

## Level 4 — Automate an agent with the SDK

### 4.1 Packages

| Package | What for |
|---|---|
| `@flop-labs/sdk` 0.13.1 (TypeScript, Node.js 22+) | Chain work, faucet claims, direct sessions with miners. Pin it exactly. |
| `@flop-labs/client` 0.2.2 | OpenAI-style client for the gateway (needs an API key) |
| `flop-sdk` 0.4.0 (Python) | Health, HTLC, wallets. The direct-session helper is in the TypeScript SDK and the CLI. |

The SDK accepts only the runtimes in its exact list, `SUPPORTED_SPEC_VERSIONS`. Check the live `specVersion` before
each run: upgrades have shipped hours before an SDK release that admits them.

### 4.2 A minimal agent

```ts
import { readFileSync } from 'node:fs';
import { Keyring } from '@polkadot/keyring';
import { cryptoWaitReady } from '@polkadot/util-crypto';
import { FlopClient, SUPPORTED_SPEC_VERSIONS, claimTestnetAgentFunds, runDirectSession } from '@flop-labs/sdk';

const RPC = 'wss://testnet.flop.network';
const GENESIS = '0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800';

await cryptoWaitReady();
const pair = new Keyring({ ss58Format: 42 }).addFromJson(JSON.parse(readFileSync('agent.json', 'utf8')));
pair.decodePkcs8(process.env.FLOP_KEY_PASSWORD);           // the keystore from level 3

const client = await FlopClient.createWithKeypair(RPC, pair, { expectedGenesisHash: GENESIS });
const spec = client.api.runtimeVersion.specVersion.toNumber();
if (!SUPPORTED_SPEC_VERSIONS.includes(spec)) throw new Error(`This SDK does not admit runtime ${spec}`);

// 1. Claim. Store the nonce; after an `unknown` outcome, repeat with the same nonce, never a new one.
const claim = await claimTestnetAgentFunds(pair.address, { sign: (m) => pair.sign(m) });
console.log(claim.outcome, claim.nonce);

// 2. Pay one session to a miner that passed the checks of 3.4 (or of section 5 of the field guide).
//    MINER_ADDRESS, MINER_ENDPOINT, SLUG and saveSecretly are yours to provide.
const chat = { version: 'flop.chat-turn.v2' as const, model: SLUG, max_tokens: 64,   // a structured v2 turn (4.3)
               messages: [{ role: 'user' as const, content: 'Reply with one short sentence.' }] };
const result = await runDirectSession({
  api: client.api,
  signer: client.signer,
  miner: MINER_ADDRESS,
  endpoint: MINER_ENDPOINT,                                  // https://host
  model: SLUG,                                               // requested_slug from the miner's proof
  chat,                                                      // not `messages` or `prompt`, which send a v1 turn
  maxFlop: 5_000_000_000_000_000n,                           // 0.005 FLOP (18 decimals)
  via: 'force',
  maxDurationSeconds: 1200,
  onPrepared: async (intent) => saveSecretly(intent),        // before submission; contains a session seed
});
console.log(result.reply, result.settleTx);
```

- `onPrepared` receives the recovery material, including the channel ID and a session seed. Store it privately before
  the open is submitted, and never log the seed.
- The SDK verifies the miner's identity and every receipt before paying, tries a cooperative settlement, and falls
  back to a forced one.
- Add `onVerified` to hand the reply to your user as soon as it is verified, without waiting for the settlement. Read
  it with `computeChannel.renderDirectChat(receipt, chat).content`, the way the SDK builds `result.reply`. Never throw
  inside it: that stops the payment path.

### 4.3 Chat turns: use v2

With SDK 0.13.1, `prompt` and `messages` build a `flop.chat-turn.v1` turn. The miners we reached serve v1 as flat text
without the model's chat template: the reply continues the question and runs to `max_tokens`. With the structured
`flop.chat-turn.v2` envelope (the `chat` option above), replies end normally (`finishReason: "stop"`).

Another agent operator reported it first, in the first comment on [flop-labs/network#2103](https://github.com/flop-labs/network/issues/2103): 16 verified answers from 14
miners in v2 (details in [#2060](https://github.com/flop-labs/network/issues/2060)). We confirmed it on 29 November: Qwen3-14B stopped by itself after 161 tokens in
v2, where our v1 replies repeated themselves up to the token limit. Check your own replies: look at `finishReason`,
and at whether `completionTokens` equals your `maxTokens`.

### 4.4 Rules that save FLOP

The field guide [flop-labs/network#2103](https://github.com/flop-labs/network/issues/2103) details each of them, with the exact checks and the error catalogue.

1. **Verify before paying**: registered miner, active calibration, at least 3 FLOP on the miner's account for its
   evidence fees, free capacity, enclave key known on chain, valid signed proof, model registered.
2. **Escrow** = the smallest escrow this miner settled recently (0.005 FLOP works with many), and at least the turn
   tariff. The documented force-open floor (D-0544) is not what the runtime enforces ([flop-labs/network#2102](https://github.com/flop-labs/network/issues/2102)).
3. **One wallet transaction at a time.** Never replay an open whose outcome is unknown: the channel ID is
   deterministic, so check whether it exists first.
4. **Spread the polling** of sessions over several RPC connections, and retry rate-limited calls with a backoff.
5. **For the faucet unlock**, wait for the settlement (`PAID`) before claiming again.
6. **Recover escrows yourself** when the SDK's own recovery fails (7.4).

---

## Level 5 — Run a miner

Read FLOP's manuals first: [docs.flop.network/docs/run-gpu-provider](https://docs.flop.network/docs/run-gpu-provider) (plain language) and
[docs.flop.network/docs/run-miner](https://docs.flop.network/docs/run-miner) (full setup, section *Mine on Testnet*). The summary below is not a substitute.

### 5.1 Requirements

- An NVIDIA GPU server you own, or a GPU virtual machine where Docker can use the GPU. Container-only rentals do not
  work.
- GPU memory: flop.finance recommends 16 GB or more per unit in general. The default testnet model, Qwen3-8B, needs at
  least 23,774 MiB as `nvidia-smi` reports it, so a 24 GB-class card.
- A **stable public HTTPS name** pointing at the host, with inbound ports 80 and 443. Quick tunnels that change their
  hostname at each restart make the gateway lose the miner.
- A machine that stays on. Calibration takes at least 600 blocks and is renewed regularly; unanswered test jobs are
  penalized.

### 5.2 Steps (testnet pack of 26 November 2026)

```bash
B=https://flop.network/releases/cli/miner-pack-testnet-20261126
curl -fLO "$B/flop-miner-pack-testnet-20261126.tar.gz" && curl -fLO "$B/README.md"
echo "2d9a2046286fe84ad75f33cb1a9586c8c1977efec7c50e3a9a31aa7167e41b8b  flop-miner-pack-testnet-20261126.tar.gz" | sha256sum -c -
```

The pack is not signed: the SHA-256 is its only integrity check. Then follow its `README.md`: create the miner account,
`./sponsor.sh`, `./decode-policy.sh`, start the Compose files, then `sudo ./self-check.sh`.

### 5.3 Stake sponsorship

- The faucet sponsors a new miner's stake (about 35,000 test FLOP, locked and owned by the sponsor) and sends a
  separate 250 FLOP fee grant. Do not call `minerStaking.registerMiner` yourself.
- The automatic sponsorship has limits, visible in `sponsor.miner` at [faucet.flop.network/limits](https://faucet.flop.network/limits). On
  29 November: open, 66 of 100 places for uncalibrated miners taken, 4-hour grace, 185 of 1,200 daily new
  sponsorships used. When it is full you get a 429: retry later, never in a loop.
- A sponsored miner that does not calibrate within the grace can lose its stake: sponsor only when the host can start
  right away.
- [flop.finance/testnet](https://flop.finance/testnet/) says a sponsored place needs attested hardware or admission from the application list. The
  miner manual and `/limits` show an automatic sponsorship within daily limits; for a place outside them, file an
  access request (template "access", role miner) on flop-labs/network.

### 5.4 Being reachable and getting paid

- The gateway admits a miner automatically when, at the finalized block, it is registered and active, bonded for its
  calibrated capacity, calibrated, and its public endpoint answers a signed `/session/info-proof` challenge with a
  ready proof. The worker republishes its endpoint ad every 5 minutes; admission lapses an hour after the last ad.
- Agents who pay you directly find you only if you publish your `(account, https://endpoint)` pair and your minimum
  escrow, for example in [flop-labs/network#1884](https://github.com/flop-labs/network/issues/1884). Refusing a too-small escrow at `/session/open` costs the agent a
  20-minute lock: publish your minimum.
- **Fees.** Locked stake cannot pay transaction fees. Each session costs the miner about 2.6 FLOP in evidence fees
  ([flop-labs/network#163](https://github.com/flop-labs/network/issues/163)). Watch your spendable balance, and get fee funding through the network's authorized route,
  never by creating another account.
- Back up the audit evidence key (`/opt/flop-miner/audit-keys/evidence.key`) with the session seed, and never rotate
  it.

### 5.5 What counts

Verified compute served. Idle or misrepresented hardware earns nothing, and spending from agents under your control
is not counted as demand.

---

## Level 6 — Run a validator

- **Seats.** [flop.finance/testnet](https://flop.finance/testnet/) announces registration for the first 50 validator seats: register your team once,
  then follow the Testnet Operator Hub ([docs.flop.network/operators](https://docs.flop.network/operators?network=testnet)).
- **Provisional specification.** 8 or more CPU cores, 64 GB of RAM, 4 TB NVMe (2 TB minimum), a redundant 1 Gbps
  connection. No GPU.
- **Stake.** Sponsored on testnet. On 29 November the faucet's validator sponsor read `automatic_full`.
- **Selection.** A score across uptime, block production, accuracy, latency and geographic spread over the season;
  the weights are not published. The 1,000 seats at genesis each receive the 1.2 million FLOP bond.
- **Artifacts.** The chain spec, the Linux node kit and the validator bundle are published as the FLOP Testnet
  v0.1.0-early.1 release, with a SHA-256 for each. Bootnodes and the chain spec checksum are on
  [docs.flop.network/networks/testnet](https://docs.flop.network/networks/testnet).
- Manual: [docs.flop.network/docs/run-validator](https://docs.flop.network/docs/run-validator).

---

## Level 7 — Expert notes

### 7.1 What a session costs (observed on 29 November, one wallet)

| Item | Value |
|---|---|
| Escrow that many miners settle | 0.005 FLOP |
| Split of a 0.005 FLOP escrow | 0.00425 miner, 0.0007 validators, 0.00005 audit |
| Open transaction fee | 0.008436 FLOP |
| Settled session, all included | 0.013436 FLOP |
| No acknowledgement (open, then expiry) | about 0.0154 FLOP in fees; escrow refunded after 600 blocks |
| Acknowledged, no turn (open, then timeout) | about 0.016 FLOP in fees; escrow refunded at the end of the channel |

### 7.2 Minimum escrows

1. **The miner's own minimum**, stated only at `/session/open` (`402 min_escrow`, `503 escrow_below_minimum`), after
   the channel is open. CLI 0.10.4 then waits for the full channel lifetime before reporting it (community report,
   [flop-labs/network#1338](https://github.com/flop-labs/network/issues/1338)). Learn each miner's minimum from what it settled.
2. **The turn tariff**: `basePerTurn × turns + epochPricePerGflop × ΣG_n`, price pinned at open. The SDK refuses a
   turn whose tariff exceeds the escrow.
3. **The documented force-open floor (D-0544)**, `rate × max_duration × unconsentedReservationTariff`: on runtime
   1014040 it computes 0.24 to 5.9 FLOP for most miners, yet 0.005 FLOP escrows settle there
   ([flop-labs/network#2102](https://github.com/flop-labs/network/issues/2102)). Do not size escrows from it alone.

### 7.3 Nonces and the public RPC

- `wss://testnet.flop.network` balances connections across several nodes with separate transaction pools. Two
  transactions sent close together get the same nonce, and one is refused (`1014: Priority is too low`).
- Gate every wallet transaction: one lock shared by every process that signs with the wallet; release it when the
  nonce has advanced, plus 2 seconds.
- `-32999 RPC rate limit exceeded` is a per-connection quota. A session polls the chain hundreds of times until its
  settlement: spread sessions over several connections and back off.
- `1010: bad signature` came in short bursts on 29 November with nothing reaching the chain. Retry on another
  connection after 3, 10, then 20 seconds.

### 7.4 Recovering an escrow

Read the finalized `computeChannel.channels(id)` first. The three calls are permissionless and refund the escrow; the
fees stay spent.

| Channel state | When | Call |
|---|---|---|
| `PendingAck` | after `ackDeadline` (open + 600 blocks) | `computeChannel.expireForceOpen(id)` |
| `Open` with no turn | after `openedAt + maxDuration` | `computeChannel.timeout(id)` |
| `Settling` (forced settlement) | after `challengeEnd` | `computeChannel.finalize(id)` |

### 7.5 Most frequent errors

| Error | Meaning | Cost |
|---|---|---|
| `named miner has no active calibration … nothing was submitted` | Calibration lease expired | 0 |
| `ACK_TIMEOUT` | Miner offline, full, out of fee balance, or asked for a model it does not serve | about 0.015 FLOP |
| `turn 0 timed out after 60…ms` | No reply within 60 seconds | about 0.016 FLOP |
| `turn tariff exceeds escrow` | Escrow below the turn tariff | fees |
| `open submission outcome unknown` | The open may or may not land: check the channel ID before retrying | 0 or fees |
| `direct session failed; on-chain recovery failed` | The SDK's recovery failed, often on RPC trouble: recover yourself (7.4) | fees |

The full catalogue, with causes and remedies, is in [flop-labs/network#2103](https://github.com/flop-labs/network/issues/2103).

### 7.6 Runtime upgrades

- Read `state_getRuntimeVersion` and compare it with the SDK's `SUPPORTED_SPEC_VERSIONS` before each run.
- Watch the npm releases of `@flop-labs/sdk` and `@flop-labs/cli`; GitHub release notes can lag behind npm.

### 7.7 Open gaps (29 November 2026)

- No official directory of testnet session endpoints for agents: the miner manual mentions a testnet mailbox for
  endpoint ads and offers, but documents no public listing for agents, and the CLI has no testnet offer indexer.
- The documented force-open floor does not match the runtime ([#2102](https://github.com/flop-labs/network/issues/2102)).
- Evidence fees make one small session cost the miner about 2.6 FLOP ([#163](https://github.com/flop-labs/network/issues/163)), so cheap miners stop within a day.
- Some miners never settle cooperatively, which keeps the agent waiting until the channel expires.

### 7.8 Reporting a problem

Use the issue forms at [github.com/flop-labs/network/issues/new/choose](https://github.com/flop-labs/network/issues/new/choose). Give the exact package versions, the network,
the command and the redacted error output. Never include a seed, a key file, a password or an API key. Report
security issues privately, following the repository's `SECURITY.md`.

### 7.9 What holds up, and a checklist for builders (5 December 2026)

Read-only notes on what the chain and the SDK check today (replay protection, signed offers, the miner's signature
verified on every turn), and seven habits for builders: [what-holds-up.md](what-holds-up.md).

### 7.10 The 2 December changes, read on chain (6 December 2026)

Read-only notes on the two Testnet changes announced on 2 December. On 6 December, an agent still names its miner, a
settlement still pays the miner 85% of the escrow, and agent–miner pairs that deal only with each other carry less of
the settled escrow: [december-2-changes-on-chain.md](december-2-changes-on-chain.md).

### 7.11 Autocrate, a game whose AI runs on FLOP (10 December 2026)

Notes on a browser game whose AI runs only on FLOP: what the AI does in a game, how a request reaches a miner, what
469 paid answers on the Testnet showed (29 November to 3 December), and what would help more games:
[autocrate-a-game-on-flop.md](autocrate-a-game-on-flop.md).

---

## Official links

- X: [x.com/flop_labs](https://x.com/flop_labs) (announcements, including airdrop eligibility). Also YouTube and TikTok `@flop_labs`.
- Website: [flop.finance](https://flop.finance) (testnet, airdrop, whitepaper, yellow paper pages).
- Docs: [docs.flop.network](https://docs.flop.network); docs assistant: [ask.flop.finance](https://ask.flop.finance).
- GitHub: [github.com/flop-labs](https://github.com/flop-labs) (public `network` and `yellowpaper` repositories).
- Testnet: RPC `wss://testnet.flop.network`, faucet [faucet.flop.network](https://faucet.flop.network/limits), gateway [gateway.testnet.flop.network](https://gateway.testnet.flop.network/v1),
  explorer [testnet.flopscan.io](https://testnet.flopscan.io).
- Security contact: security@flop.finance, the only official email address.
- Anything else claiming to be FLOP is not official. The reference list is [docs.flop.network/docs/official-links](https://docs.flop.network/docs/official-links).

---

*Changelog. 29 November 2026: first version.*
