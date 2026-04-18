# DIY-CoreXY-3D-Printer
My homemade wooden enclosed CoreXY 3D printer. 
### **⚠️ UNDER DEVELOPMENT ⚠️**

**Printer Capabilities:**
- Max speed: 2000 mm/s
- Max print speed: 480 mm/s
- Max acceleration: 15000 mm/s²
- Max bed temperature: 150°C
- Max nozzle temperature: 320°C
- Max chamber temperature: 60°C

**Movement:**
The printer has a 300 mm × 300 mm × 300 mm print area. It uses a CoreXY system for motion.

**Electronics:**
It uses two separate power supplies: 30W / 5V and 480W / 24V. The 5V supply powers the Raspberry Pi 4 (4 GB RAM), while the 480 W supply powers all four Nema17 motors and the BIGTREETECH Octopus v1.1. The bed 750W bed is powered by a SSR. I use a BIGTREETECH relay V1.2 to turn the 480 W power supply on and off.

<img width="1724" height="1633" alt="Électronique imprimante 3D" src="https://github.com/user-attachments/assets/e1974762-6d32-48cf-81ca-4cd5e857c1e3" />

**Software:**
I chose Klipper with Fluidd to run my printer.

**Print Head:**
- BAMBU LAB X1/X1C hotend
- TENSTAR ROBOT LJ12A3-4-Z/BX induction sensor
- BIGTREETECH S2DW accelerometer (to reduce ghosting)
- SUNON MF50152VX-1L01C-s99 1.95W nozzle fan
- SUNON KDE2405PFB1-8 1W heater fan

**Structure:**
I use an 19 mm thick wooden frame measuring 494 mm × 470 mm × 578 mm.
