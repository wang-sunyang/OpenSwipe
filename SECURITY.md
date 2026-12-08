# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| 1.x | ✅ |

## Reporting a Vulnerability

Please do **not** open a public issue for security-sensitive reports.

Use GitHub's private vulnerability reporting:

1. Open the repository on GitHub.
2. Go to **Security → Advisories**.
3. Click **Report a vulnerability**.

If private reporting is unavailable, contact the maintainer through the profile listed on the repository.

## Token Safety

OpenSwipe runs entirely in the browser:

- GitHub tokens are stored in `sessionStorage` for the current tab only.
- Tokens are sent only to `api.github.com`.
- Never paste a real token into an issue, pull request, screenshot, or commit.
- Prefer a fine-grained, read-only token. Do not use a classic token with repository write scopes.

## Scope

The project has no backend, database, or analytics service. Relevant reports include:

- Cross-site scripting in repository, topic, nickname, or search rendering
- Token leakage
- Unsafe handling of GitHub API responses
- Dependency or supply-chain issues (the project has no runtime dependencies)
