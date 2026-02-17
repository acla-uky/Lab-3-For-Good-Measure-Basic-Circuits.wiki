# Laboratory Report for Lab 3 of BAE305 Spring 2026
# Lab 3 – For Good Measure: Basic Circuits
By: Ada Lasley and Allison Lundy

Submitted 2/16/2026
# Introduction - Ada


# Methods/Tests - Allison
The first part of this lab was to learn how to effectively solder. This task was completed on a redboard as seen in image 1. The method followed was provided in a tutorial page via the lab manual, but it essentially consisted of heating the copper lines on the redboard itself, then holding the soldering iron to one side of the element being connected and the tin solder lead being held against the other. This practice can be seen in image 2 if it is looked at close enough. One thing that was essential was making sure the soldering iron was clean before starting the next spot. This was done by jabbing the hot iron into the ball of twisted brass. We were also told outside of the tutorial document that it may be helpful to test a bit of the tin soldering lead wire on the hot iron before starting, so that practice was performed as well. As far as what was being soldered, we followed the circuit diagram provided in the lab manual as well as below in image 3.  

<p align="center">
  <img width="380" height="375" alt="image" src= "
https://github.com/user-attachments/assets/83c9edb6-226b-4019-a71e-87587ec9ca8e"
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

The second objective of this lab was to effectively analyze Kirchhoff’s voltage law (KVL) and Kirchhoff’s current law (KCL), and to apply Thevenin’s and superposition theorems to the analysis of electrical circuits. This was first done with our previously soldered circuit. The Direct Current Power Supply (DCPS) was used as the voltage source for this part, and it supplied 10V. The voltage drop across each resistor was measured and recorded. We measured each resistor by placing the Digital Multimeter (DMM) in series with the element being analyzed. This method can be seen below in image 4. The equivalent resistance of the circuit was measured by connecting the positive and negative terminal wires to the respective DMM clamps as seen in image 5. The overall current for this circuit was also measured with the DMM by connecting the DMM in series with the DCPS and terminal wire of the circuit. Image 6 displays this method. 


<p align="center">
  <img width="501" height="600" alt="image" src= "https://github.com/user-attachments/assets/29a74d17-89bb-4690-b5d6-b73a9c40078d" />
<br>
  <em>
  <br> Image 4. Method of resistor measurement with Digital Multimeter </em>
</p> 

<p align="center">
  <img width="501" height="600" alt="image" src= "https://github.com/user-attachments/assets/918c50b9-16ef-41a6-95d6-7dcc567d2168" />
<br>
  <em>
  <br> Image 5. Equivalent resistance measurement method of soldered redboard </em>
</p> 

<p align="center">
  <img width="501" height="600" alt="image" src= "https://github.com/user-attachments/assets/0f055746-1b7d-44f6-9f63-479b26c1e1e9" />
<br>
  <em>
  <br> Image 6. Method of overall current of soldered circuit  </em>
</p> 


Next, we built another circuit on a prototyping breadboard that did not require soldering. The reference circuit provided in the lab manual can be seen below  in image 7. The physical circuit built can be seen in the following images of analysis. The voltage drop across all resistors was measured using the DMM. The clamps of the DMM were connected directly to the legs of the resistors. An example reading is shown in image 8 across R2 and R3. Also, the current across each resistor was measured by connecting the DMM in series with each. Image 9 shows this method on R1. With these values, Ohm’s law can be applied to KVL and KCL to compare expected versus real values. 

<p align="center">
  <img width="404" height="180" alt="Screenshot 2026-02-16 at 2 41 25 PM" src="https://github.com/user-attachments/assets/b28b5f29-8539-411b-a08a-e74203cb1caf" />
<br>
  <em>
  <br> Image 7. Reference circuit for the second objective provided via lab manual </em>
</p> 

<p align="center">
  <img width="404" height="550" alt="Screenshot 2026-02-16 at 2 41 25 PM" src="https://github.com/user-attachments/assets/836af4ec-36a5-40c5-802c-db6ccbf18b15" />
<br>
  <em>
  <br> Image 8. Method of measurement for voltage drop across resistors of breadboard circuit </em>
</p>

<p align="center">
  <img width="404" height="550" alt="Screenshot 2026-02-16 at 2 41 25 PM" src="https://github.com/user-attachments/assets/d8621b17-26e2-4a92-90d0-cfe95b5218f9" />
<br>
  <em>
  <br> Image 9. Method of measurement across individual resistors on breadboard circuit </em>
</p>



Lastly, the concept of Thevinin and Norton analysis was analyzed and compared against real life data. The lab manual states, “Thevenin’s Theorem states that all linear circuits, regardless of the number of components, can be expressed as a circuit with one equivalent voltage source and one equivalent resistance.” Therefore, we physically analyzed our circuit the same way we would on paper by making the fourth resistor the load bearing resistor by removing the fifth resistor. By measuring the terminals of the fourth resistor, we essentially short- circuited the circuit at its load and were able to measure the current. The last step was to measure the equivalent resistance of the whole passive circuit using the DMM. This was done by connecting the clamps of the DMM to the respective terminals of the circuit and can be seen below in image 10

<p align="center">
  <img width="404" height="550" alt="Screenshot 2026-02-16 at 2 41 25 PM" src="https://github.com/user-attachments/assets/ea1bfd33-4f61-46b6-8e61-f75048619936" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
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
There was much to learn from this lab. From working out kinks in how to properly measure a value to how to properly calculate Thevenin voltage, much knowledge was gained. 

When using the truly measured values in application of KCL, the sum of currents is -5.3x10<sup>-6 </sup>A (rather than a perfect zero). However, this value is extremely close to zero, and there is most likely an unaccounted for resistance in wires that prevents this value from ever being a perfect zero in actuality. It is close enough that validating KCL can be done confidently. To support the likelihood that this small difference was due to natural resistance in the wires, we measured the resistance between each solder, none of the wire resistances were so far outside of the parasitic resistance of .3 ohms in order to suggest a bad solder

On a similar note, the comparison of a theoretical KVL to the physical application made sense as well. While the sum of voltages was not a perfect zero, it was extremely tiny. This also makes it easy to confidently say KVL is supported in real life applications, as KCL was, as long as the expected values’ tolerances are slightly budging. 

The difference in the power delivered by the power supply and the power dissipated by every resistor was nearly equal. The difference was -5.14x10<sup>-6</sup>. This makes sense because the equation for power is P=VI, and KCL and KVL ensure the sum of voltages and currents equal zero respectively. The power dissipated in total should be equivalent to the power dissipated across each resistor because of this. 

Lastly, when calculating R<sub>Th</sub>, I<sub>N</sub>, and V<sub>Th</sub>, there was a difference in clarity of real world application to the theorems. To find the Thevenin and Norton equivalents of a circuit, the terminals where the load connects were considered. To get the Thevenin voltage, the open-circuit voltage across those terminals was found (the voltage when nothing is connected to them). Then, to find the Thevenin resistance, all independent sources in the circuit were turned off (replacing voltage sources with wires and current sources with breaks) and the total resistance seen from the same two terminals was calculated. The Norton current is found by shorting the output terminals and measuring the current that flows through that short. Then, the relationships between them I<sub>N</sub>= V<sub>Th</sub>/R<sub>Th</sub> was used to check that both the Thevenin and Norton models describe the same circuit behavior. The numbers measured on our real circuit aligned closely with that of the calculation for Thevenin voltage and resistance; however, the measured current was slightly off that of the calculated. We believe this is due to an internal DMM issue. The current is very small, so there is room for error in that measurement. 


# Conclusion - Ada



