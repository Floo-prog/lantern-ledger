# DoraHacks Gno.land — Gnome Tavern Hackathon (approved by Floo 18+, deploy-ready, not yet deployed/submitted)

## Verification status: PARTIALLY UNVERIFIED from official source
- Official URL (from organizer listings): https://dorahacks.io/hackathon/gnome-tavern/detail
  Fetching it returned HTTP 405 on 2026-12-11, so official rules text could NOT be directly verified here.
- Secondary sources conflict on pool: some say $20,000 total ($10k upfront + up to $10k retention),
  others $40,000 ($10k upfront + up to $30k retention). Treat total as **unconfirmed** until Floo/agent opens official page in a live browser.
- Consistent across secondaries: submissions 23 Nov – **18 Dec 2026 01:00 UTC = Fri 18 Dec 08:00 WIB** (nearest deadline);
  upfront 1st $2,000, 2nd $1,000, 14× Builder Awards $500, paid in GNOT (volatile; possibly USDC if compliance requires);
  retention prizes at month 3/6 for winners who keep shipping (mainnet/users/txs checks);
  individuals/teams worldwide, **18+/age of majority**, sanctions screening; identity checks reportedly only for winners before payout.
- Reported submission requirements: live Gno.land testnet deployment link, public repo with genuine Gno realm/package,
  README, demo video, project name without "Gno" prefix/official-looking branding. Judging: technical 40%, user appeal 20%, creativity 20%, docs/demo 20%.

## Gate needing Floo approval (nothing done)
1. Floo confirms 18+/majority personally.
2. Create DoraHacks account + accept hackathon terms; create/use wallet + testnet faucet claim (may need human captcha) to deploy realm — no deposit/stake should be needed, stop if asked to pay.
3. Publish public repo + demo video; submit on DoraHacks before 18 Dec 08:00 WIB.
4. If winner: identity/KYC + payout wallet (separate approval; note Floo's no-KTP/face-scan boundary may block payout — check official terms first).

## Built locally
- `lantern-ledger/lanternledger.gno` — "Lantern Ledger" pledge-board realm (post/pledge/confirm, Render list; holds no funds).
- VERIFIED 2026-12-13: Gno v1.8.1 toolchain installed, imports fixed to avl/v0 + ufmt/v0, `gno test -v` PASS 1/1 (TestPostPledgeConfirm). Onyx RPC live, chain onyx-1, faucet.gno.land 200. See DEPLOY.md, DEMO_SCRIPT.md, demo.mp4 (90s slides, honest, not screen recording).
- NOT yet deployed/submitted: needs testnet key + faucet + signing (gnokey TLS may fail behind proxy; use direct machine/Adena), DoraHacks account/terms, public repo, video upload.
- Honest odds: 14× $500 builder awards is the realistic target, but deploy+repo+video in <7 days and unverified official terms make this riskier than OpenGame despite earlier deadline.

## Submit steps once approved
Verify official page live → account/terms → faucet/testnet deploy → public repo → demo video → DoraHacks submission with deployment link before deadline.
