# Local Admin STDIO authentication intake

Current definition source: **2026-11-29**. These six definitions use the normal
Admin repository intake to create separate SYSTEM catalog identities under
`io.github.lightnow-ai/claim-mcp-stdio-admin-auth-*`. They preserve the publisher
fixtures under `acceptance/authentication/` and contain no scan results or
credentials.

Each version is `0.1.2` and uses the exact image published by
[Jenkins PR-3 build 9](https://jenkins.apitree.net/job/lightnow-ai/job/claim-mcp-stdio/job/PR-3/9/)
from source `d0a4640`:
`harbor.apitree.net/lightnow-ai/claim-mcp-stdio@sha256:6040d5cb8d6dcad64be48d954533c7d36a51e5c3dd4480bb1d27a93e0daaf41f`.
The image contains both native amd64 and arm64 variants.

Import the selected reviewed commit through the normal repository intake:

```text
https://github.com/lightnow-ai/claim-mcp-stdio/tree/<ref>/acceptance/admin-authentication/api-key
https://github.com/lightnow-ai/claim-mcp-stdio/tree/<ref>/acceptance/admin-authentication/pat
https://github.com/lightnow-ai/claim-mcp-stdio/tree/<ref>/acceptance/admin-authentication/generic
https://github.com/lightnow-ai/claim-mcp-stdio/tree/<ref>/acceptance/admin-authentication/oauth
https://github.com/lightnow-ai/claim-mcp-stdio/tree/<ref>/acceptance/admin-authentication/oauth2
https://github.com/lightnow-ai/claim-mcp-stdio/tree/<ref>/acceptance/admin-authentication/oidc
```

Use the normal Operator session and Version Operations to save the selected
credential environment variable, then manually trigger the scan. No
`runtimeFiles` are needed: `/app/auth-provider.json` is server-owned and
root:root 0444 in the immutable image. See the
[public verifier provenance](../authentication/README.md) for its isolated local
issuer, audience, independent credential digests and public signing key.

The full **SDK result envelopes** of the four list methods match baseline source
`a895294` and all six authenticated profiles in direct offline protocol checks;
sorted compact JSON SHA-256:
`04b8700c95fd7967f94de07cead506d363858bbbe8b27a58bf09718369571119`.
The complete **event/database list arrays**, using the unchanged Probe and
Orchestrator serializers, have a separate SHA-256:
`8ceb68b9ef2e7dd02e7c27c4a4fdde5fee2ed4d5e01bd2582a7ff9469fb4713d`.
That form matches the stored native Publisher API-key scan on 2026-11-16; see the
[precise comparison and scan source](../authentication/README.md#launch-contract-and-verification).
Native Admin configuration, stored scan results and visible badges must still be
verified separately after intake. No publication, ownership, isolation or
authentication-policy exception is encoded in these manifests.
