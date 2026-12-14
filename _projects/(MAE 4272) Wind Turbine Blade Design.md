---
layout: project
title: Wind Turbine Blade Design
description: Fluids and Heat Transfer Laboratory
technologies: [Autodesk Fusion, Ansys Fluent, MATLAB]
image: /assets/images/wind-turbine.jpg
---

**Project Overview:**

Our team designed and evaluated a three-bladed rotor for a small-scale wind turbine, with the goal of maximizing aerodynamic power extraction while maintaining structural integrity and meeting manufacturing and operational constraints. The design was developed around a representative wind speed of 5 m/s, selected using a Weibull wind-speed distribution. Key constraints included a maximum blade length of 6 inches, compatibility with a standardized 1-inch-radius hub, and an operating speed below 2,000 RPM. The project involved the complete engineering design process, from aerodynamic modeling and CAD development to structural analysis, fabrication, and experimental validation in a wind tunnel.

**Design Process:**

We selected a cambered NACA 4412 airfoil for its favorable lift characteristics at relatively low angles of attack, with a design angle of attack of 5.5°. The blade incorporated a linear spanwise taper to approximate the ideal chord distribution while remaining practical to manufacture, along with spanwise twist to maintain the desired angle of attack as local blade velocity increased toward the tip. We selected a design tip speed ratio (TSR) of 5 based on previous experimental results, corresponding to a target operating speed of approximately 1,300 RPM. The blade geometry was modeled in Fusion 360 and evaluated using a MATLAB-based blade element momentum (BEM) model to predict aerodynamic performance, rotor torque, and runaway speed. A separate structural analysis evaluated bending stresses caused by aerodynamic thrust. Using Accura 25 photopolymer resin properties, the analysis predicted a factor of safety of approximately 48, indicating that the design could withstand the anticipated loading.

**Testing Summary:**

The manufactured blades were evaluated in a wind tunnel at three incoming wind speeds: 4.5, 5.0, and 5.5 m/s. At each condition, the rotor was tested through a progressive torque brake sweep, beginning at minimal braking and increasing the applied load until the rotor approached stall. Wind velocity was measured using a Pitot tube and pressure transducer, while the magnetic brake recorded shaft torque and rotational speed. These measurements were used to calculate shaft power, power coefficient (Cp), and tip speed ratio, allowing experimental performance to be compared against theoretical predictions. Peak shaft power increased from approximately 0.326 W at 4.5 m/s to 0.723 W at 5.5 m/s. The experimentally observed optimal TSR averaged 6.43, compared with the design target of 5. Although the BEM model overpredicted absolute power output, the experimental results followed the expected performance trends and were comparable to previously tested NACA 4412 blade designs. The blades also maintained structural integrity throughout testing and remained within the equipment's operating limits.

**My Contribution:**

I developed the project's context, objectives, and design constraints, establishing the aerodynamic, structural, manufacturing, and operational requirements that guided the team's design decisions. I also prepared the operating assumptions and hypotheses for our design evaluation, outlining the expected relationship between wind speed, rotor speed, torque, and power output, as well as the anticipated differences between theoretical and experimental performance. During the design phase, I created the Fusion 360 CAD model of the blade geometry, incorporating the selected airfoil profile, spanwise taper, and twist. During wind tunnel testing, I recorded experimental measurements, adjusted the magnetic torque brake settings throughout each test, and set the shaft motor frequency to establish the required operating conditions. These contributions supported the project's progression from initial design requirements through CAD development and experimental performance evaluation.

**Figures:**

<figure>
  <img src="{{ '/assets/images/blade-cad.jpg' | relative_url }}" alt="Wind Turbine Blade CAD" style="width: 100%; max-width: 600px;">
  <figcaption><em>Figure 1: CAD model of wind turbine blade geometry; isometric view along span of blade.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/overall-schematic.jpg' | relative_url }}" alt="Experimental Setup" style="width: 100%; max-width: 600px;">
  <figcaption><em>Figure 2: Overall experimental setup corresponding to design project.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/torque-rotation-rate.jpg' | relative_url }}" alt="Torque vs. Rotation Rate" style="width: 100%; max-width: 600px;">
  <figcaption><em>Figure 3: Torque applied by the brake versus rotation rate at free-stream wind speeds of 4.5, 5.0, and 5.5 m/s. Each point is the mean of 4–6 samples taken at one brake setting, and error bars show ±1 standard deviation.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/power-rotation-rate.jpg' | relative_url }}" alt="Power vs. Rotation Rate" style="width: 100%; max-width: 600px;">
  <figcaption><em>Figure 4: Power curves for free-stream wind speeds of 4.5, 5.0, and 5.5 m/s. Each point is the mean of 4–6 samples taken at one brake setting, and error bars show ±1 standard deviation.</em></figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/model-measured.jpg' | relative_url }}" alt="Measured-Model" style="width: 100%; max-width: 600px;">
  <figcaption><em>Figure 5: Predicted and measured shaft power at 5 m/s. Model predictions were computed using a blade element momentum model with NACA 4412 polar data at Re = 50,000.</em></figcaption>
</figure>
