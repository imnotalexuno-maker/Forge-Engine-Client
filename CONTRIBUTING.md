# Contributing

Thank you for your interest in Forge Engine Client.

## Before contributing
- Read the project overview and architecture in README.md and docs/ARCHITECTURE.md.
- Check docs/PROJECT_STATUS.md to avoid treating planned work as implemented.
- Open or review an issue before starting large changes.
- Keep changes focused and explain their impact on the client/Core Engine boundary.

## Development principles
- Prefer explicit, versioned interfaces.
- Keep Android platform code separate from engine simulation.
- Do not duplicate Core Engine or ForgeSDK responsibilities.
- Handle lifecycle, input cancellation, errors, and resource ownership explicitly.
- Avoid placeholders that imply unsupported features work.
- Add tests for bug fixes and new behavior.
- Document limitations and platform-specific assumptions.

## Security and third-party content
- Never commit credentials, tokens, cookies, signing keys, or private user data.
- Do not add private or undocumented service endpoints.
- Do not add proprietary Roblox code or assets without explicit redistribution rights.
- Record dependency licenses and required notices.
- Treat downloaded models, scripts, plugins, and other assets as untrusted.
- Never automatically execute downloaded scripts.

## Pull requests

Include:
1. Problem and motivation.
2. Summary of implementation.
3. Tests run and their results.
4. Android devices/API levels tested, if applicable.
5. Screenshots or recordings for UI changes, where useful.
6. Known limitations and follow-up work.

Do not claim device validation if only emulator or unit tests were run.
