

# Lab Report: RISC-V Architecture and Instruction Set Simulation

## 1. Aim

The objective of this lab was to understand how a C program is translated into RISC-V assembly and machine instructions, how a RISC-V processor executes those instructions, and how the Spike simulator can be used to run and inspect a program.

The session also introduced the RV64I base integer instruction set, the RV64M multiplication and division extension, assembler pseudo-instructions, binary number representation, memory usage, the stack pointer, and the Application Binary Interface (ABI).

## 2. Tools and Their Purposes

| Tool | Purpose |
|---|---|
| `gcc` | Compiles and runs a C program on the host system |
| `riscv64-unknown-elf-gcc` | Cross-compiles C programs for a RISC-V target |
| `riscv64-unknown-elf-objdump` | Disassembles object files to display assembly instructions |
| Spike with `pk` | Simulates RISC-V program execution |
| Ubuntu virtual machine | Provides the Linux environment used for the lab |

## 3. Theory

### 3.1 RISC-V Architecture

RISC-V is an open-standard Instruction Set Architecture (ISA) based on the Reduced Instruction Set Computer (RISC) design approach. An ISA defines the instructions, registers, data types, and other rules that software uses to communicate with a processor.

Important characteristics of RISC-V include:

- It is an open and extensible instruction set architecture.
- Its instruction design is relatively simple and modular.
- It supports different architectural widths, including 32-bit and 64-bit variants.
- It has a base instruction set that can be extended with optional instruction groups.
- It can be used in embedded systems, general-purpose processors, and hardware-design research.

#### Architecture, Implementation, and Physical Design

The RISC-V ISA describes what a processor must do; it does not prescribe one particular hardware implementation. A processor core is designed to implement the ISA. For example, PicoRV32 is a RISC-V CPU core described using Verilog RTL.

The design may then proceed through physical-design stages, where the hardware description is synthesized into a netlist and developed into a physical chip layout. These are implementation steps, not requirements imposed by the RISC-V ISA. The session introduced the relationship between:

- **Architecture:** the RISC-V instruction set and its programmer-visible behavior.
- **Implementation:** a hardware core, such as PicoRV32, that executes the instructions.
- **Physical design:** the process of turning the hardware design into a layout suitable for fabrication, using a flow such as qflow.

```mermaid
flowchart TB
 A["RISC-V ISA<br/>instructions and registers"] --> B["CPU core implementation<br/>RTL such as Verilog"]
 B --> C["Synthesis"] --> D["Gate-level netlist"] --> E["Physical design"] --> F["Chip layout"]
```

```mermaid
flowchart LR
 A["RISC-V ISA"] --> B["RTL core (e.g. PicoRV32)"]
 B --> C["Synthesis"]
 C --> D["Gate-level netlist"]
 D --> E["Physical design / layout (e.g. qflow)"]
```

### 3.2 Software-to-Hardware Flow

A C program passes through several stages before it can be executed by a processor:

1. **Write the program:** The application is written in a high-level language such as C.
2. **Compile the source:** The compiler translates the C statements into assembly instructions for the selected target architecture.
3. **Assemble the code:** The assembler converts assembly instructions into machine-code instructions.
4. **Execute the instructions:** The processor fetches, decodes, and executes the machine code.
5. **Perform the operation:** The hardware carries out the operations specified by the instructions.

#### Main Components

- **Application software:** Programs that perform tasks for users, such as a stopwatch application.
- **System software:** The operating system and related low-level software. They manage resources such as memory and input/output devices and provide services to applications.
- **Compiler:** Translates a high-level language program into a lower-level representation, commonly assembly or object code.
- **Assembler:** Converts assembly-language instructions into machine-code instructions.
- **Hardware:** The processor and other hardware components that execute the machine instructions.

The assembly instruction `add x6, x10, x6`, for example, is encoded as a binary instruction. A RISC-V processor implementation decodes that instruction and performs the addition. In a hardware-design flow, the RTL description is synthesized into a gate-level netlist and then taken through physical-design steps to create a chip layout.

```mermaid
flowchart LR
 A["Application: C program"] --> B["Compiler"] --> C["Assembler"] --> D["Machine code"] --> E["Processor"] --> F["Hardware operation"]
```

```mermaid
flowchart TB
 A["C source code"] --> B["Compiler"] --> C["Assembly"] --> D["Assembler and linker"] --> E["Executable"] --> F["Fetch"] --> G["Decode"] --> H["Execute"]
```

```mermaid
flowchart LR
 A["C source"] --> B["RISC-V GCC"]
 B --> C["Assembler and linker"]
 C --> D["RISC-V executable"]
 D --> E["Spike + pk"]
 E --> F["Program output"]
```

### 3.3 RISC-V Instruction Sets

RISC-V uses a base instruction set and optional extensions. The base provides the essential instructions, while extensions add further capabilities.

| Instruction set or extension | Description |
|---|---|
| RV64I | Base integer instruction set for a 64-bit RISC-V architecture |
| RV64M | Adds integer multiplication and division instructions |
| Pseudo-instructions | Convenient assembly mnemonics that the assembler translates into real instructions |
| F and D extensions | Provide single-precision and double-precision floating-point instructions |

```mermaid
flowchart TB
 A["RISC-V ISA"] --> B["Base integer set: RV64I"]
 A --> C["Optional extensions"]
 C --> D["M: multiply and divide"]
 C --> E["F: single-precision floating point"]
 C --> F["D: double-precision floating point"]
```

### 3.4 RV64I Base Integer Instructions

RV64I is the base integer instruction set for a 64-bit RISC-V processor. It includes instructions for:

- Integer arithmetic, such as addition and subtraction.
- Logical operations, such as AND, OR, and XOR.
- Shift operations.
- Loading data from memory and storing data to memory.
- Conditional branches and jumps.

#### Integer Registers

RV64I provides 32 general-purpose integer registers, numbered `x0` through `x31`. Each register is 64 bits wide in RV64. Register `x0` is hardwired to zero: reading it always returns zero, and writes to it do not change its value.

The disassembly produced by `riscv64-unknown-elf-objdump -d` can be used to inspect the machine code as assembly instructions. Examples visible in the disassembly include:

- `lui` — loads an immediate value into the upper portion of a register.
- `addi` — adds an immediate value to a register.
- `sd` and `ld` — store and load a doubleword.
- `auipc` — adds an upper immediate to the program counter.
- `jalr` — performs an indirect jump and can save a return address.
- `ret` — an assembler pseudo-instruction used to return from a function.

```mermaid
flowchart LR
 A["Instruction"] --> B["Opcode"]
 A --> C["Register fields"]
 A --> D["Function fields"]
 A --> E["Immediate field (when present)"]
```
```mermaid
flowchart TB
 A["x0 / zero: constant 0"] --> B["x1 / ra: return address"] --> C["x2 / sp: stack pointer"] --> D["a0–a7: arguments / results"] --> E["s0–s11: callee-saved"] --> F["t0–t6: temporaries"]
```

```mermaid
flowchart TB
 Z["x0 / zero: constant zero"]
 R["x1 / ra: return address"]
 S["x2 / sp: stack pointer"]
 A["x10–x17 / a0–a7: arguments and return values"]
 T["x5–x7, x28–x31 / t0–t6: temporaries"]
 C["x8–x9, x18–x27 / s0–s11: callee-saved"]
```

| Format | Fields (from most-significant to least-significant) |
|---|---|
| R | funct7 · rs2 · rs1 · funct3 · rd · opcode |
| I | imm[11:0] · rs1 · funct3 · rd · opcode |
| S | imm[11:5] · rs2 · rs1 · funct3 · imm[4:0] · opcode |
| B | imm[12|10:5] · rs2 · rs1 · funct3 · imm[4:1|11] · opcode |
| U | imm[31:12] · rd · opcode |
| J | imm[20|10:1|11|19:12] · rd · opcode |

### 3.5 RV64M Multiplication and Division Extension

RV64M is an optional extension that adds multiplication and division operations to the base integer instruction set.

| Instruction | Description |
|---|---|
| `MUL` | Produces the lower 64 bits of a multiplication result |
| `MULH` | Produces the upper 64 bits of a signed × signed multiplication |
| `MULHU` | Produces the upper 64 bits of an unsigned × unsigned multiplication |
| `MULHSU` | Produces the upper 64 bits of a signed × unsigned multiplication |
| `DIV` / `DIVU` | Perform signed / unsigned division |
| `REM` / `REMU` | Produce the signed / unsigned remainder |
| `MULW`, `DIVW`, `DIVUW`, `REMW`, `REMUW` | Word operations that use the lower 32-bit operands and produce a sign-extended 32-bit result in RV64 |

In the compiled program shown below, instructions such as `mulw` and `divw` are used for operations on C `int` values. The `W` suffix indicates a 32-bit word operation in the RV64 instruction set.

| Operation group | Instructions | Result |
|---|---|---|
| Multiply | `MUL`, `MULH`, `MULHU`, `MULHSU` | Low or high 64 bits of product |
| Divide | `DIV`, `DIVU` | Signed or unsigned quotient |
| Remainder | `REM`, `REMU` | Signed or unsigned remainder |
| Word operations | `MULW`, `DIVW`, `DIVUW`, `REMW`, `REMUW` | 32-bit operation, sign-extended to 64 bits |

```mermaid
flowchart TB
 A["Operands A and B"] --> M["M extension arithmetic"]
 M --> P["MUL family: product"]
 M --> Q["DIV family: quotient"]
 M --> R["REM family: remainder"]
 P --> S["Integer result"]
 Q --> S
 R --> S
```

### 3.6 Pseudo-Instructions

Pseudo-instructions are convenient assembly-language mnemonics supported by the assembler. They make programs easier to read and write, but they are not necessarily separate hardware instructions. The assembler expands them into one or more real instructions.

| Pseudo-instruction | Typical expansion |
|---|---|
| `li a0, 10` | `addi a0, x0, 10` for this small immediate |
| `mv a0, s0` | `addi a0, s0, 0` |
| `ret` | `jalr x0, 0(ra)` |
| `nop` | `addi x0, x0, 0` |

The exact expansion of a pseudo-instruction can depend on the operand and the value being represented. The disassembly screenshots in Sections 3.4 and 4.2 show examples such as `mv`, `li`, and `ret`.

### 3.7 Number Representation

People commonly use the decimal number system, which has ten digits (0–9). Digital computers represent information using binary digits, or bits, each of which can have a value of either 0 or 1.

```mermaid
flowchart LR
 A["Decimal: base 10, digits 0–9"] --- B["Binary: base 2, digits 0 and 1"]
```

#### Common Data Sizes

| Unit | Size |
|---|---:|
| Byte | 8 bits |
| Halfword | 16 bits (2 bytes) |
| Word | 32 bits (4 bytes) |
| Doubleword | 64 bits (8 bytes) |

```mermaid
flowchart TB
 A["8 bits = 1 byte"] --> B["16 bits = 1 halfword"] --> C["32 bits = 1 word"] --> D["64 bits = 1 doubleword"]
```

#### Number of Possible Bit Patterns

Each bit has two possible states: 0 or 1. Therefore, a group of `n` bits can represent `2ⁿ` different bit patterns.

For example:

- 2 bits can represent 4 patterns.
- 3 bits can represent 8 patterns.
- 4 bits can represent 16 patterns.
- 64 bits can represent `2⁶⁴` patterns.

```mermaid
flowchart TB
 A["n bits"] --> B["2 possible states per bit"] --> C["2ⁿ possible bit patterns"]
 C --> D["4 bits = 16 patterns"]
 C --> E["64 bits = 2⁶⁴ patterns"]
```
```mermaid
flowchart LR
 A["64-bit value"] --> B["64 binary positions"] --> C["Unsigned interpretation"] --> D["Range: 0 to 2⁶⁴ − 1"]
```

#### 64-bit Integer Representation

For an unsigned 64-bit integer, all 64 bits contribute to the value. Its range is:

`0` to `2⁶⁴ − 1` = `18,446,744,073,709,551,615`.

```mermaid
flowchart TB
 A["64-bit integer"] --> B["Unsigned: 0 … 2⁶⁴−1"]
 A --> C["Signed two's complement: −2⁶³ … 2⁶³−1"]
```

```mermaid
flowchart LR
 A["MSB: highest bit position"] --> B["Intermediate bit weights"] --> C["LSB: 2⁰"]
```

For a signed 64-bit integer represented using two's complement, the range is `−2⁶³` to `2⁶³ − 1`.

### 3.8 Signed and Unsigned Numbers

| Interpretation | 8-bit range |
|---|---|
| Unsigned | 0 to 255 |
| Signed two's complement | −128 to 127 |

#### Unsigned Numbers

- Unsigned integers represent zero and positive values; they cannot represent negative values.
- Every bit contributes to the magnitude of the number.
- An unsigned `n`-bit number has a range from `0` to `2ⁿ − 1`.

#### Signed Numbers

- Signed integers can represent both positive and negative values.
- RISC-V uses two's complement representation for signed integer values.
- In a fixed-width two's complement representation, the most significant bit (MSB) is 0 for non-negative values and 1 for negative values.

For example, to represent −2 in 8-bit two's complement:

```text
+2          00000010
Invert      11111101
Add 1       11111110  = −2
```

#### Two's Complement Representation

Two's complement is the representation used to encode negative integers in RISC-V. To find the two's complement negation of a binary value:

1. Invert every bit (change 0 to 1 and 1 to 0).
2. Add 1 to the inverted result.

For a 64-bit two's complement value, the bit weights can be expressed as:

```text
(b63 × −2^63) + (b62 × 2^62) + ... + (b1 × 2^1) + (b0 × 2^0)
```

For example, the 8-bit representation of `−2` is `11111110`; in a 64-bit representation it is written as 62 leading 1s followed by `10` (…`1110`).

The 64-bit two's-complement weights are:

| Bit | Weight |
|---|---:|
| b63 | −2⁶³ |
| b62 … b1 | 2⁶² … 2¹ |
| b0 | 2⁰ |

For −2, the low-order bits are `…1110`; the leading bits are all 1.

The limits of a signed 64-bit two's complement integer are:

- **Largest signed value:** `0111…1111` = `9,223,372,036,854,775,807` (`2⁶³ − 1`).

```mermaid
flowchart TB
 A["Positive binary value"] --> B["Invert every bit"] --> C["Add 1"] --> D["Two's-complement negative value"]
```

- **Smallest signed value:** `1000…0000` = `−9,223,372,036,854,775,808` (`−2⁶³`).

```mermaid
flowchart LR
 A["0111…1111"] --> B["Maximum signed 64-bit value"] --> C["2⁶³ − 1"]
```

**Summary of the 64-bit integer ranges:**

| Type | Minimum | Maximum |
|---|---:|---:|
| Unsigned 64-bit | 0 | 2⁶⁴ − 1 |
| Signed 64-bit (two's complement) | −2⁶³ | 2⁶³ − 1 |

### 3.9 Memory and Stack Pointer

Memory allocation is the process of reserving space for a program's instructions and data. During program execution, memory is used for items such as global variables, dynamically allocated data, and function-call information.

The **stack** is a memory region commonly used to manage function calls. It can hold local data, saved register values, and return information while functions execute.

#### Stack Pointer

In the standard RISC-V software calling convention, the stack pointer is register `sp` (`x2`). The base ISA does not force software to use `x2` as the stack pointer, but the standard ABI convention does. It points to the current stack position and is adjusted as stack space is allocated or released.

Common uses include:

- Managing function-call stack frames.
- Providing space for local variables and temporary data.
- Saving and restoring registers. For example, `sd ra, 24(sp)` stores the return-address register, while `ld ra, 24(sp)` loads it again.
- Allocating and releasing stack space. For example, `addi sp, sp, -32` moves the stack pointer to reserve 32 bytes, and `addi sp, sp, 32` restores it when that space is no longer needed.

The slide below illustrates stack-pointer-related instructions in the assembly code:

```mermaid
flowchart TB
 A["Higher memory addresses"] --> B["Saved registers / return address"] --> C["Local variables and spill slots"] --> D["sp (x2): current stack top"] --> E["Lower memory addresses"]
```

Spike's debug mode can be started with `spike -d`. While stepping through instructions, register values such as `sp` can be inspected to observe how the program changes them.


<img width="1333" height="811" alt="Diagram of a function stack frame showing saved registers, local data, and the stack pointer" src="https://notes.yxy.ninja/OS/Process/assets/stack_frame.png" />

### 3.10 Application Binary Interface (ABI)

The Application Binary Interface defines the conventions that allow separately compiled software components to work together. In RISC-V, the ABI specifies how registers are used, how functions receive arguments and return values, and how the stack is managed.

The ABI covers:

- Register usage and preservation.
- Function calling conventions.
- Passing function arguments.
- Returning values from functions.
- Stack-frame organization and alignment.

#### Common RISC-V Register ABI Names

| Register | ABI name | Typical role |
|---|---|---|
| `x0` | `zero` | Always reads as zero |
| `x1` | `ra` | Return address |
| `x2` | `sp` | Stack pointer |
| `x3` | `gp` | Global pointer |
| `x4` | `tp` | Thread pointer |
| `x5–x7`, `x28–x31` | `t0–t6` | Temporary registers |
| `x8`, `x9`, `x18–x27` | `s0–s11` | Callee-saved registers |
| `x10–x17` | `a0–a7` | Argument registers; `a0` and `a1` are also used for return values |

In the compilation command used in this lab, `-mabi=lp64` selects the LP64 calling convention, in which `long` and pointers are 64 bits. The `-march=rv64i` option selects the RV64I base ISA.

## 4. Procedure

### 4.1 RISC-V Toolchain

A compiler toolchain is a collection of programs that transforms source code into machine code that can run on a target processor.

The RISC-V toolchain used in this lab includes:

- **GCC cross-compiler:** `riscv64-unknown-elf-gcc`
- **Assembler:** converts assembly instructions into machine code.
- **Linker:** combines object files and required libraries to create an executable.
- **Object-file utilities:** tools such as `riscv64-unknown-elf-objdump`, which inspect object files and display disassembled instructions.
- **Spike simulator:** runs RISC-V programs in a simulated processor environment, using the proxy kernel `pk` for the demonstrated workflow.

#### Compilation and Execution Flow

```text
C Program → Compiler → Assembly Code → Machine Code → Simulation
```

During the lab, C programs were compiled using the RISC-V toolchain. The generated assembly was then inspected, and the program was executed in Spike. The screenshots for these activities are included in Section 4.2. The file name used in the command is `sumton.o`; because the compiler command does not include `-c`, GCC links an executable even though the chosen filename has an `.o` suffix. The suffix alone does not make it a relocatable object file.

### 4.2 Compilation and Simulation

The practical exercises were carried out in an Ubuntu virtual machine using the RISC-V GCC toolchain and the Spike simulator.

#### Step 1: Write a C Program

A C program named `sumton.c` was created in a text editor. Its purpose was to calculate the sum of the integers from 1 through 100.

<img width="1915" height="1065" alt="Ubuntu editor screenshot of the sumton.c source program" src="https://github.com/user-attachments/assets/7ea159e9-8412-4484-9da3-ce24c3bd9616" />
<img width="1917" height="1038" alt="Ubuntu editor screenshot of the sumton.c source program" src="https://github.com/user-attachments/assets/70d8b22a-1faa-4df8-8539-127bde3bafc7" />

#### Step 2: Compile and Run on the Host System

First, the program was compiled using the native GCC compiler and executed on the Ubuntu host system. The output was `5050`, which is the expected sum of the integers from 1 to 100.

```bash
gcc sumton.c
./a.out
```

<img width="1917" height="1078" alt="Terminal screenshot showing native GCC compilation and execution" src="https://github.com/user-attachments/assets/65ee38de-565e-4f4f-b75c-da9b8ffefe8f" />

#### Step 3: Cross-Compile for RISC-V

Next, the program was compiled for the RV64I target using the RISC-V cross-compiler:

```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sumton.o sumton.c
```

The options specify the optimization level, ABI, target ISA, and output filename. An invalid option value can produce an *unrecognized command-line option* error. Also, `-march=rv64` by itself is not a complete ISA specification: the architecture string must identify a supported base ISA, such as `rv64i`.

<img width="1917" height="1021" alt="Terminal screenshot showing RISC-V cross-compilation" src="https://github.com/user-attachments/assets/8e54f360-1838-4ada-82da-75c3075693bf" />

#### Step 4: Execute the Program Using Spike

The compiled program was run in the Spike simulator with the proxy kernel:

```bash
spike pk sumton.o
```

The screenshots show the Spike setup and the program output. The calculated sum is `5050`, confirming the expected result for the exercise.

<img width="1376" height="832" alt="Spike simulator screenshot for the sumton program" src="https://github.com/user-attachments/assets/b0933bef-fcfd-49c4-99d8-75f4ae284eaa" />
<img width="1376" height="832" alt="Spike simulator screenshot for the sumton program" src="https://github.com/user-attachments/assets/d252e862-e83f-49f3-aa64-06f82114015a" />
<img width="1916" height="1012" alt="Terminal screenshot from the RISC-V simulation workflow" src="https://github.com/user-attachments/assets/f0fc5b25-c78b-493e-9d51-50036ac5e4dc" />
<img width="1917" height="1021" alt="Terminal screenshot from the RISC-V simulation workflow" src="https://github.com/user-attachments/assets/41c46164-3154-4d9a-b1d9-c75a98f9afbd" />

#### Step 5: Inspect the Generated Assembly

The `objdump` utility was used to disassemble the compiled file and examine the instructions generated by the compiler:

```bash
riscv64-unknown-elf-objdump -d sumton.o
```

The resulting assembly listing can be compared with the instruction concepts discussed in Section 3.4.

<img width="1333" height="811" alt="Terminal screenshot showing RISC-V disassembly or register inspection" src="https://github.com/user-attachments/assets/bed245f8-d5c4-44b1-9433-9ee90a4cce4f" />

<img width="1301" height="828" alt="Terminal screenshot showing RISC-V disassembly" src="https://github.com/user-attachments/assets/868b6b6b-53a0-4518-abe9-e5494edc2870" />

## 5. Experiment: Highest and Lowest Integer Values

Additional C programs were compiled and executed using Spike to examine the limits of 64-bit integer representations.

### 5.1 Highest Unsigned 64-bit Value

The first experiment attempted to calculate the maximum unsigned 64-bit value using `(unsigned long long int)(pow(2,64) - 1)`. This expression is not a reliable way to obtain the exact maximum: `pow` returns a floating-point value, which cannot represent every 64-bit integer exactly, and the rounded result may be outside the range of `unsigned long long`. For an exact C result, use `ULLONG_MAX` from `<limits.h>`, or calculate the value with integer arithmetic.

<img width="1367" height="860" alt="Terminal screenshot from the unsigned 64-bit integer-limit experiment" src="https://github.com/user-attachments/assets/1c7186da-4de3-4a8e-9d50-b8bdd21dd4d1" />

The expected maximum value is:

`2⁶⁴ − 1 = 18,446,744,073,709,551,615`

The experiment also discussed how the maximum unsigned value depends on the bit width. For example, a 10-bit unsigned value ranges from 0 to `2¹⁰ − 1 = 1023`. The same all-ones bit pattern represents −1 if interpreted as a signed two's-complement value of that width.

<img width="1351" height="812" alt="Terminal screenshot from the integer-width and signedness experiment" src="https://github.com/user-attachments/assets/0c33d8b8-74b6-4b21-9170-1886b2ea71a2" />

### 5.2 Highest and Lowest Signed 64-bit Values

The second experiment displayed the largest and smallest values that can be stored in a signed `long long int` on the 64-bit target.

<img width="1367" height="860" alt="Terminal screenshot from the unsigned 64-bit integer-limit experiment" src="https://github.com/user-attachments/assets/af3f3554-e4a7-4e29-a843-4cc4abefa66e" />

<img width="1322" height="812" alt="Terminal screenshot from the signed 64-bit integer-limit experiment" src="https://github.com/user-attachments/assets/12045f6b-5f84-4ff5-84e7-6606ebffeb5b" />

The theoretical limits for a signed 64-bit two's complement integer are `−2⁶³` and `2⁶³ − 1`. These values match the ranges discussed in Section 3.8.

## 6. Observations and Results

| Area | Observation / result |
|---|---|
| RISC-V architecture | Understood the purpose of the ISA and the relationship between software and processor hardware |
| Instruction sets | Studied the RV64I base set, the RV64M extension, and assembler pseudo-instructions |
| Number representation | Examined binary patterns, signed and unsigned values, and two's complement representation |
| Memory and ABI | Learned the role of the stack pointer and the purpose of register calling conventions |
| Toolchain | Cross-compiled C programs and inspected the generated assembly |
| Simulation | Executed the compiled program using the Spike simulator |
| Integer limits | Studied the highest unsigned value and the highest and lowest signed 64-bit values |

## 7. Conclusion

This lab provided an overview of the path from a C program to its execution on a RISC-V target. Compiling and running the program that calculates the sum of the integers from 1 to 100 made it possible to observe how a high-level program is translated into machine instructions and executed in the Spike simulator.

The study of RV64I, RV64M, pseudo-instructions, and the ABI helped explain the instruction set, arithmetic operations, register conventions, and function-call behavior. The number-representation experiments also connected the concepts of binary arithmetic and two's complement with actual program output.

Overall, the exercises strengthened the understanding of RISC-V architecture, low-level programming, toolchain usage, and simulation. These concepts provide a useful foundation for further work in processor design using Verilog RTL and in the digital physical-design flow.
