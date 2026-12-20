# mta-sts.cyberti.com.au

MTA-STS policy for `cyberti.com.au` (RFC 8461). GitHub Pages serves it at
https://mta-sts.cyberti.com.au/.well-known/mta-sts.txt (HTTPS enforced).

The repo also holds the domain's `security.txt` (RFC 9116), because the Wix
site cannot serve a file under `/.well-known/`. The site redirects
https://www.cyberti.com.au/.well-known/security.txt to it (Wix URL Redirect
Manager).

This repo is separate from the website. The site's code is in
`Cyber-Threat-Intelligence-Group/CTI-Website` (source) and
`Alex-haj/CyberTI-Wix-Dec-26` (generated Wix code).

## Files

| File | Purpose |
|---|---|
| `.well-known/mta-sts.txt` | The policy: mode, allowed MX hosts (`*.mail.protection.outlook.com`), `max_age` |
| `.well-known/security.txt` | Where to report a security problem. Its `Expires` date is moved forward on the 1st of each month by `.github/workflows/renew-security-txt.yml` |
| `CNAME` | The GitHub Pages custom domain |
| `.nojekyll` | Makes Pages serve the `.well-known` folder as-is |

## DNS records that go with it (Microsoft 365 DNS)

| Record | Value |
|---|---|
| `CNAME mta-sts` | `cyber-threat-intelligence-group.github.io` |
| `TXT _mta-sts` | `v=STSv1; id=20261220001` |
| `TXT _smtp._tls` | `v=TLSRPTv1; rua=mailto:dmarc@cyberti.com.au` |

## Changing the policy

- Mode is `enforce` (since 20 Dec 2026): sending servers that support MTA-STS refuse to deliver unless the mail server presents a valid certificate for an allowed MX host.
- Whenever `mta-sts.txt` changes, also change the `id` in the `_mta-sts` TXT record. Otherwise senders keep their cached copy.
- The TLS-RPT reports (and the DMARC reports) go to `dmarc@cyberti.com.au`. That address must exist as a mailbox, group or alias, or the reports bounce.
