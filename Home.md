# Laboratory Report for Lab 3 of BAE305 Spring 2026
# Lab 3 – For Good Measure: Basic Circuits
By: Ada Lasley and Allison Lundy

Submitted 2/16/2026
# Introduction
The goals of this lab are to successfully solder a series circuit, measure its currents and voltages, then construct a prototype circuit on a breadboard and measure currents and voltages in order to verify Kirchhoff’s Voltage Law (KVL), Kirchoff's Circuit Law (KCL), Thevinin, Norton, and the superposition theorem. In this lab, we learned how to properly solder circuit components, successfully soldered our series circuit, and measured it using a DMM. We also created the parallel circuit with the breadboard and were able to use the DMM to verify the Thevenin voltage and resistance, though our collected data did not line up with our calculated value for the Norton current.

# Methods/Tests
The first part of this lab was to learn how to effectively solder. This task was completed on a redboard as seen in Image 1. The method that we followed was provided in a tutorial page via the lab manual, and it essentially consisted of heating the copper lines on the redboard itself, then holding the soldering iron to one side of the element being connected and the solder being held against the other. This practice can be seen in Image 2. For this section of the lab, we heated our soldering iron to 550 degrees. One thing that was essential was making sure the soldering iron was clean before starting the next spot, which was done by jabbing the hot iron into the ball of twisted brass. We were also told outside of the tutorial document that it may be helpful to test a bit of the soldering wire on the hot iron before starting, so that was performed as well. Before soldering the resistors in place, we measured the resistance of each one using the DMM to make sure it was within tolerance. For our final soldered product, we followed the circuit diagram provided in the lab manual to solder the circuit as seen below in image 3.  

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

The second objective of this lab was to effectively analyze Kirchhoff’s voltage law (KVL) and Kirchhoff’s current law (KCL), and to apply Thevenin’s and superposition theorems to the analysis of electrical circuits. This was first done with our previously soldered circuit. The Direct Current Power Supply (DCPS) was used as the voltage source for this part, and it supplied 10V. The voltage drop across each resistor was measured and recorded. We measured each resistor by placing the Digital Multimeter (DMM) in parallel with the element being analyzed as can be seen below in Image 4. The equivalent resistance of the circuit was measured by connecting the positive and negative terminal wires to the respective DMM clamps as seen in Image 5. The overall current for this circuit was also measured with the DMM by connecting the DMM in series with the DCPS and terminal wire of the circuit. Image 6 displays this method. 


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

Next, we built another circuit on a prototyping breadboard that did not require soldering. The reference circuit provided in the lab manual can be seen below in Image 7. The physical circuit built can be seen in the following images of analysis. Before construction, we measured the resistance of each resistor using the DMM to ensure that it fell within tolerance. In doing so, we discovered that we had been given a 200kOhm resistor instead of a 220 kOhm resistor, and were able to swap it out for the correct value before constructing our circuit. The voltage drop across all resistors was measured using the DMM, with the clamps of the DMM connected directly to the legs of the resistors. An example reading is shown in Image 8 across R2 and R3. Then, the current across each resistor was measured by connecting the DMM in series with each. When we initially measured the currents, it gave us a very low value of .03 mA, and when the calculated voltages didn't line up with the measured voltages, we knew that something had gone wrong. It turns out that the current of the largest resistor was so low that it could not be measured correctly on the mA reading setting, and we had to read it instead with the uA setting. Once we changed the settings and measured it with more accuracy, the calculated voltage matched the measured voltage. Image 9 shows this current measuring method on R1. With these values, Ohm’s law can be applied to KVL and KCL to compare expected versus measured values. 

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



Lastly, the concept of Thevenin and Norton analysis was analyzed and compared against real life data. According to the lab manual, “Thevenin’s Theorem states that all linear circuits, regardless of the number of components, can be expressed as a circuit with one equivalent voltage source and one equivalent resistance.” Therefore, we physically analyzed our circuit the same way we would on paper by removing the fifth resistor and measuring the voltage across R4. By measuring the terminals of the fourth resistor, we essentially short-circuited the circuit at its load terminals and were able to measure the Norton current. The last step was to measure the equivalent resistance of the whole passive circuit using the DMM. This was done by connecting the clamps of the DMM to the respective terminals of the circuit and can be seen below in Image 10.

<p align="center">
  <img width="404" height="550" alt="Screenshot 2026-02-16 at 2 41 25 PM" src="https://github.com/user-attachments/assets/ea1bfd33-4f61-46b6-8e61-f75048619936" />
<br>
  <em>
  <br> Image 10. Method of measurement of equivalent or total resistance on breadboard circuit </em>
</p>


# Results

Before constructing the simple soldered series circuit, we first used the DMM to measure the true resistance of each resistor to ensure that each component was within tolerance. After setting up the circuit and connecting it to the power supply, we then measured the voltage drop over each resistor.

**Table 1: Series Circuit Resistors**
|Resistor | Stated Value (ohms) | True Value (ohms) | Voltage Drop (V)|
|:-- | :--: | :--: | --:|
|R1 | 1000 | 980 | 1.199|
|R2 | 2200 | 2180 | 2.659|
|R3 | 5100 | 5034 | 6.138|

_Table 1. Displays the resistors' stated values, true measured values, and the measured voltage drop across them for Circuit 1._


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

_Table 2. Displays the resistors' stated values, true measured values, and the measured voltage drop across them for Circuit 2._

Following this, we used the DMM to measure the currents in the parallel circuit.

**Table 3: Parallel Circuit Currents**
|Current Label | Measured Value (A) |
|:-- | --:|
|I1 | 0.0018|
|I2/3 | 0.00017|
|I4 | 0.0000153|
|I5/L | 0.00162|

_Table 3. Displays the names given to each current in the circuit and the measured value of each in amperes._

Next, using the measured currents and resistances, we calculated the expected voltage using Ohm's Law $V=IR$ and the power dissipated by each resistor using $P=I^2*R$. Note that, because they are in series, we were able to combine R2 and R3 into one conceptual resistor with a value of 21.8 kOhms.

**Table 4: KVL**
|Voltage | Measured   Voltage (V) | Resistor (ohms) | Calculated   Voltages (V) | Power Dissipated (W)|
|:-- | :--: | :--: | :--: | --:|
|V1 | 8.48 | 4749 | 8.7482| 0.01538676 |
|V2 | 3.5 | 22400 | 3.808 | 0.00064736 |
|V3 | 3.502 | 230100 | 3.52053 | 5.38641E-05 |
|V4 | 3.503 | 2168| 3.51216| 0.005689699 |

_Table 4. Shows the expected and measured voltages, the measured resistances, calculated voltages using Ohm's Law, and the power dissipated across each resistor for Circuit 2_

Using the same equation, we would expect the power supply itself to deliver a power of .021582 W, which aligns with the sum of power dissipated by the circuit components being .02178 W.

After measuring the Thevenin resistance, Thevenin voltage, and Norton current using the DMM, we calculated the theoretical values for them using Kirchoff's Circuit Law and nodal analysis.

**Table 5: Thevenin and Norton**
|  | Measured | Calculated
|:-- | :--: | --:|
|Voltage across R4 (Vth) (V) | 9.71 |9.7012|
|Norton Current (In) (A) | 0.00253 |.0003856|
|Equivalent Resistance (Rth/Rn) (ohm) | 25180 |24535|

_Table 5. Displays the measured and calculated values for Vth, In, and Rth for Circuit 2_

While we saw that the measured values for V<sub>Th</sub> and R<sub>Th</sub> aligned with our calculated values, I<sub>N</sub> did not and was measured to be substantially higher than the expected value.

# Discussion
There was much to learn from this lab. From working out kinks in how to properly measure a value to how to properly calculate Thevenin voltage, much knowledge was gained. 

When inserting the truly measured values of the first circuit into KCL, the sum of currents is -5.3x10<sup>-6 </sup>A (rather than a perfect zero, as it would ideally be as stated by the law). However, this value is extremely close to zero, and as we are working with real materials that are imperfect, there is likely an unaccounted for resistance in wires that prevents this value from ever being a perfect zero. It is close enough that validating KCL can be done confidently. To support the likelihood that this small difference was due to natural resistance in the wires, we measured the resistance between each solder, none of the wire resistances were so far outside of the parasitic resistance of .3 ohms in order to suggest a bad solder.

For the second circuit, the comparison of a theoretical KVL to the physical application made sense as well. While the sum of voltages was not a perfect zero, it was extremely tiny, and the differences between our measured and calculated voltages were all negligible. This also makes it easy to confidently say KVL is supported in real life applications within some tolerance to account for imperfect material. 

The difference in the power delivered by the power supply and the power dissipated by every resistor was nearly equal, with the difference between the calculated power dissipated by the supply and the sum of the power dissipated by the resistor being .0001957 W. This makes sense because the equation for power is $P=I^2*R$, and KCL and KVL ensure the sum of voltages and currents equal zero respectively. The power dissipated in total should be equivalent to the power dissipated across each resistor because of this. 

Lastly, when calculating R<sub>Th</sub>, I<sub>N</sub>, and V<sub>Th</sub>, there was a difference between what we observed with the DMM and the calculated values. To find the Thevenin and Norton equivalents of a circuit, we took measurements at the terminals where a load would connect. To get the Thevenin voltage, the open-circuit voltage across those terminals was found (the voltage when nothing is connected to them). Then, to find the Thevenin resistance, all independent sources in the circuit were turned off (replacing voltage sources with wires and current sources with breaks) and the total resistance seen from the same two terminals was calculated. The Norton current is found by shorting the output terminals and measuring the current that flows through that short. Then, the relationships between them I<sub>N</sub>= V<sub>Th</sub>/R<sub>Th</sub> was used to check that both the Thevenin and Norton models describe the same circuit behavior. The numbers measured on our real circuit aligned closely with that of the calculation for Thevenin voltage and resistance; however, the measured current was vastly different from the value that we calculated. As the current is very small, the DMM's background readings could have easily overshadowed it. Additionally, there is the chance that, as we neglected to initially do when measuring the individual currents of this circuit, we forgot to switch the DMM from the less precise mA mode and into the more precise uA mode. This could have led to us getting an incorrect reading for In.

# Conclusion
In conclusion, we learned many things from this lab. One of the most important things that we learned was the proper technique for soldering a circuit board, and having done this lab we feel much better equipped for future circuit board construction. The next most important thing that we learned from this lab is to make sure that, when using a DMM, it is important to have it set to the correct reading scale. When we originally were reading the currents on the parallel circuit, we originally received the very low value of .03 mA, leading to our calculated voltages not lining up with our measured voltages. Because the largest resistor was so large, the current was too small for the mA setting on the DMM, and in order to get a more accurate reading, we had to change the DMM to uA, where it then was able to display the correct values for the currents. When it came to verifying the Thevenin and Norton equivalents, something went wrong only with our Norton equivalent. Discrepancies between the expected Norton value and the measured Norton value could have been caused by one or a combination of several factors—our two major candidates being the parasitic DMM eclipsing the actual low current value of around 3.85x10<sup>-4</sup> amps or the human error of us forgetting to switch the DMM onto uA mode for the final current reading. In order to fix this issue for next time, we would double check our multimeter settings every time that we are dealing with extra large resistances and extra small currents.



