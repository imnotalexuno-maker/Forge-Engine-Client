# Roadmap

This roadmap describes intended milestones. Dates and version numbers are intentionally omitted until implementation scope and release criteria are established.

## Milestone 0 — Repository foundation
- [x] Document project purpose and ecosystem boundaries.
- [x] Document architecture direction and current repository state.
- [x] Add contribution and security guidance.
- [ ] Add CI and repository templates.
- [ ] Add a verified dependency and license inventory.

## Milestone 1 — Android application shell
- [ ] Create the Android application module.
- [ ] Define minimum Android version and supported ABIs.
- [ ] Implement application and Activity lifecycle handling.
- [ ] Add structured logging with secret redaction.
- [ ] Add a basic diagnostics screen.

## Milestone 2 — Core Engine bridge
- [ ] Define a versioned client/runtime interface.
- [ ] Integrate the native runtime through a stable boundary.
- [ ] Handle initialization, errors, shutdown, and recovery.
- [ ] Handle graphics surface creation, resize, pause, resume, and recreation.
- [ ] Add integration tests.

## Milestone 3 — Runtime sessions and input
- [ ] Implement project/session lifecycle.
- [ ] Route touch and pointer input.
- [ ] Handle touch cancellation and multi-touch.
- [ ] Validate coordinate transforms and density scaling.
- [ ] Add device-level tests.

## Milestone 4 — ForgeSDK integration
- [ ] Define the client-to-SDK interface.
- [ ] Integrate supported authentication flows.
- [ ] Verify scopes for each external operation.
- [ ] Protect tokens and redact diagnostics.
- [ ] Report unsupported operations accurately.

## Milestone 5 — Asset workflows
- [ ] Coordinate search and metadata requests.
- [ ] Coordinate thumbnail and asset downloads.
- [ ] Validate downloaded files and dependencies.
- [ ] Add persistent cache and deduplication.
- [ ] Keep untrusted scripts disabled until explicitly reviewed and authorized.

## Milestone 6 — Quality and release
- [ ] Add reproducible CI builds.
- [ ] Add automated regression suites.
- [ ] Validate on representative Android devices.
- [ ] Publish versioned artifacts and checksums.
- [ ] Maintain release notes and compatibility matrix.

## Release policy

No milestone should be marked complete based solely on a successful compile. Require tests, integration validation, and real-device verification for Android-specific behavior.
