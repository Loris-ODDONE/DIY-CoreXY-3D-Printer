# DIY-CoreXY-3D-Printer
My homemade wooden enclosed CoreXY 3D printer. 
### **/!\ UNDER DEVELOPMENT /!\\**

**Printer Capabilities:**
- Max speed: 2000 mm/s
- Max print speed: 480 mm/s
- Max acceleration: 15000 mm/s²
- Max bed temperature: 120°C
- Max nozzle temperature: 320°C
- Max chamber temperature: 60°C

**Movement:**
The printer has a 300 mm × 300 mm × 300 mm print area. It uses a CoreXY system for motion.

**Electronics:**
It uses two separate power supplies: 120 W and 480 W. The 120 W supply powers the BIGTREETECH Octopus v1.1 and the Raspberry Pi 4 (4 GB RAM), while the 480 W supply powers all four Nema17 motors and the heated bed. I use a BIGTREETECH relay V1.2 to turn the 480 W power supply on and off.

**Software:**
I chose Klipper with Fluidd to run my printer.

**Print Head:**
- BAMBU LAB X1/X1C hotend
- TENSTAR ROBOT LJ12A3-4-Z/BX induction sensor
- BIGTREETECH S2DW accelerometer (to reduce ghosting)
- SUNON MF50152VX-1L01C-s99 1.95W nozzle fan
- SUNON KDE2405PFB1-8 1W heater fan

**Structure:**
I use an 18 mm thick wooden frame measuring 400 mm × 400 mm × 400 mm.
