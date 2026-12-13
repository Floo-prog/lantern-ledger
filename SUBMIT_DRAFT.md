# Lantern Ledger — DoraHacks Gnome Tavern submit draft

Project: Lantern Ledger
Tagline: A public pledge board for Gno.land — post a task, pledge to do it, confirm completion. No funds held.

## Testnet deployment (Onyx, chain onyx-1)
- Realm path: gno.land/r/g1zm72vts7kxhu5ud6jvuf02jp8ygx0ft45337v5/lanternledger
- Live link: https://onyx.testnets.gno.land/r/g1zm72vts7kxhu5ud6jvuf02jp8ygx0ft45337v5/lanternledger
- Addpkg tx hash: 2a2933c381af291e9046df9546f9bede88aa3cc1905ce70980c3c30ca8bb3507 (height 1823640, success)
- Status: package stored inert under Onyx code-submission policy; awaiting PkgApprover enable (self-enable rejected: not a pkg approver). Render shows Page not found until enabled. PostTask seed attempted, failed internal error while inert — retry after enable.
- Faucet: 100 GNOT confirmed. Account g1zm72vts7kxhu5ud6jvuf02jp8ygx0ft45337v5

## Mainnet
Pending screening GNOT batch. Same realm path planned on gnoland-1, ~0.36 GNOT needed, 1 GNOT requested. Do not purchase without Floo approval.

## Repo contents (ready to publish public)
lantern-ledger/lanternledger.gno, lanternledger_test.gno, gnomod.toml, README.md + DEPLOY.md, DEMO_SCRIPT.md, demo.mp4 (90s honest slides)
Tests: gno test PASS 1/1 (TestPostPledgeConfirm)

## Description
Lantern Ledger is a coordination and reputation primitive: anyone posts a small community task, another address pledges, poster confirms. Render lists open/pledged/done tasks. Holds no funds, no custody risk.

## Deadline
18 Dec 2026 08:00 WIB. Winner KYC reported, method unconfirmed — stop if KTP/face scan required.
