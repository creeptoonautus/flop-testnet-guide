[← FLOP Testnet guide](README.md)

# Autocrate: a game whose AI runs on FLOP

*Notes of 10 December 2026. Unofficial community notes, not a FLOP Labs document. Written by
[@creeptoonaute](https://x.com/creeptoonaute). Corrections welcome.*

**Scope.** Autocrate, a browser game I built, as it runs on 10 December 2026, and what its backend bought from FLOP
miners on the Testnet between 29 November and 3 December 2026. The figures come from the backend's own logs; they were
not re-checked channel by channel on chain.

**What this is not.** It is not a FLOP Labs project: FLOP Labs did not take part in it and has not reviewed it. The
game is free and asks nothing of its players: no account, no wallet, no FLOP.

## In short

- [Autocrate](https://autocrate.vercel.app) is a political role-playing game in one web page. Its tagline: "One life,
  one country, one unshared power." It runs in 12 languages.
- Its AI runs only on FLOP, with no other AI provider behind it. When no answer comes in time, the game goes on without
  AI.
- Between 29 November and 3 December 2026, its backend bought 469 answers from FLOP miners through direct sessions on
  the Testnet. To my knowledge, Autocrate is the first game to buy its AI from FLOP miners on the Testnet. If you know
  of an earlier one, tell me and I will correct this.
- Those 469 answers all went to simulated games: a script plays complete games with the real game engine, through the
  game's own server functions. The backend has recorded no live player's game since the Testnet opened.
- A typical answer cost 0.0134 FLOP. Time was the hard part: in the simulated games, a paid answer took 157 seconds at
  the median (40 to 100 seconds when measured alone), too long for a live turn.

## The game

- You create a character, then play four chapters: Youth, Rise, The Palace, The Reign. In the game's words: "Taking
  power was the easy part. Now you must last."
- Each turn is a card with a choice. Choices move the country's gauges and shape the character's profile.
- 19 imaginary countries, each with its own names, titles and institutions; 100 "destiny" cards tied to the
  character's origin and temperament; 25 endings, from a failed coup or a poisoning to a dynasty or a peaceful handover.
- 12 languages: English, French, Spanish, Italian, German, Russian, Turkish, Arabic, Hindi, Simplified Chinese,
  Japanese and Korean.
- One HTML page with no dependency and no build step, hosted on Vercel, plus a few server functions.

<p>
  <img src="images/autocrate-home.png" width="180" alt="Autocrate home screen">
  <img src="images/autocrate-map.png" width="180" alt="Choosing a country on the map">
  <img src="images/autocrate-card.png" width="180" alt="A card in the Youth chapter">
  <img src="images/autocrate-ending.png" width="180" alt="An ending: the failed coup">
</p>

*Screenshots from a local copy of the game, in English, without its server: no AI text appears on them.*

## What the AI does in a game

| Task | When | What the AI writes | Shown as |
|---|---|---|---|
| Director | At the start of each chapter except The Palace, then every 6 turns of the reign | Picks at most 3 cards among those the engine allows, and writes a court note of about 35 words | "Court rumor (AI)", once, above the next card |
| Variants | Each time a recurring card shows | A new staging for that card's next occurrence | "Variant written by AI (Flop network)", once |
| Front page | At the end of the game | The next day's front page of the capital's newspaper ("The Seravo Courier"…) | On the end screen |
| Translation | At the end of the game, outside French | That front page, in the player's language | In place of the French text |

A front page written by a FLOP miner (Qwen3-14B) for a simulated game on 29 November 2026, as the backend stored it
(TITRE is the headline, CHAPEAU the standfirst):

> TITRE: Le Premier ministre Casimir Dravic tombe après une banqueroute nationale
>
> CHAPEAU: Après vingt années de pouvoir marquées par des réformes radicales et une montée en puissance, le Premier
> ministre Casimir Dravic a démissionné ce matin, laissant un pays en proie à une crise économique sans précédent.

In English (my translation): "Prime Minister Casimir Dravic falls after a national bankruptcy. After twenty years in
power, marked by radical reforms and a build-up of strength, Prime Minister Casimir Dravic resigned this morning,
leaving a country in the grip of an unprecedented economic crisis."

The rules the game sets for itself:

- **The AI chooses and writes; the engine decides.** A card's effects never change. The AI only picks among cards the
  engine already allows, so a bad answer cannot break a game.
- **The game never waits for the AI.** Every request has a deadline. Without an answer, the game plays exactly as it
  would without AI.
- **Ask early, use later.** A variant is requested as soon as the previous occurrence shows, long before it is needed.
- **Bounded input only.** The browser sends whitelisted fields within bounds (a character name, for instance, is
  letters only, 40 at most). The prompt is built on the server, with the game summary between delimiters, never read as
  instructions. The backend translates only the front page it wrote itself for that game.
- **The player's language.** Notes and variants are written in it; the front page is written in French, then
  translated.

Offline, the backend can also read anonymous game records (country played, language, ending, cards played, country of
connection; no name, no free text, no IP address) and draft a usage report and design proposals: balance changes and
new cards. Nothing enters the game without my approval. On the Testnet, this part has produced one usage report so far.

## How a request reaches a miner

```text
browser → game function (Vercel) → game backend ─┬→ free Testnet broker (tried first for live players)
                                                 └→ FLOP miner: direct session paid by the game's agent account
```

1. The game function checks the request and applies caps (one front page per game, hourly caps per IP address, daily
   caps), then calls the backend with a shared token and a hashed game id. The agent account's key stays on the
   backend: the hosting platform never holds it.
2. For a live player, the backend tries the free Testnet broker first, within 30 seconds (15 seconds for the director
   and the variants), then a direct session.
3. A direct session goes through the official SDK (`@flop-labs/sdk`, `runDirectSession`), with a `flop.chat-turn.v2`
   turn ([4.3](README.md#43-chat-turns-use-v2)). Before paying anything, the backend checks the miner: registered,
   active calibration, free capacity, enclave key bound on chain, signed `/session/info-proof` verified by the SDK, and,
   since 9 December, the minimum escrow the miner publishes in the signed offers feed
   (`mailbox.testnet.flop.network/api/session-offers`). The checks follow [4.4](README.md#44-rules-that-save-flop).
4. One turn per session. The answer is used as soon as the miner's receipt is verified; the channel is closed
   afterwards, in the background.
5. The model is the one named in the miner's signed proof. The 469 answers came from Qwen3-8B (326), Qwen3-14B (91),
   Qwen3-4B (48) and Qwen3-1.7B (4).

**Where miner addresses come from.** Signed offers carry terms but no address, and there is no official directory of
session endpoints for agents ([7.7](README.md#77-open-gaps-29-november-2026)). The backend uses the addresses that
miner operators post in the issues of `flop-labs/network`, and pays none of them before the checks above pass.

## What the Testnet run shows (29 November – 3 December 2026)

| Item | Value |
|---|---|
| Paid answers, receipt verified | 469: director 177, variants 240, front pages 34, translations 18 |
| Games behind them | 76 simulated games, in 12 languages |
| Typical cost of an answer | 0.0134 FLOP: a 0.005 FLOP escrow, plus about 0.0084 FLOP to open the channel ([7.1](README.md#71-what-a-session-costs-observed-on-29-november-one-wallet)) |
| Total spent on these answers | 20.1 FLOP, opening fees included, with a few larger escrows |
| Time to a verified answer | Median 157 s; half of them between 104 and 246 s; one in ten over 6 minutes |
| Size of a request (49 answers logged with token counts) | About 470 tokens in and 60 out for a variant; 1,300 in and 60 out for the director; 430 in and 110 out for a front page |

**Attempts.** 1,022 attempts gave 469 answers (46 %). Three failures in five came from my own backend. Leaving those
out, 469 of 686 attempts (68 %) returned an answer.

| Where | Cause | Attempts |
|---|---|---|
| My backend | On 3 and 4 December, it had lost its connection to the chain and did not reopen it. Connections now reopen on their own | 183 |
| My backend | Channel opening with an unknown outcome, mostly nonce clashes on my side: two processes signing with one account, behind a load-balanced RPC ([7.3](README.md#73-nonces-and-the-public-rpc)) | 95 |
| My backend | Its own limits: one channel opening at a time per account, balance too low for the escrow and fees | 58 |
| Before paying | No miner passed the checks: enclave key not bound, not registered, calibration expired, no free capacity, or failed recently | 35 |
| Before paying | All checked miners busy | 21 |
| After the channel opened | The session failed and the SDK's own recovery failed too; cause not recorded ([7.5](README.md#75-most-frequent-errors)) | 86 |
| After the channel opened | Escrow below the miner's minimum, stated only once the channel is open ([7.2](README.md#72-minimum-escrows)). Fixed on 9 December by reading the signed offers first | 24 |
| After the channel opened | No acknowledgement from the miner | 23 |
| After the channel opened | Miner error during the turn | 9 |
| After the channel opened | Turn timed out | 8 |
| After the channel opened | Miner endpoint error, or model not as announced | 7 |
| After the channel opened | The model returned only its reasoning | 4 |

**Time.** Measured alone on 29 November, opening a channel and getting a verified answer took 40 to 100 seconds. In
the simulated games, requests also queued, because one account opens one channel at a time
([7.3](README.md#73-nonces-and-the-public-rpc)). A live turn cannot wait that long: the game's deadlines are 15 to 45
seconds, and its hosting stops a function after 60 seconds. A paid answer that comes after the deadline is still paid,
but the player never sees it.

**Quality.** A verified receipt proves what the miner ran, not that the answer is good. Before the switch to v2 turns
([4.3](README.md#43-chat-turns-use-v2)), several of the 34 front pages repeated themselves up to the token limit, and
three answers from the two smallest models held the model's reasoning or stray tokens instead of a front page.

## Why games fit FLOP

- **Small requests, small models.** A court note or a variant is about 60 tokens. Models of 1.7 to 14 billion
  parameters wrote all 469 answers.
- **Many small purchases.** A game sends about a dozen AI requests over its length, and every game is independent:
  demand spreads over many short sessions rather than one long job.
- **Nothing to set up for players.** No account, no wallet, no FLOP: the game pays. Every paid answer is a compute
  channel on chain, with a receipt checked before the answer is used.
- **Any language.** The AI writes in the player's language.
- **Failures stay invisible.** The game never depends on an answer, so a missing miner costs the player nothing.

## What would help more games like this

1. **Miner addresses in the signed offers, or an official directory for agents.** Today a game collects them from
   GitHub issues ([7.7](README.md#77-open-gaps-29-november-2026)).
2. **A first answer within live-play deadlines, or a documented asynchronous pattern.** A direct session took 40 to
   100 seconds on its own; the game's deadlines are 15 to 45 seconds. Measured timings for sessions that carry several
   turns would tell builders what to design for.
3. **A broker key that a backend can obtain.** The free Testnet broker is the path for live play, but its key can only
   be created in a browser, behind a check that a game backend cannot pass on its own
   ([flop-labs/network#2842](https://github.com/flop-labs/network/issues/2842)).
4. **Predictable transaction fees.** On 4 December, opening one channel cost up to 2.7 FLOP for a while, about 300
   times the usual 0.0084 FLOP. My backend paused openings until fees came down: cap the fee you accept per transaction
   ([flop-labs/network#2766](https://github.com/flop-labs/network/issues/2766)).

## Try it

[autocrate.vercel.app](https://autocrate.vercel.app): free, no account, no wallet. The AI texts appear when an answer
comes in time; the game is complete without them.

## Limits

- The figures come from the backend's own logs and were not re-checked channel by channel on chain.
- All 469 paid answers went to simulated games. Live players have not reached the paid path yet, and their deadlines
  are shorter than a paid session takes.
- Testnet conditions change fast (fees, miners, runtime): figures from late November may not hold today.
- "First" is to my knowledge only.
- FLOP Labs has not reviewed these notes.
