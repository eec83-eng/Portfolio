---
layout: project
title: Thermodynamics Portfolio
description: Designing an automobile air conditioner using refrigerant R-1234yf
technologies:
  - Thermodynamics, air conditioner design, vapor-compression refrideration cycle
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge_waterloo.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

> 📄 **Pic name.** Pic shows ...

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

![Saturation pressures]({{ "/assets/images/Sat_Pres.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

*R-134a state properties*
State 1 is saturated vapor at 5 ◦C. State 3 is saturated liquid at 50 ◦C. The property values
are:


![State Properties]({{ "/assets/images/R-134a_state_properties.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}