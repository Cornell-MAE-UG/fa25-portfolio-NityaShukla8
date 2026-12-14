---
layout: project
title: Wind Turbine Blade Design
description: Fluids and Heat Transfer Laboratory
technologies: [Autodesk Fusion, Ansys Fluent, MATLAB]
image: /assets/images/wind-turbine.jpg
---

**Project Overview:**

Our team designed and evaluated a three-bladed rotor for a small-scale wind turbine, with the primary objective of maximizing aerodynamic power extraction while maintaining structural integrity and satisfying manufacturing and operational constraints. The design was developed around a representative incoming wind speed of 5 m/s, selected using a Weibull wind-speed distribution to characterize the expected operating environment. In addition to maximizing the rotor's power coefficient (Cp), we aimed to establish an appropriate fixed operating speed that would allow the turbine to extract power efficiently without exceeding the limitations of the experimental equipment. Key design constraints included a maximum blade length of 6 inches, compatibility with a standardized 1-inch-radius hub, and a target peak-power rotational speed below 2,000 RPM. The blades also needed to withstand anticipated aerodynamic loading while remaining compatible with stereolithography (SLA) manufacturing using Accura 25 photopolymer resin. The project encompassed the complete engineering design process, including aerodynamic analysis, CAD development, structural evaluation, fabrication, and experimental testing in a wind tunnel to assess how closely the manufactured rotor performed relative to theoretical predictions.

<figure>
  <img src="{{ '/assets/images/overall-schematic.jpg' | relative_url }}" alt="Experimental Setup" style="width: 100%; max-width: 600px;">
  <figcaption><em>Figure 1: Overall experimental setup corresponding to design project.</em></figcaption>
</figure>

**Design Process:**

Our design process focused on balancing aerodynamic efficiency, structural reliability, and manufacturability when selecting the blade geometry and operating conditions. We selected a cambered NACA 4412 airfoil for its favorable lift characteristics at relatively low angles of attack and established a design angle of attack of 5.5°, corresponding to the peak of its lift-to-drag ratio curve. To maximize the rotor's swept area, we used the full allowable blade length of 6 inches, paired with the standardized 1-inch-radius hub. The blade incorporated a linear spanwise taper to approximate the ideal chord distribution while maintaining a practical manufacturing geometry, as well as spanwise twist to maintain the desired angle of attack as local blade velocity increased toward the tip. Based on previous experimental results for a similar NACA 4412 blade configuration, we selected a design tip speed ratio (TSR) of 5, corresponding to a target operating speed of approximately 1,300 RPM at the design wind condition. We developed a Fusion 360 CAD model to establish the final blade geometry and verify its dimensions, twist orientation, and compatibility with the hub attachment. A MATLAB-based blade element momentum (BEM) model was then used to estimate aerodynamic performance, rotor torque, and runaway speed under the expected operating conditions. We also conducted a structural analysis to evaluate blade bending stresses resulting from aerodynamic thrust, using the predicted loading and Accura 25 material properties to assess the design's structural margin. The analysis predicted a factor of safety of approximately 48, indicating that the blades could withstand the anticipated aerodynamic bending loads while remaining well within the operational constraints of the turbine.

<figure>
  <img src="{{ '/assets/images/blade-cad.jpg' | relative_url }}" alt="Wind Turbine Blade CAD" style="width: 100%; max-width: 600px;">
  <figcaption><em>Figure 2: CAD model of wind turbine blade geometry; isometric view along span of blade.</em></figcaption>
</figure>

**Testing Summary:**

Following fabrication, the blades were mounted on the turbine and evaluated experimentally in a wind tunnel at three incoming wind speeds: 4.5, 5.0, and 5.5 m/s. At each wind speed, we conducted a progressive torque brake sweep, beginning with minimal braking and gradually increasing the applied torque until the rotor approached stall or the equipment's operating limits. Wind velocity was measured using a Pitot tube and pressure transducer, while the B5Z magnetic brake measured shaft torque and rotational speed throughout each test. Multiple measurements were recorded at each brake setting to account for fluctuations in rotor operation. The collected data were subsequently used to calculate shaft power, power coefficient (Cp), and tip speed ratio, allowing us to evaluate the relationship between incoming wind speed, rotor performance, and aerodynamic efficiency. We also compared the experimental power curves and optimal operating conditions against predictions from our MATLAB BEM model. As expected, increasing wind speed resulted in greater power output, with peak shaft power increasing from approximately 0.326 W at 4.5 m/s to 0.723 W at 5.5 m/s. However, the experimentally observed optimal TSR averaged 6.43, approximately 29% higher than our design target of 5. Additionally, the BEM model significantly overpredicted absolute power output, likely due to limitations in the airfoil polar data at the low Reynolds numbers experienced by the blades, as well as unaccounted aerodynamic and mechanical losses. Despite these discrepancies, the experimental power coefficients were comparable to those of similar previously tested NACA 4412 blade configurations. The blades also maintained their structural integrity throughout testing and operated within the torque brake's limitations. Overall, the testing demonstrated that the final design achieved consistent aerodynamic performance while highlighting opportunities to improve the accuracy of theoretical modeling and future blade designs.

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

**My Contribution:**

I developed the project's context, objectives, and design constraints, establishing the aerodynamic, structural, manufacturing, and operational requirements that guided the team's design decisions. I also prepared the operating assumptions and hypotheses for our design evaluation, outlining the expected relationship between wind speed, rotor speed, torque, and power output, as well as the anticipated differences between theoretical and experimental performance. During the design phase, I created the Fusion 360 CAD model of the blade geometry, incorporating the selected airfoil profile, spanwise taper, and twist. During wind tunnel testing, I recorded experimental measurements, adjusted the magnetic torque brake settings throughout each test, and set the shaft motor frequency to establish the required operating conditions. These contributions supported the project's progression from initial design requirements through CAD development and experimental performance evaluation.
