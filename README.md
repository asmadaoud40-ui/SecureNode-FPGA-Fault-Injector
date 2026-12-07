# SecureNode — FPGA-Based Fault Injector (FIJ)

![VHDL](https://img.shields.io/badge/Language-VHDL-blue)
![FPGA](https://img.shields.io/badge/FPGA-Zynq--7000-orange)
![Board](https://img.shields.io/badge/Board-ZedBoard-purple)
![Vivado](https://img.shields.io/badge/Vivado-2023.2-red)
![Validation](https://img.shields.io/badge/Functional%20Validation-PASSED-brightgreen)

## Project Overview

SecureNode is an academic collaborative project focused on the design and validation of a secure FPGA-based IoT System-on-Chip (SoC).

This repository highlights the development of the **Fault Injector (FIJ)**, a configurable hardware IP designed to introduce controlled faults into data streams and evaluate the robustness of downstream security and data integrity mechanisms.

The module was implemented in VHDL, integrated into the SecureNode architecture, and functionally validated on a ZedBoard featuring a Xilinx Zynq-7000 SoC.

## Key Features

- Configurable hardware fault injection.
- Six fault injection modes.
- AXI4-Lite register-based configuration.
- AXI4-Stream data transmission.
- Deterministic and pseudo-random fault targeting.
- LFSR-based pseudo-random generation.
- Protected arming mechanism.
- Frame and word-level targeting.
- Configurable injection repetition.
- Injection counters and event monitoring.
- Hardware and software reset management.
- Automated hardware validation using DMA.

## System Architecture

The FIJ module is integrated between the stream controller and the frame firewall.

```text
               ARM Cortex-A9
                     |
                 AXI4-Lite
                     |
                     v
              FIJ Configuration

TGEN / SPI / DMA
        |
        v
    STREAMCTL
        |
        v
 +------------------+
 |  Fault Injector  |
 |    FIJ - IP 10   |
 +------------------+
        |
        v
       FILT
        |
        v
    ANOM / RLE
        |
        v
     DMA / DDR
```

The FIJ intentionally modifies selected frames, allowing downstream modules to evaluate data integrity and fault detection mechanisms.

## Hardware Specifications

| Parameter | Specification |
|---|---|
| Development board | ZedBoard |
| SoC | Xilinx Zynq-7000 |
| Processor | ARM Cortex-A9 |
| Target clock frequency | 100 MHz |
| RTL language | VHDL |
| Control interface | AXI4-Lite |
| Data interface | AXI4-Stream |
| Data width | 32 bits |
| IP slot | 10 |
| Base address | `0x43C90000` |
| IP identifier | `0x54500A01` |
| Frame format | Technopont Frame (TPF) |

## TPF Frame Structure

Data is exchanged using the Technopont Frame (TPF) format, consisting of 32-bit words.

| Word index | Field | Description |
|---|---|---|
| 0 | MAGIC / TYPE / LENGTH | Frame identification and payload length |
| 1 | SRC / FLAGS / SEQ | Source identifier, flags and sequence number |
| 2 to N+1 | PAYLOAD | Application data |
| N+2 | CHECKSUM | XOR-based integrity verification |

- Valid MAGIC value: `0xA5`.
- Payload length: 1 to 256 words.
- Maximum frame size: 259 words.
- TLAST identifies the final word of the frame.

## Fault Injection Modes

| Mode | Name | Description |
|---|---|---|
| 0 | NONE | Transparent transmission |
| 1 | BITFLIP | Inverts a selected bit |
| 2 | DROP | Removes a selected word |
| 3 | DUP | Duplicates a selected word |
| 4 | DELAY | Introduces a configurable transmission delay |
| 5 | MAGIC | Corrupts the frame identification field |
| 6 | TRUNCATE | Terminates a frame prematurely |

The original checksum is intentionally not recalculated after corruption, allowing downstream integrity mechanisms to detect injected faults.

## RTL Design

The FIJ implements a store-and-forward architecture based on a finite state machine with two principal states:

- **CAPTURE:** Receives and stores incoming frame words.
- **SEND_FRAME:** Transmits the frame while applying the configured fault when the injection conditions are satisfied.

```mermaid
stateDiagram-v2
    [*] --> CAPTURE
    CAPTURE --> CAPTURE: Receive words
    CAPTURE --> SEND_FRAME: TLAST accepted
    SEND_FRAME --> SEND_FRAME: Transmit / Inject
    SEND_FRAME --> CAPTURE: Transmission completed
```

The design handles AXI4-Stream handshaking and backpressure to prevent unintended data loss or duplication.

## Register Map

| Offset | Register | Function |
|---|---|---|
| `0x00` | CONTROL | Module control and arming |
| `0x04` | STATUS | Current hardware status |
| `0x08` | IRQ_ACK | Interrupt acknowledgment |
| `0x0C` | ID | IP identification |
| `0x10` | SCRATCH | Register access verification |
| `0x20` | FAULT_MODE | Fault selection |
| `0x24` | TGT_FRAME | Target frame |
| `0x28` | TGT_WORD | Target word |
| `0x2C` | TGT_BIT_DLY | Target bit or delay |
| `0x30` | REPEAT | Injection repetition |
| `0x34` | SEED | Pseudo-random generator seed |
| `0x38` | INJ_CNT | Injection counter |
| `0x3C` | LAST_INJ | Last injection information |
| `0x40` | ARM_KEY | Protected arming key |

## Protected Arming Mechanism

To prevent unintended fault injection, the FIJ requires a controlled activation sequence:

1. Clear the ARM control bit.
2. Configure the fault mode and targeting parameters.
3. Write the authorization key `0xFA17C0DE`.
4. Set the ARM control bit.
5. Verify the ARMED status bit.

Configuration registers are protected against modification while the module is armed.

Fault injection can be disabled through disarming, reset, or bypass control.

## Timing Optimization

An initial implementation revealed a critical timing path associated with a variable modulo operation.

The RTL was optimized using sequential modulo computation and intermediate registers to reduce combinational complexity.

| Metric | Initial implementation | Optimized implementation |
|---|---:|---:|
| Worst Negative Slack | -15.300 ns | -3.141 ns |
| Timing violation reduction | — | 79.5% |

**WNS improvement: 12.159 ns.**

The optimization significantly reduced the timing violation while preserving the tested functional behavior.

Full timing closure at the target frequency of 100 MHz remains an optimization objective.

## Hardware Validation

The FIJ was functionally validated on a physical ZedBoard using an automated embedded C test application running on the ARM Cortex-A9.

The validation workflow included:

1. FPGA synthesis and implementation using Vivado.
2. Bitstream generation and FPGA programming.
3. Hardware register verification using XSCT.
4. Embedded C application compilation using ARM GCC.
5. ELF deployment to the Cortex-A9.
6. DMA-based frame transmission and reception.
7. Comparison of received data against expected results.
8. UART test reporting through PuTTY.

### Hardware Test Results

| Test | Result |
|---|---|
| IP identification | PASS |
| AXI4-Lite register access | PASS |
| Register configuration | PASS |
| Protected arming | PASS |
| Configuration locking | PASS |
| DMA communication | PASS |
| Transparent transmission | PASS |
| BITFLIP | PASS |
| DROP | PASS |
| DUP | PASS |
| DELAY — data integrity and injection count | PASS |
| MAGIC corruption | PASS |
| TRUNCATE | PASS |
| Frame targeting | PASS |
| Repeated injection | PASS |
| Pseudo-random reproducibility check | PASS |
| Injection counters | PASS |
| Software reset | PASS |
| Interrupt acknowledgment | PASS |
| Malformed frame handling | PASS |

### Final Hardware Test Report

```text
TST,FIJ,bitflip_data,PASS,bit 5 du mot 3 inverse
TST,FIJ,drop_data,PASS,mot 4 supprime, 10 mots recus
TST,FIJ,dup_data,PASS,mot 4 duplique, 12 mots recus
TST,FIJ,delay_data,PASS,donnees identiques malgre D=25
TST,FIJ,magic_data,PASS,octet MAGIC corrompu, reste intact
TST,FIJ,truncate_data,PASS,TLAST anticipe sur mot 5, 6 mots recus

TST,FIJ,bilan,PASS,tous les tests passent
INF,fin du test FIJ
```

**Results:**

- 24 automated test blocks executed.
- All six fault injection modes functionally validated.
- Zero failures reported by the embedded test application.

These results demonstrate successful functional validation for the executed hardware scenarios, rather than exhaustive verification or full timing closure.

## My Contributions

- Design and implementation of the FIJ hardware IP in VHDL.
- Development of the frame reception and transmission state machine.
- Implementation of configurable fault injection mechanisms.
- AXI4-Lite register integration and AXI4-Stream data handling.
- RTL debugging and timing analysis.
- Sequential modulo optimization and intermediate register integration.
- Vivado synthesis, implementation and bitstream generation.
- Hardware integration and debugging on ZedBoard.
- Execution and analysis of automated embedded hardware tests.

## Tools and Technologies

| Category | Technologies |
|---|---|
| Hardware design | VHDL, RTL, FSM |
| FPGA development | AMD Xilinx Vivado 2023.2 |
| Embedded development | Vitis, ARM GCC, C |
| Communication | AXI4-Lite, AXI4-Stream, UART |
| Hardware debugging | XSCT, JTAG, PuTTY |
| Hardware platform | ZedBoard, Zynq-7000 |
| Version control | Git, GitLab, GitHub |

## Engineering Skills

This project provided practical experience in:

- FPGA-based digital system design.
- Hardware/software co-design.
- SoC integration.
- Fault injection and system robustness.
- Register-level hardware debugging.
- Timing analysis and RTL optimization.
- Embedded system validation.
- Engineering requirements and interface compliance.

## Academic Context

Developed as part of the SecureNode collaborative engineering project at the École Nationale Supérieure d'Ingénieurs de Tunis (ENSIT).

**Team:** 10 — Fault Injector (FIJ)

**Contributor:** Asma Daoud

This repository focuses on my RTL development, hardware integration and validation contributions within the collaborative project.
