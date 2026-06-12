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

TlaliNantli Ground Station es la plataforma de recepción y visualización de telemetría desarrollada por el equipo TlaliNantli para el concurso CanSat 2026. Su objetivo es recibir telemetría e imágenes de la carga útil, procesarlas en tiempo real y presentarlas en una interfaz visual clara para el equipo de vuelo.

> [!NOTE]
> Este repositorio documenta la arquitectura del sistema, el diseño y los resultados. El código fuente no está disponible públicamente.

## Contenido

- [Visión general](#visión-general)
    - [Resumen](#resumen)
    - [Objetivos operativos](#objetivos-operativos)
- [Arquitectura](#arquitectura)
    - [Arquitectura de alto nivel](#arquitectura-de-alto-nivel)
    - [Stack](#stack)
    - [Diagrama de flujo](#diagrama-de-flujo)
    - [Flujo de datos](#flujo-de-datos)
- [Interfaz de Usuario](#interfaz-de-usuario)
    - [WebView](#webview)
    - [Estructura web local](#estructura-web-local)
    - [Mensajería UI](#mensajería-ui)
- [Capturas](#capturas)

## Visión general

### Resumen

La estación recibe paquetes por serial, separa telemetría e imágenes, los convierte a estructuras internas y los expone a la interfaz. El Core encapsula el protocolo y la lógica de reconstrucción, mientras que WebView entrega la experiencia visual en una ventana de escritorio con contenido web local.

### Objetivos operativos

- Monitorear variables atmosféricas y dinámicas en tiempo real.
- Ver la reconstrucción progresiva de imágenes durante el vuelo.
- Registrar el historial de telemetría con sellos de tiempo UTC.
- Operar con fuentes reales (serial) y simuladas (mock) sin cambiar la interfaz.

> [!IMPORTANT]
> La estación está diseñada para operación en campo. La claridad y la estabilidad importan más que la cantidad de gráficos.

## Arquitectura

### Arquitectura de alto nivel

- **Core**: enrutamiento de paquetes, conversión de carga útil y servicios.
- **WebView**: Avalonia UI + WebView2 con un servidor de archivos local.
- **Puertos de salida**: interfaces que desacoplan el Core de la presentación.

> [!NOTE]
> El Core es agnóstico a la interfaz. Las salidas se inyectan como puertos, lo que permite cambiar la presentación o registrar datos sin modificar el protocolo.

### Stack

- **C# + Avalonia**: base nativa y multiplataforma con sólido soporte para serial.
- **WebView como renderizador**: interfaz moderna sin necesidad de recrear gráficos complejos.
- **Chart.js + Three.js**: gráficos nítidos y un visor 3D acelerado por GPU.

> [!IMPORTANT]
> Se evitó Electron debido al costo de recursos y la complejidad del stack de Node para telemetría serial. El Core en C# permanece como la única fuente de verdad.

### Diagrama de flujo

```mermaid
flowchart LR
    A[Serial o Mock] --> B[IPacketReceiver]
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

### Flujo de datos

1. `IPacketReceiver` recibe bytes (serial o mock).
2. `PacketRouter` identifica el tipo de paquete (telemetría o imagen).
3. `TelemetryConverter` o `SampleConverter` convierte la carga útil.
4. `TelemetryService` o `ImageService` procesa y notifica.
5. `TelemetryPresenter` y `ImagePresenter` emiten mensajes a la interfaz.

## Interfaz de Usuario

### WebView

El proceso de la interfaz inicia un servidor local en `http://127.0.0.1:5000` y sirve recursos web locales. La ventana de Avalonia carga el HTML y recibe eventos a través de `window.postMessage` con dos tipos principales:

- `Telemetry`: muestras de telemetría con sellos de tiempo UNIX.
- `Image`: bytes del búfer de imagen.

> [!IMPORTANT]
> El servidor es local y solo sirve archivos estáticos. La interfaz no tiene dependencias externas ni llamadas a la red.

### Estructura web local

La interfaz web es local y modular. Se organiza en tres capas:

- **Entrada**: inicialización de la aplicación y registro de eventos.
- **Servicios**: gestión de estado y eventos de dominio.
- **Vista**: Web Components para telemetría, registros (logs), gráficos y visualización 3D.

> [!NOTE]
> La interfaz web mantiene el renderizado 3D en JS para aprovechar la GPU y las librerías web maduras, con un puente unidireccional (C# -> JS) para evitar la duplicación de estado.

> [!IMPORTANT]
> El Core sigue siendo la fuente de verdad y la interfaz solo visualiza el estado. Esto mantiene la lógica de vuelo estable y portátil.

### Mensajería UI

```mermaid
sequenceDiagram
    participant Core
    participant Presenter
    participant WebView
    participant JS

    Core->>Presenter: Handle(telemetry o image)
    Presenter->>WebView: PostWebMessage(type, data)
    WebView->>JS: window.postMessage
    JS->>JS: listeners actualizan servicios y componentes
```

## Capturas

<p align="center">
    <img src="docs/media/screenshot.jpeg" alt="screenshot" width="520"/>
</p>
