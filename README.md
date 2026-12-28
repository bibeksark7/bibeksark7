<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <img src="banner-light.svg" width="100%" alt="Bibek Sarkar. Electrical Engineering at McMaster University. RTL design, verification and embedded systems. Open to 2027 internships.">
</picture>

I'm a second-year Electrical Engineering (Co-op) student at McMaster, looking for **2027 internships** in design verification, RTL/FPGA design and embedded systems.

### Projects

| | What it is | Results so far |
|---|---|---|
| **[RISC-V Core](https://github.com/bibeksark7/RISC-V-Core)**<br>[![CI](https://github.com/bibeksark7/RISC-V-Core/actions/workflows/ci.yml/badge.svg)](https://github.com/bibeksark7/RISC-V-Core/actions/workflows/ci.yml) | 5-stage RV32IM CPU in SystemVerilog, checked against Spike in lockstep | 11.9M random instructions with 0 mismatches<br>1,468 / 1,468 coverage bins<br>92 riscv-formal checks |
| **[CNN Accelerator](https://github.com/bibeksark7/CNN-Accelerator)**<br>[![CI](https://github.com/bibeksark7/CNN-Accelerator/actions/workflows/ci.yml/badge.svg)](https://github.com/bibeksark7/CNN-Accelerator/actions/workflows/ci.yml) | int8 accelerator with an 8×8 systolic array and a UVM testbench, built into a RISC-V SoC | Bit-exact on 10,000 MNIST images<br>207 / 207 UVM coverage bins<br>375× faster than software on the SoC, in simulation |
| **[Sightline](https://github.com/bibeksark7/Sightline)** | Home risk scores from aerial photos | Built in 36 hours by a team of 4 at Ignition Hacks |

### Right now

- Designing a 24 V BLDC motor controller at IEEE McMaster
- Working on power distribution for the McMaster Intelligent Ground Vehicle team's robot
- Learning STM32 firmware
- Next for the RISC-V core: a 2-wide out-of-order version

### A bug I like

My CNN accelerator had an address error that every test missed. The bad offset was always a multiple of 784, which is also a multiple of 16, and the buffer it read from has 16 entries. It landed on the right value every time. I only found it in code review, and it's now BUG-011 in the [bug log](https://github.com/bibeksark7/CNN-Accelerator/blob/main/docs/bug_log.md).

### Tools I use

- **Languages:** SystemVerilog, C, C++, Python, Java, TypeScript
- **Verification:** UVM, SVA, cocotb, Verilator, Icarus Verilog, Spike, SymbiYosys
- **Hardware:** Quartus Prime, EasyEDA, PSpice, Analog Discovery 3, WaveForms

### Contact

[LinkedIn](https://www.linkedin.com/in/bibeksarkar7) · [bibeksark7@gmail.com](mailto:bibeksark7@gmail.com)
