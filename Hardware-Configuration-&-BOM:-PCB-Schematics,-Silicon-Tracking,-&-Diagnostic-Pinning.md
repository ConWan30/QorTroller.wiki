### Hardware Configuration & BOM: PCB Schematics, Silicon Tracking, & Diagnostic Pinning

This document serves as the implementation specification for the upcoming **Physical Prototype Phase (M3–M10)** of the QorTroller architecture. It outlines the core physical component mapping, routing design rules, and diagnostic pin allocations required to transition our verified testnet software standard into solid silicon.

---

## 1. Physical Component Manifest (Proposed Bill of Materials)

To enforce verifiable human agency at the absolute physical edge, the hardware assembly completely bypasses stock, un-attested controller chipsets. The core structural components are organized into dedicated compute, security, and sensing blocks:

| Component ID | Generic Nomenclature | Technical Selection | Subsystem Purpose | Implementation Status |
| :--- | :--- | :--- | :--- | :--- |
| **U1** | System Microcontroller | STM32H7 / ESP32-S3 | High-frequency 1000 Hz HID polling, multi-sensor fusion processing, local TinyML footprint tracking. | **Roadmap Target** (Pending Halo Capital) |
| **U2** | Cryptographic Secure Element | **ATECC608A** | Localized hardware-rooted ECDSA-P256 signing of the 228-byte PoAC block. Storage of private factory-provisioned device identity keys. | **Roadmap Target** (Pending Halo Capital) |
| **U3** | 6-Axis Inertial Measurement Unit | Bosch **BMI088** | Captures ultra-fine high-frequency acceleration vectors to validate mechanical button/trigger displacement forces against L2 gravity invariants. | **Roadmap Target** (Pending Halo Capital) |
| **U4** | Input Magnetometer Array | Hall-Effect Sensors | Tracks absolute position vectors for the thumbsticks and trigger throw mechanics, preventing optical sensor drift or analog wear patterns. | **Roadmap Target** (Pending Halo Capital) |

---

## 2. Silicon-Rooted Attestation & Key Isolation (The U2 Boundary)

A key innovation of the physical V.A.P.I. standard is the hardware separation between the primary compute engine (**U1**) and the cryptographic core (**U2**).

+---------------------------------------------+
|               QorTroller PCB                |
|                                             |
|  +--------------------+                     |
|  |     Primary MCU    |                     |
|  |       (U1)         |                     |
|  +--------------------+                     |
|            |                                |
|            | Inter-Chip Bus                 |
|            | (Strict I2C Shielded, 400kHz)  |
|            v                                |
|  +--------------------+                     |
|  |   Secure Element   |                     |
|  |     ATECC608A      |                     |
|  |       (U2)         |                     |
|  +--------------------+                     |
+---------------------------------------------+

### The I2C Attack Protection Protocol
To prevent inline bus snooping or physical side-channel injection over the inter-chip communication traces running between U1 and U2, the hardware specification enforces the following constraints:
1. **Physical Trace Isolation:** The I2C clock (`SCL`) and data (`SDA`) routing channels are buried deep inside the internal layers of a 4-layer PCB, completely shielded above and below by contiguous solid copper ground planes (GND).
2. **Encrypted Inter-Chip Session Keys:** At factory provisioning, a unique symmetric ephemeral transport secret is generated inside the ATECC608A chip. Every PoAC telemetry summary sent from U1 to U2 for signing is encrypted prior to bus transmission, ensuring raw biometric primitives are never exposed on exposed physical copper paths.

---

## 3. Reference Diagnostic Pin Mapping Matrix

During the early prototyping stages, specific structural testing pins are mapped out on exposed pads to allow for deep oscillographic debugging and continuous hardware-in-the-loop (HIL) automated checking.

+-----------------------+
              |      Primary MCU      |
              |         (U1)          |
              +-----------------------+
                |    |    |    |    |
+---------------+    |    |    |    +---------------+
| PB10               |    |    |               PA13 |
v                    v    v    v                    v
[I2C1_SCL]            PC10  PC11  PC12              [SYS_SWDIO]
|     |     |
v     v     v
[SPI3_SCK][SPI3_MISO][SPI3_MOSI]

| Pin Number (MCU) | Native Bus Assignment | Logic Configuration | Bound Firmware Subsystem | Target Validation State |
| :--- | :--- | :--- | :--- | :--- |
| `PB10` | I2C1_SCL | Pull-Up (4.7 kΩ) | Crypto Handshake Engine | Coordinates the hardware clock interface directly to the ATECC608A Secure Element. |
| `PB11` | I2C1_SDA | Open-Drain | Crypto Handshake Engine | Bi-directional data pipeline delivering 164-byte payload bodies for signature execution. |
| `PC10` | SPI3_SCK | Push-Pull | High-Speed IMU Data | Synchronizes high-frequency polling telemetry from the Bosch BMI088 array. |
| `PC11` | SPI3_MISO | Input / High-Z | High-Speed IMU Data | Primary ingress path for 1000+ Hz mechanical acceleration data. |
| `PC12` | SPI3_MOSI | Output | High-Speed IMU Data | Configuration interface commands targeting local sensor invariant adjustments. |
| `PA13` | SYS_SWDIO | Internal Pull-Up | Debug / Flash Control | Direct serial wire diagnostic trace utilized for automated firmware validation uploads. |

---

## 4. Current Hardware Implementation Baseline

### 🧪 Live Software Reference Emulation
Because physical silicon prototyping requires significant capitalization, all cryptographic hardware execution loops are currently routed through an explicit reference simulation layer in software. The `SecureElementBackend` interface class inside our repository **intentionally triggers a `NotImplementedError`** on compile execution. This design standard guarantees that our testnet infrastructure remains 100% honest—declaring zero "phantom proofs" until real physical copper is manufactured.

### 🔮 Proposed Integration Path (The IoTeX Halo Grant Lifecycle)
Upon the successful closing and funding of the pending **IoTeX Halo Project Grant selection window**, this blueprint will act as the source of truth for our physical assembly line. The resulting hardware prototypes will natively embed **IoTeX ioID decentralized hardware identity frames** right into the secure element logic, generating cryptographically pure data streams that link directly to **W3bstream off-chain zero-knowledge engines** on the network edge.