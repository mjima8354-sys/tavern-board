# Tavern Board — a bounty board with escrow on Gno.land

> Gnome Tavern Hackathon (Gno.land), December 2026.

**What it is.** A notice board for the tavern, on-chain. Anyone can post
a quest (title, description, reward, deadline) and the reward is locked
in escrow in the realm at posting time. Someone else claims the quest,
submits proof (a URL), and the poster approves the proof — only then
does the escrow pay out to the claimer. The poster can cancel an open
quest for a full refund. No frontend is needed: the realm renders
itself as a web page through gnoweb (`Render`).

**Why it matters for Gno.** Builders looking for paid work and projects
looking for help have no on-chain place to meet. Tavern Board is that
place, with the money held by the chain instead of by trust — and it is
genuinely Gno-native: realm state, escrow through the banker, and a
free web UI from `Render`. It is the kind of small, useful primitive an
ecosystem needs first: bounties are how open-source work gets paid,
and this board lets anyone run one without a trusted intermediary.

## Live deployment

- **Testnet (Onyx, chain-id `onyx-1`):**
  https://onyx.testnets.gno.land/r/g1l8pktj9vpfrlhgzqp9j98vxpzae2afwadjgs4f/tavernboard
- **Realm path:** `gno.land/r/g1l8pktj9vpfrlhgzqp9j98vxpzae2afwadjgs4f/tavernboard`
- **Realm address:** `g1nxrqnp7jw8656mfvf5fqu0ewpt789mw8xsfsy0`
- **Deploy TX:** `/poZnTLwqXsDPzWnEV623kbIkLtPmUuFH6P0kptnDUA=`, height 1754721
  (10 Dec 2026)
- **Live state at deploy (verified via RPC `qeval`):** `QuestCount()` 5,
  `RealmBalance()` 1,100,000 ugnot. Quest 0 is `Completed` — a full
  post → claim → submit → approve cycle paid out exactly 1,000,000 ugnot
  to the claimer on testnet. Quests 1–4 are `Open` demo quests
  (500,000 / 300,000 / 200,000 / 100,000 ugnot).

Use the `onyx.testnets.gno.land` host for the link above — the
`latest.testnets.gno.land` alias returned 404 when checked on 10 Dec 2026.

## How it works

| Step | Call | Rule |
|---|---|---|
| 1. Post | `PostQuest(title, description, reward, deadline)` with `-send <reward>ugnot` | Reward > 0, deadline a future unix timestamp; the `-send` amount must equal `reward` exactly |
| 2. Claim | `ClaimQuest(id)` | Only while Open; one active claim; the claim lasts 3 days |
| 3. Prove | `SubmitProof(id, proofURL)` | Only the claimer, only while Claimed |
| 4. Pay | `ApproveProof(id)` | Only the poster, only while Submitted; pays the full reward to the claimer |
| 4b. Reject | `RejectProof(id)` | Only the poster; returns the quest to Claimed so new proof can be submitted |
| — Cancel | `CancelQuest(id)` | Only the poster, only while Open; full refund |
| — Expire | `ExpireQuest(id)` | Anyone; settles lapsed claims (back to Open) and past-deadline quests (refund to poster) |

Statuses: `Open → Claimed → Submitted → Completed`, plus `Cancelled`
(refund). A `Submitted` quest never expires — the proof arrived in
time, so the poster may still approve after the deadline. Expiry is
lazy: there is no on-chain scheduler, so an expired quest stays visible
until someone calls `ExpireQuest` (or `ClaimQuest` / `CancelQuest` /
`SubmitProof`, which check the claim window first). Block time is only
precise to about a minute, so deadlines are day-scale by design.

**Safety properties** (all enforced in the realm, no trusted party):

- The poster cannot pull escrow out after a claim exists (`CancelQuest`
  only works while Open).
- The claimer cannot take the reward without approval (only
  `ApproveProof`, only by the poster, pays out).
- A second claim on a claimed quest fails; proof from anyone but the
  claimer fails; approval by anyone but the poster fails.
- Every coin movement is checked against the attached `-send`
  (`IsUserCall` + `unsafe.OriginSend`), so intermediate realms and
  scripts cannot fake a payment.
- A panic reverts the whole transaction, so no function ever panics
  after moving coins in the same call — refunds only happen in
  `ExpireQuest` / `CancelQuest` as terminal actions.

## Try it (Onyx testnet)

Get testnet GNOT from the faucet at https://faucet.gno.land first,
then use `gnokey` (`gno` toolchain v1.8.1). All calls use
`-gas-fee 5000ugnot -gas-wanted 5000000 -chainid onyx-1 -remote
https://rpc.onyx.testnets.gno.land:443`.

```sh
PKG="gno.land/r/g1l8pktj9vpfrlhgzqp9j98vxpzae2afwadjgs4f/tavernboard"
REMOTE="https://rpc.onyx.testnets.gno.land:443"

# 1. Post a quest with a 1 GNOT reward, deadline 7 days from now
DEADLINE=$(($(date +%s) + 604800))
gnokey maketx call -pkgpath "$PKG" \
  -func "PostQuest" -args "Write the tavern guide" -args "A short guide for new visitors" \
  -args 1000000 -args $DEADLINE -send 1000000ugnot \
  -gas-fee 5000ugnot -gas-wanted 5000000 -chainid onyx-1 \
  -remote "$REMOTE" <your-key>

# 2. Claim it (another key) — <id> is the quest id returned by PostQuest
gnokey maketx call -pkgpath "$PKG" \
  -func "ClaimQuest" -args "<id>" -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote "$REMOTE" <claimer-key>

# 3. Submit proof (claimer key)
gnokey maketx call -pkgpath "$PKG" \
  -func "SubmitProof" -args "<id>" -args "https://example.com/proof" \
  -gas-fee 5000ugnot -gas-wanted 5000000 -chainid onyx-1 \
  -remote "$REMOTE" <claimer-key>

# 4. Approve it (poster key) — the escrow pays the claimer
gnokey maketx call -pkgpath "$PKG" \
  -func "ApproveProof" -args "<id>" -gas-fee 5000ugnot -gas-wanted 5000000 \
  -chainid onyx-1 -remote "$REMOTE" <poster-key>

# Read-only: list quests, check one quest, check escrow
gnokey query vm/qeval -data "$PKG.ListQuests(\"All\")" -remote "$REMOTE"
gnokey query vm/qeval -data "$PKG.RealmBalance()" -remote "$REMOTE"
```

Or just open the live link above in a browser — the gnoweb page shows
the board, and its Actions tab gives copy-paste `gnokey` commands.

**Gas notes (measured on Onyx, 10 Dec 2026):** `PostQuest` ~3.3M gas
(~1,022 bytes storage, ~102,200 ugnot), `ClaimQuest` / `SubmitProof`
~2.75M, `ApproveProof` ~3.1M — all under the 5,000,000 gas-wanted
above. The docs' 2,000,000 example runs out of gas on real escrow
calls (proven in the Day-1 spike). Deploying with `addpkg` is
different: preprocessing scans every file in the package, so it needs
`-gas-wanted 50000000` (the first deploy attempt at 5,000,000 failed
out of gas at 31.6M gas used, because the test file was still in the
package; with the test file removed the deploy used 19.5M gas). The
test file is in this repo for local testing — it is not part of the
on-chain package.

## Architecture

- **State:** `quests map[int]Quest` (poster, claimer, title,
  description, reward, deadline, claim deadline, status, proof URL)
  and `nextID int`. Quest ids only grow; quests are never deleted.
- **Crossing functions (6 + 1):** `PostQuest`, `ClaimQuest`,
  `SubmitProof`, `ApproveProof`, `RejectProof`, `CancelQuest`, plus
  `ExpireQuest` (lazy expiry, callable by anyone). All crossing
  functions require a direct user call (`IsUserCall`).
- **Read-only:** `GetQuest(id)`, `ListQuests(status)` (`""` / `"All"`
  = all quests), `RealmBalance()`, `QuestCount()`, `Now()`,
  `RealmAddress()`, and `Render(path)` — Markdown for gnoweb, with a
  table of all quests ordered by id (map iteration is not
  deterministic, so `Render` and `ListQuests` loop `0..nextID-1`).
- **Escrow:** coins arrive push-only via `-send` and are verified with
  `unsafe.OriginSend().AmountOf("ugnot")`; coins leave only through
  `banker.NewBanker(banker.BankerTypeRealmSend, cur).SendCoins(...)`
  in `ApproveProof` (to the claimer), `CancelQuest` and `ExpireQuest`
  (refund to the poster). The realm's own address is captured in
  `init()` and falls back to `chain.PackageAddress(pkgPath)`.
- **Time:** deadlines are unix seconds from `time.Now().Unix()`
  (block time, deterministic). A claim lasts 3 days (`claimWindow`).

## Development

Requires the Gno toolchain v1.8.1 (`gno`, `gnokey`, `gnodev`) and
`GNOROOT` pointing at a v1.8.1 source checkout — the binary-only
install points `GNOROOT` at a build-machine path that does not exist:

```sh
export GNOROOT="$HOME/workspace/gnome-tavern/gno-src"
export PATH="$HOME/.gno/bin:$PATH"

gno fmt ./...
gno lint ./...
gno test ./... -v
gnodev .   # local devnet + gnoweb at http://127.0.0.1:8888
```

Results (10 Dec 2026, verified in this repo): `gno fmt` clean,
`gno lint` 0 issues, `gno test` **7/7 PASS** — full lifecycle,
cancel/refund, reject-and-resubmit, lazy claim expiry,
deadline-expiry refund, list filter, and Render.

Tests cover success paths and state assertions. Negative guard
behaviour (approve by a non-poster, second claim, submit by a
non-claimer, wrong `-send` amount) cannot be unit-tested — Gno panics
abort the test suite in v1.8.1 — so it is proven on the local devnet
and on Onyx instead: on testnet, the full post → claim → submit →
approve cycle paid exactly 1,000,000 ugnot, and the four guards above
were verified live on devnet with their exact error messages.

## Layout

```
tavern-board/
  gnomod.toml            # module = "gno.land/r/g1l8pktj9vpfrlhgzqp9j98vxpzae2afwadjgs4f/tavernboard"
  tavern_board.gno       # realm: state, crossing functions, Render
  tavern_board_test.gno  # unit tests (success paths + state)
  README.md
  LICENSE (MIT)
```

## Known limitations

- Expiry is lazy (no scheduler on-chain); minute precision, not seconds.
  On a local `gnodev` devnet, chain time only advances when a block is
  produced, so an expiry needs a successful transaction after the
  deadline before `ExpireQuest` sees it; on a live chain blocks flow
  continuously, so the lag is at most one block.
- A failed transaction still burns gas (1.6–1.9M gas units on the
  guard failures measured on devnet).
- No dedicated frontend — the UI is the gnoweb `Render` page plus
  `gnokey` calls.
- Quest titles should avoid the `|` character (it would break the
  Markdown table in `Render`).
- One realm, one board; no per-user reputation or dispute arbitration
  beyond reject-and-resubmit.

## Hackathon

Built for the Gnome Tavern Hackathon (Gno.land, via DoraHacks),
December 2026. Written from scratch from docs.gno.land and our own
Day-1 escrow spike — no code from other participants' realms was
read or copied.
