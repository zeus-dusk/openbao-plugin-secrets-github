# Hardened build patches

Base: `rknightion/openbao-plugin-secrets-github` (fork of `martinbaillie/vault-plugin-secrets-github`),
v0.1.6 line. Diff vs base is the OpenBao SDK port only (import rewrites, standby-header
forwarding, label constants) — no functional changes beyond the cherry-picks below.

Security cherry-picks applied on top of the base branch:

| Local | Upstream | Purpose |
|---|---|---|
| b099cda | e84e769 | Reject empty token constraints (prevents accidental installation-wide mints) |
| f289686 | — | Require private key when changing base URL |
| ad662e1 | — | Fix nil client when config changes during client creation |
| 112d04c | — | Record revocation failures in metrics and logs |
| 546adde | #168 | Skip inaccessible repositories when minting constrained tokens |
| 15538fe | — | Fix race on project name in tests |
| fc699ae | — | Fix race in revocation metric test |

Test fixtures: `github/client_test.go` fake token/hash replaced with a non-credential
pattern (`jit-fake-token-...`) so push protection does not flag the repo. Tests pass
unchanged with the substituted constants.

Build: `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build` (Go 1.27.4).
Image: `Containerfile.hardened` (FROM scratch), built by
`.github/workflows/hardened-image.yml` → `ghcr.io/zeus-dusk/openbao-plugin-secrets-github`.

## Local build fix: ldflags for projectName/projectDocs (2026-12-04)
The hardened image build originally ran plain `go build`, leaving the
linker-injected `projectName` empty. The plugin sends it as the HTTP
User-Agent on every GitHub API call; GitHub rejects requests without a
User-Agent (403 "Request forbidden by administrative rules"), so every
token mint failed. Fixed in .github/workflows/hardened-image.yml by passing
-X ...github.projectName / projectDocs. Verified end-to-end: minted
installation token returns HTTP 200 from api.github.com.
