# BagiDuit — split payment links & campaign escrow on Gno.land

BagiDuit is a single-file Gno realm that turns revenue sharing into a
link: create a split once (recipients + basis points), share it, and
every payment is distributed instantly and verifiably on-chain. It also
offers simple campaign links: contributions are held in escrow by the
realm until a target is reached (then distributed pro-rata) or a
deadline passes (then every contributor pulls their money back in
full).

Built for the **Gnome Tavern Hackathon** (Gno.land) on DoraHacks.
BagiDuit is a full rewrite in Gno of our own earlier EVM project of the
same name (payment links with automatic multi-recipient splits, built
for the Aevum and Arbitrum Open House hackathons).

## Status

- Toolchain: gno / gnokey **v1.8.0**
- Local tests: `gno test` — **8/8 test groups pass**
- **Deployed on the Onyx testnet** (`onyx-1`), 2026-11-28.

**Canonical deployment (use this one):**

```
gno.land/r/g1tmm4ttljqs2s2a2c5wlpnr54kjuswk4xlvswqt/bagiduit2
```

Realm package address (holds campaign escrow):
`g15laf9vxhyrefw2gx62h853tykl4ktsmzz020ms`

Deploy transaction: `7be2e057541168d7425dcacd29d585af07ae7bfb1e8b01abb3ae4f2ff7bbf5c3`
(block 1472681).

Live pages (gnoweb renders the realm's `Render` output):

- Index: https://onyx.testnets.gno.land/r/g1tmm4ttljqs2s2a2c5wlpnr54kjuswk4xlvswqt/bagiduit2
- Demo split: https://onyx.testnets.gno.land/r/g1tmm4ttljqs2s2a2c5wlpnr54kjuswk4xlvswqt/bagiduit2:split/0
- Demo campaign: https://onyx.testnets.gno.land/r/g1tmm4ttljqs2s2a2c5wlpnr54kjuswk4xlvswqt/bagiduit2:campaign/0

An earlier deployment at `…/bagiduit` (deploy tx `cf6e8aa9…`,
block 1472246) remains on-chain as v1; it is functionally identical
except for the cosmetic index-link issue described below. Packages
are immutable, so the fixed build ships as `bagiduit2` — **the
`bagiduit2` deployment above is the canonical one for this
submission.**

## Live demo on Onyx (2026-11-28, fully reconciled on-chain)

Split **"Warung Berkah"** (70/20/10) paid with 5.000001 GNOT:
3.500001 / 1.0 / 0.5 GNOT landed exactly (the 1-ugnot rounding dust
went to the first recipient, as designed); the realm held 0 afterwards.

Campaign **"Galang Dana Mesin Kopi"** (target 10 GNOT, deadline block
1473218): two contributors added 6 + 4 GNOT into escrow (realm balance
exactly 10 GNOT), then `Finalize` distributed 7 / 2 / 1 GNOT pro-rata;
realm back to 0, status `finalized`.

| Step | Tx hash (hex) | Block |
|---|---|---|
| Deploy (addpkg) | `7be2e057541168d7425dcacd29d585af07ae7bfb1e8b01abb3ae4f2ff7bbf5c3` | 1472681 |
| CreateSplit | `d3a7423e844210bdbc4a237ec3d3f558910d9236e44193b83f3989c03e596963` | 1472692 |
| Pay 5.000001 GNOT | `3cb3603fa93c81d1c6f0d239d4c2ff5af6e016bfa33e304d71d9cc0eec5a5661` | 1472695 |
| CreateCampaign | `6a1cd56ca1b062a54ebf1fec4c69ae3e5fd7221782a5a7926fa660a7123b87de` | 1472718 |
| Contribute 6 GNOT | `ee38195e97907c83b99fda00c1c4f19734533c81bab27a62ed5d88e86eb9e955` | 1472719 |
| Contribute 4 GNOT | `89bd193c865f5a7adab63182982d68ae358eae48c3206171784a760259d7bdf9` | 1472720 |
| Finalize | `c460c4829f0cb53ea78a835707fd7b8eac5e25cff8b73276a25c4f9925445d87` | 1472724 |

The v1 deployment's index page had a cosmetic flaw: its markdown
links contained a duplicated `r/` segment (`/r/r/<addr>/…`), so they
404'd on gnoweb (detail pages worked at canonical URLs). That
one-line fix is what `bagiduit2` ships: its index now links to
`/r/<addr>/bagiduit2:split/0` and `/r/<addr>/bagiduit2:campaign/0`,
verified live on gnoweb (index and both detail pages HTTP 200, no
`/r/r/` anywhere in the page).

## How it works

All amounts are in **ugnot** (1 GNOT = 1,000,000 ugnot). Shares are
basis points and must sum to exactly 10,000.

| Function | What it does |
|---|---|
| `CreateSplit(title, recipientsCSV, bpsCSV) → id` | Create a reusable payment link (1–10 recipients). |
| `Pay(id)` *(payable)* | Pay a split; the attached ugnot is distributed instantly: floor shares per recipient, rounding dust to the first recipient. Splits never hold funds. |
| `CreateCampaign(title, targetUgnot, durationBlocks, recipientsCSV, bpsCSV) → id` | Create an escrow campaign ending `durationBlocks` from now. |
| `Contribute(id)` *(payable)* | Add the attached ugnot to a campaign's escrow. |
| `Finalize(id)` | Once the target is reached, anyone can distribute the full collected total pro-rata. Terminal. |
| `Refund(id)` | After the deadline, if the target was missed, each contributor pulls back exactly their own contribution (once). |

Public read-out is the realm's `Render`: the index page lists every
split and campaign; `split/<id>` and `campaign/<id>` show details.
gnoweb renders it as a web page and its Actions tab provides call
forms — no separate frontend needed.

Safety properties, all covered by tests:

- **Conservation**: distributions always add up to exactly the amount
  paid in; escrow is held at the realm's own package address.
- **Checks-effects-interactions**: bookkeeping is updated before any
  coin moves; refund balances are zeroed before sending.
- **Terminal states**: a finalized campaign can never be reopened or
  refunded; a refund can never be taken twice.
- Payable entry points accept only direct user calls
  (`cur.Previous().IsUserCall()` + `runtime.AssertOriginCall()`).

## Run the tests

Requires the Gno toolchain (v1.8.0) and its source tree as `GNOROOT`:

```sh
export PATH="$HOME/.gno/bin:$PATH"
export GNOROOT="$HOME/.gno/gnoroot"   # source tree of the v1.8.0 release
gno test .
```

The test suite has zero external dependencies (no `gno.land/p/...`
imports), so it runs in a plain checkout.

## Layout

```
bagiduit.gno        the realm (state, splits, campaigns, Render)
bagiduit_test.gno   invariant tests (gno test)
gnomod.toml         module gno.land/r/<deployer>/bagiduit2
```

## License

MIT
