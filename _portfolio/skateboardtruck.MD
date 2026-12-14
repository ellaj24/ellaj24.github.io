---
title: "Skateboard Truck"
excerpt: "A skateboard truck optimized with generative design."
header:
  image: /assets/img/pliers_main.jpeg

  teaser: /assets/img/pliers_main.jpeg
gallery:
  - image_path: /assets/img/pliers_iteration.jpeg

   
---
## Loads

| Name | Magnitude | Location | Rationale |
|---|---|---|---|
| Rider + Board Weight | 250 N per axle end (500 N total) | Cylindrical bearing-seat faces at both axle ends, perpendicular to the deck | Assuming a combined rider and board mass of 100 kg, the total weight is 981 N, rounded to 1000 N. Dividing by 2 trucks and 2 axle ends per truck gives approximately 250 N per axle end. |
| Lateral Carving | 200 N per axle end (400 N total) | Axial bearing load-transfer faces at both axle ends, parallel to the axle | Assuming a lateral acceleration of 0.8g during aggressive carving, the total lateral force is 100 × 0.8 × 9.81 = 784.8 N. Assuming equal distribution across 2 trucks and 2 axle ends per truck gives approximately 196 N per axle end, rounded to 200 N. |
| Curb Impact | 1000 N | Cylindrical bearing-seat faces at one axle end, perpendicular to the deck | Simulates a single wheel encountering a curb or uneven surface. An assumed dynamic amplification factor of 4 is applied to the normal static wheel load of 250 N, resulting in an equivalent static impact load of 1000 N. |



# CAD Model

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH90d2dQT28d5b602811173105476a813c84?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true"  frameborder="0"></iframe>



 




{% include gallery caption="Iterations" %}
