# Deploy Lantern Ledger to Onyx testnet

Verified 2026-12-13: Gno toolchain v1.8.1, `gno test -v` PASS (1/1),
Onyx RPC https://rpc.onyx.testnets.gno.land/status live, chain `onyx-1`,
faucet https://faucet.gno.land (200).

## Steps (signing machine / live browser)
1. Install toolchain v1.8.1 (docs.gno.land/builders/getting-started).
2. Create a **testnet-only** key — never reuse a mainnet key, never share the mnemonic:
   ```sh
   gnokey add floo-onyx
   gnokey list   # copy the g1... address
   ```
3. Fund from faucet: paste g1 address at https://faucet.gno.land, pick Onyx.
   Deploy locks a storage deposit; request again after cooldown if needed.
4. Set module path to your address in `lantern-ledger/gnomod.toml`:
   `module = "gno.land/r/<g1-address>/lanternledger"`
5. Deploy (from `lantern-ledger/`):
   ```sh
   gnokey maketx addpkg \
     -pkgpath "gno.land/r/<g1-address>/lanternledger" \
     -pkgdir . \
     -chainid onyx-1 \
     -remote https://rpc.onyx.testnets.gno.land:443 \
     -gas-wanted 5000000 -gas-fee 2000000ugnot \
     -broadcast floo-onyx
   ```
   Dry-run first with `-simulate only` if supported; adjust gas from simulation.
6. Seed demo data:
   ```sh
   gnokey maketx call -pkgpath "gno.land/r/<g1-address>/lanternledger" \
     -func PostTask -args "Water the tavern plants" -args "Three pots by the door" \
     -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 \
     -gas-wanted 2000000 -gas-fee 2000ugnot -broadcast floo-onyx
   ```
7. Verify: open https://onyx.testnets.gno.land/r/<g1-address>/lanternledger
8. Submit on DoraHacks with deployment link, public repo, README, demo video
   before 18 Dec 2026 01:00 UTC (08:00 WIB).

## Blockers / notes
- `gnokey` TLS to RPC may fail behind some proxies (`tls: first record does not
  look like a TLS handshake` seen from this VM; curl works). Sign from a machine
  with direct internet or via Adena wallet in a live browser.
- Winner KYC before payout is reported; method unconfirmed — check official
  DoraHacks terms live before submitting. Stop if payment/deposit/KTP/face scan asked.
- No wallet keys in this repo. Testnet GNOT has no monetary value.
