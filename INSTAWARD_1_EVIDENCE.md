# Instaward 1 of 3 — Wallet-native agent onboarding on Stellar

**Status — recorded and verified 2026-12-09; awaiting publication.** The target was ten distinct agents across three signers on Stellar testnet; the run bound ten. A funded account, a signed challenge and a payment answer three different questions. The evidence below connects them by G-address.

## TL;DR

| SOW evidence | What to check | Run result |
|---|---|---|
| D1 · Video and screenshots | Watch the operator connect, sign and see the binding for each wallet. Compare the wrong-network screen in §5. | Recorded 2026-12-09 on a local dashboard and API against the sandbox database (§6): 102 s, voiced ([video](./demo/stellar-wallet-onboarding.mp4), [screenshots](instaward-1/screenshots/)). Time codes: Varial connect 00:33, sign 00:35, bound with tier change 00:37; xBull connect 00:48, sign 00:50, bound 00:52; Albedo connect 01:03, sign 01:05, bound 01:07; wrong-network refusal 01:18. |
| D2 · Explorer links and binding records | Follow one resolving account link per agent. Match its address to its active SEP-10 row, then inspect the three separate wallet payments. | 10 agents bound (4 Varial, 3 xBull, 3 Albedo). 10 of 10 stellar.expert account pages returned HTTP 200 on 2026-12-09 and `--check-links` exited 0. |
| D3 · Public manifest | Open the machine-readable and human-readable manifest in Sly’s public MIT evidence repository. | Generated manifest: [JSON](instaward-1/bindings/manifest.json) · [Markdown](instaward-1/bindings/manifest.md). Published to the MIT evidence repository on 2026-12-09 at revision [`1378eaf`](https://github.com/Sly-devs/stellar-evidence/tree/1378eafcc6c77b46e687570756221eb1f0601b1f). Agent-card links point at the public sandbox host (`sandbox.getsly.ai`), and the manifest was regenerated against it on 2026-12-09 at 11:46Z after the server code was confirmed live there. |

## §1 Reproduce one bind yourself

Use a spare T0 agent in an eligible sandbox operator tenant. Run the following three shell commands from a directory where Node can import `@stellar/stellar-sdk`. Set `API_URL`, `AGENT_ID`, `DEMO_API_KEY` (sandbox), `G_ADDRESS` and the corresponding disposable `TESTNET_SECRET` in your environment. Set `WEB_AUTH_DOMAIN` to the sandbox’s configured SEP-10 web auth domain. This SDK reproduction omits the browser wallet label.

```sh
CHALLENGE=$(curl --fail-with-body -sS -H "Authorization: Bearer $DEMO_API_KEY" \
  -H 'Content-Type: application/json' \
  --data "$(jq -nc --arg g "$G_ADDRESS" '{stellar_address:$g,network:"stellar:testnet"}')" \
  "$API_URL/v1/agents/$AGENT_ID/stellar/challenge")

SIGNED=$(CHALLENGE="$CHALLENGE" node --input-type=module -e '
  import { Keypair, Networks, WebAuth } from "@stellar/stellar-sdk";
  const response = JSON.parse(process.env.CHALLENGE);
  const c = response.data ?? response;
  const key = Keypair.fromSecret(process.env.TESTNET_SECRET);
  if (c.network_passphrase !== Networks.TESTNET || !c.home_domain.endsWith(":agent:" + process.env.AGENT_ID))
    throw Error("Unexpected network or agent");
  const { tx, clientAccountID } = WebAuth.readChallengeTx(c.challenge_xdr, c.server_account,
    Networks.TESTNET, c.home_domain, process.env.WEB_AUTH_DOMAIN);
  if (clientAccountID !== key.publicKey() || clientAccountID !== process.env.G_ADDRESS)
    throw Error("Unexpected signing account");
  tx.sign(key);
  process.stdout.write(tx.toXDR());')

curl --fail-with-body -sS -H "Authorization: Bearer $DEMO_API_KEY" \
  -H 'Content-Type: application/json' \
  --data "$(jq -nc --arg g "$G_ADDRESS" --arg x "$SIGNED" \
    '{stellar_address:$g,signed_xdr:$x,network:"stellar:testnet"}')" \
  "$API_URL/v1/agents/$AGENT_ID/stellar/bind"
```

A successful response carries the binding ID, address, proof method and tier outcome. Sign-in challenges expire and stay off chain.

| Refusal code | Meaning |
|---|---|
| `challenge_expired` | The signature arrived after the challenge’s time bound. Request a fresh challenge. |
| `wrong_network` | The selected wallet network or signature passphrase differs from the challenge network. |
| `bad_signature` | The expected account did not provide a valid signature. |
| `address_mismatch` | The submitted address differs from the account named in the challenge. |
| `address_already_bound` | Another agent already has an active binding for this address. |

## §2 D1 — Connect, sign and bind in each wallet

The first column identifies the signer. Each capture is taken from the dashboard or signer during the bind. Albedo’s credential fields are masked during import and approval.

| Wallet | Connection | Signature | Bound agent | Video time |
|---|---|---|---|---|
| Varial (formerly Freighter) | [Connect](instaward-1/screenshots/varial-connect.png) | [Sign](instaward-1/screenshots/varial-sign.png) | [Bound](instaward-1/screenshots/varial-bound.png) | Beat 3 starts 00:27. Connect popup 00:33, sign popup 00:35, tier flips to T1 at 00:37, bound row “via Varial” at 00:39. |
| xBull | [Connect](instaward-1/screenshots/xbull-connect.png) | [Sign](instaward-1/screenshots/xbull-sign.png) | [Bound](instaward-1/screenshots/xbull-bound.png) | Beat 4 starts 00:43. Connect popup 00:48, sign popup 00:50, tier flips to T1 at 00:52, bound row “via xBull” at 00:54. |
| Albedo | [Connect](instaward-1/screenshots/albedo-connect.png) | [Sign](instaward-1/screenshots/albedo-sign.png) | [Bound](instaward-1/screenshots/albedo-bound.png) | Beat 5 starts 00:58. Connect popup (public key) 01:03, sign popup 01:05, tier flips to T1 at 01:07, bound row “via Albedo” at 01:09. |

**LOBSTR.** Kit 2.8.0’s LOBSTR module ignores the requested network. In `@creit.tech/stellar-wallets-kit` 2.8.0, `esm/sdk/modules/lobstr.module.js`, `signTransaction` (lines 60-62, repeated in `signMessage` at lines 76-78) reads: `if (opts?.networkPassphrase) { console.warn("Lobstr doesn't allow specifying the network that should be used, we skip the value"); }` and then calls LOBSTR's `signTransaction(xdr)` without a network. A testnet challenge therefore comes back signed for LOBSTR's own network (mainnet), and the server refuses it as `wrong_network`. This pack treats LOBSTR as a mainnet-only signer. [Kit 2.8.0 module](https://unpkg.com/@creit.tech/stellar-wallets-kit@2.8.0/modules/lobstr)

LOBSTR was not exercised in this run: no manual attempt, no refusal capture, and the kit-source citation is above. The automated recording covers Varial’s wrong-network refusal.

## §3 D2 — Account, binding and payment proof

Copy the generated rows from the [Markdown manifest](instaward-1/bindings/manifest.md). Reviewers can also inspect the [JSON manifest](instaward-1/bindings/manifest.json). Follow each account link on stellar.expert and compare it to its binding record. The explorer shows account and transaction history. Sly verifies and stores the signed SEP-10 proof off chain.

| Agent | Wallet | Testnet G-address and explorer link | Binding ID | Proof verified (UTC) | Tier before → after | Wallet payment | Account page (screenshot) |
|---|---|---|---|---|---|---|---|
| s1-varial-01 `f87ce905-e5c8-4b26-8f22-eb6886cbfa75` | Varial (formerly Freighter) | [GDYWMX…QZDC](https://stellar.expert/explorer/testnet/account/GDYWMX3CAEMQZL7PYA2SF7SFBLG3LVRZML475FTILZ4EVHJIWXHTQZDC) | `25809023-c612-4965-a8cf-b529b226a54f` | 2026-12-09 04:21:40 | T0 → T1 | [a84af9dae9…](https://stellar.expert/explorer/testnet/tx/a84af9dae98b1bc33d9e8746f3484e70357a2e9967e99f14c7859888b75d73bd) | [Account page](instaward-1/screenshots/varial-s1-varial-01-account.png) |
| s1-varial-02 `7bfe0014-250d-4ae0-ac88-13708cd0bc95` | Varial (formerly Freighter) | [GAMCTO…ZLJ7](https://stellar.expert/explorer/testnet/account/GAMCTOIDFKYGY7JB7MSJ4DSJC5FJQBZHDRQGNGEIHD34XL2MXIRWZLJ7) | `60416823-771f-491a-b876-ff6e2c654314` | 2026-12-09 04:22:23 | T0 → T1 | — | [Account page](instaward-1/screenshots/varial-s1-varial-02-account.png) |
| s1-varial-03 `b55eb213-c365-48d1-85f2-7ec4a91945e7` | Varial (formerly Freighter) | [GB532C…AVOT](https://stellar.expert/explorer/testnet/account/GB532C7TOEKHUNIYKNKSAIMWQDSTVFX5FT6C2553OBRIILBB65HXAVOT) | `39484be8-ede6-4b5c-a288-7253daee04c9` | 2026-12-09 04:22:45 | T0 → T1 | — | [Account page](instaward-1/screenshots/varial-s1-varial-03-account.png) |
| s1-varial-04 `788a7d26-e84f-40f2-96e0-c95157b866dd` | Varial (formerly Freighter) | [GBU3FE…IUNH](https://stellar.expert/explorer/testnet/account/GBU3FENQ7SJ36QLQHEUVBCH5ZM3EECWFB6PWB6QFV22L3QFQR7VPIUNH) | `2622910f-dd33-4b4b-86f0-7a3b305449a6` | 2026-12-09 04:23:10 | T0 → T1 | — | [Account page](instaward-1/screenshots/varial-s1-varial-04-account.png) |
| s1-xbull-01 `c8a48f03-837c-4ae1-b41b-e6db1e6e6c1d` | xBull | [GAXUVZ…VNTJ](https://stellar.expert/explorer/testnet/account/GAXUVZWLKYU2LDM6AOKXXX6VWTP3YHJWERDSHTRYNAQ3TKWZLMH4VNTJ) | `a98af2f5-353c-4a06-8086-5f93ffba10eb` | 2026-12-09 04:24:08 | T0 → T1 | [63b4d85359…](https://stellar.expert/explorer/testnet/tx/63b4d8535942ec98ca7a50e9a44636f7e705b3b19fd3a37ca7778735a90d68e8) | [Account page](instaward-1/screenshots/xbull-s1-xbull-01-account.png) |
| s1-xbull-02 `f871619e-93e4-477c-ad11-9689397f727f` | xBull | [GCTZKW…L2GI](https://stellar.expert/explorer/testnet/account/GCTZKWYUM5HOGOJFDBYFMM2JSDKACMVKMO2GHGATA2BBF3RLO4HVL2GI) | `b59581d3-c296-4133-8e2b-a7939a0b3c09` | 2026-12-09 04:24:52 | T0 → T1 | — | [Account page](instaward-1/screenshots/xbull-s1-xbull-02-account.png) |
| s1-xbull-03 `8a13da4c-9fa2-4a3e-b993-606dd8fb1ef1` | xBull | [GC5243…O5ZJ](https://stellar.expert/explorer/testnet/account/GC5243HGQ2TCUHLFNKSPHNM4J5Y5H4FUGC2CB4ILS44GDWY2SNOCO5ZJ) | `a6af1802-07c0-4769-ae07-89c6e3ba534f` | 2026-12-09 04:25:12 | T0 → T1 | — | [Account page](instaward-1/screenshots/xbull-s1-xbull-03-account.png) |
| s1-albedo-01 `0b7fa793-b284-4f49-bb2f-8fd3efc02e8b` | Albedo | [GARNNF…WBZU](https://stellar.expert/explorer/testnet/account/GARNNF35EN44FLRASDR2J22ANJ2R76RSM7AZFIAL4CLKLEE55CVMWBZU) | `3a1ab9ca-036c-4a2b-a83a-a2751617fbb3` | 2026-12-09 04:25:58 | T0 → T1 | [fa19345281…](https://stellar.expert/explorer/testnet/tx/fa1934528182e88fcd546a5c5dabc7d215e49613238ba8ba14b97ebd7802c56a) | [Account page](instaward-1/screenshots/albedo-s1-albedo-01-account.png) |
| s1-albedo-02 `b7567b11-bc10-4cd2-be5e-891103da5136` | Albedo | [GAWHFS…KMMB](https://stellar.expert/explorer/testnet/account/GAWHFSZWXLSQDVMG2CNP4JGETATGHHX2OKD3TVFWQ3MYZGKTCIXTKMMB) | `0e13b71c-0188-43ee-bd51-d6a1997f455f` | 2026-12-09 04:26:35 | T0 → T1 | — | [Account page](instaward-1/screenshots/albedo-s1-albedo-02-account.png) |
| s1-albedo-03 `a6bb6ba0-0eb5-459b-8f93-91fb81fed30e` | Albedo | [GC6YTA…EDNA](https://stellar.expert/explorer/testnet/account/GC6YTAG7SNN6MGAMUI6C7BO43HEJ7E6ANB4IJL7AYNLL36LT2CWVEDNA) | `1e18238d-66a7-4e64-924f-47ca209a6bf3` | 2026-12-09 04:26:50 | T0 → T1 | — | [Account page](instaward-1/screenshots/albedo-s1-albedo-03-account.png) |

Two records expose proof at different points. The active agent binding has `proof_method: "sep10"`, the signing `wallet_id` and the G-address. A governed Stellar witness receipt carries `agent_chain_proof: "sep10"`. The existing receipt illustrates that field independently of this recording. [Witness receipt, line 41](receipts/rcpt_95ca309c-b7be-43c4-9c33-169e18dca382.json#L41)

| Wallet | Paying agent and source | Testnet XLM transaction |
|---|---|---|
| Varial | s1-varial-01, `GDYWMX3CAEMQZL7PYA2SF7SFBLG3LVRZML475FTILZ4EVHJIWXHTQZDC` | [`a84af9dae98b1bc33d9e8746f3484e70357a2e9967e99f14c7859888b75d73bd`](https://stellar.expert/explorer/testnet/tx/a84af9dae98b1bc33d9e8746f3484e70357a2e9967e99f14c7859888b75d73bd) · 0.01 XLM to the treasury, text memo `s1-varial-015d64ca017e` (Horizon: successful, one native payment operation) |
| xBull | s1-xbull-01, `GAXUVZWLKYU2LDM6AOKXXX6VWTP3YHJWERDSHTRYNAQ3TKWZLMH4VNTJ` | [`63b4d8535942ec98ca7a50e9a44636f7e705b3b19fd3a37ca7778735a90d68e8`](https://stellar.expert/explorer/testnet/tx/63b4d8535942ec98ca7a50e9a44636f7e705b3b19fd3a37ca7778735a90d68e8) · 0.01 XLM to the treasury, text memo `s1-xbull-015d64ca017e` (Horizon: successful, one native payment operation) |
| Albedo | s1-albedo-01, `GARNNF35EN44FLRASDR2J22ANJ2R76RSM7AZFIAL4CLKLEE55CVMWBZU` | [`fa1934528182e88fcd546a5c5dabc7d215e49613238ba8ba14b97ebd7802c56a`](https://stellar.expert/explorer/testnet/tx/fa1934528182e88fcd546a5c5dabc7d215e49613238ba8ba14b97ebd7802c56a) · 0.01 XLM to the treasury, text memo `s1-albedo-015d64ca017e` (Horizon: successful, one native payment operation) |

Compare the sender, treasury destination, native XLM amount and memo on each transaction. The run log associates a payment with its sending agent. Other agents of the same wallet type have their own account links.

## §4 D3 — Tier at bind

The grant applies in the sandbox to an eligible operator-initiated bind. A compare-and-set update grants T1 only while the agent is at T0. The evidence pairs two authenticated reads of `GET /v1/agents/:id` with the verified binding row.

| Observation | Evidence |
|---|---|
| Before the wallet signs | Each agent was read at T0 (`kya_tier_before` 0 in the run log, “Tier 0 — Unverified” in the per-wallet before frames: [Varial](instaward-1/screenshots/varial-before.png) · [xBull](instaward-1/screenshots/xbull-before.png) · [Albedo](instaward-1/screenshots/albedo-before.png)). |
| After the signature verifies | The same agents read T1 after the bind (`kya_tier_after` 1), with the binding IDs in §3 and the per-wallet bound frames in §2. Tier-flip captures for one agent per wallet: [Varial](instaward-1/screenshots/varial-s1-varial-01-tier.png) · [xBull](instaward-1/screenshots/xbull-s1-xbull-01-tier.png) · [Albedo](instaward-1/screenshots/albedo-s1-albedo-01-tier.png). |
| All participating agents | 10 of 10 agents T1. Read-only query, tenant-filtered: 10 `audit_log` rows with `action = 'kya_tier_granted_on_sep10_bind'` since 2026-12-09T04:20:35Z, one per agent. |

## §5 Refusal paths exercised

| Exercise | Evidence |
|---|---|
| Varial switched to Mainnet | “Wrong network — Varial (formerly Freighter) is on Mainnet (Public network). This bind runs on Stellar Testnet only. Switch Varial (formerly Freighter) to Testnet, then try again.” [Screenshot](instaward-1/screenshots/varial-wrong-network.png) · [Mainnet switch](instaward-1/screenshots/varial-mainnet.png). The harness read the chain bindings before and after and found them unchanged. Video time: the Mainnet switch is on screen from 01:12 and the refusal copy from 01:18 to 01:21. |
| User rejects the wallet prompt | Not exercised in this run. |
| Wallet prompt times out | Not exercised in this run. |
| Other server refusal codes in §1 | Codes: challenge_expired (the challenge is past its expiry; refused one second after expires_at); wrong_network (the wallet signed for a different network than the bind asked for, or the challenge was issued for another network); signature_missing (only Sly's signature is on the challenge); bad_signature (a signature is present but not a valid one from the claimed address); address_mismatch (the challenge was issued for a different address); challenge_invalid (not a Sly challenge for this agent, such as malformed XDR or another agent's challenge); address_already_bound (the address is already bound to a different agent, returned as 409). Exercised in the browser: wrong_network (Varial on Mainnet, §5 above). Exercised by the unit tests in `apps/api/tests/unit/stellar-wallet-bind.test.ts`, describe block “refusals carry a code the dashboard can explain”: “wrong network: a wallet left on Mainnet signs the testnet challenge → wrong_network, nothing written”; “wrong network: the bind asks for pubnet on a testnet challenge → wrong_network (server signature names testnet)”; “expired: refused one second past expires_at (strict — the SDK alone would allow 5 more minutes)” (challenge_expired); “bad signature: another key signed the challenge → bad_signature; no client signature → signature_missing”; “another address's challenge → address_mismatch; another agent's challenge or junk XDR → challenge_invalid”; and “an address already bound in tenant %s returns 409 and leaves the binding untouched” (address_already_bound, run for two tenants). The wallet-rejected and prompt-timeout paths were not exercised in the browser run. |

## §6 Honest disclosures

- Sandbox operator agents are provisioned at T1. The fixtures script resets the designated agents to T0 before recording to make the tier change observable. Existing completed fixtures keep their recorded outcome. Provisioning rule: `apps/api/src/services/onboarding/provision-agent.ts` line 213 in Sly's monorepo (private).
- LOBSTR has no documented testnet mode. Albedo is a web signer. Varial and xBull use unpacked browser extensions.
- All funding, signatures and payments in this walkthrough use Stellar testnet. Receipts retain their existing format. Receipt assembly: `apps/api/src/routes/x402-stellar.ts` line 237 in Sly's monorepo (private).
- The walkthrough was recorded on a local dashboard (localhost:3000) against a local API (localhost:4000) on the shared sandbox database, because the 112.7 and 112.8 code was not yet deployed. The accounts and payments are real Stellar testnet.
- As of 9 December 2026 the Stellar networks page states that no further testnet resets are scheduled for 2026 and that 2027 dates have not been announced ([Stellar networks](https://developers.stellar.org/docs/networks#testnet-and-futurenet-data-reset), read 2026-12-09). Testnet resets clear all accounts and transactions, so this pack stores a screenshot of every account page and the Horizon record of every payment.

## §7 Provenance

| Item | Version or reference |
|---|---|
| API, dashboard and harness revisions | Server `a99022f40` (feat/112.7-sep10-server-parity), dashboard `d7b4e7dcd` (feat/112.8-wallet-picker), harness `0a89614c6` plus later fixes on feat/instaward-1-integration (local, unpushed). |
| Stellar Wallets Kit | 2.8.0 |
| Varial extension | 5.53.1 · [Release archive](https://github.com/stellar/freighter/releases/download/5.53.1/build-5.53.1.zip) |
| xBull extension | 1.40.0 · manifest.json sha256 `6b47c8c7ee62b800d2cd1ab1089bff79afdedc29cfd2130e72d7bfae9a27d8f0` (CRX from the Chrome Web Store, unpacked) |
| Browser and run window | Playwright 1.65.2 · Chromium 159.0.8154.6 · 2026-12-09 04:20:43Z to 04:30:32Z (UTC); local API on localhost:4000, local dashboard on localhost:3000, Stellar testnet. |
| Run log and publication | [Run JSON](instaward-1/run-2026-12-09T04-20-43.213Z.json) · published MIT evidence revision: [`1378eaf`](https://github.com/Sly-devs/stellar-evidence/tree/1378eafcc6c77b46e687570756221eb1f0601b1f) (2026-12-09). |

### How the work unfolded (SOW sprint start 1 September 2026)

Dated records only: merged pull-request dates in Sly's monorepo (private, so numbers are stated, not linked), commits in this repository, ledger-stamped testnet activity, and SEP-10 binding rows in Sly's database.

| When | What | Line |
|---|---|---|
| 22 Aug | SOW submitted; suggested sprint start 1 Sep. | context |
| 14 Sep to 25 Oct | 23 SEP-10 binds on testnet driven by script and by Para custody: 23 agents across 2 tenants. This is the "scripting against the API" path the SOW's problem statement describes, live before any browser surface. The account pages carry their September and October funding dates on stellar.expert. | direct |
| 29 Sep | This repository hardened: a committed secret removed, gitleaks on every commit (`f6e34da` here, #267 in the monorepo). | direct |
| 1 Oct | Reusable script bind path with friendbot funding added, later driven by the recording harness. | direct |
| 2 Oct | Instaward 2 scope live on testnet: KYA attestation contract on Soroban, first attestations written, ledger-stamped 2 Oct (#274 merged 10 Oct). | supporting |
| 10 to 12 Oct | Para as Stellar managed custody (#265); Phase A demo of a Para-custodied Stellar wallet, Soroban attestation and governed x402 payment (#290); per-agent network and live-agent gate on the Stellar bind (#293); x402-Stellar hardening (#301, #302); Para Stellar wallets first-class in the dashboard (#303 to #306). | supporting |
| 24 to 28 Oct | Epic 109 agent discovery and onboarding with the WisdomTree governed venue (#313); governed-order settlement made resilient and proven (#316, #317, #336). | adjacent |
| 4 Nov | Para Stellar onboarding and kill-switch MCP tools (#311). | supporting |
| 6 to 8 Nov | Bring-your-own Solana wallet with ed25519 proof of possession (#464), person-signed wallet moves (#504), external-wallet proof hardening (#538): the sibling flows that forced the one-picker decision. | adjacent |
| 7 Nov | PR #507 opened: first browser SEP-10 bind through the Stellar Wallets Kit, 22 files, 45 tests. Parked because it shipped a Stellar-only button. | direct |
| 12 Nov | Epic 112 investigation merged (#509): nine wallet flows inventoried, one universal "Link wallet" picker chosen. | direct |
| 29 Nov | x402-Stellar signs only a plain USDC transfer to the named payee (#865); an active conduct mark blocks tier increases (#856), the gate the tier-at-bind grant now runs behind. | supporting |
| 7 Dec | Auto-sponsoring venues grant the tier once the principal is verified (#953); agents request test USDC top-ups (#962). | adjacent |
| 8 Dec | Epic 112 decision record adopted; 112.7 server parity and 112.8 picker built (#972, #973); recording harness built; first three browser binds in Varial, xBull and Albedo. | direct |
| 9 Dec | Ten browser binds across three wallets, 04:20 to 04:30 UTC; #972, #973 and #974 merged; this evidence published at `1378eaf`. | direct |

| Measure | Sep | Oct | Nov | Dec (to the 9th) |
|---|---|---|---|---|
| Commits on Stellar code paths in the monorepo | 1 | 9 | 15 | 16 |
| SEP-10 binds on testnet (Sly database) | 17 | 6 | 0 | 13 |

WisdomTree, the governed venue this onboarding feeds, took 127 merged pull requests in the same window (11 in October, 105 in November, 11 in December); it is the platform around the tranche, not the tranche.

November shows no new testnet binds because the browser work was redesigned around the universal picker after #507 and #509. The September and October binds were script-driven, which is exactly the gap this tranche closes.

## §8 Verification log

| Check | Result |
|---|---|
| Manifest generation and link resolution | `instaward-s1-manifest.ts --tenant <tenant> --since 2026-12-09T04:20:35Z --agents <10 ids> --payments <run json> --check-links`, 2026-12-09 04:29Z: 10 binding rows, 10 agents, 3 wallet types, exit 0. (The script needed a one-line fix to unwrap the API’s `{ success, data }` body.) Regenerated 2026-12-09 11:46Z with `PUBLIC_API_URL=https://sandbox.getsly.ai` and the same arguments: 10 binding rows, exit 0 with `--check-links`; only the agent-card hosts and the generated-at stamp changed. |
| Agent and transaction evidence | 10 active `sep10` `stellar:testnet` bindings, 10 agents at T1, 3 distinct wallet ids; 10 of 10 stellar.expert account links resolve; Horizon confirms three successful outgoing native payments of 0.01 XLM from the paying agent to the treasury with the run memos. |
| Walkthrough review | Measured duration 101.6 s, voiced (narrate-lib default ElevenLabs voice, 7 beats, mean audio level -21.5 dB). Frame review 2026-12-09: every beat was inspected at 2-second intervals. Beat time codes: 1 title 00:01, 2 wallet picker 00:11, 3 Varial 00:27, 4 xBull 00:43, 5 Albedo 00:58, 6 wrong-network refusal 01:12, 7 explorer and API proof 01:22, outro 01:38. Seen on screen: the picker with all four wallets, each wallet’s connect and sign popup, the bound row “via <wallet>” with the tier change from T0 to T1, the Varial Mainnet switch and the refusal copy, then the stellar.expert account, payment and chain-bindings screens. No secret key is readable in any frame. Disclosures from the review: the dashboard shows a Next.js development badge in the bottom-left corner of several frames, and the first-beat title slate and the picker are held still while the narration runs. The Albedo secret-key field is masked in captures (checked on `albedo-sign.png`). |
| Publication | Pushed to `Sly-devs/stellar-evidence` main on 2026-12-09 as ten commits ending at [`1378eaf`](https://github.com/Sly-devs/stellar-evidence/tree/1378eafcc6c77b46e687570756221eb1f0601b1f); this row was added in the following commit. |
