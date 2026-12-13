# Hardened build patches

Base: `rknightion/openbao-plugin-secrets-github` (fork of `martinbaillie/vault-plugin-secrets-github`),
v0.2.0 line. Earlier v0.1.6 security cherry-picks (empty token constraints, `base_url`
private-key guard, nil-client race, revocation failure metrics/logs, test races) are now
upstream in v0.2.0, along with lease lifecycle hardening (#279) and issuer-bound
revocation / HTTPS-only `base_url` / bounded responses & redirects (#296).

Fork-specific patches carried on top of v0.2.0:

| Purpose | Notes |
|---|---|
| Skip inaccessible repositories when minting constrained tokens (upstream #168) | `github/client.go`, `github/path_token.go`, `github/path_permission_set.go`, `github/path_token_permission_set.go`, `github/path_metrics.go`, `github/client_skip_inaccessible_test.go` (uses `url.PathEscape` + bounded metric counter) |
| Non-credential test fixture tokens | `github/client_test.go` & `github/integration_test.go` fake tokens replaced with `jit-fake-token-...` so push protection does not flag the repo |

Build: `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build` (Go 1.27.5).
Image: `Containerfile.hardened` (FROM scratch), built by
`.github/workflows/hardened-image.yml` → `ghcr.io/zeus-dusk/openbao-plugin-secrets-github`.
