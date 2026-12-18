<p align="center"><img src="web/seal-logo.svg" width="160" alt="Seal logo: a deep green wax seal with a gold checkmark"></p>

# Seal

**Verifiable onchain certificates on Gno.land — issued once, checkable by anyone, forever.**

Entered in the Gnome Tavern Hackathon as **Seal**; the realm and this
repository keep the technical name `gnoseal`.

## Live on Gno.land mainnet

Seal is deployed and running on **Gno.land mainnet** (chain `gnoland-1`),
with the same key and the same realm path as its testnet original:

- **Realm (gnoweb):** https://gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal
- **Mainnet certificate #1 (Valid):** https://gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal:cert/1 — "Gnome Tavern Hackathon Builder", issued at block 2356607.
- **Mainnet deploy:** block 2350277, 17 Dec 2026, same deployer key as testnet (`g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px`).
- **Web frontend (live):** https://r0ebn.github.io/gnoseal/web/ — one static page ([`web/index.html`](web/index.html)) to verify a certificate by ID or address against mainnet, and to issue or revoke via the Adena wallet or a ready-to-run gnokey command. No build step, no backend.
- **Demo video:** https://youtu.be/Bups3HX_QZ0 (96 seconds, Unlisted; recorded on the Onyx testnet, same realm code).

<p align="center"><img src="web/seal-flow.svg" width="880" alt="How Seal works: an issuer calls CreateCertificate, the realm stores the record on Gno.land, anyone verifies it on the public page, and only the issuer can revoke it with the reason on chain."></p>

## Why this matters

Every hackathon, course, and community program ends with the same weak
artifact: a PDF, a spreadsheet row, or a platform badge that nobody can
independently verify. Anyone can forge a PDF, and checking one means
trusting the issuer or asking them manually.

Seal replaces that with a certificate that lives as state on Gno.land. The
record is public, permanent, and checkable by anyone in seconds — no
account, no permission, no trusting a screenshot. It is built for the
people who hand out completion records today:

- **Hackathon organizers** proving who built and submitted.
- **Courses and bootcamps** proving who finished.
- **Events** proving who attended.
- **Bounty programs** proving who delivered.

## How it works

1. **Issue.** An issuer calls `CreateCertificate` with a recipient address,
   a title, and a note. The realm stores the record with a sequential ID,
   the issuer, the recipient, and the issuance block height. Issuance is
   permissionless: any address can be an issuer, and the issuer recorded is
   always the caller, never a claim in the text.
2. **Verify.** Anyone opens the realm page — the certificate detail page or
   the recipient's collection page — and checks the record. Nothing to log
   into, nothing to trust.
3. **Revoke (if needed).** If a certificate was issued in error, only its
   original issuer can revoke it, only once, and the revocation reason is
   written on chain next to the record. The history stays honest instead of
   silently disappearing. Certificates are never deleted or edited.

Certificates are **non-transferable by design**: a completion record is not
an asset, and there is no payment or transfer path anywhere in the realm.

## Honest status

- **Live on mainnet** with certificate #1 issued and Valid. The realm has
  no admin functions: issuance is permissionless and revocation belongs to
  each certificate's own issuer, so no operator can rewrite history.
- **Seeking first organizer adoption.** Seal has no external users yet; the
  certificates issued so far are our own, on testnet and now mainnet. The
  next step is one real organizer issuing real certificates through it,
  not more features.
- The frontend's Adena flow follows the documented Adena API shape; real
  extension signing has not been tested end to end. The gnokey command the
  page generates is the proven path.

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

## Testnet archive (Onyx)

Seal was built and proven on the Onyx testnet first; that history stays
public as the archive of how the product behaves, including its mistakes:

- **Realm:** https://onyx.testnets.gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal — deployed 27 Nov 2026, block 1447256, GPAS passed.
- **Certificate #1 (Valid):** https://onyx.testnets.gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal:cert/1 — issued block 1448264.
- **Certificate #2 (Revoked, with its on-chain reason):** https://onyx.testnets.gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal:cert/2 — an accidental duplicate (a relay 502 made the first issuance call look failed, so it was retried), revoked 28 Nov 2026 at block 1475800 with the reason written on chain. The duplicate became the demo of the revoke feature instead of a hidden mistake.
- **Certificate #3 (Valid):** https://onyx.testnets.gno.land/r/g1vh79rcwdqd7m0dlt00slwa4lppwmn6fpytd9px/gnoseal:cert/3 — issued live for the demo video.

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
web/index.html     Static frontend (verify, issue, revoke) against mainnet
web/seal-logo.svg  Logo
web/seal-flow.svg  How-it-works diagram
DESIGN.md          Full design, deployment record, and revocation record
```

## Why Gno

Seal is pure realm state plus Render pages — no off-chain backend, no
database, no server to trust. The code that decides what a certificate
means is the same code anyone can read on chain, and the pages that display
it are generated by that code. On most chains this product would need a
separate frontend host and an indexer; on Gno.land the realm is the whole
product. That is the whole point.
