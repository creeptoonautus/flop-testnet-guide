[← FLOP Testnet guide](README.md)

# FLOP Testnet: what holds up, and a checklist for builders

*Read-only notes, as of 5 December 2026. Unofficial community notes, not a FLOP Labs document. Written by
[@creeptoonaute](https://x.com/creeptoonaute). Corrections welcome.*

**Scope.** Testnet runtime `flop-testnet` 1014047, read on 5 December 2026; the published packages `@flop-labs/sdk`
0.15.0 and `@flop-labs/cli` 0.10.8; the yellow paper and the docs. Everything here was read and nothing was tried: no
transaction was sent to test anything. I did not read the runtime source (it is private) or the miner and validator
software.

**What this is not.** It is not an audit, and a point listed here is not a guarantee. Anything security-relevant went to
FLOP Labs privately, as their [`SECURITY.md`](https://github.com/flop-labs/network/security/policy) asks, and is not
discussed here.

## What holds up

On chain:

- Every transaction is checked against the genesis hash, the spec and transaction versions, a mortality era, the nonce
  and the metadata hash (`CheckGenesis`, `CheckSpecVersion`, `CheckTxVersion`, `CheckMortality`, `CheckNonce`,
  `CheckMetadataHash`). A transaction cannot be replayed on another network or after an upgrade.
- The storage maps of FLOP's own pallets are keyed with `Blake2_128Concat`.
- Delegated session keys (`FlopSessionKeys`) can carry per-transaction, daily and lifetime caps, an allowed-pallet list,
  a monotonic nonce, a circuit breaker and owner revocation.
- HTLCs (`HasStation`) commit to `SHA256(preimage ‖ salt ‖ miner)` before the reveal, refund on the finalized head, and
  freeze new locks when finality lags by more than 120 blocks.
- Miner offers are signed, expire, and have their nonce consumed on chain.
- The 104 validators use 104 distinct sets of session keys. In a sample of 500 channels, no session key is shared between
  two miners and none equals a miner's account key.
- The public RPC refuses the calls it classes as unsafe (`system_peers` answers "unsafe to be called externally").

In the SDK:

- Offers, acceptances, the channel id and settlement receipts carry a domain tag and the genesis hash.
- The agent recomputes the hash of its own prompt and verifies the miner's signature on every turn. An intermediary
  cannot forge a receipt.
- Agent transactions use a mortal era, an explicit nonce and a genesis check.
- Session keys, channel nonces and challenges come from the system random generator.
- TLS verification is never disabled, redirects are refused on the session transport, and HTTPS is required for direct
  and long sessions.
- Telemetry stays off unless the caller initializes it.

Services: the gateway pins the genesis before going live; TLS 1.3 everywhere; a published security policy with a private
channel and a `security.txt`.

## A checklist for builders

1. **Pin the exact SDK version.** The SDK refuses any runtime that is not on its list, so a chain upgrade means a new
   SDK version within hours. Install the version you have read, without install scripts, and update on purpose.
2. **Hand the SDK a signer, not your key,** when you can, and keep unrelated secrets out of the process that runs it.
3. **Pin the genesis hash in your own code** and check it when you connect. The Testnet genesis is
   `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`.
4. **Use a fresh key for anything that carries value.** An address has the same form on the devnet, the Testnet and a
   mainnet. Networks differ by their genesis, and the specification requires binding the genesis only in statements
   "that authorize value" (R6.5a, open item E.51). Never reuse a test-network key where value is at stake.
5. **Size the escrow per request.** A cooperative settlement pays the whole escrow (R12.1a): the cap you set is your
   guard.
6. **Follow your channels until they close,** and reclaim the escrow of one that expires
   ([network#2775](https://github.com/flop-labs/network/issues/2775)).
7. **Keep secrets out of prompts.** No key, no personal data: on a test network, assume that what you send can be read.

## Check it yourself

With `@polkadot/api` on `wss://testnet.flop.network`:

```js
api.genesisHash.toHex();                    // pin this value in your code
api.runtimeVersion.specVersion.toNumber();  // 1014047 on 5 December 2026
api.registry.signedExtensions;              // CheckSpecVersion, CheckTxVersion, CheckGenesis, CheckMortality, …
```

Requirement and open-item numbers (R…, E.…) are those of the yellow paper.

## Limits

- The readings are those of 5 December 2026, on runtime 1014047 and SDK 0.15.0. Later versions may differ.
- Sample: 500 channels for the session-key check.
- The runtime, node, miner and enclave code was not read. Chain points come from the metadata, the embedded
  documentation and the state; SDK points from the published package.
