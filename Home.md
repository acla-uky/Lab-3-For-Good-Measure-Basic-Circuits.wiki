# Laboratory Report for Lab 3 of BAE305 Spring 2026
# Lab 3 – For Good Measure: Basic Circuits
By: Ada Lasley and Allison Lundy

Submitted 2/16/2026
# Introduction - Ada


# Methods/Tests - Allison
The first part of this lab was to learn how to effectively solder. This task was completed on a redboard as seen in image 1. The method followed was provided via a link in the lab manual. It essentially consisted of heating the copper lines, also known as traces, on the redboard itself, then holding the soldering iron to one side of the element being connected and the tin lead being held against the other and fed until completion. This practice can be seen in image 2 if it is looked at close enough. One thing that was essential was making sure the soldering iron was clean before starting a new spot. This was done by jabbing the hot iron into the ball of twisted brass. We were also given a tip outside of the tutorial document that it may be helpful to test a bit of the tin soldering lead on the hot iron before starting, so that practice was performed as well. As far as what was being soldered to the board, we followed the circuit provided in the lab manual. A reference is shown below in image 3. 

<p align="center">
  <img width="380" height="375" alt="image" src= "https://github.com/user-attachments/assets/7c82bf32-349a-4682-a3f7-ab27d501293e"
<br>
  <em>
  <br> Image 1. Top view of redboard after circuit was completed and soldered </em>
</p>

<p align="center">
  <img width="380" height="375" alt="image" src="https://github.com/user-attachments/assets/7ac11135-2374-4d50-b4bf-2970cce27a3b"
<br>
  <em>
  <br> Image 2. Soldering technique on resistor </em>
</p>

<p align="center">
  <img width="201" height="203" alt="Screenshot 2026-02-15 at 3 20 16 PM" src="https://github.com/user-attachments/assets/484d8a98-d281-417b-8b38-e5be14d68fd1" />
<br>
  <em>
  <br> Image 3. Reference circuit diagram for circuit built on redboard </em>
</p>

The second objective of this lab was to effectively analyze Kirchoff's Voltage and Current Laws and to apply Thevenin's theorems to the analysis of circuits. This was first done with our previously soldered circuit. The Direct Current Power Supply (DCPS) was used as the voltage source for this part. The voltage drop across each resistor was measured and recorded. we measured each resistor by placing the Digital Multimeter (DMM)in series with the element being analyzed. This method can be seen below in image 4. 

<p align="center">
  <img width="501" height="600" alt="image" src= "https://github.com/user-attachments/assets/3fa9d6a5-57c3-41c8-9296-8e1c0097756f" />
<br>
  <em>
  <br> Image 4. Method of resistor measurement with Digital Multimeter on Resistor 3 from Image 3 </em>
</p> 

Next, we built another circuit on a prototyping breadboard that did not require soldering. The reference circuit provided in the lab manual can be seen below in image 5. The physical circuit build can be seen in the following images of analysis. The voltage drop across all resistors was measured using the DMM.

<p align="center">
  <img width="433" height="195" alt="Screenshot 2026-02-16 at 8 15 12 AM" src="https://github.com/user-attachments/assets/aecca192-2c58-432b-840d-1555225d0ecc" />
<br>
  <em>
  <br> Image 5. Reference circuit for the second objective provided via lab manual </em>
</p> 


Lastly, the concept of seven and Norton a was applied and compared against real life data. The lab manual states, "Devon theorem states that all in your circuits, regardless of the number of components, can be expressed as a circuit with one equivalent, voltage source, and one equivalent resistance." Theref by measuring the terminals of the fourth resistor, we essentially sort circuit at the circuit at its load and we're able to measure the current. The last step was to measure the equivalent resistance of the whole passive circuit using the DMM.

*THERE ARE MORE PICTURES I HAVE I JUST NEEDED TO FIGURE OUT WHERE TO USE THEM*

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



