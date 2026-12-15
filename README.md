# PIC-8259 Programmable Interrupt Controller (Verilog)

![Language](https://img.shields.io/badge/HDL-Verilog-007ACC?style=flat-square)
![Domain](https://img.shields.io/badge/Domain-Digital%20Design%20%26%20Verification-222222?style=flat-square)

Hardware RTL modeling and implementation of the **Intel 8259 Programmable Interrupt Controller (PIC)** in **Verilog**, designed with modular architecture and verified using **Verilog testbenches**.

## Implemented Modules

| File | Description |
|---|---|
| `Control_Logic.v` | Main controller managing interrupt handshake, sequencing, and state coordination |
| `Priority_Resolver.v` | Resolves highest-priority active interrupt based on configured priority mode |
| `resolve_priority.v` | Priority resolution helper logic |
| `Interrupt_Request.v` | Interrupt Request Register (**IRR**) tracking incoming interrupt lines |
| `In_Service.v` | In-Service Register (**ISR**) tracking currently serviced interrupts |
| `CascadeModule.v` | Master/slave cascading support for multi-PIC configurations |
| `Read_WriteLogic.v` | CPU read/write control interface and command decoding |
| `DataBuffer.v` | Bidirectional data bus buffer module |
| `rotate_left.v` / `rotate_right.v` | Bit rotation utilities supporting rotating priority modes |

## Verification

- Verified individual modules and integrated controller behavior using **Verilog testbenches** covering interrupt prioritization, cascading, and read/write sequencing.

## Tech Stack

- **HDL:** Verilog
- **Concepts:** Digital Logic Design, Interrupt Handling, Priority Resolution, RTL Verification

## Author

**Ahmed Gamal Soliman** — [LinkedIn](https://www.linkedin.com/in/ahmed-gamal-454538281/) | [GitHub](https://github.com/Ahmedgamalsoli)
