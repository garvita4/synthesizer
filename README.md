# Synthesizer

I wanted a synth I could play anywhere without a laptop, so I designed the schematic for one. It has 26 piano keys, 4 pads, 5 encoders, a display, stereo speakers and a battery, all driven by an ESP32-S3.

![Final CAD Render 1](Images/CAD1.png)
![Final CAD Render 2](Images/CAD2.png)
![Final CAD Render 3](Images/CAD3.png)
![Final CAD Render 4](Images/CAD4.png)

##  Collaboration & Attribution

I built this with my friend **Mr. Chronos** (https://github.com/Chronos-03/MusicBoard).I was learning a lot of this from scratch, so we worked side by side in meet sessions and debugged each other's problems. That's why our files look so similar. The schematic is my own work. The PCB layout is Mr. Chronos's, i copied his and resolved all the errors..which is why my board is identical to his.

## Hardware features & design

[Full Schematic](Images/schematics.png)

### 30-key matrix & rgb backlight

The keyboard has 30 mechanical keys, with 26 piano keys and 4 customizable control pads arranged in a 5×6 matrix. Each key is protected by a `1N4148W` diode and uses Kailh MX hot-swap sockets, making switch replacement easy. There are 35 `SK6812MINI-E` LEDs which provide individual key lighting and status indicators.

![30-Key Matrix & Backlighting Schematic](Images/SWitch.png)

### Audio engine & output
The audio system uses a `PCM5102A` 32-bit I2S DAC with a simple RC filter on the DAC output. Audio is played through built-in stereo speakers powered by a `PAM8403` amplifier (3W × 2). A `PJ-307` headphone jack automatically switches off the speakers when headphones are connected.

![Audio Engine & Output Schematic](Images/jack.png)
![Audio Engine & Output Schematic](Images/DtoA%20convertor.png)

### Connectivity & storage
it has two USB Type-C ports, one for charging and the other for data transfer and firmware updates.It also includes a built-in MicroSD slot for saving custom sounds, synth patches, and MIDI recordings.

![Connectivity & Storage Schematic](Images/sd%20card.png)

### Battery & power management
this is powered by a 10,000mAh 3.7V LiPo battery and has a physical slide switch to turn it on or off. The `IP5306` manages battery charging and power, with a separate button to activate it. The system provides 5V for the speakers and RGB LEDs, while an `AP2112K-3.3` regulator supplies 3.3V to the display, DAC, and other components.

![Power & Battery Schematic](Images/charging.png)

### Microcontroller
The `ESP32-S3-WROOM-1-N16R8` runs the audio, reads the keys and drives the display. I picked the N16R8 version for the extra PSRAM, which the samples will need.

![ESP32-S3 Microcontroller Schematic](Images/ESP32.png)

### Rotary encoders & I2C expansion
Five `EC11` rotary encoders, each with a push button, help adjust sound settings and other controls. Their 15 signal lines connect to an `MCP23017-E/SO` 16-bit I2C port expander.I ran out of ESP32 pins, so the encoders go through an MCP23017 I2C expander.

![Rotary Encoders & MCP23017 Schematic](Images/encoder.png)

### Display Interface
The `ST7789` IPS display connects over a dedicated SPI bus and is meant to show the waveform, the selected instrument and the battery level.

![Display Interface Schematic](Images/display.png)

---

## PCB Layout & Specifications

the board is a custom **2-layer FR4 PCB** measuring approximately 300mm × 100mm. Both top and bottom layers have a continuous copper ground pour to help reduce noise from the SPI and I2S signals and keep digital switching noise away from the analog audio circuit.The layout is Mr. Chronos's work.

![PCB Layout & Copper Pour](Images/PCBfrontlayer.png)
![PCB Layout & Copper Pour](Images/PCBbacklayer.png)

---

## CAD & 3D-Printed Enclosure
The board is over 300mm wide, which doesn't fit on most printer beds, so I split the enclosure into four parts.
* **Top Left Faceplate**
* **Top Right Faceplate**
* **Bottom Left Shell**
* **Bottom Right Shell**

### Enclosure Assembly Instructions

1. **Bottom Shell Assembly (Bottom Left + Bottom Right):**
   The bottom shell is made of two parts joined by a groove-and-rod alignment system. The Bottom Left section has circular grooves measuring 10mm in diameter and 2.5mm deep. The Bottom Right section has matching alignment rods measuring 10mm in diameter and 2.5mm tall.
   Apply super glue to the mating surfaces, align the rods with the grooves, and press the two halves together until they sit flush. Hold them in place and allow the glue to cure.

   ![Bottom Shell Interlock Assembly](Images/Bottom.png)

2. **Top Faceplate Assembly (Top Left + Top Right):**
   The two top faceplate sections use the same alignment system. Each joint has matching 10mm diameter × 2.5mm grooves and rods.
   Apply super glue along the joining surfaces, fit the rods into their corresponding grooves, and clamp the two halves together until the adhesive has cured.

   ![Top Faceplate Interlock Assembly](Images/Top.png)


## Firmware
This is still a prototype and the hardware hasn't been tested yet. Once the boards and enclosure are made, I'll test everything and fix whatever breaks.

## Bill of Materials (BOM)

Part | Quantity | Unit Price (USD) | Total (USD) | Vendor | Link
ESP32-S3-WROOM-1-N16R8 Module | 1 | $4.37 | $4.37 | Robu.in | https://robu.in/product/espressif-esp32-s3-wroom-1-n16r8-module/
Custom PCB | 1 | $45.98 | $45.98 | Zbotic | https://zbotic.in/pcb-manufacturing/
PAM8403 Amplifier | 1 | $1.97 | $1.97 | ICS India | https://lcscindia.com/part/C5122557
Switches | 5 | $2.11 | $10.55 | Meckeys | https://meckeys.com/shop/accessories/keyboard-accessories/key-switches/gateron-optical-switch-pack/
Inductor (Shielding) | 1 | $1.17 | $1.17 | ICS India | https://lcscindia.com/part/C167216
TOTAL | | | $64.04 | |
