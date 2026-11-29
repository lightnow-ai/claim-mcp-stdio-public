# STDIO authentication acceptance

The six definitions exercise startup credentials against the normal OCI execution
path. They preserve the anonymous default and all four complete capability lists.
No authentication result is injected into the server response.

## Public provider configuration

`provider.json` was refreshed on **2026-11-29** from an isolated, persistent
Keycloak 26.8.2 `claim-authentication` fixture for image version **0.1.2**.
The previous provider signing key could no longer be recovered after its local
runtime was retired. The opaque credential verifier data is unchanged.
`provider-0.1.1.json` preserves the public verification data of the immutable
0.1.1 manifests; their image references remain unchanged.
The provider uses the official digest-pinned image, a realm import and an owned
data volume. Preserve that private volume and realm export when stopping the
fixture: a new issuer key requires another image version. It contains no credential values or private keys:

- `opaque_sha256`: SHA-256 digests of the three independently generated high
  entropy API-key, PAT and generic credentials retained in the operator's private
  local credential store. Clients cannot override the expected digests.
- `issuer`: the actual signed issuer of that local Keycloak realm,
  `http://127.0.0.1:8026/realms/claim-authentication`. This is an isolated local
  fixture, not a public provider or a production issuer.
- `audience`: the fixture resource `claim-mcp-authentication`.
- `jwks`: the real issuer's **RS256 signature keys only**, projected to public
  `kty`, `kid`, `alg`, `use`, `n` and `e`. The unrelated encryption key, X.509
  certificate metadata and all private/symmetric key material are excluded.

The server performs offline signature and claim validation. It makes no request
to the loopback issuer from the sandbox. Tokens are obtained separately through
the real local issuer's normal grant and passed only in the selected credential
environment variable. Registry/Admin tokens have the wrong audience.

The Docker build copies this server-owned file to `/app/auth-provider.json`,
owned by root with mode 0444. The existing authenticator still rejects writable
files, missing or wrong credentials, invalid signatures, issuer/audience mismatch,
expired tokens, ID tokens and access tokens without the required `read` scope.

The public configuration is pinned by the OCI image digest. Rotating the local
fixture credentials or issuer keys requires a new immutable fixture image and
manifest version; neither the client configuration nor an existing image changes
the expected credentials. This file is for this controlled local acceptance setup
and is not a credential configuration for arbitrary installations.

## Launch contract and verification

Server options are `packageArguments`, following the selected image. Docker
runtime options precede the image. The read-only configuration is already in the
image, so the client config supplies only the selected credential environment
variable and requires no `runtimeFiles`.

Verified **2026-11-16**:

- The six 0.1.1 manifests pin the amd64/arm64 index published by
  [Jenkins PR-3 build 3](https://jenkins.apitree.net/job/lightnow-ai/job/claim-mcp-stdio/job/PR-3/3/)
  from source `4abacff`:
  `sha256:bb53c78c4424b26eb0456841604e1c14577003769448d02f2a8aae3dc47b61d1`.
  The build passed 31 tests and verified image-user/file ownership and permissions
  on both native architectures.
- Real Registry API `ProbeRequestBuilder` output for all six definitions was
  accepted by the unchanged orchestrator `parse_launch`.
- Direct offline local-image protocol checks accepted all six profiles, including
  real access tokens from the isolated Keycloak issuer. The complete **SDK result
  envelopes** for all four list methods match baseline source `a895294`;
  sorted compact JSON SHA-256:
  `04b8700c95fd7967f94de07cead506d363858bbbe8b27a58bf09718369571119`.
  This hash includes outer SDK result fields; it is not the event list hash.
- Missing and wrong credentials were rejected before MCP startup in all six
  profiles; a real Keycloak token for another audience was also rejected.

For the **event/database list form**, the existing Probe SDK item serializer
(`by_alias=True`, `mode="json"`, `exclude_none=True`), `ProbeOutputParser`,
`ScanCompleted` and its normal event `model_dump()` were applied unchanged to both
real protocol observations. All six native Publisher STDIO `0.1.1` journeys passed
on **2026-11-16**: API key, PAT, generic credential, OAuth, OAuth 2 and OIDC token.
Each used real OCI acquisition and Probe execution, completed with `success`,
and showed the corresponding badge. Event auth equals stored auth and matches
both admitted snapshots; every configuration has zero runtime files. All four
complete arrays, including nested item fields and order, equal the baseline and
each other (tools/resources/resource templates/prompts: `1/0/0/0`). The
[owning Registry UI acceptance record](https://github.com/lightnow-ai/registry-ui/blob/f9091b536acc41323f76c8e5e28fee84ffc7b96e/.impeccable/review/authentication/CONFIGURATION.md#actual-stdio-publisher-journeys)
contains all six concrete owner links and their verified badges.
Sorted compact JSON SHA-256 of that list form:
`8ceb68b9ef2e7dd02e7c27c4a4fdde5fee2ed4d5e01bd2582a7ff9469fb4713d`.

The existing event model restores its optional `title: null`; SDK-only optional
null fields do not appear in this form. No manual field removal, deduplication or
item sorting was used. All six Publisher cases are accepted through native stored
scans and visible badges. The independent Admin STDIO configuration and scan
journeys remain open; Publisher results do not establish Admin acceptance.

## Refreshed 0.1.2 acceptance image

[Jenkins PR-3 build 9](https://jenkins.apitree.net/job/lightnow-ai/job/claim-mcp-stdio/job/PR-3/9/)
published source `d0a4640` with the refreshed public provider keys as the immutable
amd64/arm64 index
`sha256:6040d5cb8d6dcad64be48d954533c7d36a51e5c3dd4480bb1d27a93e0daaf41f`.
All twelve current Publisher/Admin definitions select this new **0.1.2** version.
The historical 0.1.1 definitions and their digest remain recoverable at
[source `c4d2d50`](https://github.com/lightnow-ai/claim-mcp-stdio/tree/c4d2d505c6727cc92941b5bab58d1ee1b09485b7/acceptance).
No anonymous default release or existing stored snapshot was changed.

On 2026-11-29, the locked source tests passed (31 cases). The local image
completed real MCP initialization, all four complete list methods and `identify`
for all six startup profiles, as UID 10001 with no network and a read-only root.
The three token profiles consumed actual Keycloak access tokens; missing/wrong
credentials and tokens for another audience were rejected before startup. These
are transport checks; current Registry persistence and independent Admin UI
journeys require their own native scan evidence.
