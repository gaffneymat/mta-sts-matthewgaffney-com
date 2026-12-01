# MTA-STS policy for matthewgaffney.com

This public repository serves the RFC 8461 policy at:

`https://mta-sts.matthewgaffney.com/.well-known/mta-sts.txt`

The policy ran in `testing` mode from 2 September 2026. On 1 December 2026 it moved to `enforce` after 16 TLS-RPT aggregate reports (Google, Microsoft) showed no failed sessions. The `mx` pattern `*.mail.icloud.com` covers Apple's `mx01` and `mx02` hosts and any single-label rename.

When changing the policy, also update the `_mta-sts.matthewgaffney.com` TXT record with a new unique `id` so sending MTAs refresh their cached policy.
