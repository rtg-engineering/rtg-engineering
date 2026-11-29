# RTG Engineering

RTG Engineering develops modular software for **RF sensing, wireless analysis, geospatial intelligence, edge processing, and operator-facing decision support**.

Our public repositories showcase selected components of a broader engineering platform used to collect, normalize, correlate, analyze, and visualize heterogeneous sensor data across RF, wireless, cellular, GPS, and mission-oriented workflows.

## What We Build

* **RF and SDR systems**

  * spectrum monitoring
  * IQ processing
  * signal analysis
  * RF event generation
  * RF/ML workflows

* **Wireless sensing**

  * Wi-Fi and HaLow survey workflows
  * Bluetooth / BLE / Zigbee observations
  * LTE / 5G cellular survey integration
  * serving / neighbor topology
  * signal-history analysis

* **Geospatial analytics**

  * GPS-correlated observations
  * drive-test analysis
  * likely-source-area estimation
  * uncertainty-aware geolocation
  * coverage and route visualization
  * follow-on measurement planning

* **Sensor fusion**

  * normalized multi-source event pipelines
  * persistent entities and tracks
  * duplicate suppression
  * cross-source correlation
  * Pattern-of-Life analytics
  * distributed sensing workflows

* **Edge and embedded systems**

  * Linux
  * Docker
  * Jetson-class edge compute
  * hardware-integrated collectors
  * low-latency event processing
  * reproducible replay and validation

* **Operator workflows**

  * shared event timelines
  * source-aware inspection
  * maps and topology views
  * evidence export
  * mission-oriented dashboards
  * CoT-compatible integration paths

## Public Projects

### [SDR-Shark](https://github.com/rtg-engineering/sdr-shark)

Software-defined radio analysis and visualization platform for spectrum exploration, RF event generation, signal-processing experimentation, and integration with broader sensing workflows.

### [RF Sentinel](https://github.com/rtg-engineering/rf-sentinel)

Passive multi-protocol RF sensing platform focused on normalized observations, entity tracking, signal history, topology, Pattern-of-Life analytics, and integration with shared operator workflows. The public repository is a hardware-free demonstration; live collection, the SDK and production use are licensed. [Product page](https://rtgspectrum.com/rf-sentinel/) · [Editions](https://rtgspectrum.com/rf-sentinel/#evaluation)

## Commercial Products and Services

| | |
|---|---|
| [RF Sentinel](https://rtgspectrum.com/rf-sentinel/) | Licensed passive RF monitoring with evidence-backed investigations |
| [RF Sentinel SDK](https://rtgspectrum.com/rf-sentinel/sdk/) | Read-only API clients for C, C++, Python and Rust, by evaluation agreement |
| [RF Sentinel Command](https://rtgspectrum.com/rf-sentinel/#command) | Coordinated monitoring across sensor stations (commercial development) |
| [Secure boot for embedded Linux](https://www.rtgllc.io/secure-boot-embedded-linux/) | Chain of trust from fused keys to signed OTA updates |
| [A/B updates with rollback](https://www.rtgllc.io/ab-updates-embedded-linux/) | Dual-slot embedded Linux updates that recover on their own |
| [Embedded Linux engineering](https://www.rtgllc.io/embedded-linux-engineering/) | BSPs, bring-up, device integration and production transition |

## Broader Platform

RTG Engineering software is designed around a common engineering pattern:

```text
Sensors and Collectors
        ↓
Normalized Observations
        ↓
Entities / Tracks / Relationships
        ↓
Temporal + Geospatial Context
        ↓
Pattern of Life / Fusion / Uncertainty
        ↓
Operator Analysis and Evidence
```

Additional platform capabilities include wireless survey tooling, cellular survey workflows, shared trace analysis, geospatial RF analytics, simulation and replay, and mission-oriented passive sensing.

Some components are maintained privately while public repositories provide reproducible technical proof and integration examples.

## Engineering Principles

We favor:

* measurable behavior over marketing claims
* deterministic replay and repeatable tests
* explicit uncertainty and confidence
* modular interfaces
* source-aware evidence
* edge-first processing where appropriate
* graceful degradation
* clear separation between demonstrated capability and future roadmap

## Applications

The underlying platform can support work across:

* RF and wireless engineering
* sensor integration
* cellular and Wi-Fi drive testing
* spectrum awareness
* geospatial RF analysis
* industrial and critical-infrastructure monitoring
* distributed sensing
* defense and mission systems
* passive C-UAS sensing and fusion research
* prototype-to-field transition

## Learn More

**RTG Spectrum** (RF products): https://rtgspectrum.com/ · [contact](https://rtgspectrum.com/contact/?source=github-org)

**RTG LLC** (engineering services): https://www.rtgllc.io/ · [contact](https://www.rtgllc.io/contact/?source=github-org)

Public repositories are intended to demonstrate selected technical capabilities. Additional customer-specific, prototype, and commercial development may be maintained privately.
