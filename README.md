# 32-Bit Processor Design Using Logisim Evolution

## Project Overview

This project presents the design and implementation of a 32-bit processor using Logisim Evolution. It demonstrates the fundamental components of a processor and how they interact to execute basic operations.

The processor is designed using separate interconnected circuits to represent its main functional units.

## Processor Components

The project consists of the following circuits:

- **Main:** The top-level circuit that integrates the processor components.
- **ALU (Arithmetic Logic Unit):** Performs arithmetic and logical operations, including addition, subtraction, AND, and OR.
- **Register File:** Provides register storage and data access.
- **Program Counter (PC):** Maintains the current instruction address.
- **Instruction Memory:** Stores and provides processor instructions.
- **Data Memory:** Provides memory storage and data access.
- **Main Control Unit:** Generates control signals based on instruction information.
- **ALU Control:** Generates the control signals required for ALU operations.

## Tools & Technologies

- Logisim Evolution 5.1.0
- Digital Logic Design
- Computer Architecture

## Project Structure

```text
Logisim-32Bit-Processor/
│
├── Logisim-32Bit-Processor.circ
├── README.md
│
└── Screenshots/
    ├── Main.png
    ├── ALU.png
    ├── RegisterFile.png
    ├── ProgramCounter.png
    ├── InstructionMemory.png
    ├── DataMemory.png
    └── MainControl.png
```

## How to Run

1. Download or clone this repository.
2. Install Logisim Evolution.
3. Open the `.circ` project file.
4. Select the `main` circuit to view the complete processor design.
5. Explore the individual circuits to understand their functionality.

## Project Goals

- Understand the internal organization of a processor.
- Apply digital logic design concepts.
- Implement and connect the main processor components.
- Explore the interaction between the ALU, registers, memory, and control unit.

## Author

**Omar Mohamed**

Computer and Artificial Intelligence Engineering Student  
Sohag University – Egypt

---

*This project was developed as part of my learning journey in Computer Architecture and Digital Logic Design.*
