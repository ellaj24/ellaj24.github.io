---
title: "Skateboard Truck"
excerpt: "A skateboard truck optimized with generative design."
header:
  image: /assets/img/header.png
  teaser: /assets/img/header.png
gallery:

---

# Discussion

## Powder bed fusion and generative design

Generative design is a method of designing components based on a set of structural and geometric requirements. Rather than manually determining where material should be placed, the user defines the loads, constraints, preserve geometries, and obstacle geometries, and the software determines where material is necessary. Because the resulting geometries are often organic and irregular in shape, they can be difficult to manufacture using traditional methods. Powder bed fusion allows for the fabrication of these complex geometries as material is fused together layer by layer. Thus, the pairing of these two technologies allows for the design and fabrication of lightweight components with fewer geometric limitations.

An additional advantage of generative design is its ability to reduce the number of components in an assembly. In 2018, [General Motors worked with Autodesk](https://blogs.autodesk.com/inthefold/how-gm-and-autodesk-use-generative-design-for-vehicles-of-the-future/) to redesign a seat bracket to which seat belts are fastened. Engineers defined the required connection points, strength, and mass of the bracket, and over 150 design options were generated. The selected design consolidated eight separate components into a single 3D-printed component that was 40% lighter and 20% stronger than the original assembly. In automotive applications, reducing mass is desirable as it can reduce fuel consumption and increase the range of electric vehicles. Additionally, reducing the number of components reduces the number of connections between parts and the amount of assembly required. This is similar to what was done in this project, as the truck hanger and motor mounting plate were combined into a single component.

## Determining the load cases

To determine the loads applied to my model, I considered the forces the truck would experience during normal riding as well as during more extreme situations. Because the exact forces experienced by the truck are unknown, many of the values used were estimations.

To account for the weight of the rider and skateboard, a total mass of 100 kg was assumed. Assuming the weight is evenly distributed between the four wheels, a force of approximately 250 N was applied to each axle end. To account for turning, lateral forces of 200 N were applied along the axle, assuming a lateral acceleration of 0.8g. Additionally, to account for a wheel hitting a bump or curb, a force four times the static wheel load (1000 N) was applied to each axle end in separate load cases.

The motor torque of 8 N·m was given in the assignment. Using the pitch radius of the 18-tooth motor pulley, the difference in belt tensions was calculated to be approximately 559 N. To account for belt pretension, a radial force of 800 N was assumed and applied to both the motor and wheel pulley locations in opposing directions. Remote forces were used to account for the distance of the motor pulley and the center of mass of the motor from the mounting plate.

It was also necessary to consider which forces would occur simultaneously. For example, because a rider would be standing on the skateboard while the motor is operating, the rider's weight was included in the motor drive load case. A separate load case was created for regenerative braking, in which the direction of the motor torque was reversed.

To improve this process, forces and accelerations could be measured while riding the skateboard under different conditions. This would allow for more accurate load magnitudes and reduce the number of assumptions made.

## Comparison of AlSi10Mg and 17-4 PH stainless steel

Both materials were studied using the same loads, constraints, unrestricted manufacturing method, and minimum safety factor target of 2. The following values were obtained from the final converged outcomes in Fusion 360.

| Property | AlSi10Mg Aluminum | 17-4 PH Stainless Steel |
|---|---:|---:|
| Mass (kg) | 0.231 | 0.197 |
| Volume (mm³) | 86,591.215 | 25,309.049 |
| Maximum von Mises stress (MPa) | 120 | 269.241 |
| Minimum safety factor | 2.000 | 2.228 |
| Maximum displacement (mm) | 0.743 | 1.196 |
| Number of iterations | 31 | 28 |

Although stainless steel has a much greater density than aluminum, the stainless steel outcome was approximately 14.7% lighter than the aluminum outcome. The greater strength of stainless steel allowed the software to generate a design with approximately 70.8% less material by volume. This difference can also be seen in the resulting geometries, as the stainless steel outcome consists of thinner structures and larger open regions than the aluminum outcome.

Both outcomes met the minimum safety factor requirement of 2. However, the stainless steel outcome had a greater maximum displacement despite having a higher safety factor. Thus, although the stainless steel outcome was lighter and had a greater margin against yielding, the aluminum outcome experienced less deformation under the applied loads. This demonstrates that minimizing mass does not necessarily result in the stiffest design.

## Critique of generative design

One limitation I encountered while using generative design was that the software does not consider how components are assembled unless the space required for assembly is defined as obstacle geometry. For example, one of my initial outcomes had a bump between the two bearing locations on the axle. Although the bearings could theoretically sit in their designated locations, the inner bearing could not be slid onto the axle. Thus, additional obstacle geometry was necessary to restrict material from being generated between the bearings.

Another limitation is that the generated geometries are not necessarily easy to manufacture. In a [study conducted by NASA](https://ntrs.nasa.gov/citations/20220012523), several limitations of metal additive manufacturing were discussed, including poor dimensional tolerances relative to CNC machining, greater surface roughness, and material properties that vary depending on the printing process. Thus, additional machining and testing may be necessary.

I think generative design is most useful in applications where minimizing weight and reducing the number of components are of great importance, such as in the aerospace and automotive industries. However, for simpler components, the time required to define the geometries, determine the loads, and generate outcomes may not be worth the benefits. Although generative design can reduce the amount of manual modeling required, it is still necessary for the user to understand how the component functions and ensure that the resulting design is practical.

# Generative Design Study Specifications

| Parameter | Value |
|---|---|
| Objective | Minimize mass |
| Minimum safety factor | 2 |
| Manufacturing method | Unrestricted |
| Materials | AlSi10Mg Aluminum and 17-4 PH Stainless Steel |
| Structural constraints | Fixed pivot and kingpin/bushing support interfaces |
| Number of load cases | 6 |

# Loads

| Name | Magnitude | Location | Rationale |
|---|---|---|---|
| Rider + Board Weight | 250 N per axle end (500 N total) | Cylindrical bearing-seat faces at both axle ends, perpendicular to the deck | Assuming a combined rider and board mass of 100 kg, the total weight is 981 N, rounded to 1000 N. Dividing by 2 trucks and 2 axle ends per truck gives approximately 250 N per axle end. |
| Lateral Carving | 200 N per axle end (400 N total) | Axial bearing load-transfer faces at both axle ends, parallel to the axle | Assuming a lateral acceleration of 0.8g during aggressive carving, the total lateral force is 100 × 0.8 × 9.81 = 784.8 N. Assuming equal distribution across 2 trucks and 2 axle ends per truck gives approximately 196 N per axle end, rounded to 200 N. |
| Left Wheel Impact | 1000 N | Cylindrical bearing-seat faces at the left axle end, perpendicular to the deck | Simulates the left wheel encountering a curb or uneven surface. An assumed dynamic amplification factor of 4 is applied to the static wheel load of 250 N, resulting in an equivalent static impact load of 1000 N. |
| Right Wheel Impact | 1000 N | Cylindrical bearing-seat faces at the right axle end, perpendicular to the deck | Simulates the right wheel encountering a curb or uneven surface. Both sides are evaluated independently because the integrated motor mount creates an asymmetric hanger geometry. |
| Motor Drive Torque | 8 N·m (8000 N·mm) | Four preserved mounting pad faces, about the motor shaft axis | The Flipsky 6374 motor produces 8 N·m of torque, as specified in the assignment. The motor mounting plate must resist the reaction torque generated during propulsion. |
| Motor Pulley Belt Force | 800 N | Remote force at the center of the motor pulley, directed toward the wheel pulley | The 18-tooth motor pulley has a belt pitch of 5 mm, giving a pitch radius of 14.32 mm. Dividing the motor torque of 8000 N·mm by the pitch radius gives a belt tension difference of approximately 559 N. A resultant radial force of 800 N is assumed to account for belt pretension. |
| Wheel Pulley Belt Reaction | 800 N | Cylindrical bearing-seat faces at the motor-side axle end, directed toward the motor pulley | The timing belt pulls the motor and wheel pulleys toward each other. An opposing radial force of 800 N is applied to the motor-side axle to represent the belt force transferred through the wheel bearings. |
| Motor Weight | 8.5 N | Remote force at the approximate center of mass of the motor, directed toward the ground and transferred through the four motor mounting pads | Assuming a motor mass of 0.85 kg, the gravitational force is 0.85 × 9.81 = 8.34 N, rounded to 8.5 N. The remote force accounts for the bending moment caused by the offset between the motor's center of mass and the mounting plate. |
| Regenerative Braking Torque | 8 N·m (8000 N·mm) | Four preserved motor mounting pad faces, about the motor shaft axis, opposite to propulsion torque | During regenerative braking, the motor applies torque opposite to the direction of propulsion. A maximum braking torque equal to the specified driving torque of 8 N·m is assumed. Rider weight, motor weight, and radial belt forces remain applied simultaneously. |

# Rendering of the Completed Assembly

![Rendering of the Completed Longboard Assembly](/assets/img/squareassembly.png)

# Motor and Truck Movement

## Motor and Pulley Operation

![Motor and Pulley Operation](/assets/img/motor.gif)

## Truck Rotation and Turning

![Truck Rotation and Turning](/assets/img/rotate.gif)

# Physical SLS Printed Prototype

## Standalone Printed Truck Hanger

![Standalone Printed Truck Hanger](/assets/img/alone.jpeg)

## Assembled Truck – Front View

![Assembled Truck Front View](/assets/img/assembledfront.jpeg)

## Assembled Truck – Side View

![Assembled Truck Side View](/assets/img/assembledside.jpeg)

# CAD Models

## Steel Model

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfdbf1e708145c2fa7?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

## Aluminum Model

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf235c6ff1ce9a6c2b?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>
