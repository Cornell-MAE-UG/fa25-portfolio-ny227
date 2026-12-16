---
layout: project
title: MAE 4272 Blade Design Project
description: Assignment
image: /assets/images/heat-transfer.png
---

## MAE 4272 - Wind Turbine Blade Design and Testing
*Cornell University, Fall 2026	Team of 4: Zoe Matzkin, Rachel Ortiz, Toby Huynh, Nuo Xiang Yan*

<br>

### Project Overview

Our task was to design, print, and experimentally test a wind turbine blade to work optimally for a given metric given design constraints (size under 6 in, torque under 3.5 Ncm, and flexural strength of 55 MPa) within a certain wind speed distribution (modeled using a Weibull distribution with the constants k=5, c=5 m/s).

### Design Process
Our team decided to build a blade that had the best performance in terms of generating power. From this goal, we applied the available power formula on top of the Weibull probability distribution formula, which returned 5.35 m/s as the highest possible power extracted for that wind speed over time. As such, we decided to design our blade to perform optimally for that wind speed. Using formulas from Wilson et al., we estimated an ideal tip speed ratio of 3.6, which we increased to 4.5 at 1290 RPM to keep under the brake limit requirement while sacrificing as little power as possible. We then also used the same airfoil shape as we did in previous labs, NACA 4412, so that we could compare the results later. Using the data for the NACA airfoil, we then used optimum rotor theory to find our chord and twist values, giving a blade that tapers from 1.67 in to 0.68 in and twists from 31.9° to 0.3°. Our models predicted power generation of 3.55 W (Cp = 0.39), and a cantilever bending check gave a structural safety factor of about 14, well below the required threshold.

<figure>
  <img src="{{ "/assets/images/blade_cad.png" | relative_url }}" alt="CAD model of the wind turbine blade" style="max-width:100%;">
  <figcaption>CAD model of the final blade with depicted dimensions 6 in span, 31.9° root pitch to 0.3° tip pitch, and an axial depth about 0.68 in.</figcaption>
</figure>

<br>

### Testing and Results

We tested the blades in Cornell’s Big Blue wind tunnel at 3.7, 4.4, and 5.35 m/s. with torque and rotor speed logged through
LabVIEW. The planned protocol was to hold the rotor at 1290 rpm across wind speeds.
However, in practice the rotor stalled before it could be slowed to 1290 rpm at 5.35 m/s, so each
test became a torque sweep at fixed tunnel speed. The measured tunnel speeds were 3.75, 4.4 and
5.33 m/s. It would have been ideal to test a wind speed above 5.35 m/s, but we deemed this
unsafe and proceeded without it. At each of these wind speeds, we measured the wind speed, rotor speed, and torque produced while increasing the brake current (which increases the brake torque, slowing the rotor down until stall to produce a power curve). The power curves we obtained from these tests showed that at 5.35 m/s, the best measured power, 0.54 W, is about 15% of the predicted 3.55 W, and it
occurred at about 2170 rpm. We found that designing for a higher Reynolds number was the biggest cause of this discrepancy between power generation. The blade
operates at Re ≈ 30,000 at 1290 rpm, below the Re = 50,000 airfoil data used in the design, so its
boundary layer separates more easily and it stalls earlier.

### My Contribution

My contribution for this design project was largely involved with writing up the reports and double checking all of the calculations to see if assumptions held up and that the results were within bounds that we wanted them to be in. 

<figure>
  <img src="{{ "/assets/images/cp_expected_vs_measured.png" | relative_url }}" alt="Expected vs measured power coefficient vs rotor speed" style="max-width:100%;">
  <figcaption>Expected vs actual
performance. (a) Power predicted
at 1290 rpm by the blade element
analysis compared with the best
measured power at each wind
speed. (b) Power coefficient vs
rotor speed expected from the Wilson et al. correlation (dashed) and measured (solid), x mark the stalling points.</figcaption>
</figure>

[View Lab Report pdf]({{ "/assets/MAE_4272_Lab_Report.pdf" | relative_url }}).

