<p align="center"><img src="web/seal-logo.svg" width="160" alt="Seal logo: a deep green wax seal with a gold checkmark"></p>

# Seal

**Verifiable onchain certificates on Gno.land — issued once, checkable by anyone, forever.**

Entered in the Gnome Tavern Hackathon as **Seal**; the realm and this
repository keep the technical name `gnoseal`.

Seal is a [Gno](https://gno.land) realm that turns a completion record —
a hackathon build, a course, an event, a bounty — into state on the chain
instead of a PDF, a spreadsheet row, or a platform badge nobody can
independently verify. An issuer calls one function; anyone can then open the
realm's public page and verify the certificate. No account, no permission,
no trusting a screenshot.

Built for the **Gnome Tavern Hackathon** (DoraHacks) on the **Onyx testnet**.

## Live demo

- **Realm (gnoweb):** https://onyx.testnets.gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal
- **Certificate #1 (Valid):** https://onyx.testnets.gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal:cert/1
- **Certificate #2 (Revoked, with its on-chain reason):** https://onyx.testnets.gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal:cert/2
- **Demo video:** https://youtu.be/Bups3HX_QZ0 (96 seconds, Unlisted)
- **Web frontend (live):** https://r0ebn.github.io/gnoseal/web/ — one static page ([`web/index.html`](web/index.html)) to verify a certificate by ID or address, and to issue or revoke via the Adena wallet or a ready-to-run gnokey command. No build step, no backend.

## How it works

1. **Issue.** An issuer (a hackathon organizer, a course, an event, a
   bounty program) calls `CreateCertificate` with a recipient address, a
   title, and a note. The realm stores the record with a sequential ID, the
   issuer, the recipient, and the issuance block height.
2. **Verify.** Anyone opens the realm page — the certificate detail page or
   the recipient's collection page — and checks the record. Nothing to log
   into, nothing to trust.
3. **Revoke (if needed).** If a certificate was issued in error, only its
   original issuer can revoke it, and the revocation reason is written on
   chain next to the record. The history stays honest instead of silently
   disappearing. Certificates are never deleted or edited.

Certificates are **non-transferable by design**: a completion record is not
an asset, and there is no payment or transfer path anywhere in the realm.

## Functions

| Function | What it does |
| --- | --- |
| `CreateCertificate(recipient, title, note) uint64` | Validates the recipient address, a non-empty title (≤ 120 bytes), and a note (≤ 560 bytes). Records the caller as issuer and the current block height. Returns the new sequential ID. |
| `RevokeCertificate(id, reason)` | Only the original issuer, only once, with a non-empty reason (≤ 280 bytes). Sets the revoked flag and stores the reason. |
| `Count() uint64` | Total certificates ever issued, including revoked ones. |
| `GetCertificate(id) Certificate` | A copy of one certificate by ID. |
| `CertificatesOf(recipient) []uint64` | The recipient's certificate IDs, in issuance order. |

## Render pages

The whole user interface is the realm itself — `Render` produces Markdown
that gnoweb serves:

| Page | Shows |
| --- | --- |
| Home (`/r/.../gnoseal`) | Intro, total issued, and the most recent certificates. |
| `cert/<id>` | One certificate in full: title, recipient, issuer, issuance height, status (Valid / Revoked), revoke reason when revoked. |
| `addr/<address>` | All certificates issued to one address. |

## Live state (Onyx testnet)

- **Deployed:** 27 Nov 2026, block 1447256, tx `eJovOopDVzp3Nn/8IThNQePrpkInogo9ltJ/XPtUJRI=` — GPAS **passed** 2026-11-27T08:56:15Z.
- **Enabled on chain:** 27 Nov 2026 ~17:55 WITA.
- **Certificate #1** — "Gnome Tavern Hackathon Builder", issued block 1448264, **Valid**.
- **Certificate #2** — identical duplicate issued by accident (a relay 502 made the first issuance call look failed, so it was retried). **Revoked** 28 Nov 2026, block 1475800, with the reason written on chain: _"Duplicate certificate: issued twice when the first issuance call was retried after a relay 502 error. Certificate #1 is the valid original."_ The duplicate became the demo of the revoke feature instead of a hidden mistake.

## Tests

```bash
gno test .      # 14/14 passing
gno lint ./...  # clean
gno fmt ./...   # clean
```

Coverage: issuance and read-back of every field, sequential IDs, invalid
recipients, empty/over-long titles and notes, revoke by issuer, revoke by a
non-issuer (rejected), double revoke (rejected), revoke/get of nonexistent
IDs, the per-recipient index, and Render output for home, certificate detail
(valid and revoked), address pages, and unknown routes.

## Project layout

```text
gnoseal.gno        Realm logic: Certificate, CreateCertificate, RevokeCertificate, queries
render.gno         Render routes: home, cert/<id>, addr/<address>
gnoseal_test.gno   Unit tests (crossing-call aborts asserted with uassert)
render_test.gno    Render output tests
gnomod.toml        Module: gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal
DESIGN.md          Full design, deployment record, and revocation record
```

## Why Gno

Seal is pure realm state plus Render pages — no off-chain backend, no
database, no server to trust. The code that decides what a certificate
means is the same code anyone can read on chain, and the pages that display
it are generated by that code. That is the whole product.

## Notes

- Testnet only. The realm runs on Onyx (`onyx-1`) and the deployer key
  holds testnet GNOT only.
- See `DESIGN.md` for the full design, the gas lessons learned while
  deploying (the chain requires a minimum fee of 1 ugnot per 1000
  gas-wanted), and the complete deployment and revocation records.
