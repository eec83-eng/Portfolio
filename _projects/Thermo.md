---
layout: project
title: Thermodynamics Portfolio
description: Designing an automobile air conditioner using refrigerant R-1234yf
technologies:
  - Thermodynamics, air conditioner design, vapor-compression refrideration cycle
featured: true   # change to true to always show this project on your home page
image: /assets/images/coverr1234yf.png
imagealt: Image shows picture of refrigerant R-1234yf
---

> 📄 **Refriderant** R-1234yf

![Objective Thermo]({{ "/assets/images/Objective_Thermo.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**1. System description and assumptions**

 ![System]({{ "/assets/images/System.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

 The following design is built on the following assumptions:
 - Steady-state operation
 - Negligible pressure losses in the evaporator, condenser, and connecting lines
 - Saturated vapor enters the compressor (zero suction superheat)
 - Saturated liquid leaves the condenser (zero liquid subcooling)
 - The expansion valve is isenthalpic: h<sub>4</sub> = h<sub>3</sub>
 - Compressor isentropic efficiency is 75% for both refrigerants
 - Changes in kinetic and potential energy are negligible

**2. Fixed design requirements**

The following requirements apply to the original R-134a system and the replacement R-1234yf
system
 ![Fixed design requirements]({{ "/assets/images/Fixed_Req.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

For this exercise, both saturation temperatures are held fixed during the refrigerant conversion.
In an actual automobile, the condenser temperature is influenced by ambient temperature,
condenser airflow, and heat-rejection rate. Holding it fixed here isolates the effects of changing
refrigerant.

**3. R-134a baseline: supplied operating conditions and results**

bundle exec jekyll serve![Saturation pressures]({{ "/assets/images/Sat_Pres.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

*R-134a state properties*
State 1 is saturated vapor at 5<sup>◦</sup>C. State 3 is saturated liquid at 50<sup>◦</sup>C. The property values
are:


![State Properties]({{ "/assets/images/R-134a_state_properties.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

*R-134a performance calculations*

![Performance Calculations]({{ "/assets/images/Perf_calc.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![Performance Calculations]({{ "/assets/images/Cont.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

**R-134a baseline summary**

![Baseline Summary]({{ "/assets/images/Base.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}


**4. Student assignment: redesign using R-1234yf**

The manufacturer now wishes to replace R-134a with R-1234yf. The replacement system
must maintain the same evaporator cooling capacity and the same evaporator and condenser
saturation temperatures.

Use the supplied R-1234yf property tables. Do not use R-134a property values for the
R-1234yf calculations. All enthalpies, entropies, and specific volumes must come from the
R-1234yf tables.

**Part A: Determine the R-1234yf operating pressures**
1. From the R-1234yf saturated-temperature table, determine the evaporator pressure at 5<sup>◦</sup>C.
![A1]({{ "/assets/images/A1.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

2. Determine the condenser pressure at 50<sup>◦</sup>C.
![A2]({{ "/assets/images/A2.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

3. Calculate the compressor pressure ratio. Compare it with the R-134a pressure ratio
![A3]({{ "/assets/images/A3.png" | relative_url }}){: style="width: 35%; height: auto; display: block;"}
R-134a is 3.64 which is larger than for our new R-1234yf, because R-1234yf has a higher evaporator pressure and a lower condenser pressure


**Part B: Determine the four thermodynamic states**
1. State 1: Determine h1, s1, and v1 for saturated R-1234yf vapor at 5 ◦C.
Calculate the compressor pressure ratio. Compare it with the R-134a pressure ratio
![B1]({{ "/assets/images/B1.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

2. State 3: Determine h3 for saturated R-1234yf liquid at 50 ◦C.
![B2]({{ "/assets/images/B2.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

3. State 4: Apply the isenthalpic expansion-valve relation, h4 = h3. Determine the
quality x4 at the evaporator pressure.
![B3]({{ "/assets/images/B3.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

4. State 2s: At the condenser pressure, use s2s = s1 to determine the isentropic compressor
discharge enthalpy h2s. You may need to interpolate in the R-1234yf superheated-vapor
table. Check whether this state is in the superheated region or inside the saturation
dome.
![B4]({{ "/assets/images/B4.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

5. State 2: Use the specified compressor isentropic efficiency of 0.75 to determine the
actual discharge enthalpy h2
![B5]({{ "/assets/images/B5.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}


**Part C: Calculate R-1234yf system performance**

*Calculate the following quantities:*
1. Refrigeration effect, qe = h1 − h4.
![C1]({{ "/assets/images/C1.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

2. Required refrigerant mass flow rate, using ˙Qe = 6.50 kW.
![C2]({{ "/assets/images/C2.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

3. Compressor power, ˙Wc = ˙m(h2 − h1).
![C3]({{ "/assets/images/C3.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

4. Cooling COP, COPR = ˙Qe/ ˙Wc.
![C4]({{ "/assets/images/C4.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

5. Condenser heat-rejection rate, ˙Qc = ˙Qe + ˙Wc.
![C5]({{ "/assets/images/C5.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

6. Compressor inlet volumetric flow rate, ˙V1 = ˙mv1.
![C6]({{ "/assets/images/C6.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}


**Part D: Evaluate the conversion**

*Compare your R-1234yf results with the R-134a baseline. Address each of the following:*

<ins>*1. How much does the required refrigerant mass flow rate change (in percent)?*</ins>
There is an increase by 33.6%
**insert image**
![D1]({{ "/assets/images/D1.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

<ins>*2. How much does the compressor inlet volumetric flow rate change (in percent)?*</ins>
![D2]({{ "/assets/images/D2.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
Answer: 14.8%

<ins>*3. If compressor speed and volumetric efficiency remain unchanged, what change in compressor displacement would be required to maintain the same cooling capacity?*</ins>
![D3]({{ "/assets/images/D3.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

<ins>*4. How does compressor power change?*</ins>
![D4]({{ "/assets/images/D4.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

<ins>*5. How does the cooling COP change?*</ins>
![D5]({{ "/assets/images/D5.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

<ins>*6. How does the condenser heat-rejection requirement change?*</ins>
![D6]({{ "/assets/images/D6.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

<ins>*7. Which operating pressures change, and by how much?*</ins>
![D7]({{ "/assets/images/D7.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

<ins>*8. Based on your calculations, explain why changing refrigerant may require changes to the compressor and expansion valve even when the cooling capacity and evaporator temperature are unchanged*</ins>

While we can see that the condensor and evaporator pressures differ only slightly between R-134a and R-1234yf, R-1234yf has a lower refrigeration effect which means that more refrigerant has to circulate to have the same effect. Because mroe refridgent is moving through the system, it needs a higher compressor displacement which takes more power, lowering the cooling COP and increasing the condenser heat rejection. Another thing to take into consideration is that the expansion valve has to deal with this as well, refering to the higher mass flow rate and higher vapor fraction leaving the valve, so while the pressures seam close, there are still differences that need to be taken into consideration.


**Table Summary**
![Table Summary Extra Calc]({{ "/assets/images/tsumcalc.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![Table Summary1]({{ "/assets/images/tsum1.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![Table Summary2]({{ "/assets/images/tsum2.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
![Table extraint]({{ "/assets/images/extr.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
