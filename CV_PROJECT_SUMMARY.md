# thin-edge.io — CV Project Summary for Andrej Schreiner

## Project Overview

**thin-edge.io** is an open-source, cloud-agnostic IoT edge framework written in Rust, designed for secure, lightweight device connectivity on resource-constrained hardware (ARM/x86 Linux, ≥16 MB RAM). Maintained by Software AG under the Apache 2.0 license.

- **Repository:** <https://github.com/thin-edge/thin-edge.io>
- **Website:** <https://thin-edge.io>
- **Language:** Rust (~28,000 lines across 23 crates)
- **Target platforms:** Raspberry Pi, embedded Linux (armv7, arm64, amd64)
- **Cloud integrations:** Cumulocity IoT, Azure IoT Hub

---

## CV One-Liner

> Contributed to **thin-edge.io**, an open-source Rust-based IoT edge framework enabling secure, cloud-agnostic connectivity for lightweight embedded devices.

---

## CV Bullet Points

### Codebase Contributions

- Contributed to **thin-edge.io**, an open-source IoT edge framework (~28k lines of Rust) connecting lightweight devices to cloud platforms (Cumulocity IoT, Azure IoT Hub)
- Worked within a **modular Rust workspace** (23 crates) covering MQTT-based IPC, cloud mappers, certificate management, and plugin-based software management
- Developed components targeting **ARM and x86 embedded Linux** devices with as little as 16 MB RAM
- Collaborated on a **cloud-agnostic architecture** using MQTT as the central message bus with pluggable cloud mapper components
- Participated in CI/CD pipelines (GitHub Actions) including cross-compilation for **amd64, armv7, and arm64**, automated Debian packaging, and integration/system testing

### Deployment & Operations

- Deployed and operated **thin-edge.io** on edge devices (Raspberry Pi / embedded Linux) to connect IoT sensors and actuators to cloud platforms
- Configured secure device connectivity using **X.509 certificates and TLS** for cloud authentication
- Managed device software lifecycle (install, update, remove) remotely via **Cumulocity IoT / Azure IoT Hub** integration
- Integrated telemetry pipelines using **MQTT, collectd, and Thin-Edge JSON** for real-time data collection and cloud forwarding

---

## Technical Keywords

Rust · IoT · Edge Computing · MQTT · Embedded Linux · ARM · Cloud Integration · Cumulocity IoT · Azure IoT Hub · TLS/X.509 · Cross-compilation · GitHub Actions CI/CD · Debian Packaging · Open Source

---

## Architecture Quick Reference

| Aspect          | Detail                                                                 |
|-----------------|------------------------------------------------------------------------|
| **What**        | Lightweight edge agent for IoT devices                                 |
| **Why Rust**    | Memory safety, no runtime/GC, small binary size for constrained devices|
| **Architecture**| Local MQTT bus for IPC; cloud mappers translate Thin-Edge JSON to cloud-specific formats |
| **Cloud support**| Cumulocity IoT (primary), Azure IoT Hub, extensible to others         |
| **Plugin system**| Language-agnostic software management plugins (apt, Docker, custom)   |
| **Target HW**   | Raspberry Pi, ARM/x86 Linux, devices with ≥16 MB RAM                 |
| **Community**   | ~15 contributors, maintained by Software AG                           |
