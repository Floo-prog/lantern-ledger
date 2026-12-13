# Lantern Ledger deploy status — 13 Dec 2026

## Done
- Testnet-only key `floo-onyx` created (gnokey v1.8.1, -nobackup).
  Address: `g1zm72vts7kxhu5ud6jvuf02jp8ygx0ft45337v5`
  Keybase: `~/.config/gno/data/keys.db` (dir 700, files 600).
  Password file: `.keys/password.txt` (600). Mnemonic never printed/stored.
- `lantern-ledger/gnomod.toml` module set to
  `gno.land/r/g1zm72vts7kxhu5ud6jvuf02jp8ygx0ft45337v5/lanternledger`

## Blockers (exact)
1. Faucet captcha: Onyx faucet API `https://faucet.onyx.testnets.gno.land`
   method `drip` returns `{"error":{"message":"invalid captcha request","code":-32600}}`
   without hCaptcha token (sitekey in faucet hub JS). Needs live browser
   at https://faucet.gno.land → Onyx → paste address → solve hCaptcha → 100/200/300 GNOT.
2. gnokey TLS: `gnokey query/maketx -remote https://rpc.onyx.testnets.gno.land:443`
   fails `tls: first record does not look like a TLS handshake` (egress proxy;
   curl to same RPC works). Workaround: sign offline, broadcast via curl:
   - `gnokey maketx addpkg -broadcast=false ... > tx.json` (compose)
   - get account number/sequence via curl ABCI `auth/accounts/<addr>`
   - `gnokey sign -tx-path tx.json -account-number N -account-sequence S -chainid onyx-1 floo-onyx`
   - broadcast signed tx JSON via curl POST to RPC `broadcast_tx_commit`
   Same for PostTask call. Verify Render:
   https://onyx.testnets.gno.land/r/g1zm72vts7kxhu5ud6jvuf02jp8ygx0ft45337v5/lanternledger

## Mainnet plan (gnoland-1, https://rpc.gno.land:443)
- No faucet; need real GNOT (screening batch before 16 Dec 08:00 WIB per task).
  Do NOT purchase without Floo approval.
- Package size: lanternledger.gno 2243 + gnomod.toml 89 + README 1132 = 3464 bytes.
  Storage deposit rate observed 100 ugnot/byte → ~346,400 ugnot ≈ 0.35 GNOT locked.
  Set `-max-deposit 2000000ugnot` (2 GNOT cap), gas-fee ~5000ugnot,
  gas-wanted 5000000. Total needed ≈ 0.36 GNOT + seed PostTask gas (~0.01 GNOT).
  Request/allocate 1 GNOT to be safe (deposit refundable on package deletion rules permitting).
- Same offline-sign + curl broadcast flow, chainid gnoland-1.
- Verify: https://gno.land/r/g1zm72vts7kxhu5ud6jvuf02jp8ygx0ft45337v5/lanternledger
