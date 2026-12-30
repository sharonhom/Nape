# DIY Trackball "Nape" Build Guide

![](images/top.jpeg)

Nape is an open-source compact trackball device. Manufacturing, assembling, and using the PCB requires some technical knowledge such as soldering, coding, and Git.
If you want a ready-to-use device, we strongly recommend purchasing "Nape Pro," the commercial version of Nape sold by Keychron.

## Parts & Tools Checklist

First, make sure you have all the required parts and tools.

### Parts

You will need the following parts:

![](images/DSCF0448.jpeg)

![](images/DSCF0449.jpeg)


| No. | Part | Qty | Where to Buy |
|-----|------|-----|--------------|
| 1  | Printed Circuit Board (PCB) | 1 | — |
| 2  | PMW3610 sensor and lens | 1 | [AliExpress](https://ja.aliexpress.com/item/1005007118767775.html) |
| 3  | Key switch sockets (Choc) | 3 | [AliExpress](https://ja.aliexpress.com/item/1005006007846154.html) / [Yushakobo](https://shop.yushakobo.jp/products/a01ps) |
| 4  | Tactile switches | 3 | [AliExpress](https://ja.aliexpress.com/item/1005001629184984.html) / [Yushakobo](https://shop.yushakobo.jp/products/a0800ts-01-1) |
| 5  | Horizontal slide switch | 1 | [AliExpress](https://ja.aliexpress.com/item/32810428058.html) / [Yushakobo](https://shop.yushakobo.jp/products/5624) |
| 6  | M2 screws, 8mm | 4 | [Amazon (Black)](https://www.amazon.co.jp/dp/B0CQN8XRN1) / [Amazon (White)](https://www.amazon.co.jp/dp/B083DLYZBP) |
| 7  | Ceramic bearing balls | 3 | [Amazon](https://www.amazon.co.jp/dp/B0CCJ2JQYD) |
| 8  | M2 heat-set insert nuts | 4 | [Amazon](https://www.amazon.co.jp/dp/B0CTTLJL6S) |
| 9  | Magnets (6mm diameter × 3mm) | 4 | [Daiso](https://jp.daisonet.com/products/4549131156621) |
| 10 | Top plate (3D printed) | 1 | — |
| 11 | Bottom plate (3D printed) | 1 | — |
| 12 | Ball case 25mm / 19mm (3D printed) | 1 | — |
| 13 | Reset button (3D printed) | 1 | — |
| 14 | Switch cap (3D printed) | 1 | — |
| 15 | Keycaps (3D printed, or commercial Choc V2 keycaps) | 3 | — |
| 16 | Rubber feet / cushion pads | 4 | [Amazon](https://www.amazon.co.jp/dp/B00V5MQQB4) |
| 17 | Seeed XIAO BLE nRF52840 | 1 | [Akizuki Denshi](https://akizukidenshi.com/catalog/g/g117341/) |
| 18 | Key switches (Lofree Low-profile POM) | 3 | [Lofree](https://lofree.co.jp/collections/switch) |
| 19 | Trackball 25mm / 19mm | 1 | [Amazon](https://www.amazon.co.jp/dp/B0D4DYH8XY), [Shakupan (BOOTH)](https://shakupan.booth.pm/items/6457643) |
| 20 | Lithium polymer battery (3.7V, JST PH 2-pin connector *watch polarity*) | 1 | [Selecting and modifying a battery for Nape (Japanese)](https://men-bou.net/nape-battery/) |

Below are important notes for specific parts. Please read carefully before purchasing.

#### Trackball Compatibility

![Left: Elecom, Right: Shakupan](images/NapeBuildGuide_00065.jpeg)

*Left: Elecom, Right: Shakupan*

The following trackballs have been tested and confirmed to work with Nape. Products or colors not listed in this table may not track properly.

| Manufacturer / Product | Size | Confirmed Working |
|---|---:|---|
| [Elecom](https://www.amazon.co.jp/dp/B0D4DYH8XY) | 25mm | Red, Silver |
| Perixx | 25mm | Red (other colors unconfirmed) |
| [Shakupan (Dyed ball)](https://shakupan.booth.pm/items/6457643) | 25mm | Black, Light Blue, Gray (other colors unconfirmed) |
| Shakupan (Frosted trackball) | 25mm | Blue (other colors unconfirmed) |
| Keychron (for Nape Pro) | 25mm | Blue, Silver (White, Purple, Yellow, and Orange do **not** work!) |

Elecom, Perixx, and Keychron balls feature both smooth glide and good tracking sensitivity. Shakupan balls have a slightly more textured feel compared to Elecom, so choose according to your preference. Polishing periodically with a product like [Bonanza](https://www.amazon.co.jp/dp/B000AR70IS) helps maintain a smooth glide.

#### Lithium Polymer Battery

Unlike the lithium-ion batteries found in smartphones, lithium polymer (LiPo) batteries carry a higher risk of fire. Please carefully read the instructions for the battery you purchase and handle it properly. **We cannot take responsibility for any accidents caused by improper handling.**  
Avoid charging via USB while unattended, such as while sleeping or away from home.

Commercial batteries verified by the designer are summarized in this article:

[Notes on Selecting and Modifying a LiPo Battery for Nape (Japanese)](https://men-bou.net/nape-battery/)

### Required Tools

Please prepare the following tools:

| Tool | Example Purchase URL | Notes |
|----|----|----|
| Soldering iron | [https://www.amazon.co.jp/dp/B006MQD7M4](https://www.amazon.co.jp/dp/B006MQD7M4) | Temperature-controlled. Used at 260°C–320°C. |
| Soldering iron stand | [https://www.amazon.co.jp/dp/B000TGNWCS](https://www.amazon.co.jp/dp/B000TGNWCS) | Linked item includes a brass cleaning wire. |
| Solder | [https://www.amazon.co.jp/dp/B0C8YWSZ9S](https://www.amazon.co.jp/dp/B0C8YWSZ9S) | Thin solder chosen to fit the underside pads of the XIAO nRF52840. |
| Flush cutters | [https://www.amazon.co.jp/dp/B000TGJSWG](https://www.amazon.co.jp/dp/B000TGJSWG) | Used for trimming component leads. Any kind works. |
| Masking tape | [https://www.amazon.co.jp/dp/B0FKSBYKV4](https://www.amazon.co.jp/dp/B0FKSBYKV4) | For holding parts in place. Any kind works. |
| Phillips screwdriver | [https://www.amazon.co.jp/dp/B002SQLEIG](https://www.amazon.co.jp/dp/B002SQLEIG) | Sized for M2 screws. |
| Flux | [https://www.amazon.co.jp/dp/B07MYZQSSR](https://www.amazon.co.jp/dp/B07MYZQSSR) | Makes soldering much easier. |
| Desoldering wick | [https://www.amazon.co.jp/dp/B002TKEGRM](https://www.amazon.co.jp/dp/B002TKEGRM) | Very helpful if you make a soldering mistake. |
| Tweezers | [https://www.amazon.co.jp/dp/B07BRSTLRQ](https://www.amazon.co.jp/dp/B07BRSTLRQ) | Used during assembly. |
| Heat-resistant mat | [https://www.amazon.co.jp/dp/B07T8G79DW](https://www.amazon.co.jp/dp/B07T8G79DW) | Protects your desk. |
| Key switch puller & keycap puller | [https://www.amazon.co.jp/dp/B0BFL6VW9Q](https://www.amazon.co.jp/dp/B0BFL6VW9Q) | Tools for removing key switches and keycaps. |
| Quick-drying wood glue | — | Used to glue the ceramic bearing balls in place. |
| Toothpicks | — | Used to apply wood glue. |
| Wet wipes | — | Used to wipe away excess wood glue. |
| USB-C cable | — | Used for flashing firmware and wired testing. |

You may omit some tools at your own discretion, but because one component is difficult to solder, please make sure you have **flux and desoldering wick**.

### Firmware

Normally, download and use the latest prebuilt firmware. No GitHub account or repository fork is required.

1. Open the [latest Release](https://github.com/menbou0202/zmk-config-nape/releases/latest).
2. Download `nape-console.uf2` from "Assets" and save it to your PC. ("Source code" is not the firmware.)
3. Flash it to Nape following the "Flashing the Firmware" section of this guide.

Once the compatible firmware is flashed, you can change your keymap, DPI, combos, and more from [Nape Console](https://menbou0202.github.io/nape-console/). See [How to Use Nape Console](https://github.com/menbou0202/nape-console/blob/main/HOW_TO_USE.md) for instructions.

#### Editing Config Files and Building Yourself

If you want to edit settings that cannot be changed in Nape Console, fork the config repository to your own GitHub account and build it yourself.

1. Log in to GitHub and open [zmk-config-nape](https://github.com/menbou0202/zmk-config-nape).
2. Click "Fork" in the upper right to copy it to your account. Use the `main` branch.
3. Open "Actions" in your fork and enable workflows if prompted.
4. Edit `config/nape.keymap` or other files as needed, then commit and push your changes to `main`. The build will start automatically.
5. To build without editing any files, go to "Actions" → "Build ZMK firmware" → "Run workflow", select `main`, and run it.
6. Once the build succeeds, open the workflow run, download the `firmware` ZIP from "Artifacts", and extract `nape-console.uf2`.

The current `main` branch is the official Nape Console release. The previous `console-beta` branch has been merged into `main`.

## Soldering Components

### Installing Key Switch Sockets (Difficulty: ★)

![](images/socket-1.jpeg)

Mount the key switch sockets on the back of the PCB (the side with markings such as `Nape v1.0`) at the three positions labeled `SW1`, `SW2`, and `SW3`. Refer to [this video](https://www.youtube.com/watch?v=ehVMPcwq1AQ) for soldering guidance.

*Note: The Choc switch sockets used by Nape have a specific orientation. See [this guide](https://www.eisbahn.jp/yoichiro/2021/01/kailh_choc_v1_socket.html#gsc.tab=0) for details.*

![Reference photo after installation (1)](images/socket2-1.jpeg)

![Reference photo after installation (2)](images/NapeBuildGuide_00006.jpeg)

*Reference photos after installation*

### Installing the Trackball Sensor (Difficulty: ★★)

Install the optical sensor (`PMW3610`) that tracks ball movement.

> [!NOTE]
> When shipped, the sensor and lens may be packed snapped together. Push out the two legs of the lens to separate them before working. Be careful, as the legs break easily.

Pay attention to the sensor orientation. Align the text on the sensor with the `PMW3610` silkscreen on the back of the PCB, then insert the pins.

![](images/NapeBuildGuide_00007-1.jpeg)

Once inserted all the way, hold it flat against the PCB with masking tape so it does not lift.

![](images/sensorMask-1.jpeg)

Solder from the front side of the PCB. Using flux will make this go more smoothly. The PMW3610 is recommended to be soldered at a maximum of 260°C for no more than 7 seconds. Adjust your soldering iron temperature and take your time, letting it cool between pins.

![](images/NapeBuildGuide_00009.jpeg)

![](images/NapeBuildGuide_00010.jpeg)

![Reference photo after installation](images/NapeBuildGuide_00011.jpeg)

*Reference photo after installation*

After soldering, peel off the two protective stickers on the sensor.

![](images/NapeBuildGuide_00012.jpeg)

Attach the included lens. The lens has a specific orientation—match the photos below.

![](images/NapeBuildGuide_00013.jpeg)

![](images/NapeBuildGuide_00014.jpeg)

> [!NOTE]
> Depending on part tolerances, the lens may come loose easily. If the lens shifts during use, **you can secure it by melting the tips of the lens legs.** Press the soldering iron against the leg through the tip of a pair of tweezers and melt it slowly. This is somewhat tricky, so skip it if you feel unsure.

![](images/ashi_cap-1.jpg)

![](images/IMG_3670.jpg)

### Installing the XIAO nRF52840 (Difficulty: ★★★)

The XIAO nRF52840 (hereafter "XIAO") is the tiny microcontroller at the heart of Nape. This is the hardest part to solder, so work carefully.

Place the XIAO on the front side of the PCB, then insert the two included pin headers through the holes from above.

*Note: Inserting the pin headers requires quite a bit of force. Be careful not to injure yourself.*

**Note: Do NOT solder these pin headers. They are only used to temporarily hold the position.**

![Ensure the XIAO sits flush against the PCB with no gap (1)](images/NapeBuildGuide_00015-1.jpeg)

![Ensure the XIAO sits flush against the PCB with no gap (2)](images/NapeBuildGuide_00016.jpeg)

![Ensure the XIAO sits flush against the PCB with no gap (3)](images/NapeBuildGuide_00017.jpeg)

*Ensure the XIAO sits flush against the PCB with no gap*

Start soldering from the rectangular opening (through-hole) on the back of the PCB.  
First, apply flux to the two XIAO pads visible through the opening.

![](images/flux2-1.jpeg)

Feed solder through the round notches at the corners of the opening to connect them to the pads on the underside of the XIAO. Because the two pads are very close together, be careful not to let the solder bridge between them.

In the photo below, a B-type tip (included with the FX600 soldering iron) is used. The trick is to heat the XIAO pad with the iron tip while feeding thin solder (φ0.6mm) in through the round notch.

![](images/throughHole-1.jpeg)

Inspect visually and compare against the reference photo to verify there is no bridge. Connecting the battery while bridged will destroy the XIAO.

![](images/NapeBuildGuide_00021_mod.jpeg)

If you accidentally create a bridge, don't panic—use desoldering wick to clean it up and try again.

That finishes the soldering on the back side. Move to the front side.

First, remove the temporary pin headers. Since only part of the underside is soldered so far, be sure to hold the XIAO firmly in place while removing them. Pushing them out from underneath with a hard, flat object makes removal easier.

![](images/NapeBuildGuide_00022_mod.jpeg)

Solder the side edges of each pin on both sides of the XIAO to the PCB pads. The solder does not need to flow all the way up into the top holes of the XIAO—as long as the sides and pads are cleanly joined, it is fine.

![](images/NapeBuildGuide_00023.jpeg)

![](images/NapeBuildGuide_00024.jpeg)

![Reference photo after installation](images/NapeBuildGuide_00025.jpeg)

*Reference photo after installation*

### Installing the Slide Switch (Difficulty: ★)

Install the slide switch used to turn power on and off when running on battery.

On the back of the PCB at the spot labeled `POWER`, place the horizontal slide switch so the switch slider protrudes past the edge of the PCB, and insert its legs from the back side.

![Position the switch so the slider protrudes past the edge of the PCB (1)](images/NapeBuildGuide_00031.jpeg)

![Position the switch so the slider protrudes past the edge of the PCB (2)](images/NapeBuildGuide_00032.jpeg)

*Position the switch so the slider protrudes past the edge of the PCB*

Secure it with masking tape so it doesn't lift.

![](images/NapeBuildGuide_00033.jpeg)

Solder the three legs from the front side of the PCB. Trim the legs as short as possible with flush cutters.

![](images/NapeBuildGuide_00034.jpeg)

![](images/NapeBuildGuide_00035.jpeg)

### Installing the Tactile Switches (Difficulty: ★)

Install the rear buttons, primarily used for Bluetooth and layer control.

![](images/NapeBuildGuide_00026.jpeg)

There are three positions labeled `RESET` on the back of the PCB. Insert the legs from the back side and secure them with masking tape so they don't lift.

![](images/NapeBuildGuide_00027.jpeg)

![](images/NapeBuildGuide_00028-1.jpeg)

Solder the legs from the front side of the PCB. Once soldered, trim the legs as short as possible with flush cutters.

![](images/NapeBuildGuide_00029.jpeg)

![](images/NapeBuildGuide_00030.jpeg)

### Reference Photos After Soldering

![](images/NapeBuildGuide_00036.jpeg)

![](images/result-1.jpeg)

## Preparing the Case

### Preparing the Top Case

Press the magnets into the holes on the top surface of the top case.

![](images/DSCF0451.jpeg)

You can seat them by pressing firmly with a hard object. If the fit is loose, use glue.

![](images/DSCF0453.jpeg)

Make sure **both exposed magnet faces have the same polarity**. This allows the ball case (prepared next) to attach regardless of orientation.

![](images/DSCF0454.jpeg)

### Preparing the Ball Case

![](images/DSCF0455.jpeg)

Embed the magnets into the holes on the underside of the ball case. First, stick the ball-case magnets onto the magnets already embedded in the top case.

![](images/DSCF0458.jpeg)

Place the ball case directly over them,

![](images/DSCF0462.jpeg)

and press down firmly.

![](images/DSCF0463.jpeg)

Remove the ball case and check that the magnets on the underside are seated all the way in. If they are shallow, press them further in firmly with your fingers.

![](images/DSCF0464.jpeg)

Glue the ceramic bearing balls in place.
Use a toothpick to apply a small amount of wood glue into the diamond-shaped recesses inside the ball case.

![](images/DSCF0465.jpeg)

![](images/DSCF0467.jpeg)

Place a bearing ball into the recess and press it firmly into the groove while wiping away any squeezed-out glue with a wet wipe.

![](images/DSCF0471.jpeg)

![](images/DSCF0472.jpeg)

Repeat for all three positions to finish.

### Preparing the Bottom Case

Install the heat-set insert nuts.
Place the insert nuts in the four corner holes of the bottom case in the orientation shown in the photo.

![](images/DSCF0473.jpeg)

Heat your soldering iron to around 320°C, press the tip straight down into the center hole of the insert nut, and slowly melt it into the bottom case.

![](images/DSCF0477.jpeg)

Once it is about two-thirds of the way in, flip the case over and press it against a flat, heat-resistant surface (such as a 3D printer build plate) to seat it flush and straight.

![](images/DSCF0478.jpeg)

## Assembly

Assemble the case and electronics together.

### Combining the Top Plate and PCB

First, insert the reset button through the small hole on the underside of the top plate. This button is used to press the tiny button on the surface of the XIAO.

![](images/NapeBuildGuide_00038.jpeg)

![](images/NapeBuildGuide_00039.jpeg)

Place the PCB over the reset button. When properly aligned with the grooves on the underside of the top plate, it will sit flush with no gap.

![](images/NapeBuildGuide_00040.jpeg)

![](images/NapeBuildGuide_00041.jpeg)

While holding the PCB in place with your fingers, install the three key switches from the top side of the top plate. Double-check the pin orientation and press until they click into place. Note that the rightmost key switch in the photo is oriented upside down compared to the other two.

![Hold the reset button so it doesn't fall out while working (1)](images/NapeBuildGuide_00042.jpeg)
![Hold the reset button so it doesn't fall out while working (2)](images/NapeBuildGuide_00043.jpeg)

*Hold the reset button so it doesn't fall out while working*

### Installing the Trackball

Press the trackball into the ball case on the top plate.

![](images/NapeBuildGuide_00066.jpeg)

![](images/NapeBuildGuide_00044.jpeg)

![Reference photo after installation](images/NapeBuildGuide_00047.jpeg)

*Reference photo after installation*

### Flashing the Firmware

Test functionality before closing up the case completely.

Connect the XIAO's USB port to your PC with a USB cable. Double-press the reset button. If pressed properly, you should feel a crisp click-click.

![](images/NapeBuildGuide_00046_mod.jpeg)

The XIAO's internal storage will appear on your PC as a drive named `XIAO SENSE`.

![](images/20250323_201819.png)

Copy the firmware file into `XIAO SENSE` to complete flashing. On macOS, a message saying the transfer failed or the disk was not ejected properly will appear, but the firmware has still been written—you can safely ignore it.

![](images/20250324_005131.png)

![On macOS, this error appears when XIAO-SENSE unmounts—this is normal.](images/20250323_202329.png)

*On macOS, this error appears when `XIAO-SENSE` unmounts—this is normal.*

### Wired Functionality Test

Test the device while connected to your PC via USB cable. Press each key switch to verify it responds. By default, Key3 is Left Click, Key2 is Right Click, and Key1 is Middle Click.

![](images/keys.png)

Roll the trackball to verify that the cursor moves. By default, the orientation is set as shown in the photo below.

![](images/GnNiPcMaIAA_NaH.jpeg)

*Note: You can change the trackball orientation using the configuration methods described below.*

If only a key does not respond, remove the key switch and check whether its pins are bent.

If anything else does not work, suspect a soldering issue. Remove the key switches and PCB from the top plate, visually inspect the solder joints, and reflow any suspicious spots:

- Trackball sensor (`PMW3610`) pin joints
- XIAO side pad joints
- Key switch socket joints

### Installing the Battery (For Wireless Use)

Verify that the power switch is OFF (the slider is OFF when pushed toward the outside edge of the PCB).

![](images/NapeBuildGuide_00048_mod.jpeg)

Check the battery polarity. As shown in the photo, **the red wire must be on the right side**. Some batteries have reversed polarity—if so, re-pin the plug yourself to correct it. Connecting the battery with reversed polarity and turning on the power will destroy the XIAO.

![OK if the red wire is on the right side](images/Nape---1.jpeg)

*OK if the red wire is on the right side*

Plug the battery connector into the socket on the back of the PCB.

![](images/Nape---2.jpeg)

### Screwing Together the Bottom Plate

Place the switch cap and battery into the bottom plate. Position the battery so the wires exit toward the USB port side.

![](images/Nape---3.jpeg)

Join the top plate and bottom plate together while checking the following points:

- The battery wires are not pinched
- The power switch slider fits into the groove of the switch cap
- There is no gap between the top plate and bottom plate (the PCB may catch slightly, but pressing gently will seat it cleanly into the bottom plate)

![](images/NapeBuildGuide_00053.jpeg)

![](images/NapeBuildGuide_00052.jpeg)

![](images/NapeBuildGuide_00054.jpeg)

Fasten the four screws. Be careful not to strip the screw heads.

![](images/NapeBuildGuide_00055.jpeg)

Stick the four rubber feet into the recesses on the bottom surface.

![](images/NapeBuildGuide_00056.jpeg)

Attach the keycaps.

![](images/NapeBuildGuide_00057.jpeg)

Assembly is complete! Great job.

![](images/NapeBuildGuide_00058.jpeg)

## How to Use Nape

For a guide on using Nape with the default firmware, see:

[How to Use the "Nape" DIY Trackball Keyboard (Japanese)](https://men-bou.net/nape-trackball-userguide/)

## Changing the Keymap

With Nape Console–compatible firmware, you can change your keymap directly from a web browser on a USB-connected PC without reflashing the firmware. For connection steps, getting compatible firmware, and assigning/saving keys, see:

[Nape Console User Guide & Keymap Editing](https://github.com/menbou0202/nape-console/blob/main/HOW_TO_USE.md)

The legacy `nape.uf2` firmware does not support Nape Console. You must flash the compatible firmware first.
