# Fireworks

This is a fireworks PCB. I made this because starting 2026, fireworks are forbidden on New Years Eve in The Netherlands. Fireworks are always a huge tradition for my family and for our people in general, and I made a little 'fake' firework simulation to make up for it.

<img width="3000" height="4000" alt="PXL_20261206_202820817" src="https://github.com/user-attachments/assets/b4724cc9-de9f-4715-bb73-146d7d5ee7c7" />

## Simulation

The LEDs are all connected to a 5V power source, which routes through 1k capacitors to the LEDs. Between the LEDs and the capacitors are transistors, whose outputs are fed into each other. In between the LEDs are capacitors, which constantly charge and discharge due to the constant change in voltage. This creates a sequencing effect in each of the LED series. They are connected in groups of three.

[Link to schematic](https://is.gd/zdDuyj)
![Falstad Simulation Gif](./Attachments/falstad.gif)

## Schematic

![](./Attachments/schematic.png)

## PCB

![](./Attachments/pcb.png)

---

Much thanks to Rudy (@Outdatedcandy82), for staying super patient and helping me wherever he could!
