---
layout: project
title: Bridge Design
description: Ithaca Tompkins Pedestrian Gorge Bridge
technologies:
  - Excel
featured: True   # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Schematic of Pedestrian Truss Bridge and Free Body Diagram
---
In order to design a safe and operational bridge it is crucial for the engineers to consider a number of different variables not just "the strongest material" per say. This is because there are different failure modes that could be experienced calling for differebunt paramaters in the design as a means to avoid these failures. Regarding a truss design, the members that the truss is made of are subject to 2 kinds of loading: Tension and Compression. For the members in Compression, extra consideration goes into the potential buckling failure mode which ends up being a function purely on the geometry and elastic modulus of the members themselves. Peeking into Euler's Buckling Equation for a pin-pin support it is apparent that the a large length greatly reduces the minimum load to cause the member to buckle. As such for the members in compression there are different ways to mitigate this while keeping a relatively simple design. Zero force members are often incorporated to effectively reduce the overall length of a member greatly improving its buckling resistance. Furthermore, when designing a bridge for a specific load case it is important to consider the influence of the weight of the components themselves. The entire structure must support these loading paramters as well as its own weight. This causes a somewhat circular / iterative design cycle wherein making the bridge handle the anticipated loads is not enough and extra support must be considered for its own weight without this significantly increasing the size of the memebers themselves. That is why I incorpoated a weight factor in the loading calculations so that the total load the members are designed to are made to account for its weight.

