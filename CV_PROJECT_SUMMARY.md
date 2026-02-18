# thin-edge.io — CV Project Summary for Andrej Schreiner

## Role: Lead Product Manager

---

## Project Overview

**thin-edge.io** is an open-source, cloud-agnostic IoT edge framework written in Rust, designed for secure, lightweight device connectivity on resource-constrained hardware (gateways, PLCs, routers, embedded Linux with ≥16 MB RAM). Maintained by Software AG under the Apache 2.0 license.

- **Repository:** <https://github.com/thin-edge/thin-edge.io>
- **Website:** <https://thin-edge.io>
- **Language:** Rust (~28,000 lines across 23 crates)
- **Target platforms:** Raspberry Pi, industrial gateways, PLCs, embedded Linux (armv7, arm64, amd64)
- **Cloud integrations:** Cumulocity IoT, Azure IoT Hub, extensible to others
- **Target market:** Industrial IoT — gateway/hardware manufacturers, IIoT service providers, industrial equipment OEMs

---

## CV One-Liner

> Led product vision and strategy for **thin-edge.io**, an open-source IoT edge framework (Rust, ~28k LOC) enabling cloud-agnostic device connectivity, management, and extensibility for resource-constrained industrial hardware.

---

## CV Bullet Points

### Product Leadership

- **Led product vision and strategy** for thin-edge.io, an open-source IoT edge framework bridging IT and OT worlds for industrial device enablement
- **Authored the product vision** defining the framework's cloud-agnostic, vendor-neutral architecture addressing 5 distinct user personas — from fleet operators to embedded engineers
- **Defined the product roadmap** covering cloud connectivity, device lifecycle management (provisioning, OTA updates, remote access, decommissioning), and southbound protocol integration
- **Identified and validated target market** across industrial gateway manufacturers, IIoT service providers, and equipment OEMs, positioning thin-edge.io as a foundation for digital services
- **Drove adoption strategy** from POC to production rollout, ensuring the framework meets industrial requirements for robustness, security, and 10-20 year device lifecycles
- **Defined 5 user personas** (End User, System Integrator, Interface Developer, Plugin Developer, Core Developer) with distinct needs, balancing conflicting IT/OT requirements through design principles
- **Shaped key technical decisions** — plugin architecture for extensibility, MQTT-based IPC for language-agnostic integration, vendor-neutral data model for multi-cloud support

### Product Scope & Impact

- Managed a product addressing the **full edge device lifecycle**: provisioning, configuration, monitoring, software/firmware OTA updates, remote access, and decommissioning
- Defined a **multi-persona extensibility model** — CLI/config for system integrators, foreign-language interfaces (Python/JS) for solution developers, Rust crates for embedded engineers
- Positioned the framework to run on **brownfield industrial hardware** (≥16 MB RAM), enabling customers to IoT-enable existing device fleets without hardware replacement
- Drove **open-source community strategy** under Apache 2.0, enabling contributions while maintaining enterprise-grade quality through CLA and code review processes

---

## Technical Keywords

Product Management · IoT Strategy · Edge Computing · IIoT · Product Vision · Open Source · Rust · MQTT · Embedded Linux · ARM · Cloud Integration · Cumulocity IoT · Azure IoT Hub · Device Management · OTA Updates · Industrial Gateways · PLCs · IT/OT Convergence · User Personas · Roadmap · Go-to-Market

---

## Vision Summary (interview-ready)

thin-edge.io solves a core IIoT problem: device teams repeatedly waste time building custom embedded code for cloud connectivity, certificate management, message queuing, and remote device management — typically locked to one vendor. thin-edge.io provides a lightweight, modular, cloud-agnostic framework with reusable components so teams can focus on business-specific logic instead of reinventing infrastructure. Key differentiators: no vendor lock-in (language, cloud, payload agnostic), runs on ≥16 MB RAM brownfield hardware, extensible plugin system, and designed for production rollout with industrial-grade robustness and security.

---

## Architecture Quick Reference

| Aspect           | Detail                                                                 |
|------------------|------------------------------------------------------------------------|
| **What**         | Lightweight edge framework for IoT devices                             |
| **Why Rust**     | Memory safety, no runtime/GC, small binary size for constrained devices|
| **Architecture** | Local MQTT bus for IPC; cloud mappers translate Thin-Edge JSON to cloud-specific formats |
| **Cloud support**| Cumulocity IoT, Azure IoT Hub, extensible connector framework          |
| **Plugin system**| Language-agnostic: CLI/config, Python/JS interfaces, Rust crate plugins|
| **Device mgmt**  | Provisioning, OTA updates, remote config, remote access, decommission  |
| **Target HW**    | Industrial gateways, PLCs, routers, Raspberry Pi (≥16 MB RAM)         |
| **Market**       | Gateway OEMs, IIoT service providers, equipment manufacturers          |
| **Community**    | ~15 contributors, open-source (Apache 2.0), maintained by Software AG  |
