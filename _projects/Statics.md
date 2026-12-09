---
layout: project
title: Statics and Mechanics of Solids Portfolio
description: Finding best materials and geometries for a truss design
technologies:
  - Statics and Mechanics
  - Google Spreadsheets
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge_waterloo.jpg
imagealt: Photograph of a Virginia bridge orriginally constructed in 1878 and rehabilitated, photographed in 2026.

---

> **Iron Pratt through-truss bridge** Originally constructed in 1878 and rehabilitated, photographed in 2026.

[Open my spreadsheet](https://docs.google.com/spreadsheets/d/1-VX4RXwzvqq9pgD5BJHzistPBCR94Fgr1MSAD4w81vg/edit?gid=492320380#gid=492320380){:target="_blank" rel="noopener noreferrer"}

**Inital Thought Process**

When designing my bridge, I thought about the different things that could be picked (cross-sectional shape, number of bottom members, material, cross-section dimensions, cross-section shape, etc.). With so many things to choose between, it is easy to become overwhelemd, with a process of this type, my approach is to first think about what the different factors impact. For this question, the most logical factor for me to choose was the cross section dimension, so that is where I started. But what values to pick? I knew that the length of the diagonal bar was around three meters so it makes sense for the cross-sectional dimensions to be square for the geometrical effect and for a good starting point and for the width to be much less than three meters so I picked 0.05 meters.

![Material]({{ "/assets/images/Material.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
*Image from spreadsheet of different conditions on left (bolded items are factors I selected) and conditions and final answer on right*


<br><br> 

![full body]({{ "/assets/images/full body.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
*Diagram of full truss of bridge*

<br><br> 

![spread]({{ "/assets/images/spread.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
*Diagram of weight distribution on single truss of bridge*

<br><br> 

*Following calculations performed to find forces due to pedistrian load divided by two to account for the weight distribution across both trusses*

P<sub>truss</sub> = 30/2 = 15kN

![rl]({{ "/assets/images/w.png" | relative_url }}){: style="width: 75%; height: auto; display: block;"}

![rl]({{ "/assets/images/rl.png" | relative_url }}){: style="width: 75%; height: auto; display: block;"}

![p]({{ "/assets/images/P.png" | relative_url }}){: style="width: 75%; height: auto; display: block;"}

![p]({{ "/assets/images/joint.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}


![p]({{ "/assets/images/length dia.png" | relative_url }}){: style="width: 25%; height: auto; display: block;"}

<br>

L<sub>d</sub> = 3.20m

L<sub>T</sub> = 5(4)+6(3.2) = 39.21m

<br>

A = bh

A = (0.05)(0.05)

A = 0.0025 m<sup>2</sup>


<br><br> 

**Method of Joints**
![method of joints]({{ "/assets/images/moj.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

<br><br> 

*The following calculations are based on method of joints to find forces and reactions:*

<br>

If the value is negative then it is in compression, if the value is positive then it is in tension.

![p]({{ "/assets/images/calc.png" | relative_url }}){: style="width: 50%; height: auto; display: block;"}

![p]({{ "/assets/images/selfw.png" | relative_url }}){: style="width: 50%; height: auto; display: block;"}

![p]({{ "/assets/images/fos.png" | relative_url }}){: style="width: 25%; height: auto; display: block;"}

![p]({{ "/assets/images/FOSb.png" | relative_url }}){: style="width: 25%; height: auto; display: block;"}


![p]({{ "/assets/images/pcrcalc.png" | relative_url }}){: style="width: 50%; height: auto; display: block;"}

![p]({{ "/assets/images/virt2.png" | relative_url }}){: style="width: 75%; height: auto; display: block;"}

**Finalized data**
![p]({{ "/assets/images/member.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}

![p]({{ "/assets/images/does.png" | relative_url }}){: style="width: 100%; height: auto; display: block;"}
As seen in the table above, the smallest FOS is 2.33 which is larger than the required FOS of 2, while not being too far over as to make it too expensive

*for formatting equations a screen shot of desmos graphing calculator was used