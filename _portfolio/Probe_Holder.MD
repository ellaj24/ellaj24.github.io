---
title: "Adaptive Ultrasound Probe Holder"
excerpt: "An SLS-printed adaptive ultrasound probe holder designed using top-down modeling."
header:
  image: /assets/img/ellieheader.PNG
  teaser: /assets/img/elliemainrender.PNG

---

# Introduction

The objective of this project was to design an adaptive ultrasound probe holder for Ellie, an emergency room nurse with a limb deformity. Ellie needs to be able to hold an ultrasound probe with one hand while keeping her other hand free. Her current solution is to use tape to secure the probe to her hand. However, the probe can shift over time and when pressure is applied. Additionally, a more professional-looking solution is desirable when interacting with patients.

Because Ellie has significant wrist mobility, it was important to design a device that would not restrict this movement. The probe should also sit close to her palm to allow her to maintain control over its position while applying pressure. Additionally, the device must be compatible with both ultrasound probe sizes.

Because of the nature of her job, the material used to fabricate the device must be suitable for skin contact and chemically compatible with the germicidal wipes used to disinfect medical equipment.

# Design

## Top-down modeling

To design the device, I used a top-down modeling approach by importing the 3D scan of Ellie's hand into Fusion 360. This allowed me to design the geometry of the device based on the shape and dimensions of her hand rather than relying on individual measurements.

Although my final design consisted of one continuous piece and did not require multiple moving components, top-down modeling was beneficial in determining the geometry and relative positions of the hand cuff and probe holder.

By importing the ultrasound probe models into the assembly and using joints to position them relative to Ellie's hand, I was able to work directly off the geometries of the probes. This allowed me to generate a surface that followed the shape of the probe and determine where the probe should be held relative to her palm.

The geometry of the hand cuff was driven by the 3D scan of Ellie's hand, while the geometry of the probe holder was driven by the imported ultrasound probe models. Thus, the geometries of both functional sections of the device were determined using other objects in the assembly.

## Hand cuff and probe holder design

I chose to design a clip-style device because I wanted Ellie to be able to easily put on and remove the device without requiring additional fasteners or straps. The hand cuff was designed to fit snugly around her hand while maintaining her existing wrist mobility.

A similar clip-style mechanism was used to hold the ultrasound probe in place. Because the device needed to accommodate two different probe sizes, the flexibility of the material was an important consideration when determining the dimensions of the probe holder.

The probe holder was modeled based on the geometry of the smaller ultrasound probe. The intention was for the holder to securely fit the smaller probe while being flexible enough to expand around the larger probe. Thus, both probes could be used with the same device without requiring interchangeable components or an additional adjustment mechanism.

## Final Design Rendering

![Adaptive ultrasound probe holder rendering](/assets/img/elliemainrender.PNG)

*Fusion 360 rendering of the adaptive ultrasound probe holder.*

## Fusion 360 CAD model

<iframe src="https://vanderbilt643.autodesk360.com/shares/public/SH0b002QT4f665d759cfc6b1eec6c76595e4?mode=embed" width="640" height="480" allowfullscreen="true" webkitallowfullscreen="true" mozallowfullscreen="true" frameborder="0"></iframe>

# Material Selection and Fabrication

The device was fabricated using nylon through selective laser sintering (SLS), a powder bed fusion method of additive manufacturing.

One of the reasons I chose nylon was its ability to flex when printed with thin geometries. I was able to leverage this material property when designing both the hand cuff and probe holder. Rather than incorporating hinges or other mechanical components, the geometry of the device itself allows the clips to expand when the device is put on or when a probe is inserted.

This also allowed the device to be fabricated as one continuous piece, reducing the number of components required for assembly.

Another important consideration when selecting a material was its intended use in a hospital. Nylon was selected with skin contact and compatibility with germicidal wipes in mind. Because the device would be in contact with Ellie's skin and would need to be disinfected between uses, both of these properties are important. For clinical use, the specific nylon grade, surface finish, and compatibility with the disinfectant being used would need to be verified.

# Printed Prototype

## Standalone device

![SLS-printed adaptive ultrasound probe holder](/assets/img/Elliedevicealone.jpeg)

*Adaptive ultrasound probe holder fabricated as a single nylon component using selective laser sintering.*

## Device mounted on the hand

![Adaptive ultrasound probe holder mounted on the hand](/assets/img/EllieHand.jpeg)

*Printed prototype demonstrating the fit and position of the device relative to the hand.*

# Testing and Design Iterations

## Probe holder fit

One iteration that the device had to go through was adjusting the size of the opening of the probe holder. Initially, the printed device fit the larger ultrasound probe but did not securely hold the smaller probe.

To account for this, I decreased the size of the opening of the probe holder. Because of the flexibility of the nylon, the smaller opening was still able to expand around the larger probe while providing a more secure fit around the smaller probe.

The probe holders in the final iteration were able to accommodate both probe sizes while allowing for ease of insertion and removal. This demonstrated the benefit of using the flexibility of the material rather than incorporating an additional mechanism to adjust the size of the holder.

## Hand cuff fit

Although the probe holders functioned as intended, the final iteration of the hand cuff did not fit securely enough around Ellie's hand. During testing, Ellie indicated that the device was too loose.

Additionally, during testing, it became evident that the device would be more suitable if the probe holder were positioned on the side of her palm rather than on top of her hand. This was a consideration that became more apparent when testing the physical prototype than when designing the device in Fusion 360.

# Discussion and Future Improvements

If I were to complete another iteration of the device, I would decrease the size of the hand cuff to create a tighter fit around Ellie's hand. Because the nylon is flexible, the opening could be made smaller while still allowing Ellie to easily put on and remove the device.

I would also change the position of the probe holder so that it is mounted on the side of her palm rather than on top of her hand. Based on the observations made during testing, this orientation would be more suitable for Ellie. The revised positioning would need to be tested to ensure that she could comfortably apply pressure to the probe while maintaining her existing wrist mobility.

However, care would need to be taken to ensure that decreasing the size of the hand cuff does not cause discomfort or restrict her wrist mobility. The device must be tight enough to remain in place while pressure is applied to the probe but not so tight that it becomes uncomfortable to wear.

I would retain the clip geometry of the probe holders because they appropriately accommodated both probe sizes and allowed for easy insertion and removal.

Further testing could be done to determine how well the device maintains its position when pressure is applied to the probe and after repeated insertion and removal of the probes. It would also be beneficial to evaluate the fit and comfort of the device over longer periods of use.

Overall, top-down modeling was particularly useful for this project because the geometry of the device was dependent on both the shape of Ellie's hand and the geometries of the ultrasound probes. Additionally, by considering the material properties of nylon during the design process, I was able to create a device that accommodated multiple probe sizes without requiring multiple moving components. This project also demonstrated the importance of testing physical prototypes with the intended user, as some limitations of the design were not apparent during CAD modeling alone.
