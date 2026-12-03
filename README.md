# AFF – Assisted Filament Feeder

> [!WARNING]
> **UNTESTED.** This is still on paper. I haven't built it or tried it on a printer yet.

*Less pushing, more printing.*

AFF is a little battery-powered helper I'd like to try for loading filament by hand.

## Why AFF?

I kept seeing people ask for help with manual loading on the Bambu Lab P3C with the AMS 3P. Pushing filament through a long PTFE tube by hand is the bit I'd like to make easier.

I'm still waiting for my P3C. I figured I'd share the idea early in case anyone wants to try it, tweak the design, or share what they find.

## How it works

With the jaws open, you'd lay the filament in the guides above and below the drive wheel, then squeeze the pliers. The wheel and bearing would grip the filament as the jaws close. At the end of the closing travel, the microswitch next to the motor would click and the motor would start feeding the filament toward the extruder. Once it gets there, you'd let go and finish loading as usual.

It would run on its own battery and work independently of the printer and its firmware. If it works out, it could help with other manual-loading setups too.

## Build notes

The renders below show the current AFF design. Both STEP and STL files are available for printing, modification, and further development. [STL files](STL/) · [STEP assembly](STEP/Assisted-Filament-Feeder.step)

<img src="Images/AFF-Assembly-Isometric-A.png" alt="Isometric view of the redesigned AFF from the motor side" width="600">

### Parts I'd try

- **TP4057 USB-C charger board** and a **protected 3.7 V, 300 mAh LiPo**. I'm looking at the single-cell EEMB **LP602030**, listed at **32 × 20.5 × 6.7 mm** with **50 ± 3 mm** leads. The pack still needs a test fit. [TP4057 datasheet](https://toppwr.com/uploadfile/file/20240913/66e3cef054ad8.pdf)
- **6 V DC motor.** I have **300, 500, and 1,000 RPM** versions to try. Those are their rated speeds. I'll see how each one runs directly from the LiPo and how it feeds filament.
- **D2F normally open microswitch** for jaw activation, plus a **flyback diode (D1)** across the motor.
- **Printed 10.45 mm drive wheel**, a **608 idler bearing**, and the fasteners. [Drive wheel STL](STL/Filament-Drive-Wheel-12T.stl)

### Wiring idea

Here's the updated wiring sketch I made with ChatGPT. The TP4057 would charge the protected LiPo from USB-C. The LiPo would power the motor directly through the D2F switch, which should close when the jaws reach the end of their travel.

![Untested schematic with a TP4057 USB-C charger, protected 1S LiPo, D2F switch, DC motor, and D1 flyback diode](Images/AFF-Wiring-Concept.png)

**D1** would sit in parallel across the motor, with the **cathode (banded end) on motor +** and the **anode on motor −**. It gives the motor current a path when the switch opens and limits the voltage spike. [Microchip brushed DC motor application note](https://ww1.microchip.com/downloads/en/appnotes/00905b.pdf#page=3)

I'd check the charger current against the cell's spec and compare the motor's startup and stall current with the switch and battery ratings. I'd keep the motor off while charging.

### Where the wires would go

1. **Inside the handle.** The battery and charger would sit under the removable cover. The USB-C port is now on the underside of the handle. The battery leads would stay in the electronics compartment.

   <img src="Images/AFF-Handle-Electronics-Compartment.png" alt="Open electronics compartment with the battery and charging board" width="430">
   <img src="Images/AFF-Assembly-Underside.png" alt="Underside of the pliers showing the USB-C port" width="315">

2. **Through the arm.** The wires would run along the internal channel highlighted in blue, from the electronics compartment toward the motor.

   ![Blue highlight showing the internal wire channel from the electronics compartment to the motor area](Images/AFF-Handle-Channel-Cutaway.png)

3. **At the motor and microswitch.** The motor leads would come up out of the lower channel opening. The microswitch leads would drop down from above into that same opening. The red arrows show the two routes. I'd check that the wires stay clear of moving parts throughout the full jaw travel.

   ![Motor leads emerging from the lower channel and microswitch leads dropping into the same opening from above](Images/AFF-Motor-and-Feed-Cutaway.png)

4. **At the jaws.** I'd lay a scrap of filament in the guides above and below the drive wheel while the jaws are open, then squeeze. The wheel and bearing should grip the filament first. The microswitch should click only at the end of the closing travel and release when the jaws open again.

   <img src="Images/AFF-Feed-Mechanism-Open.png" alt="Open jaws with filament positioned in the guides" width="390">
   <img src="Images/AFF-Feed-Mechanism-Closed.png" alt="Closed jaws with the filament between the drive wheel and idler bearing" width="360">

### Drive wheel

I think the printed **10.45 mm** wheel should do for a first try. I'd check the fit on the motor's **3 mm D-shaft** and see how it grips the filament. A **10, 10.5, or 11 mm** wheel with the same D-shaped bore should be in the right ballpark. All of these sizes still need a real test.

![Front view of the printable 12-tooth filament drive wheel and its D-shaped bore](Images/AFF-Filament-Drive-Wheel.png)

### Additional CAD views

<img src="Images/AFF-Assembly-Isometric-B.png" alt="AFF CAD assembly from the opposite side" height="250">
<img src="Images/AFF-Assembly-Orthographic.png" alt="Orthographic view of the redesigned AFF CAD assembly" height="250">
<img src="Images/AFF-Open-Jaws.png" alt="AFF CAD assembly with the jaws open" height="250">

## License & Attribution

The original materials created by TheSquiffy for AFF are licensed under Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0). [Full license text](LICENSE)

When sharing licensed AFF material or an adaptation, use the following attribution in a manner reasonable for the medium. Include the license notice and indicate any changes.

**AFF – Assisted Filament Feeder by TheSquiffy**  
[Original AFF repository](https://github.com/TheSquiffy/Assisted-Filament-Feeder)

Modifications, improvements, and remixes of AFF's licensed materials are encouraged.

Any third-party material is subject to its own licensing terms.

## ⚠️ Disclaimer & Limitation of Liability

AFF is an experimental, untested DIY hardware project provided **"AS IS"**, without warranties of any kind, express or implied.



The author makes no guarantees regarding its safety, functionality, reliability, performance or compatibility with any 3D printer or filament feeding system.



Building, assembling, modifying and using this device is entirely at your own risk.



To the fullest extent permitted by applicable law, the author and contributors shall not be held liable for any damage, injury, equipment failure, electrical fault, battery-related incident, fire, loss of warranty or any other direct or indirect consequences arising from the use or misuse of this project.



Users are solely responsible for verifying the safety and suitability of their implementation before operating the device.



AFF is an independent community project and is not affiliated with, sponsored by or endorsed by any 3D printer manufacturer.
