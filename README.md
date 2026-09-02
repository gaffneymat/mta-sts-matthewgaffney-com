# MTA-STS policy for matthewgaffney.com

This public repository serves the RFC 8461 policy at:

`https://mta-sts.matthewgaffney.com/.well-known/mta-sts.txt`

The initial policy is deliberately in `testing` mode. Review DMARC and TLS-RPT aggregate reports sent to the domain's reporting mailbox before changing the policy to `enforce`.

When changing the policy, also update the `_mta-sts.matthewgaffney.com` TXT record with a new unique `id` so sending MTAs refresh their cached policy.
