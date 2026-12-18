---
title: "Skateboard Truck"
excerpt: "A skateboard truck optimized with generative design."
header:
  image: /assets/img/header.png

  teaser: /assets/img/squareassembly.png
gallery:
  - image_path: /assets/img/pliers_iteration.jpeg

   
---
## Loads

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

### Motor and Pulley Operation

![Motor and Pulley Operation](/assets/img/motor.gif)

### Truck Rotation and Turning

![Truck Rotation and Turning](/assets/img/rotate.gif)

## Physical SLS Printed Prototype

### Standalone Printed Truck Hanger

![Standalone Printed Truck Hanger](/assets/img/alone.jpeg)

### Assembled Truck – Front View

![Assembled Truck Front View](/assets/img/assembledfront.jpeg)

### Assembled Truck – Side View

![Assembled Truck Side View](/assets/img/assembledside.jpeg)

# CAD Model

## Steel Model
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfdbf1e708145c2fa7?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>

## Aluminum Model
<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cf235c6ff1ce9a6c2b?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>




{% include gallery caption="Iterations" %}
