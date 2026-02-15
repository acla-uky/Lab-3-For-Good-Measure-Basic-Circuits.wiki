# Laboratory Report for Lab 3 of BAE305 Spring 2026
# Lab 3 – For Good Measure: Basic Circuits
By: Ada Lasley and Allison Lundy

Submitted 2/16/2026
# Introduction - Ada


# Methods/Tests - Allison



<p align="center">
  <img width="380" height="315" alt="image" src= "https://github.com/user-attachments/assets/9811ddde-3a73-4d66-9613-a6ca6ecfae06" 
  <br>
  <em>
  <br> Figure 8. The connection of DMM to o-scope. </em>
</p>


# Results - Ada

Before constructing the simple soldered series circuit, we first used the DMM to measure the true resistance of each resistor to ensure that each component was within tolerance. After setting up the circuit and connecting it to the power supply, we then measured the voltage drop over each resistor.

**Table 1: Series Circuit Resistors**
|Resistor | Stated Value (ohms) | True Value (ohms) | Voltage Drop (V)|
|:-- | :--: | :--: | --:|
|R1 | 1000 | 980 | 1.199|
|R2 | 2200 | 2180 | 2.659|
|R3 | 5100 | 5034 | 6.138|

After measuring the voltage drop over each resistor, we used the DMM to measure the current in the circuit. The current was 1.23 amps.

Next, we used the DMM to measure the true value of the resistors that we would be using in the parallel circuit to ensure that each was within tolerance. After constructing the circuit, we then measured the voltage across each resistor.

**Table 2: Parallel Circuit Resistors**
|Assigned Values (kohm) | Measured Values (kohm) | Voltage Across (V)|
|:-- | :--: | --:|
|4.7 | 4.749 | 8.48|
|6.8 | 7.19 | 1.121|
|15 | 15.21 | 2.375|
|220 | 230.1 | 3.502|
|2.2 | 2.168 | 3.503|

Following this, we used the DMM to measure the currents in the parallel circuit.

**Table 3: Parallel Circuit Currents**
|Current Label | Measured Value (A) |
|:-- | --:|
|I1 | 0.0018|
|I2/3 | 0.00017|
|I4 | 0.0000153|
|I5/L | 0.00162|

Next, using the measured currents and resistances, we calculated the expected voltage using Ohm's Law and the power dissipated by each resistor using [INSERT EQUATION HERE]. Note that, because they are in series, we were able to combine R2 and R3 into one conceptual resistor.

**Table 4: KVL**
|Voltage | Measured   Voltage (V) | Resistor (ohms) | Calculated   Voltages (V) | Power Dissipated (W)|
|:-- | :--: | :--: | :--: | --:|
|V1 | 8.48 | 4749 | 8.7482| 0.01538676 |
|V2 | 3.5 | 22400 | 3.808 | 0.00064736 |
|V3 | 3.502 | 230100 | 3.52053 | 5.38641E-05 |
|V4 | 3.503 | 2168| 3.51216| 0.005689699 |

Using the same equation, we would expect the power supply to deliver a power of .021582 W, which aligns with the sum of power dissipated by the circuit components being .02178 W.

[FIGURE OUT THEVENIN NORTON STUFF]

**Table 5: Thevenin and Norton**
|  | Measured | Calculated
|:-- | :--: | --:|
|Voltage across R4 (Vth) | 9.71 |  |
|Norton Current (In) | 0.00253 |  |
|Equivalent Resistance (Rth/Rn) | 25180 |  |











# Discussion - Allison 


# Conclusion - Ada



