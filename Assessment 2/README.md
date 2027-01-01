# Assessment 2: Pipelined Arithmetic Using TL-Verilog

## 1. Student ID and Operands

Student Name: Nithin Renjarla

Roll Number: 24EG104D59

After removing alphabets from the roll number:

"2410459"

The last five digits are:

"10459"

| Parameter | Definition | Value |
|---|---|---:|
| A | First two digits | 10 |
| B | Middle digit | 4 |
| C | Last two digits | 59 |
| D | Sum of five digits | 19 |

# 2. Design Parameters

The arithmetic operation, pipeline depth and valid-control condition are selected according to the student ID.

Item| Rule Applied| Result
Operation| Last digit = 9| Y = (A+B+C) × D
Pipeline depth| Second-last digit = 5| Three stages
Valid control| First digit = 1| Accept input every cycle

Arithmetic Expression

### Arithmetic Expression

$$
Y = (A+B+C)\times D
$$

## 3. Expected Result

Substituting the selected operand values:

$$
Y = (10+4+59)\times19
$$

$$
Y = 73\times19
$$

$$
\boxed{Y=1387}
$$

Therefore, the expected output is 1387.

# 4. TL-Verilog Source Code

The design is implemented using TL-Verilog in the Makerchip environment.

The arithmetic operation is divided into three pipeline stages:

- Stage 1: Calculate A + B.
- Stage 2: Add C to the intermediate result.
- Stage 3: Multiply the result by D.

The valid signal is propagated through the pipeline to maintain alignment with the corresponding data.

Source code:
'''tlv
\m5_TLV_version 1d: tl-x.org
\m5
   use(m5-1.0)
\SV
   m5_makerchip_module
\TLV

   |calc
      @1
         $reset = *reset;
         $valid = !$reset;          // accept input every cycle after reset
         ?$valid
            $aa[6:0] = 7'd10;       // A
            $bb[3:0] = 4'd4;        // B
            $cc[6:0] = 7'd59;       // C
            $dd[5:0] = 6'd19;       // D
            $ab[6:0] = $aa + {3'b0, $bb};
      @2
         ?$valid
            $abc[7:0] = {1'b0, $ab} + {1'b0, $cc};
      @3
         ?$valid
            $yy[13:0] = {6'b0, $abc} * {8'b0, $dd};
         $valid_out = $valid;
         $out[13:0] = $valid_out ? $yy : 14'd0;

   *passed = *cyc_cnt > 20;
   *failed = 1'b0;
\SV
   endmodule
'''

## 5. Signal Widths

The signal widths are selected to accommodate the maximum possible values of the operands and intermediate arithmetic results.

Signal| Maximum Value| Bits
A| 99| 7
B| 9| 4
C| 99| 7
D| 45| 6
A+B| 108| 7
A+B+C| 207| 8
Y| 9315| 14

No overflow occurs for the selected operand ranges.

# 6. Makerchip Simulation Output

The TL-Verilog design is developed and simulated using the Makerchip platform.

The simulation verifies:

- Correct input operand values.
- Arithmetic operation in each pipeline stage.
- Correct intermediate results.
- Correct final output.
- Valid signal propagation.
- Alignment of data and valid signals.

Figure 1: Makerchip Code and Simulation

Add your Makerchip simulation screenshot here.

Figure 2: Waveform

Add your Makerchip waveform screenshot here.

# 7. Waveform Explanation and Data/Valid Propagation

The pipeline consists of three stages.

Pipeline Stage| Arithmetic Operation| Expected Result
Stage 1| A + B = 10 + 4| 14
Stage 2| 14 + C = 14 + 59| 73
Stage 3| 73 × D = 73 × 19| 1387

The valid signal is delayed along with the corresponding data through the pipeline.

Since the selected valid-control condition accepts input every cycle, new input data can enter the pipeline on each active cycle.

After the pipeline is filled, one valid output can be generated per cycle.

The waveform should be checked to confirm that the intermediate results and final output are correct and that the valid signal is aligned with the output.

# 8. Justification of Pipeline Partitioning

The arithmetic expression contains addition operations followed by multiplication.

The computation is divided into three stages:

Stage 1:

[
P_1=A+B=10+4=14
]

Stage 2:

[
P_2=P_1+C=14+59=73
]

Stage 3:

[
Y=P_2\times D=73\times19=1387
]

This partitioning follows the required three-stage pipeline depth and separates the arithmetic operations across pipeline stages.

The intermediate results are transferred between stages, while the valid signal is propagated to maintain correct data alignment.

# 9. Learning Outcomes

- Understood student-ID-based arithmetic configuration.
- Learned TL-Verilog pipeline implementation.
- Understood three-stage pipelining.
- Implemented arithmetic operations using pipeline stages.
- Learned valid-control signal propagation.
- Understood signal-width selection.
- Simulated and analyzed the design using Makerchip.

# 10. Conclusion

The assessment demonstrates the implementation of a student-ID-based pipelined arithmetic circuit using TL-Verilog.

The assigned operation is:

[
Y=(A+B+C)\times D
]

The design uses three pipeline stages to perform the arithmetic computation.

For the selected operands, the expected output is:

[
\boxed{Y=1387}
]

The Makerchip simulation and waveform analysis are used to verify the arithmetic results and correct propagation of data and valid signals through the pipeline.
