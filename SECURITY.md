# Security Policy

## Scope

This policy covers security issues in Forge Engine Client and its integration boundaries with Core Engine, ForgeSDK, Android, and external services.

## Reporting

Please do not publish exploitable vulnerabilities, credentials, private tokens, or sensitive user data in public issues. Contact the repository maintainer through a private channel available from the repository owner profile and provide:
- A concise description.
- Affected version or commit.
- Reproduction conditions that do not expose real user data.
- Potential impact.

## Security requirements

- Never commit API keys, OAuth client secrets, access tokens, refresh tokens, cookies, or signing keys.
- Never include credentials in logs, screenshots, crash reports, or test fixtures.
- Use least-privilege scopes and permissions.
- Validate downloaded files and external input.
- Treat scripts, plugins, and assets from external sources as untrusted.
- Do not automatically execute downloaded scripts.
- Use documented APIs and authorized endpoints only.
- Keep third-party license and attribution records.
