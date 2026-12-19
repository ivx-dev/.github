# Intelligent Vehicle Experience (IVX)

IVX is an intelligent automotive infotainment and agentic experience platform built on Automotive Grade Linux (AGL UCB). It integrates native infotainment, Apple CarPlay, Android Auto and Nina/Metis intelligence with Perotheia automotive middleware.

## Repository architecture

| Repository | Responsibility | Status |
|---|---|---|
| [ivx](https://github.com/ivx-dev/ivx) | Master integration, manifests and releases | Established |
| [ivx-docs](https://github.com/ivx-dev/ivx-docs) | System concept, designs and ADRs | Established |
| [meta-ivx](https://github.com/ivx-dev/meta-ivx) | Downstream AGL Yocto distribution | Established |
| [meta-ivx-bsp](https://github.com/ivx-dev/meta-ivx-bsp) | Multi-target BSP integration | Established |
| [ivx-device](https://github.com/ivx-dev/ivx-device) | Hardware, CAD and BOM | Established |
| [ivx-hmi](https://github.com/ivx-dev/ivx-hmi) | Qt/QML cockpit and reusable Neptune-derived components | Established |
| .github | Organization profile and shared workflows | Established |
| ivx-platform | Platform services and HAL integration | Planned |
| ivx-infotainment | Native infotainment services | Planned |
| ivx-connectivity | Bluetooth and smartphone projection | Planned |
| ivx-audio | Audio focus and microphone routing | Planned |
| ivx-vehicle | KUKSA, VSS, FlexRay and capability interfaces | Planned |
| ivx-firmware | ESP32 peripheral firmware | Planned |
| ivx-experience | Nina/Metis integration and experience orchestration | Planned |
| ivx-tests | System integration and acceptance tests | Planned |

```mermaid
flowchart TD
  I[ivx: master integration] --> D[ivx-docs]
  I --> H[ivx-hmi / ivx-experience]
  I --> S[Platform / infotainment / connectivity / audio / vehicle services]
  I --> Y[meta-ivx / meta-ivx-bsp]
  I --> B[ivx-device / ivx-firmware]
  I --> T[ivx-tests]
  Y --> A[AGL UCB upstream]
  H --> Q[Qt / Neptune 3 UI]
  H --> N[Nina / Metis]
  S --> P[Perotheia / KUKSA / PipeWire / BlueZ]
```

## Platform boundaries

- AGL UCB is upstream; IVX is a downstream distribution.
- Dragon Q6A and Raspberry Pi 4 are reference targets.
- Perotheia provides package-based OTA.
- IVX manages the main console and optional auxiliary displays; the safety-critical instrument cluster remains independent. Remote supplementary navigation is supported in the architecture.
- Cabin and surround cameras are future extensions.

## Related projects

[Nina](https://github.com/nina-ai-dev) · [Metis](https://github.com/metis-lang-dev) · [Perotheia](https://github.com/perotheia) · [AGL](https://www.automotivelinux.org/) · [Neptune 3 UI](https://github.com/qtproject/qt-apps-neptune3-ui)

Start with the [engineering documentation](https://github.com/ivx-dev/ivx-docs).
