# Flashcart-with-CPLD-FPGA-Mapper (Code is not available because it is in debug)
Multilayer PCB for FPGA Mapper (In development)

# GBA Flashcart with CPLD Mapper

This project is a custom flash cartridge for the Game Boy Advance (GBA), designed to run homebrew games and ROMs using a parallel Flash memory and a CPLD-based address mapper.

## 📦 Features

- **Compatible with GBA console**
- **CPLD (Mapper)**: Manages address decoding, bank switching, and memory mapping.
- **Flash Memory**: 29GL256 (32 Mbit x 8 or 16-bit mode) for storing game data.
- **GBA Slot Connector**: Standard 40-pin interface.
- **JTAG Interface**: For programming the CPLD.
- **Fully open hardware**: Schematic available in EAGLE format.

## 📐 Schematic Overview
<img width="2058" height="1423" alt="Schematic" src="https://github.com/user-attachments/assets/c2240556-3f77-4235-bf6d-c21a8593a46b" />

Eagle Tool View (4 layers)

<img width="1111" height="722" alt="Eagle" src="https://github.com/user-attachments/assets/49c176ec-8991-41c2-9df6-1c2a777b5092" />

PCB Top Layer

<img width="937" height="607" alt="Top GBA" src="https://github.com/user-attachments/assets/7a15bb8f-b1a9-4dcd-96b0-63435dbbe30f" />

Bottom

<img width="937" height="607" alt="Bottom GBA" src="https://github.com/user-attachments/assets/1225cdd9-eeda-46c7-993f-326ccdaffcc8" />


The circuit consists of:

- **CPLD Mapper**: Handles address lines and control logic for accessing the Flash memory.
- **29GL256 Flash**: Stores ROM data; directly accessed by the GBA.
- **GBA Connector**: Connects directly to the GBA console via standard edge connector.
- **JTAG Header**: For in-system programming of the CPLD (e.g. using Xilinx or Altera tools).
- **Decoupling capacitors** and **pull-up resistors** for signal stability.

## 🧠 How It Works

1. The GBA accesses memory via address and data buses.
2. The CPLD receives the address lines and maps them correctly to the Flash memory.
3. Data from the Flash is returned to the GBA via the shared data bus.
4. Additional logic in the CPLD can implement features like bank switching or save emulation (if implemented in the code).

## 🛠️ Tools Required

- CPLD Programmer (JTAG)
- EAGLE (for editing schematic/PCB)
- Flash programmer (if Flash is not programmed in-circuit)
- Soldering tools and PCB manufacturing

## 📂 Files

- `schematic.sch`: Main schematic file (EAGLE format)
- `board.brd`: Optional board layout (if available)
- `mapper.vhdl` or `mapper.v`: VHDL/Verilog file for CPLD logic (to be added)
- `README.md`: This file

## 🚀 Future Improvements

- Add support for save memory (SRAM or EEPROM)
- Add USB interface for reprogramming
- Create multi-ROM menu system in CPLD
- Design custom 3D-printable cartridge shell

## 📜 License

This project is open-source and released under the **MIT License**. Feel free to modify and improve it.

---

**Disclaimer**: This project is intended for educational and homebrew development purposes only. Please do not use it to run pirated games. 
