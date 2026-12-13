# mta-sts.cyberti.com.au

MTA-STS policy for cyberti.com.au (RFC 8461), served by GitHub Pages at
https://mta-sts.cyberti.com.au/.well-known/mta-sts.txt

Mode is `testing`: receiving servers report TLS problems (TLS-RPT to dmarc@cyberti.com.au) but never refuse mail.
Move to `enforce` only after a few weeks of clean reports. When the policy changes, also update the `id` in the `_mta-sts` DNS TXT record.
