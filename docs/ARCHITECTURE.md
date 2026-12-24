# Architecture

## Purpose

Forge Engine Client is the Android-facing host and integration layer for the Forge ecosystem. It connects Android platform services to the Core Engine runtime without taking ownership of engine simulation or editor authoring responsibilities.

## Component responsibilities

### Forge Engine Client
- Android application lifecycle and process integration.
- Graphics surface ownership and lifecycle notifications.
- Platform input collection and routing.
- User-selected file access and app storage.
- Runtime session orchestration.
- Client-side diagnostics and device capability reporting.
- Delegation to ForgeSDK for account and cloud operations.

### Core Engine (C.E.C.)
- Scene graph and DataModel.
- Runtime object lifecycle and service semantics.
- Rendering and graphics resource management.
- Physics and simulation.
- Luau execution and script scheduling.
- Camera, input abstractions, and audio runtime.
- Serialization and supported project/asset formats.

### ForgeEdit
- Project authoring and editing workflows.
- Explorer, Properties, script editor, scene tools, and playtesting UI.
- Project management and editor-specific state.

### ForgeSDK
- Reusable service clients and authentication workflows.
- Official external API integrations where documented and authorized.
- Asset discovery, metadata, download coordination, and publishing workflows where supported.
- Shared developer utilities.

## Dependency direction

The client depends on stable Core Engine interfaces. Core Engine should not depend on Android UI code. ForgeEdit and ForgeSDK should communicate through defined interfaces rather than reaching into client internals.

## Runtime boundary

A client session should have explicit states such as created, initializing, ready, running, paused, stopping, stopped, and failed. State transitions must be deterministic and observable.

Android lifecycle events must be forwarded to the runtime. Surface destruction/recreation must not leave stale GPU handles or input targets. Resource restoration belongs to the component that owns each resource.

## Graphics

The current Core Engine direction is a native renderer with Vulkan and a GLES fallback. The client should provide surface dimensions, lifecycle events, and supported device capabilities. It must not assume that all Android GPUs expose identical limits or extensions.

## Input

Platform input should be normalized before it reaches engine-facing interfaces. Touch cancellation, multi-touch identity, coordinate scaling, surface insets, and lifecycle interruption must be handled explicitly. UI hit-testing and world interaction should have defined priority rules.

## Authentication and network services

ForgeSDK owns supported OAuth/Open Cloud workflows. Tokens must be protected, scopes must be checked per operation, and unsupported API capabilities must return explicit errors. The client must not store credentials in plain text or expose them through logs.

## Asset safety

Downloaded files are untrusted input. Validate format, size, integrity, dependencies, and permissions. Downloaded scripts and plugins must not execute automatically.

## Observability

Diagnostics should identify component, operation, project, and error category without recording secrets or unnecessary personal data. Performance reporting should distinguish measured device results from estimates or targets.

## Status

This document describes intended boundaries. This repository currently has no implementation source to verify these components. Update this document as interfaces and code are added.
