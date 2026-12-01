# MTA-STS policy for klartext-ai.com

This repo hosts the MTA-STS policy for `klartext-ai.com`. It is served at:

https://mta-sts.klartext-ai.com/.well-known/mta-sts.txt

## What MTA-STS is and why we have it

By default, email between mail servers is encrypted only opportunistically. If an
attacker sits in the network path, they can strip the encryption (a "STARTTLS
downgrade") or redirect mail to a server they control, and the sending server will
quietly deliver the mail in plain text.

[MTA-STS (RFC 8461)](https://datatracker.ietf.org/doc/html/rfc8461) closes that gap.
It lets us publish a policy that tells other mail servers:

- only deliver mail for `klartext-ai.com` to the MX hosts we list (`smtp.google.com`), and
- only over TLS with a valid certificate. If that fails, don't deliver.

Our mail is hosted on Google Workspace, so the only allowed MX is `smtp.google.com`.

## Why it lives on GitHub Pages

The standard requires the policy file to be served over **HTTPS** at a fixed address:
`https://mta-sts.<domain>/.well-known/mta-sts.txt`, with a valid certificate for
that hostname. Our DNS is managed in Squarespace, and Squarespace can't host a
plain text file at a `.well-known` path on its own subdomain.

GitHub Pages does the job for free:

- the `CNAME` file maps the site to `mta-sts.klartext-ai.com`
- GitHub provides the HTTPS certificate automatically
- `.nojekyll` stops Jekyll from ignoring the `.well-known` folder, which starts with a dot
- every push to `main` deploys automatically, within a minute or two

The repo is public on purpose. The policy is public information by design.

## How the pieces fit together

| Piece | Where | Value |
|---|---|---|
| Policy file | this repo, `.well-known/mta-sts.txt` | `mode`, `mx`, `max_age` |
| Subdomain | Squarespace DNS: `mta-sts` CNAME → GitHub Pages | serves the policy |
| Policy announcement | Squarespace DNS: `_mta-sts` TXT | `v=STSv1; id=<YYYYMMDD>` |
| TLS reporting (TLS-RPT) | Squarespace DNS: `_smtp._tls` TXT | `v=TLSRPTv1; rua=mailto:dmarc@klartext-ai.com` |

Sending servers check the `_mta-sts` TXT record. When its `id` changes, they fetch the
policy file again and cache it for `max_age` seconds (currently 7 days).

TLS-RPT reports from Google, Microsoft and others arrive daily at
`dmarc@klartext-ai.com`. They show whether senders could deliver to us over TLS.

## History

- **2026-11-05**: published in `mode: testing`. Failures were only reported, nothing was blocked.
- **2026-12-01**: two weeks of TLS reports (Google, Microsoft) showed 0 failures.
  Switched to `mode: enforce` and bumped the DNS id to `20261201`.

## Changing the policy

1. Edit `.well-known/mta-sts.txt` and push to `main`.
2. Check that it's live: `curl https://mta-sts.klartext-ai.com/.well-known/mta-sts.txt`
3. **Then** bump the `id` in the `_mta-sts` TXT record in Squarespace DNS (use today's
   date, `YYYYMMDD`). Without a new id, senders keep the old cached policy.

**If we ever change mail provider or MX hosts**, update the `mx:` lines here *before*
changing the MX records. While `mode: enforce` is active, an MX that isn't listed will
cause mail to bounce. If you're unsure, switch to `mode: testing` first, bump the id,
and wait for `max_age` to pass.
