# 2-Stage Arithmetic Pipeline using TL-Verilog (Makerchip)

## ASSESSMENT @2

**Date:** 1 January 2027  
**Roll Number:** `24EG104B42`  
**Numeric Student ID:** `10442`  
**Pipeline Name:** `|calc`

---

## 1. Overview

This project implements a two-stage pipelined arithmetic design using **TL-Verilog (TLV)** in the **Makerchip IDE**.

The pipeline accepts one set of input operands every clock cycle and computes:

\[
Y = (A + B + C) \times D
\]

The design contains two pipeline stages, `@0` and `@1`:

- **Stage `@0`:** Loads the input operands and asserts the input-valid signal.
- **Stage `@1`:** Calculates the intermediate sum, performs the multiplication, and propagates the valid signal to the output.

## 2. Input Operand Calculation from Roll Number

**Roll Number:** `24EG104B42`  
**Numeric Student ID:** `10442`

The digits used for the calculation are:

| Digit | Value |
|---|---:|
| d1 | 1 |
| d2 | 0 |
| d3 | 4 |
| d4 | 4 |
| d5 | 2 |

The input operands are calculated using the same formulas:

- **A** = 10 × d1 + d2 = 10 × 1 + 0 = **10** (`0x0A`)
- **B** = d3 = **4** (`0x04`)
- **C** = 10 × d4 + d5 = 10 × 4 + 2 = **42** (`0x2A`)
- **D** = d1 + d2 + d3 + d4 + d5 = 1 + 0 + 4 + 4 + 2 = **11** (`0x0B`)

### Expected arithmetic result

\[
Z = A + B + C = 10 + 4 + 42 = 56
\]

\[
Y = Z \times D = 56 \times 11 = 616
\]

Therefore:

- **Z = 56** (`0x38`)
- **Y = 616** (`0x0268`)

## 3. Complete TL-Verilog Source Code

Paste the following code into the Makerchip editor:

```tlv
\m5_TLV_version 1d: tl-x.org
\m5

\SV
m5_makerchip_module

\TLV
   // Connect reset
   $reset = *reset;

   // Roll Number: 24EG104B42
   // Numeric Student ID: 10442
   // d1=1, d2=0, d3=4, d4=4, d5=2

   // Arithmetic expression:
   // Y = (A + B + C) * D

   |calc
      @0
         // FIRST PIPELINE STAGE
         // Input operands

         $A[7:0] = 10;
         $B[7:0] = 4;
         $C[7:0] = 42;
         $D[7:0] = 11;

         // Accept input every cycle
         $valid_in = 1'b1;

      @1
         // SECOND PIPELINE STAGE
         // Intermediate addition
         $Z[7:0] = $A + $B + $C;

         // Final multiplication
         $Y[15:0] = $Z * $D;

         // Valid output
         $valid_out = $valid_in;

   // Simulation completion
   *passed = *cyc_cnt > 40;
   *failed = 1'b0;

\SV
endmodule
```

## 4. Pipeline Architecture

| Pipeline Stage | Operation | Signals |
|---|---|---|
| `@0` | Load input operands and assert input-valid | `$A`, `$B`, `$C`, `$D`, `$valid_in` |
| `@1` | Calculate the sum, multiply by D, and propagate valid | `$Z`, `$Y`, `$valid_out` |

The pipeline accepts one input set per cycle. The intermediate sum is **56**, and the final multiplication result is **616**.

## 5. Simulation Results

The following values are shown in the Makerchip waveform viewer:

| Signal | Stage | Decimal | Hexadecimal |
|---|---:|---:|---:|
| `$A` | `@0` | 10 | `0x0A` |
| `$B` | `@0` | 4 | `0x04` |
| `$C` | `@0` | 42 | `0x2A` |
| `$D` | `@0` | 11 | `0x0B` |
| `$Z` | `@1` | 56 | `0x38` |
| `$Y` | `@1` | **616** | `0x0268` |

The simulation completion conditions are:

```tlv
*passed = *cyc_cnt > 40;
*failed = 1'b0;
```

The supplied waveform screenshot shows the steady-state output values `$Z = 0x38` and `$Y = 0x268`, with the valid signals asserted.

## 6. Makerchip Screenshots

### 6.1 Code and Simulation Overview

The screenshot shows the TL-Verilog source code for roll number `24EG104B42`, together with the generated Makerchip pipeline diagram.

![Makerchip code and simulation overview]<img width="1920" height="1020" alt="CODE" src="https://github.com/user-attachments/assets/6414cf50-d76e-4e8c-922d-6559dd6b2b1d" />


### 6.2 Simulation Waveform

The waveform displays the input operands and calculated outputs. The observed steady-state values are:

- `$A = 0x0A`
- `$B = 0x04`
- `$C = 0x2A`
- `$D = 0x0B`
- `$Z = 0x38` (56)
- `$Y = 0x268` (616)

![Makerchip simulation waveform]<img width="1920" height="1020" alt="WAVE_FORM" src="https://github.com/user-attachments/assets/5b81b295-408e-47e0-a927-a8bef3b90543" />


### 6.3 Pipeline Diagram

The Makerchip diagram shows the `/top` module containing the `|calc` pipeline. The input signals enter at stage `@0`, and the arithmetic and output logic are represented at stage `@1`.

<img width="1920" height="1020" alt="DIAGRAM" src="https://github.com/user-attachments/assets/1008bba3-c76d-4430-a647-976e61cf5c77" />


## 7. Conclusion

A two-stage arithmetic pipeline was implemented using TL-Verilog in the Makerchip IDE for roll number **24EG104B42**. The input operands were calculated from numeric student ID `10442`.

The design computes:

\[
Y = (10 + 4 + 42) \times 11 = 616
\]

The intermediate result is **Z = 56 (`0x38`)**, and the final output is **Y = 616 (`0x0268`)**. The Makerchip code, waveform, and pipeline diagram screenshots are included above as evidence of the implementation and simulation.
