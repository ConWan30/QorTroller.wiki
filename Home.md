# Welcome to the QorTroller Technical Wiki

QorTroller is a multi-layer cryptographic architecture designed to secure the **Action boundary** of the Partially Observable Markov Decision Process (POMDP) loop. It functions as the foundational reference implementation for **V.A.P.I. (Verifiable Autonomous Physical Intelligence)**.

The system's goal is to establish an absolute provenance layer for verified human physical traces. This provides tournament-grade competitive integrity without relying on invasive kernel-level desktop surveillance, while simultaneously supplying structured, privacy-sanitized human telemetry to Spatial AI and Physical-AI simulation pipelines.

---

## 🔬 Production Layer: Live & Verifiable Software Foundation
The core software infrastructure of QorTroller is not conceptual; it is fully compiled, actively deployed, and reviewer-auditable on the **IoTeX Testnet (Chain ID: 4690)**. 

### 1. On-Chain Ledger & State Control
* **Smart Contract Matrix:** Deployed across `[N_CONTRACTS]` live, non-superseded smart contracts coordinating device registries, player consent manifests, and invariant validation tracking.
* **Continuous Integration Bounds:** `[N_INVARIANTS]` strict protocol invariants systematically enforced via continuous integration hooks (`scripts/vapi_invariant_gate.py`) to police incoming telemetry state boundaries at 1000+ Hz.
* **Automated Diagnostics:** End-to-end multi-chain and bridge operations are fully validated via an active suite of **4,330+ automated bridge tests**.

### 2. Empirical Verification Benchmarks
The live repository features third-party reproducible dataset benchmarks verifying true human-to-device tracking:
* **Biometric Trace Separation:** Achieved a stable inter-player biometric separation ratio of **1.199 at $N=37$**, with all individual player-pairs executing strictly above the 1.0 tournament validation threshold.
* **Session Integrity:** Validated continuously via a completed 100-session Grind-Integrity Chain (`GIC_100`).
* **On-Chain Footprint:** Features a real, verified device footprint mapped directly to the testnet registry.

---

## 🏗️ Hardware Phase: Proposed Roadmap (Pending Halo Grant Support)
The system cleanly segregates this stabilized software foundation from the unbuilt physical hardware layer. The upcoming development cycle focuses on transitioning our validated software primitives directly into a dedicated physical controller.

[ PHYSICAL EDGE ]                           [ DECENTRALIZED INFRASTRUCTURE ]
+-----------------------------------+                 +----------------------------------+
|  Human User -> Physical Inputs   |                 |                                  |
|                 |                 |                 |     IoTeX Testnet (Chain 4690)   |
|    9-Layer PITL Stack (L0-L5)     |  Signed Receipt |   +--------------------------+   |
|                 |                 | --------------> |   | Registry & Governance    |   |
|       On-Device TinyML            |     (PoAC)      |   | [N_CONTRACTS] Deployed   |   |
|                 |                 |                 |   +--------------------------+   |
|  ATECC608A Silicon Attestation   |                 |                 ^                |
+-----------------------------------+                 +-----------------|----------------+
| Computes ZK Proofs
+-----------------|----------------+
|   W3bstream Off-Chain Engine     |
|   (VHR Groth16 Verification)     |
+----------------------------------+

### 1. Physical Input Trust Layers (PITL) Separation
Telemetry processing is split into active testnet systems and hardware roadmap objectives:
* **Layers L0–L5 (Live Software Primitives):** High-frequency Raw HID polling (L0), IMU gravity discrepancy filtering (L2), local TinyML behavioral classification (L3), Mahalanobis biometric fingerprint loops (L4), and temporal rhythm analysis (L5). (**Operational / Reviewer-Auditable in Repo**)
* **Layers L6–L8 (Hardware Roadmap Primitives):** Integration of active haptic response challenges (L6), physical Galvanic Skin Response (GSR) surface electrodes (L7), and secure Bluetooth transport constraints (L8). (**Designed / Proposed Hardware Phase**)

### 2. Bridging to Real Silicon (The Grant Objective)
Currently, the firmware layer interacts with an abstract software interface (`SecureElementBackend`) which **intentionally throws a `NotImplementedError`**. This prevents the generation of software-spoofed "phantom proofs."

With the hopeful acquisition of the IoTeX Halo Grant, we will systematically replace this mock backend with custom physical hardware targets:
* **M3 Target:** Custom PCB layout routing the primary MCU and a physical **ATECC608A Secure Element** emitting genuine silicon-attested signatures to the IoTeX Testnet using **ioID** for device identity.
* **M7 Target:** 3D-printed ergonomic enclosure shell implementation, wireless communication paths, on-device TinyML weights tuning, and initialization of the World-Model Provenance (WMP) telemetry lane.
* **M10 Target:** Complete fabrication run of a specialized validation batch (5–10 operational units) coupled with an independent third-party firmware and hardware root-of-trust security audit report.

---

## 📖 Wiki Navigation Index
* **[V.A.P.I. Architectural Framework](./docs/architecture)** — POMDP mathematical alignment and trust boundary proofs.
* **[Smart Contract Manifest](./docs/contracts)** — Functional ledger architecture registry and variable parameters.
* **[Hardware Configuration & BOM](./docs/hardware)** — PCB schematics, silicon tracking, and diagnostic pinning.

***
💡 *For real-time code updates, automated test configurations, and active pull requests, return to the main [QorTroller Repository](https://github.com/ConWan30/QorTroller).*