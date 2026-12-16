# RISC-V-Workshop
# RISC-V ISA, Toolchain & Simulation Labs

## 1. Introduction

This workshop focuses on understanding the RISC-V Instruction Set Architecture (ISA), software compilation flow, compiler optimization, assembly programming, instruction-level debugging, and hardware simulation.

The experiments demonstrate the complete journey of a program from C source code to RISC-V assembly, machine code, and finally execution on a simulated RISC-V processor.

The workshop uses the RISC-V GNU toolchain, Spike ISA simulator, Icarus Verilog, and PicoRV32 processor core.

## 2. Objectives

- Understand the RISC-V Instruction Set Architecture.
- Study the software compilation process from C code to machine code.
- Compare native GCC and RISC-V cross-compilation.
- Understand compiler optimization levels such as -O1 and -Ofast.
- Analyze generated assembly instructions using the disassembler.
- Debug RISC-V programs using the Spike simulator.
- Understand signed and unsigned integer representations.
- Learn the RISC-V Application Binary Interface (ABI).
- Integrate C programs with custom assembly functions.
- Execute RISC-V programs using the PicoRV32 RTL processor.

## 3. Environment and Tools

| Component | Tools Used |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating System | Ubuntu Linux |
| Native Compiler | GCC |
| RISC-V Cross Compiler | riscv64-unknown-elf-gcc |
| Disassembler | riscv64-unknown-elf-objdump |
| ISA Simulator | Spike |
| Proxy Kernel | pk |
| RTL Simulator | Icarus Verilog |
| Processor Core | PicoRV32 |
| Editors | Vim, Leafpad |

## 4. Theoretical Background

### 4.1 From Application Software to Hardware

A program written in a high-level language such as C cannot be directly understood by a processor.

It passes through multiple stages:

1. Application software: The program is written in C or another programming language.
2. Compiler: Converts high-level source code into assembly instructions.
3. Assembler: Converts assembly instructions into binary machine code.
4. ISA: Defines the instructions understood by the processor.
5. Hardware: Executes the machine instructions.
<img width="800" alt="02_sw_stack_app_to_Hardware" src="https://github.com/user-attachments/assets/20ba0f07-68e7-4e82-a29f-ce1778799f87" />


### 4.2 ISA, RTL and Physical Design

The Instruction Set Architecture defines the instructions supported by a processor.

The hardware implementation follows these stages:

- ISA: Defines the processor instruction set.
- RTL: Describes the hardware behavior using Verilog.
- Synthesis: Converts RTL into a gate-level netlist.
- Physical Design: Converts the netlist into a physical chip layout.

### 4.3 RISC-V Instruction Extensions

- RV64I: Base 64-bit integer instruction set.
- RV64M: Supports multiplication and division operations.
- RV64F: Supports single-precision floating-point operations.
- RV64D: Supports double-precision floating-point operations.

### 4.4 Application Binary Interface (ABI)

ABI defines how software components communicate with each other.

It specifies:
- Function argument registers.
- Return value registers.
- Stack pointer usage.
- Register preservation rules.
- Function calling conventions.

Important RISC-V registers:

| Register | ABI Name | Purpose |
|---|---|---|
| x0 | zero | Always contains zero |
| x1 | ra | Return address |
| x2 | sp | Stack pointer |
| x5-x7 | t0-t2 | Temporary registers |
| x8-x9 | s0-s1 | Saved registers |
| x10-x17 | a0-a7 | Arguments and return values |
| x18-x27 | s2-s11 | Saved registers |
| x28-x31 | t3-t6 | Temporary registers |

### 4.5 Signed and Unsigned Number Representation

A byte contains 8 bits, a word contains 32 bits, and a doubleword contains 64 bits.

For a 64-bit unsigned integer:

Maximum value = 2^64 - 1

For a 64-bit signed integer using two's complement:

Minimum value = -2^63

Maximum value = 2^63 - 1

This experiment demonstrates how data types determine the range of values that can be represented.

## 5. Experimental Labs

### Lab 1: Native GCC vs RISC-V GCC

**Aim:** To write a C program that calculates the sum of numbers from 1 to N and execute it using the native GCC compiler.

**Procedure:**
1. Create the C program sum1ton.c.
2. Set N = 100.
3. Compile using GCC.
4. Execute the generated program.
5. Observe the output.

**Command:**
```bash
gcc sum1ton.c
./a.out
```

**Result:**

Output: Sum of numbers from 1 to 100 is 5050.

The program was successfully executed on the host x86 processor.

### Lab 2: Compiler Optimization and Disassembly

**Aim:** To cross-compile a C program for RISC-V using different optimization levels and analyze the generated assembly instructions.

**Commands:**
```bash
riscv64-unknown-elf-gcc -O1 -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c

riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o sum1ton.o sum1ton.c

spike pk sum1ton.o
```

**Disassembly:**
```bash
riscv64-unknown-elf-objdump -d sum1ton.o | less
```

**Observations:**
- -O1 and -Ofast are compiler optimization options.
- The compiler optimized the loop into a countdown sequence.
- The disassembly showed instructions such as addiw and bnez.
- The program executed successfully in the Spike simulator.

**Result:**

The RISC-V program was successfully compiled, disassembled, and executed using Spike. The output was 5050.

### Lab 3: Debugging with Spike

**Aim:** To understand instruction execution and observe register changes using the Spike debugger.

**Command:**
```bash
spike -d pk sum1ton.o
```

**Commands used inside Spike:**

| Command | Purpose |
|---|---|
| until pc 0 100b0 | Run until the specified PC address |
| reg 0 a2 | Display register a2 |
| reg 0 sp | Display stack pointer |
| Enter | Execute the next instruction |
| q | Exit Spike |

**Observations:**
- The LUI instruction loaded an immediate value into a register.
- The ADDI instruction modified the stack pointer.
- The stack pointer decreased from 0x3ffffffb50 to 0x3ffffffb40.
- Instructions were executed one at a time.

**Result:**

Successfully debugged the RISC-V program and observed changes in registers and stack memory during instruction execution.

### Lab 4: Signed and Unsigned Number Ranges

**Aim:** To understand and verify the maximum and minimum values of signed and unsigned integer data types.

**Commands:**
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o unsignedHighest.o unsignedHighest.c

spike pk unsignedHighest.o

riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o signedHighest.o signedHighest.c

spike pk signedHighest.o
```

**Observations:**

| Data Type | Observed Value |
|---|---:|
| Unsigned 64-bit maximum | 18446744073709551615 |
| Signed 64-bit minimum | -9223372036854775808 |
| Signed 32-bit maximum | 2147483647 |
| Signed 32-bit minimum | -2147483648 |

**Result:**

Successfully verified the signed and unsigned integer ranges. The experiment demonstrated that the data type determines the numerical range.

### Lab 5: C Programming with Custom Assembly

**Aim:** To integrate a C program with a user-defined RISC-V assembly function and understand ABI-based function calling.

**Procedure:**
1. Create the C caller program.
2. Write a custom assembly function in load.s.
3. Pass function arguments through a0 and a1.
4. Perform the summation using assembly instructions.
5. Return the result through a0.
6. Compile both files and execute using Spike.

**Assembly Instructions:**
```asm
load:
    add  a4, a0, zero
    add  a2, a0, a1
    add  a3, a0, zero

loop:
    add  a4, a3, a4
    addi a3, a3, 1
    blt  a3, a2, loop

    add  a0, a4, zero
    ret
```

**Compilation:**
```bash
riscv64-unknown-elf-gcc -Ofast -mabi=lp64 -march=rv64i -o 1to9_custom.o 1to9_custom.c load.s

spike pk 1to9_custom.o
```

**Observations:**
- Initially, an invalid instruction named bit caused an assembly error.
- It was corrected using the valid RISC-V instruction blt.
- The C program successfully called the assembly function.
- The assembly function returned the summation result.

**Result:**

Output: Sum of numbers from 1 to 9 is 45.

Successfully integrated C programming with custom RISC-V assembly.

### Lab 6: Running on PicoRV32 (RV32IM)

**Aim:** To execute a RISC-V program on the PicoRV32 processor using RTL simulation and Icarus Verilog.

**Tools and Files:**
- picorv32.v
- testbench.v
- start.S
- start.ld
- riscv.ld
- syscalls.c
- load.S
- rv32im.sh
- 1to9_custom.c

**Procedure:**
1. Navigate to the RISC-V workshop lab directory.
2. Inspect the PicoRV32 processor RTL.
3. Check the Verilog testbench.
4. Make the simulation script executable.
5. Run the simulation script.
6. Observe the processor output and generated files.

**Commands:**
```bash
cd ~/riscv_workshop_collaterals/labs

chmod 777 rv32im.sh

./rv32im.sh
```

**Working Process:**

The simulation script performs the following operations:

1. Cross-compiles the C and assembly programs for RV32IM.
2. Links the required startup and support files.
3. Generates firmware.elf.
4. Converts the firmware into hexadecimal memory files.
5. Compiles the PicoRV32 RTL and testbench using Icarus Verilog.
6. Executes the RTL simulation.

**Observations:**

- The first simulation printed: Sum of number from 1 to 2 is 3.
- After modifying the C program, the next simulation printed: Sum of number from 1 to 3 is 6.
- The simulation displayed TRAP after program execution.
- The TRAP message indicated that the program reached its termination instruction.

**Result:**

Successfully executed the RISC-V program on the PicoRV32 RTL processor using Icarus Verilog.

## 6. Learning Outcomes

After completing this workshop, the following technical skills and concepts were learned:

1. Understood the complete compilation flow from C source code to machine instructions.
2. Gained practical knowledge of the RISC-V ISA and its instruction extensions.
3. Learned how to use native GCC and RISC-V cross-compilers.
4. Understood the impact of compiler optimization on generated assembly code.
5. Learned to inspect machine instructions using the RISC-V disassembler.
6. Gained experience in debugging programs using the Spike simulator.
7. Understood signed and unsigned integer representation and numerical ranges.
8. Learned the RISC-V ABI and register calling conventions.
9. Gained practical experience in integrating C programs with assembly functions.
10. Understood the relationship between ISA, RTL, synthesis, and physical design.
11. Learned how to execute RISC-V firmware using the PicoRV32 processor in RTL simulation.
12. Gained hands-on experience with Linux-based development tools and simulation workflows.

## 7. Key Outcomes and Achievements

The major achievements of the workshop are:

- Successfully compiled and executed a native C program.
- Successfully cross-compiled programs for the RISC-V architecture.
- Compared different compiler optimization levels.
- Analyzed generated assembly instructions.
- Observed register values and stack pointer changes using Spike.
- Verified 32-bit and 64-bit signed and unsigned numerical limits.
- Successfully called a custom assembly function from a C program.
- Corrected assembly instruction errors during debugging.
- Successfully executed firmware on the PicoRV32 processor through RTL simulation.

## 8. Experimental Results

| Lab | Experiment | Final Result |
|---|---|---|
| Lab 1 | Native GCC execution | Sum = 5050 |
| Lab 2 | RISC-V compilation and optimization | Successful compilation and Spike execution |
| Lab 3 | Spike debugging | Register and stack pointer changes observed |
| Lab 4 | Signed and unsigned ranges | Numerical limits verified |
| Lab 5 | C and custom assembly integration | Sum = 45 |
| Lab 6 | PicoRV32 RTL simulation | Sum = 3 and Sum = 6 |

**Overall Result:**

All six experiments were successfully completed. The workshop demonstrated the software compilation process, RISC-V instruction execution, debugging, assembly integration, and processor-level RTL simulation.

## 9. Limitations

The workshop has the following limitations:

1. **Simulation Environment:** The experiments were performed in a virtualized Ubuntu environment rather than on a physical RISC-V development board.

2. **Processor Scope:** The hardware-level experiment used the PicoRV32 RV32IM core, which does not demonstrate every feature of the RV64 architecture studied in the theoretical sections.

3. **Instruction Coverage:** Only selected RISC-V instructions and extensions were explored. The complete ISA was not implemented or tested.

4. **Optimization Analysis:** The optimization comparison focused on generated assembly and program execution. Detailed performance measurements, execution cycles, and memory usage comparisons were not performed.

5. **Hardware Verification:** The PicoRV32 experiment was limited to RTL simulation. FPGA implementation and physical silicon testing were not performed.

6. **Floating-Point Testing:** Floating-point instruction extensions were studied theoretically, but complete practical floating-point execution experiments were not included.

7. **Physical Design:** Synthesis, placement, routing, and physical layout implementation were studied conceptually but were not performed as part of these six experiments.

## 10. Conclusion

The RISC-V ISA, Toolchain and Simulation workshop provided practical knowledge of the RISC-V processor architecture and its software-to-hardware execution flow.

Through six experiments, we learned how to write C programs, compile them using native and cross-compilers, analyze generated assembly instructions, and debug execution using the Spike simulator.

The workshop also provided hands-on experience with signed and unsigned number representations, ABI-based function calling, and custom assembly programming.

Finally, executing RISC-V firmware on the PicoRV32 processor using Icarus Verilog helped us understand how software instructions are executed by hardware described using RTL.

Overall, this workshop strengthened our understanding of RISC-V architecture, compiler toolchains, assembly programming, debugging, and RTL simulation. It also provided a foundation for further learning in processor design, computer architecture, embedded systems, and VLSI design.

## 11. Future Scope

The workshop can be extended through the following activities:

- Implement additional RISC-V instructions and test their functionality.
- Perform detailed performance comparisons between optimization levels.
- Explore advanced RISC-V extensions.
- Implement and verify additional processor modules using Verilog.
- Perform FPGA-based implementation of the RISC-V processor.
- Explore synthesis, static timing analysis, and physical design.
- Develop more complex C and assembly-based applications.

## 12. References

- RISC-V Instruction Set Architecture documentation.
- RISC-V GNU Toolchain.
- Spike RISC-V ISA Simulator.
- PicoRV32 processor documentation.
- Icarus Verilog documentation.
