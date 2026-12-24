# Forge Engine Client

**The Android-facing client layer for the Forge development ecosystem.**

Forge Engine Client is the planned application/host layer that connects the Core Engine runtime with the Android environment and the wider Forge toolchain. Its purpose is to provide a reliable place/runtime client for opening, running, inspecting, and eventually publishing projects created with Forge tools.

> **Project status:** Documentation and repository scaffold. This repository currently contains no application source code. The architecture and roadmap below describe the intended project; they are not a claim that these systems are already implemented here.

## Project ecosystem

| Component | Responsibility |
|---|---|
| **Core Engine (C.E.C.)** | The underlying engine/runtime: scene and DataModel representation, rendering, physics, Luau execution, input, audio, camera, serialization, and runtime services. |
| **Forge Engine Client** | Android-facing host/client: application lifecycle, device integration, runtime session management, user-facing client workflows, and communication with Core Engine and Forge services. |
| **ForgeEdit** | The authoring environment/editor: project creation, scene editing, Explorer, Properties, script editing, testing, and project management. |
| **ForgeSDK** | Shared SDK and service integration layer: authentication flows, supported Roblox/Open Cloud integrations, asset workflows, and reusable developer tooling. |

The components are intended to work together, but they are not interchangeable. The client must not duplicate engine responsibilities or pretend that an external service is available when it is not.

## Goals

- Provide an Android-first client for the Forge runtime.
- Integrate with Core Engine through explicit, versioned interfaces.
- Handle Android lifecycle events, surfaces, input, storage, and device capabilities.
- Open and run supported Forge projects and supported Roblox place/model formats.
- Keep local/offline functionality distinct from features requiring network access.
- Integrate with ForgeSDK for supported account and cloud workflows.
- Report capability, permission, compatibility, and asset-loading errors honestly.
- Preserve predictable performance on mid-range Android hardware.

## Intended capabilities

The following are project goals, not a statement that they are currently available in this repository.

### Runtime and project sessions
- Create, open, resume, and close runtime sessions.
- Load supported project formats through Core Engine.
- Maintain clear project state and report parse or compatibility errors.
- Keep editing, local playtesting, and cloud publishing as separate operations.

### Android integration
- Respect Activity and application lifecycle transitions.
- Handle graphics-surface creation, resize, pause, resume, and recreation.
- Route touch, keyboard, pointer, and controller input where supported.
- Use Android storage APIs and user-selected files.
- Expose device capability and performance information without assuming every GPU supports the same features.

### Account and cloud integration
- Delegate authentication to ForgeSDK.
- Use documented OAuth 2.0 and Open Cloud capabilities only where the required scopes and permissions are available.
- Keep access and refresh tokens out of logs, source control, and diagnostic reports.
- Clearly distinguish account sign-in from permission to perform a specific cloud operation.
- Never depend on session-cookie extraction, private endpoints, or authentication bypasses.

### Asset workflows
- Coordinate asset search, metadata, thumbnails, downloads, validation, caching, and import through supported services.
- Verify asset permissions and availability before attempting to use an asset.
- Treat downloaded scripts and plugins as untrusted content; do not execute them automatically.
- Preserve attribution and license information for third-party content.

## Architecture

The intended dependency direction is:

~~~text
Android application / Forge Engine Client
                 |
        Client integration layer
                 |
       Core Engine public interface
                 |
   Runtime: scene, renderer, physics,
    Luau, audio, input, serialization
                 |
       Platform / graphics backends

ForgeSDK <---- authenticated service workflows
ForgeEdit <--- project authoring and editor workflows
~~~

### Architectural boundaries

- **Client layer:** owns Android lifecycle and platform integration.
- **Core Engine:** owns simulation and runtime semantics.
- **ForgeEdit:** owns authoring and editor interaction.
- **ForgeSDK:** owns reusable integrations with external services.
- **External services:** remain subject to their official API contracts, scopes, rate limits, and content permissions.

Interfaces between these components should be explicit, documented, and versioned. Avoid circular dependencies and duplicated business logic.

### Core Engine integration

The current Core Engine development direction uses a native Rust core exposed to Android through JNI, with a Kotlin Android host and a GPU renderer using Vulkan with a supported GLES fallback. The runtime roadmap includes scene/DataModel handling, Rapier physics, Luau scripting, audio, input, serialization, and Roblox-format interoperability.

The client should consume stable interfaces rather than reach into internal engine implementation details. Exact dependencies and versions must be confirmed against the Core Engine repository before integration.

## Compatibility and interoperability

Forge is an independent project. Roblox compatibility is implemented progressively and must be described feature by feature.

- A file extension being recognized does not guarantee full format compatibility.
- Importing a place does not guarantee every Roblox service, class, property, script, asset, or behavior is supported.
- Roblox-specific APIs and cloud workflows must use documented interfaces and valid permissions.
- Unsupported features should produce explicit diagnostics rather than silent placeholders.

## Security

- Do not commit API keys, OAuth secrets, access tokens, refresh tokens, cookies, signing keys, or personal data.
- Do not print credentials in logs or crash reports.
- Use least-privilege scopes and permissions.
- Validate files and downloaded assets before processing.
- Keep untrusted scripts isolated and require deliberate user action before execution.
- Do not use private Roblox endpoints or undocumented authentication techniques.
- Report security issues privately to the repository maintainer rather than publishing exploit details.

See [SECURITY.md](SECURITY.md).

## Build and development status

This repository currently has no application source tree or build configuration. Therefore, there are no verified build, install, or test commands for this repository yet.

Before adding implementation:
1. Confirm the client/runtime interface expected by Core Engine.
2. Choose and document the Android application module structure.
3. Add reproducible build configuration and pinned dependency versions.
4. Add automated tests for lifecycle, input routing, storage, and client/engine boundaries.
5. Add device-level validation for graphics-surface recreation, touch input, and runtime stability.
6. Document the minimum Android version and supported ABIs from the actual build configuration.

Do not copy build commands from another Forge repository unless they are confirmed to apply here.

## Roadmap

| Area | Planned work | Status |
|---|---|---|
| Repository foundation | Documentation, contribution rules, security policy | In progress |
| Android host | Application shell and lifecycle integration | Planned |
| Core Engine bridge | Versioned client/runtime interface | Planned |
| Project sessions | Open, resume, close, and run projects | Planned |
| Input and surfaces | Touch routing and graphics-surface lifecycle | Planned |
| ForgeSDK integration | Account and supported cloud workflows | Planned |
| Asset pipeline | Metadata, download, validation, cache, import coordination | Planned |
| Diagnostics | Logs, compatibility reports, and performance metrics | Planned |
| Release pipeline | Reproducible builds, signed artifacts, release notes | Planned |

Roadmap items may change as interfaces and compatibility requirements are validated. A roadmap item is not complete until code, tests, and documentation demonstrate it.

## Repository structure

The intended structure may evolve as implementation is added:

~~~text
Forge-Engine-Client/
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── CHANGELOG.md
└── docs/
    ├── ARCHITECTURE.md
    ├── PROJECT_STATUS.md
    └── ROADMAP.md
~~~

## Contributing

Contributions should be focused, documented, and testable. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Do not submit proprietary Roblox code, assets, or extracted resources unless their use and redistribution are explicitly permitted.

## License

This repository currently includes the Apache License 2.0. See [LICENSE](LICENSE). Third-party dependencies and assets may have separate terms; each must be reviewed and attributed independently. The Apache license does not grant rights to third-party trademarks or proprietary Roblox content.

## Project links

- [Forge Engine Client](https://github.com/imnotalexuno-maker/Forge-Engine-Client)
- [Core Engine](https://github.com/imnotalexuno-maker/CoreEngine)
- [ForgeSDK](https://github.com/imnotalexuno-maker/ForgeSDK)

Forge Engine Client is an independent, unofficial project and is not affiliated with, endorsed by, or sponsored by Roblox Corporation.
