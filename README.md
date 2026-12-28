# FPGA & Digital IC Engineering Portfolio

A portfolio of five original, synthesizable, end-to-end verified RTL and FPGA engineering projects demonstrating **RTL design**, **computer architecture**, **AI hardware acceleration**, **fixed-point DSP**, **AMBA AXI & serial protocols**, **clock domain crossing (CDC)**, **cocotb/SymbiYosys formal verification**, and **measured FPGA synthesis & static timing closure**.

> **Engineering Integrity Statement:** Every simulation check count, CPI metric, SNR gain, resource utilization figure (LEs, FFs, DSPs, BRAM), and `Fmax`/slack number reported across this portfolio was **directly measured** using Icarus Verilog, Verilator, Yosys, SymbiYosys (Z3), cocotb/pytest, and Intel Quartus Prime Lite 18.1 (`EP4CE115F29C7`). AMD Vivado scripts (Artix-7) are provided as reproducible templates (`NOT RUN`), and physical FPGA hardware validation is honestly marked `NOT APPLICABLE`.

---

## Featured Flagship Project — [FPGA AI Hardware Accelerator](https://github.com/zhaoshengteh/FPGA-AI-Accelerator)

Quantized **INT8 × INT8 → INT32** matrix multiplication and fused **ReLU** accelerator with **AXI4-Lite** control and **AXI4-Stream** data interfaces, benchmarking **Sequential (1 PE)** vs. **Parallel (8 PEs)** vs. **Pipelined Parallel (8 PEs)** microarchitectures end-to-end:
- **1,572 / 1,572** bit-exact NumPy co-simulation checks passed across all 3 architectures.
- **+21.6% Fmax gain** (`62.66 → 76.19 MHz`) from PE multiplier pipelining at only `+1.5%` LE overhead.
- **1.084 INT8 GOPS** measured FPGA throughput (**9.40× wall-clock speedup** over sequential baseline).

![AI Accelerator Measured Benchmarks](assets/ai_benchmarks.png)

---

## Project Gallery & Master Comparison

| # | Repository | Domain | Key Architecture & Interfaces | Verified Results | Quartus Prime 18.1 (`EP4CE115F29C7`) |
|---|---|---|---|---|---|
| 1 | **[FPGA-AI-Accelerator](https://github.com/zhaoshengteh/FPGA-AI-Accelerator)** *(Flagship)* | AI Hardware / AXI | INT8 GEMM + ReLU, AXI4-Lite + AXI4-Stream, 3 microarchitectures | 1,572/1,572 checks vs NumPy; **9.40× speedup** (`1.084 GOPS`) | `18,153` LEs, `8` DSPs, `2,048` BRAM bits, **76.19 MHz** |
| 2 | **[Pipelined-RISCV-Processor](https://github.com/zhaoshengteh/Pipelined-RISCV-Processor)** | Computer Architecture | 5-stage RV32I (37 instrs), forwarding, load-use stall, flush, CPI counters | 4 assembly programs bit-exact vs Python ISS (**CPI 1.22–1.49**) | `3,198` LEs, `1,723` FFs, **60.54 MHz** (+3.48 ns @ 50 MHz) |
| 3 | **[FPGA-DSP-Accelerator](https://github.com/zhaoshengteh/FPGA-DSP-Accelerator)** | DSP / Fixed-Point | Q1.15 16-tap AXI4-Stream FIR (Sequential vs Pipelined Transposed) | 1,601/1,601 checks (0 LSB err); **+15.61 dB SNR**; **24.2× speedup** | Pipe: `1,318` LEs, `32` DSPs, **110.29 MHz** (`110.29 MSPS`) |
| 4 | **[FPGA-CDC-Verification](https://github.com/zhaoshengteh/FPGA-CDC-Verification)** | CDC & Formal Verification | 2-FF sync, reset bridge, toggle+ACK pulse sync, Gray-code Async FIFO | 226 SV + 4 cocotb regimes + **SymbiYosys Z3 formal PASS** | `82` LEs, **250.0 MHz** restricted Fmax, 15 sync chains |
| 5 | **[FPGA-Communication-Subsystem](https://github.com/zhaoshengteh/FPGA-Communication-Subsystem)** | Serial Protocols / SoC | UART (7/8b, parity), 4-mode SPI, open-drain I2C (Sr/stretch), FIFOs, Bridge | 122/122 unit + end-to-end UART→SPI/I2C sensor checks | `983` LEs, `604` FFs, `256` mem bits, **99.36 MHz** |

---

## Visual Engineering Highlights

| Communication Bridge Waveforms | RISC-V Pipeline CPI & Hazard Breakdown |
|---|---|
| ![Communication Subsystem Waveform](assets/comm_waveform.png) | ![RISC-V CPI Breakdown](assets/riscv_cpi.png) |

| DSP Q1.15 FIR Time-Domain (+15.61 dB SNR) | DSP Frequency Response & RTL Spectrum |
|---|---|
| ![DSP Time Domain](assets/dsp_time_domain.png) | ![DSP Frequency Response](assets/dsp_freq_response.png) |

---

## Portfolio Validation Matrix

| Project | Simulation | Lint (`Verilator -Wall`) | Synthesis (`Yosys` + `Quartus 18.1`) | Timing (`TimeQuest STA`) | Formal (`SymbiYosys`) | Hardware |
|---|---|---|---|---|---|---|
| `FPGA-Communication-Subsystem` | **PASS** (122/122) | **PASS** (0 warn) | **PASS** (983 LEs) | **PASS** (99.36 MHz) | NOT APPLICABLE | NOT APPLICABLE |
| `Pipelined-RISCV-Processor` | **PASS** (14 unit + 4 ISS) | **PASS** (0 warn) | **PASS** (3,198 LEs) | **PASS** (60.54 MHz) | NOT APPLICABLE | NOT APPLICABLE |
| `FPGA-AI-Accelerator` | **PASS** (1,572/1,572) | **PASS** (0 warn) | **PASS** (3 archs) | **PASS** (76.19 MHz) | NOT APPLICABLE | NOT APPLICABLE |
| `FPGA-DSP-Accelerator` | **PASS** (1,601/1,601) | **PASS** (0 warn) | **PASS** (2 archs) | **PASS** (110.29 MHz) | NOT APPLICABLE | NOT APPLICABLE |
| `FPGA-CDC-Verification` | **PASS** (226 SV + 4 cocotb) | **PASS** (0 warn) | **PASS** (82 LEs) | **PASS** (250.0 MHz) | **PASS** (Z3 `bmc`+`prove`) | NOT APPLICABLE |

---

## Skills & Technology Matrix

| Engineering Competency | Evidence Across Portfolio |
|---|---|
| **SystemVerilog / Verilog RTL** | 26 synthesizable RTL modules, zero Verilator `-Wall` warnings, zero latches |
| **Computer Architecture** | 5-stage RV32I CPU, EX/MEM & MEM/WB forwarding, load-use stalling, CPI counters |
| **AI Hardware Acceleration** | Parameterized INT8×INT8→INT32 GEMM PE array, fused ReLU, pipelined vs unpipelined STA |
| **AMBA AXI Protocols** | AXI4-Lite slave control registers, AXI4-Stream `TVALID/TREADY/TLAST` backpressure |
| **DSP & Fixed-Point Design** | Q1.15 transposed systolic vs sequential FIR, 40-bit guard bits, saturation, FFT/SNR |
| **Communication Protocols** | Configurable UART, 4-mode SPI master, open-drain I2C master (Sr & clock stretching) |
| **CDC & Multi-Clock Design** | 2-FF sync (`ASYNC_REG`), reset bridge, toggle+ACK pulse sync, Gray-code async FIFO, SDC/XDC |
| **Digital Verification** | Self-checking SV testbenches, Python/NumPy/SciPy golden models, **cocotb + pytest**, **SymbiYosys + Z3** |
| **FPGA Synthesis & Timing** | Intel Quartus Prime 18.1 P&R + TimeQuest STA + metastability reports; Yosys; Vivado Tcl templates |
| **CI / Version Control** | GitHub Actions RTL CI workflows (`ci.yml`) and reproducible `Makefile` flows in all 5 repos |

## Recommended Interview Walkthrough Order
1. **`FPGA-AI-Accelerator`** *(Lead with the flagship)* — Demonstrates AXI4-Lite/Stream, INT8 quantization, pipelining vs. area/Fmax trade-offs (`9.40×` speedup).
2. **`Pipelined-RISCV-Processor`** — Demonstrates deep computer architecture fundamentals (forwarding priority, load-use stalls, branch flush, Golden ISS verification).
3. **`FPGA-CDC-Verification`** — Differentiates senior-level IC/FPGA discipline (Gray-code math, `set_max_delay` skew constraints, cocotb, and Z3 formal proofs).
4. **`FPGA-DSP-Accelerator`** — Demonstrates fixed-point rigor (Q1.15, guard bits, saturation) and transposed systolic pipelining (`24.2×` throughput gain).
5. **`FPGA-Communication-Subsystem`** — Demonstrates practical embedded peripheral RTL & protocol integration (UART/SPI/I2C hardware bridge).

Each repository includes a dedicated `docs/interview-guide.md` (15–16 technical Q&As + architecture trade-offs + real bugs fixed) and `docs/resume-bullets.md`.

## Contact
- **Name:** `[Your Full Name]`
- **Degree:** Electronic Engineering Undergraduate (`[University Name]`, Expected `[Year]`)
- **Email:** `[your.email@example.com]`
- **LinkedIn:** `[https://linkedin.com/in/your-profile]`
- **GitHub:** https://github.com/zhaoshengteh
