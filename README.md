# SecureNode — FPGA-Based Fault Injector (FIJ)

![VHDL](https://img.shields.io/badge/Language-VHDL-blue)
![FPGA](https://img.shields.io/badge/FPGA-Zynq--7000-orange)
![Board](https://img.shields.io/badge/Board-ZedBoard-purple)
![AXI](https://img.shields.io/badge/Interface-AXI4-blueviolet)
![Vivado](https://img.shields.io/badge/Vivado-2023.2-red)
![Validation](https://img.shields.io/badge/Functional%20Validation-PASSED-brightgreen)

## Project Overview

SecureNode is a collaborative engineering project dedicated to the design and implementation of a secure FPGA-based IoT System-on-Chip (SoC).

This repository presents the **Fault Injector (FIJ)**, a configurable hardware IP designed to introduce controlled faults into data streams and evaluate the robustness of downstream security and data integrity mechanisms.

The module is implemented in VHDL, integrated into a Zynq-7000 architecture, and functionally validated on a physical ZedBoard through automated hardware tests.

## Key Features

- Six configurable fault injection modes.
- Deterministic and pseudo-random fault targeting.
- LFSR-based pseudo-random generation.
- Frame, word, and bit-level targeting.
- Configurable injection repetition.
- Protected arming mechanism.
- AXI4-Lite register-based configuration.
- AXI4-Stream data transmission.
- Optimized sequential RTL architecture.
- Injection counters and event monitoring.
- Automated DMA-based hardware validation.

## System Architecture

The FIJ is integrated between the Stream Controller (STREAMCTL) and the Frame Firewall (FILT) within the SecureNode processing chain.

```mermaid
flowchart TD
    A[Traffic Generator / SPI / DMA] --> B[STREAMCTL]
    B --> C[Fault Injector - FIJ]
    C --> D[Frame Firewall - FILT]
    D --> E[Anomaly Detection - ANOM]
    E --> F[RLE Compression]
    F --> G[DMA / DDR Memory]
    H[ARM Cortex-A9] -->|AXI4-Lite Configuration| C
    C -->|Status and Events| H
    style C fill:#2563eb,color:#ffffff,stroke:#1e40af
```

The FIJ intentionally introduces faults into selected frames, providing controlled scenarios for evaluating downstream fault detection and data integrity mechanisms.

## Hardware Specifications

| Parameter | Specification |
|---|---|
| Development board | ZedBoard |
| SoC | Xilinx Zynq-7000 |
| Processor | ARM Cortex-A9 |
| Target clock frequency | 100 MHz |
| Hardware description language | VHDL |
| Control interface | AXI4-Lite |
| Data interface | AXI4-Stream |
| Data width | 32 bits |
| IP slot | 10 |
| Base address | `0x43C90000` |
| IP identifier | `0x54500A01` |
| Frame format | Technopont Frame (TPF) |

## TPF Frame Structure

SecureNode modules exchange data using the **Technopont Frame (TPF)** format, a common frame structure based on 32-bit words.

| Word index | Field | Description |
|---|---|---|
| 0 | MAGIC / TYPE / LENGTH | Frame identification, data category, and payload length |
| 1 | SRC / FLAGS / SEQ | Source identifier, flags, and sequence number |
| 2 to N+1 | PAYLOAD | Application data |
| N+2 | CHECKSUM | XOR-based integrity verification |

### Frame Characteristics

- MAGIC signature: `0xA5`.
- Payload length: 1 to 256 words.
- Total frame length: N + 3 words.
- Maximum valid frame size: 259 words.
- TLAST identifies the final word of the frame.

### Supported Data Types

| TYPE | Description |
|---|---|
| `0x01` | Sensor samples |
| `0x02` | Generic data |
| `0x03` | Test data |

## Fault Injection Modes

The FIJ supports six configurable fault injection mechanisms.

| Mode | Name | Description |
|---|---|---|
| 0 | NONE | Transparent frame transmission |
| 1 | BITFLIP | Inverts a selected bit within a word |
| 2 | DROP | Removes a selected word |
| 3 | DUP | Duplicates a selected word |
| 4 | DELAY | Introduces a configurable transmission delay |
| 5 | MAGIC | Corrupts the frame identification signature |
| 6 | TRUNCATE | Terminates the frame prematurely |

The FIJ intentionally preserves the original checksum and length fields rather than recalculating them to conceal injected faults.

## RTL Architecture

The FIJ implements a buffered store-and-forward architecture with sequential frame processing and configurable fault targeting.

The hardware architecture consists of several functional blocks:

- Frame reception and buffering.
- Incoming frame integrity verification.
- Protected arming and configuration management.
- Frame selection and injection scheduling.
- LFSR-based pseudo-random generation.
- Sequential modulo computation.
- Fault injection engine.
- Registered AXI4-Stream output control.
- Injection counters and event generation.

```mermaid
flowchart TD
    A[AXI4-Stream Input] --> B[Frame Reception and Buffer]
    B --> C[Frame Integrity Verification]
    C --> D[Frame Selection]
    E[AXI4-Lite Register Bank] --> F[Protected Arming Logic]
    F --> D
    E --> G[Target Configuration]
    H[LFSR Generator] --> I[Sequential Modulo Computation]
    I --> J[Target Selection]
    G --> J
    D --> J
    J --> K[Fault Injection Engine]
    K --> L[Registered Output Control]
    L --> M[AXI4-Stream Output]
    L --> N[Injection Counters and Events]
    style K fill:#2563eb,color:#ffffff,stroke:#1e40af
    style I fill:#7c3aed,color:#ffffff
    style F fill:#0f766e,color:#ffffff
```

### RTL Optimization

The hardware implementation incorporates:

- Sequential modulo computation for pseudo-random target selection.
- Intermediate registers for combinational path optimization.
- Sequential processing of complex arithmetic operations.
- Frame buffering and controlled data transmission.
- Registered output signals and backpressure management.

The design targets a 100 MHz operating frequency on the Zynq-7000 platform.

### AXI4-Stream Communication

The architecture implements standard AXI4-Stream handshake management:

- Data transfers occur when TVALID and TREADY are simultaneously asserted.
- TDATA and TLAST remain stable during backpressure.
- TVALID generation is independent of TREADY.
- Controlled data transmission prevents unintended word loss or duplication.

## Fault Targeting Strategies

### Deterministic Targeting

When `RANDOM = 0`, injection parameters are explicitly configured through the register interface:

- Target frame.
- Target word.
- Target bit or delay.
- Injection repetition interval.

This strategy enables controlled and repeatable fault injection scenarios.

### Pseudo-Random Targeting

When `RANDOM = 1`, an LFSR-based generator provides pseudo-random fault targeting.

Sequential modulo computation adapts generated target indices to the frame size.

Using identical seeds, configurations, and input sequences enables reproducible injection scenarios.

## Register Map

The FIJ is controlled through an AXI4-Lite memory-mapped register interface.

| Offset | Register | Function |
|---|---|---|
| `0x00` | CONTROL | Module control and arming |
| `0x04` | STATUS | Hardware status |
| `0x08` | IRQ_ACK | Interrupt acknowledgment |
| `0x0C` | ID | IP identification |
| `0x10` | SCRATCH | Register access verification |
| `0x20` | FAULT_MODE | Fault mode selection |
| `0x24` | TGT_FRAME | Target frame index |
| `0x28` | TGT_WORD | Target word index |
| `0x2C` | TGT_BIT_DLY | Target bit or delay |
| `0x30` | REPEAT | Injection repetition |
| `0x34` | SEED | Pseudo-random generator seed |
| `0x38` | INJ_CNT | Injection counter |
| `0x3C` | LAST_INJ | Last injection information |
| `0x40` | ARM_KEY | Protected arming key |

## Protected Arming Mechanism

The FIJ integrates a protected activation mechanism to prevent unintended fault injection.

The arming sequence consists of:

1. Clearing the ARM control bit.
2. Configuring the fault mode and targeting parameters.
3. Writing the authorization key `0xFA17C0DE`.
4. Setting the ARM control bit.
5. Verifying the ARMED hardware status.

```mermaid
flowchart TD
    A[Configure FIJ] --> B[Write Authorization Key]
    B --> C[Set ARM Bit]
    C --> D{Valid Arming Sequence?}
    D -->|Yes| E[FIJ Armed]
    D -->|No| F[FIJ Remains Disarmed]
    E --> G[Fault Injection Enabled]
    F --> H[Transparent Transmission]
    style E fill:#16a34a,color:#ffffff
    style F fill:#dc2626,color:#ffffff
```

Configuration registers are protected against modification while the module is armed.

Fault injection can be disabled through disarming, reset, or bypass control. The arming key prevents accidental activation and is not intended as cryptographic authentication.

## Hardware Validation

The FIJ was functionally validated on a physical ZedBoard using an automated embedded C test application running on the ARM Cortex-A9.

The validation application generates TPF frames, configures the FIJ, transfers data through the DMA, and compares the received frames against expected results.

### Validation Architecture

```mermaid
flowchart TD
    A[Embedded C Test Application] --> B[DDR Transmission Buffer]
    B --> C[DMA MM2S]
    C --> D[STREAMCTL]
    D --> E[FIJ Hardware IP]
    E --> F[Downstream Processing Chain]
    F --> G[DMA S2MM]
    G --> H[DDR Reception Buffer]
    H --> I[Expected vs Received Data Comparison]
    I --> J[UART Communication]
    J --> K[PuTTY - PASS / FAIL Report]
    style E fill:#2563eb,color:#ffffff
    style K fill:#16a34a,color:#ffffff
```

### Functional Test Results

| Test category | Result |
|---|---|
| IP identification | PASS |
| AXI4-Lite register access | PASS |
| Register reset values | PASS |
| Configuration management | PASS |
| Invalid parameter rejection | PASS |
| Protected arming | PASS |
| Configuration locking | PASS |
| DMA communication | PASS |
| Transparent transmission | PASS |
| Frame targeting | PASS |
| Repeated injection | PASS |
| Pseudo-random reproducibility check | PASS |
| Injection counters | PASS |
| Software reset | PASS |
| Interrupt acknowledgment | PASS |
| Malformed frame handling | PASS |

### Fault Injection Validation

| Fault mode | Hardware observation | Result |
|---|---|---|
| BITFLIP | Bit 5 of word 3 inverted | PASS |
| DROP | 10 words received instead of 11 | PASS |
| DUP | 12 words received instead of 11 | PASS |
| DELAY | Data integrity preserved with a configured delay of 25 cycles | PASS |
| MAGIC | Frame identification byte corrupted | PASS |
| TRUNCATE | Frame terminated after 6 words | PASS |

### Hardware Test Report

```text
TST,FIJ,transparent,PASS,trame intacte desarme
TST,FIJ,bitflip_data,PASS,bit 5 du mot 3 inverse
TST,FIJ,drop_data,PASS,mot 4 supprime, 10 mots recus
TST,FIJ,dup_data,PASS,mot 4 duplique, 12 mots recus
TST,FIJ,delay_data,PASS,donnees identiques malgre D=25
TST,FIJ,magic_data,PASS,octet MAGIC corrompu, reste intact
TST,FIJ,truncate_data,PASS,TLAST anticipe sur mot 5, 6 mots recus
TST,FIJ,random_repro,PASS,meme graine donne meme injection

TST,FIJ,bilan,PASS,tous les tests passent
INF,fin du test FIJ
```

### Validation Summary

| Indicator | Result |
|---|---|
| Automated test blocks executed | 24 |
| Fault injection modes validated | 6/6 |
| Reported test failures | 0 |
| Functional hardware validation | PASSED |
| Hardware platform | Physical ZedBoard |

The results demonstrate successful functional validation of all executed hardware scenarios. Full timing closure and precise latency measurements are outside the scope of these functional results.

## Tools and Technologies

| Category | Technologies |
|---|---|
| Hardware description | VHDL |
| Digital design | RTL, FSM, LFSR |
| FPGA development | AMD Xilinx Vivado 2023.2 |
| Embedded development | Vitis, ARM GCC, C |
| Hardware architecture | Zynq-7000, ARM Cortex-A9 |
| Communication interfaces | AXI4-Lite, AXI4-Stream, UART |
| Data transfer | AXI DMA |
| Hardware debugging | XSCT, JTAG |
| Validation platform | ZedBoard |
| Serial terminal | PuTTY |
| Version control | Git, GitLab, GitHub |

## My Contributions

As a member of Team 10, my responsibilities focused on RTL development, hardware optimization, system integration, and functional validation.

- Design and implementation of the FIJ hardware IP in VHDL.
- Development of the frame reception, buffering, and transmission architecture.
- Implementation of six configurable fault injection mechanisms.
- Development of deterministic and pseudo-random targeting logic.
- Integration of AXI4-Lite registers and AXI4-Stream interfaces.
- Implementation of protected arming and configuration management.
- RTL architecture optimization through sequential arithmetic and intermediate registers.
- FPGA synthesis, implementation, and bitstream generation.
- Hardware integration and debugging on ZedBoard.
- Execution and analysis of automated DMA-based hardware tests.
- Functional validation of the implemented fault injection mechanisms.

## Academic Context

**Institution:** École Nationale Supérieure d'Ingénieurs de Tunis (ENSIT)

**Project:** SecureNode — Secure IoT System-on-Chip

**Team:** 10 — Fault Injector (FIJ)

**Contributor:** Asma Daoud

This repository highlights my RTL development, hardware optimization, system integration, and hardware validation contributions within the collaborative SecureNode engineering project.
