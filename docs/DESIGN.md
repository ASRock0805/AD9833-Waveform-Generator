# Design Document — AD9833-Waveform-Generator

## 1. Purpose and Scope

The sketch configures an AD9833 DDS device over SPI to output a
selected waveform. Configuration is static: register words are written
once during initialization.

## 2. Hardware Topology

```mermaid
flowchart LR
  MCU["Arduino MCU"] -->|"SPI (MOSI/SCK/CS)"| DDS["AD9833 DDS"]
  DDS --> Out["Analog waveform output"]
  MCU --> Serial["Serial debug"]
```

## 3. SPI Register Write Sequence

```mermaid
sequenceDiagram
  participant M as "Arduino MCU"
  participant D as "AD9833"
  M->>D: "0x2100 reset + DB28"
  M->>D: "0x50C7 FREQ0 LSB (4295)"
  M->>D: "0x4000 FREQ0 MSB (0)"
  M->>D: "0xC000 PHASE0 (0)"
  M->>D: "0x2000 exit reset, sine output"
```

The frequency tuning word written by the sketch is
$FTW = 4295$ (14-bit LSB field `0x50C7`, MSB field zero). Output
frequency follows the DDS relation

$$f_{out} = \frac{FTW}{2^{28}} \cdot f_{MCLK}$$

where $f_{MCLK}$ is `[Not specified in source; verify against physical hardware]`.

## 4. Data Structures

Compile-time constants only: waveform control words and the register
write sequence in `WriteAD9833`.

## 5. Boundary Conditions and Known Limitations

- Frequency and phase are fixed at compile time; no runtime tuning
  interface is implemented.
- SPI clock rate and chip-select assignment are
  `[Not specified in source; verify against physical hardware]`.
