[![lang-en](https://img.shields.io/badge/lang-en-red.svg?style=flat-square)](README.md)
[![lang-es](https://img.shields.io/badge/lang-es-yellow.svg?style=flat-square)](README.es.md)

<p align="center">
    <img src="docs/media/tlalinantli_logo.jpg" alt="TlaliNantli logo" width="160"/>
</p>

<p align="center">
    <img alt="dotnet" src="https://img.shields.io/badge/.NET-10-512BD4?style=flat-square"/>
    <img alt="ui" src="https://img.shields.io/badge/UI-Avalonia-5C2D91?style=flat-square"/>
    <img alt="webview" src="https://img.shields.io/badge/WebView-WebView2-0A66C2?style=flat-square"/>
    <img alt="telemetry" src="https://img.shields.io/badge/Channel-Serial%20Telemetry-0B7285?style=flat-square"/>
</p>

TlaliNantli Ground Station is the telemetry reception and visualization platform developed by the TlaliNantli team for the CanSat 2026 contest. Its goal is to receive telemetry and images from the
payload, process them in real time, and present them in a clear visual interface
for the flight team.

> [!NOTE]
> This repository documents the system architecture, design, and results. Source code is not publicly available.

## Contents

- [Overview](#overview)
    - [Summary](#summary)
    - [Operational objectives](#operational-objectives)
- [Architecture](#architecture)
    - [High-level architecture](#high-level-architecture)
    - [Stack](#stack)
    - [Flow diagram](#flow-diagram)
    - [Data flow](#data-flow)
- [User Interface](#user-interface)
    - [WebView](#webview)
    - [Local web structure](#local-web-structure)
    - [UI messaging](#ui-messaging)
- [Captures](#captures)

## Overview

### Summary

The station receives packets over serial, separates telemetry and images, converts
them to internal structures, and exposes them to the UI. The Core encapsulates the
protocol and reconstruction logic, while the WebView delivers the visual experience
in a desktop window with local web content.

### Operational objectives

- Monitor atmospheric and dynamic variables in real time.
- View progressive image reconstruction during flight.
- Record telemetry history with UTC timestamps.
- Operate with real (serial) and simulated (mock) sources without changing the UI.

> [!IMPORTANT]
> The station is designed for field operation. Clarity and stability matter more
> than the number of charts.

## Architecture

### High-level architecture

- **Core**: packet routing, payload conversion, and services.
- **WebView**: Avalonia UI + WebView2 with a local file server.
- **Output ports**: interfaces that decouple Core from presentation.

> [!NOTE]
> Core is UI-agnostic. Outputs are injected as ports, which allows swapping the
> presentation or logging data without changing the protocol.

### Stack

- **C# + Avalonia**: native, cross-platform base with strong serial support.
- **WebView as renderer**: modern UI without redoing complex graphics.
- **Chart.js + Three.js**: crisp charts and GPU-accelerated 3D viewport.

> [!IMPORTANT]
> Electron was avoided due to resource cost and Node stack complexity for serial
> telemetry. The C# Core remains the single source of truth.

### Flow diagram

```mermaid
flowchart LR
    A[Serial or Mock] --> B[IPacketReceiver]
    B --> C[PacketRouter]
    C -->|Telemetry| D[TelemetryConverter]
    C -->|Image| E[SampleConverter]
    D --> F[TelemetryService]
    E --> G[ImageService]
    F --> H[ITelemetryOutputPort]
    G --> I[IImageOutputPort]
    H --> J[TelemetryPresenter]
    I --> K[ImagePresenter]
    J --> L[WebView UI]
    K --> L
```

### Data flow

1. `IPacketReceiver` receives bytes (serial or mock).
2. `PacketRouter` identifies the packet type (telemetry or image).
3. `TelemetryConverter` or `SampleConverter` converts the payload.
4. `TelemetryService` or `ImageService` processes and notifies.
5. `TelemetryPresenter` and `ImagePresenter` emit messages to the UI.

## User Interface

### WebView

The UI process starts a local server at `http://127.0.0.1:5000` and serves local
web assets. The Avalonia window loads the HTML and receives events through
`window.postMessage` with two main types:

- `Telemetry`: telemetry samples with UNIX timestamps.
- `Image`: image buffer bytes.

> [!IMPORTANT]
> The server is local and serves only static files. The UI has no external
> dependencies or network calls.

### Local web structure

The web UI is local and modular. It is organized into three layers:

- **Entry**: application bootstrap and event registration.
- **Services**: state management and domain events.
- **View**: Web Components for telemetry, logs, charts, and 3D visualization.

> [!NOTE]
> The web UI keeps 3D rendering in JS to leverage GPU and mature web libraries,
> with a one-way bridge (C# -> JS) to avoid duplicate state.

> [!IMPORTANT]
> Core remains the source of truth and the UI only visualizes state. This keeps
> flight logic stable and portable.

### UI messaging

```mermaid
sequenceDiagram
    participant Core
    participant Presenter
    participant WebView
    participant JS

    Core->>Presenter: Handle(telemetry or image)
    Presenter->>WebView: PostWebMessage(type, data)
    WebView->>JS: window.postMessage
    JS->>JS: listeners update services and components
```

## Captures

<p align="center">
    <img src="docs/media/screenshot.jpeg" alt="screenshot" width="520"/>
</p>