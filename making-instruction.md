# A9000 • Making and assembly instructions

Use the [illustrated assembly guide](assembling.pdf) at the bench. The step numbers below match its drawings. Letters and numbers such as **F4** identify the first part of each STL filename. Left and right refer to the seated user facing the keyboard. The sockets are at the rear. All dimensions are in millimetres.

## Files and print quantities

The [print list](print-list.csv) gives the quantity, material, size in the supplied orientation and relative path of every STL. Print at **100% in millimetres**. Repeated pieces share a single file. The complete set uses **62 ABS pieces and 3 one-piece resin keycaps**.

| Folder | Contents | Pieces |
| --- | --- | ---: |
| [01-frame](STL/01-frame/) | F1–F4 • two front and two rear frame sections. F4 includes the keyboard cable opening and Pi bay | 4 |
| [02-tray](STL/02-tray/) | T1–T4 underside sections, 3 long T5 locating pins and 1 short T6 pin | 8 |
| [03-lid](STL/03-lid/) | L1–L2 surround, L3–L4 grille, L5–L6 guards, L7 badge | 7 |
| [04-internals](STL/04-internals/) | D1–D2 keyboard supports, D3–D4 mounting plates, 13 D5 spacers, 13 D6 pins, 4 D7 support rings, 4 D8 Pi posts, 2 D9 stops | 40 |
| [05-rear](STL/05-rear/) | R1 and R2 rear panels, R3 DC inlet retainer | 3 |
| [06-keycaps-resin](STL/06-keycaps-resin/) | K1 RESET, K2 MENU, K3 USER, one complete print per key | 3 |
| [Control PCB fabrication files](PCB/A9000-controls-Gerber.zip) | Two copper layers, masks, paste, front legend, board profile, drill files and job data | 1 board |

**Before a full print run**, check your keyboard revision against step 15, compare the rear adapters with R1 and R2, and test the fit of one D5/D6 pair, a D8 insert and a keycap. Each STL was checked digitally for a single closed mesh and self-intersections. Physical tolerances still depend on your printer, resin, fasteners and donor parts.

## Parts and tools

- **Keyboard** — one 89-key HAVIT KB487L. Keep the complete switch plate and PCB, original caps, keyed internal lead and 14 thin, black, flat-head self-tapping screws. Photograph the key layout and cable connections before dismantling.
- **MiSTer** — DE10-Nano with four lower M3 standoffs, Analog I/O board v6.1 with fan and stack hardware, compatible 128 MB SDRAM module for GPIO 0, and a prepared microSD card. The model places the underside of the DE10 board 10 mm above the mounting plates. Check your stack height.
- **MT-32 Pi** — Raspberry Pi Zero 2 W, prepared microSD card and a low-profile right-angle MiSTer user-port cable. This layout uses a direct GPIO connection. The former indicator-board mounts are absent from F4.
- **Controls** — one fabricated PCB, three PCB-compatible Cherry MX switches, a right-angle five-position 2.50 mm header, its mating housing and contacts, and a five-way lead to P3. Check that P3 is populated on your I/O board.
- **Rear I/O** — a four-port USB hub that fits the R1 pocket, HDMI and Ethernet panel couplers, an AVGAFF-2 female VGA coupler or matching equivalent, 3.5 mm stereo panel jack with nut, matching DC inlet and rocker switch. Prepare the nine leads listed in steps 13–14. Check actual connector bodies and flange holes against the prints before modifying cables.
- **Workshop** — flat reference surface, square, callipers, small clamps, files, cap puller, suitable drivers, insert tool, soldering equipment, insulation, strain relief and a continuity meter. Use an adhesive suitable for the printed ABS and follow its instructions. If using acetone-based cement, observe the [NIOSH acetone precautions](https://www.cdc.gov/niosh/npg/npgd0004.html). Keep solvent work away from ignition sources and complete it before hot work.
- **Power** — use an external regulated supply compatible with the complete stack. Verify the voltage, polarity, load current and switch rating from the hardware documentation. The marking on the printed panel alone does not establish the current required by your build. Keep mains voltage outside the enclosure.

### Fastener checklist

The quantities below exclude the fan and the hardware supplied within the MiSTer stack. Measure screw length against the actual grip thickness and usable thread depth. Hardware marked **trial** is a starting size to check before buying a full set.

| Where | Quantity | Hardware |
| --- | ---: | --- |
| Lid | 12 | M3 threaded inserts, four front, four side, four rear |
| Front frame under D1 and D2 | 8 | M3 threaded inserts, four per side |
| D1 and D2 to frame | 8 | M3 × 5 |
| Keyboard to D1 and D2 | 14 | Reuse the HAVIT self-tappers, nine left and five right |
| D3 and D4 to DE10-Nano | 4 | M3 screws driven from below into the board’s own standoffs, two per plate. Select length to suit |
| D8 posts | 4 each | M2.5 inserts and M2.5 × 5 socket screws, trial |
| Control PCB | 6 each | M3 male/female brass standoffs and M3 × 5 screws. Modelled standoff body 8 mm with a 6 mm male end |
| HDMI and Ethernet | 4 | M3 × 8 countersunk, trial. Check the head diameter |
| VGA | 2 | M3 × 10 pan head, trial |
| Three panel adapters | 6 | Matching M3 nuts, nominal 5.5 mm across flats |
| Front underside | 4 | M3 × 5 |
| Side wings and rear | 4 + 4 | M3 screws. Measure the two groups independently before fitting |
| Tray | 4 | Flat cylindrical rubber discs sized for Ø15 mm recesses, 0.5 mm deep. Choose equal thicknesses that project beyond the tray |

**Insert count for this arrangement** — 20 M3 and 4 M2.5. D7 has an 8 mm clear bore. It supports the underside of the mounting plate around the screw head. Keep the bore free of inserts and adhesive.

## Print and prepare

Use the same ABS and finish for the rear panels and housing. Allow about 1.84 kg of ABS including a 10% allowance under the project estimate. Two 1 kg spools provide a practical starting quantity. The reference calculation used a 0.4 mm nozzle, 0.20 mm layers, three perimeters, four top and bottom layers and 80% infill. Check the slicer preview and adjust supports for each part. L3 spans 214.64 mm, so check usable bed width, clips and brim clearance.

- F1–F4 have their flat bases down. T1–T4 have the flat inside face down. The visible faces of the surround and grille lie against the bed. Protect the finish and remove first-layer flare at the seams.
- Print the two 1.2 mm guards separately, flat. Clear all slots before bonding. Avoid support material trapped inside the vents.
- Print K1, K2 and K3 once each in resin. Each file already joins the body and its lettered top. Keep supports off the letters and MX socket. Orient the open cavity to drain. Wash and cure according to the resin supplier’s instructions. Check the cross socket before pressing a cap onto a switch.
- Before fitting any insert, compare the pilot with the insert maker’s dimensions. Practise on a spare print. Keep the insert coaxial and finish flush. Let it cool before applying torque.
- Dry-fit every joint first. Remove flash, check the assembly against a flat surface, then apply adhesive only on mating faces. Keep guides and fastener holes open. Allow each bond to cure before loading it.

## Order the control PCB

Send [A9000-controls-Gerber.zip](PCB/A9000-controls-Gerber.zip) as supplied. Use two-layer FR-4, 1.6 mm thickness and the supplied 118 × 32 mm outline. The plot line adds 0.05 mm to the bounding size reported by some viewers. Inspect the fabrication preview before approving the order.

- Confirm **six Ø3.2 mm mounting cutouts** in the outline layer. They are routed circles in Edge.Cuts. The NPTH drill file contains the three switch locating holes.
- Check for five plated connector holes on 2.50 mm centres and two plated contacts per switch. The board footprint is JST EH S5B-EH horizontal. An older schematic value says XH2.54. Match the actual footprint, mating plug and clearance to the right of J1.
- Use switches with a compatible locating post and two electrical pins. Check for extra plastic locating pegs before ordering. The three switches stay soldered to the PCB during future servicing.

## Assembly sequence

### 01–03 • Frame and tray

1. With the front edge towards you, arrange F1 and F2 left to right. Place F3 and F4 behind them in the same order. Bond the front pair, the rear pair, then join both halves on a flat surface. Verify a clear 12 mm cable passage through both skins of the right partition.
2. Repeat the pairing sequence with T1–T4. The foot pockets face out. Check the stepped edges before bonding.
3. Place the tray with its inner face up. Follow drawing **03A**. Use the four Ø4.4 mm locating holes, one per quadrant. Fit the three longer T5 pins to T1, T3 and T4. Fit the single shorter **T6 in T2, front right**. The front right frame pocket is only 1 mm deep. Both pin types are Ø4.2 mm with chamfered ends. The supplied lengths of 3.6 and 2.6 mm allow for clearance in the nominal pockets. Check the printed diameter and depth before applying adhesive.
4. Trial-fit the frame over all four pins. The faces must meet without force. Use a thin film of ABS adhesive on the pins and seat them fully in the 2 mm deep tray pockets. Apply adhesive to the mating surfaces and the exposed ends of the pins. Avoid filling the blind holes. Lower the frame evenly over the pins and check screw access from below. The pins stay bonded in the joint. The tray seams are offset from the frame seams.
5. Clamp the assembly flat until cured. Turn the case over as shown in **03C**. Each tray quadrant has one shallow circular recess, Ø15 mm and 0.5 mm deep. Clean the four seats. Centre one flat, coin-shaped rubber disc in each recess, with its flat face against the tray. The discs must sit entirely inside the circles with equal projection above the surrounding plastic. Leave the screw openings clear. Save the 13 headed D6 pins for the internal mounting plates.

### 04–06 • Lid and vent guards

1. Join L1 to L2 along the keyboard surround. Separately join L3 to L4, aligning all six vent rows across the joint.
2. Fit L5, the longer guard, under the left half. Fit L6 under the right half. Keep the wider solid margin towards the keyboard. Each 1.6 mm slot follows the edge of the 5 mm vent farthest from the user. Sight through all 18 left and 12 right openings. Bond only the solid strips.
3. Join the surround to the grille. Check the lid against the assembled frame, then lift it off to cure. Fit the 12 M3 inserts at the marked underside positions in step 06. Keep L7 aside.

### 07–09 • Keyboard supports and mounting points

1. Install eight M3 inserts in the front frame. Fit D1 on the left and D2 on the right with the small plastic bosses up. Use four M3 × 5 screws per side. Keep all 14 small pilot holes clear for the original keyboard screws.
2. Print drawing sheets **08L and 08R** at actual size on landscape A4. Disable scaling and verify both 50 mm bars with a ruler. The solid datums are the inside rear wall and the corresponding inside side wall. Measure forward from the rear and inward from the side. Trim paper around obstructions or use the tabulated offsets. These centres are for positioning bonded supports.
3. Locate seven D5 spacers under D3 and six under D4. Check the positions against the holes in the plates. Centre two D7 rings under each plate’s DE10 screw holes. The four ring centres make a 100 × 61.5 mm rectangle. Test the fit of the complete module described in step 11 before permanently fixing the supports.
4. Locate the four D8 posts in the right bay on a 58 × 23 mm rectangle. The centre lines lie 15.5 and 73.5 mm in from the right inner wall, and 82.99 and 105.99 mm forward from the rear inner wall. Bond the broad feet to the floor. Keep the posts vertical and the gap underneath the Pi open.
5. The D8 model has a 3.6 mm pilot, 5.5 mm deep, for a proposed 4 mm long M2.5 insert. Check actual fit on a spare post. Fit all four inserts flush. The nominal post height is 20 mm.

### 10 • Prepare the rear panels on the bench

R1 is on the user’s left and R2 on the right. The order reverses when looking at the rear sockets. Fit the USB hub from inside R1, align its three exposed ports, and check it is supported without loading the solder joints. Secure HDMI, VGA and Ethernet with two screws and nuts each. Fit the audio jack and its nut, DC inlet with R3 behind it, and the snap-in rocker. Check the rear panel grooves before wiring.

Mark every conductor before cutting any donor lead. Remove the fourth hub socket only after identifying its four USB pads. Preserve the keyboard-side connector and connect its lead to the freed downstream pads. Connect the hub’s upstream lead separately. Follow the signal names on your hardware and meter each conductor. Insulate the joints, add strain relief and test the unpowered harness. Prepare the panel ends of the leads in the table below, then leave the panels on the bench.

### 11–12B • Install the electronics as a module

1. Assemble the DE10-Nano, SDRAM on GPIO 0, Analog I/O board and fan using the stack hardware. Retain the four lower threaded standoffs. Prepare the microSD cards before closing access.
2. On the bench position D3 and D4 under the DE10-Nano, with the raised part of D3 on the left. Align the two Ø3.3 mm holes in each plate with the lower standoffs. **Drive four M3 screws upwards through the plates into the standoffs.** The plate is 2 mm thick at these holes. Select a head that clears the 8 mm ring bore and the 5 mm space below the plate. Check the threads engage without bottoming out.
3. Support both plates and lower the complete assembly into the frame. Each screw head enters a D7 bore. Both plates should rest on the rings without bending. If the module rocks, check the screw heads, ring height and spacing before continuing.
4. Seat the D6 pins through the plates into D5, seven on the left and six on the right. Fit the D9 stops at the rear of D3 as drawn in 12A. Check R1 and its adapters before bonding the stops. Their nominal centres are 49.43 mm apart.
5. Lower the pre-wired panels into their slots. Keep the cables inboard. Check the two upper edges sit at the same height. Pass the angled HDMI end through the opening by the button support while access is clear.
6. Solder and test the Pi cable before placing the Pi on the four D8 posts. The microSD end faces left. Route the keyboard lead between the post rows before tightening the Pi if necessary. Secure the Pi with four M2.5 screws.

### 13–14 • Connect and route the leads

The numbers below match the two plan views. The lines show routes. Check actual bend radii and connector clearance on your parts. Leave enough slack to unplug each board before lifting it.

| No. | Connection | Route and checks |
| ---: | --- | --- |
| 1 | HDMI panel coupler to DE10 HDMI | Straight panel end, compact angled board end. Follow the passage around the button support in a broad curve |
| 2 | Ethernet coupler to DE10 Ethernet | Two unbooted RJ45 ends. Keep the loop outside the Pi cable |
| 3 | VGA coupler to Analog I/O VGA | Fit a tested short lead with two male DE-15 ends. Verify continuity against the actual coupler |
| 4 | Panel stereo jack to Analog I/O audio | Solder the panel end and use a 3.5 mm stereo plug at the board. Identify contacts with a plug and meter |
| 5 | DC inlet through rocker to DE10 power | Switch the verified positive conductor. Insulate and secure the joints. Verify barrel polarity at the unplugged board end |
| 6 | USB hub upstream to DE10 OTG | Route by the rear wall to the micro-USB socket beside Ethernet. Keep clear of the control ribbon |
| 7 | MiSTer J4 user port to Pi GPIO | Route the compact angled plug towards the Pi, clear of the rear panel guides. See the pin table below |
| 8 | I/O P3 to control PCB J1 | Use a five-position ribbon. Leave the control end parked to the right until step 17 |
| 9 | Hub fourth downstream pads to HAVIT | Pass beneath the controls, between the Pi post rows, around the front right post and through the arch. Leave a smooth turn at the hub |

#### MT-32 Pi cable

J4 uses a USB-style connector for MiSTer signals. Label this lead **MiSTer USER PORT ONLY**. Keep it away from standard USB devices. Use the [MT-32 Pi interface pinout](https://github.com/dwhinham/mt32-pi/wiki/MiSTer-FPGA%3A-Interface-pinout) and the [Raspberry Pi header orientation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#gpio) to check physical pin numbers. Verify both ends by continuity. Leave the J4 power connection open if the Pi has its own supply.

| J4 contact | Signal | Pi physical pin |
| ---: | --- | ---: |
| 1 | +5 V when powered from J4 | 2 |
| 2 | MIDI to Pi RX | 10 |
| 3 | I²C SDA | 3 |
| 4 | Ground | 6 |
| 5 | I²S data from Pi | 40 |
| 6 | I²S bit clock | 12 |
| 7 | I²C SCL | 5 |
| 8 | I²S word select | 35 |
| 9 | Unused in this build | Leave open |

### 15 • Install the HAVIT keyboard

Use a cap puller for the keys covering the mounting screws. Keep stabilisers and keycaps in order. Disconnect the internal lead and lift the donor assembly out of its shell. Plug the routed lead into the underside of the keyboard before lowering the board. Keep the cable along the right edge and check it clears the bosses. Use the original self-tappers in the positions marked in step 15. Start all nine left and five right screws by hand, tighten gently and reinstall the caps.

### 16–18 • Build and install the controls

1. Place the control PCB component side up with J1 at the right. Seat S1, S2 and S3 flat and point the opening of J1 to the right. Check the fit under the surround. Solder all three switches and the header on the bench.
2. Check J1 at the marked first pad and match the **signals** to P3 on your I/O revision. With the board disconnected, each switch should close only its signal to common when pressed.

| J1 pin | Signal | Switch and cap |
| ---: | --- | --- |
| 1 | GND | Common |
| 2 | No connection | Leave open |
| 3 | RST | S1 • K1 RESET |
| 4 | OSD | S2 • K2 MENU |
| 5 | USR | S3 • K3 USER |

3. Fit the six brass standoffs. Bow the ribbon gently to the right to clear the descending board. Seat the complete soldered assembly and secure it with six M3 × 5 screws. Straighten the ribbon and slide its plug horizontally into J1.
4. Support the PCB from below and press each one-piece resin keycap straight onto its MX stem. Check all three keys return freely.

### 19–20 • Close and check

- [ ] With all power disconnected, inspect every solder joint and verify polarity, switch operation, ground continuity and absence of unintended shorts. Check the J4 wiring separately from the USB hub.
- [ ] With the harness checked and electronics secured, test the keyboard, controls, fan, video, audio, Ethernet, hub and Pi. Switch off and disconnect the supply before adjusting wiring or fitting the lid.
- [ ] Check that all 30 vent slots are clear, the fan turns freely, the panel tops sit level and every lead clears the closing seam.
- [ ] Lower the lid without forcing it. Check every key moves freely. Fit L7 from above into the recess and secure its rim after checking the fit.
- [ ] Support the case on padded edges so the switches are unloaded. Start the four front, four side and four rear screws from below. Follow the angled rear bores. Tighten evenly, stopping if a screw binds or a gap opens.
- [ ] Return the computer to its feet. Repeat the functional test and check that all sockets remain accessible.

For service, disconnect power first. Lift the control caps and unplug the ribbon sideways before removing the complete soldered control board. Disconnect board ends before lifting the rear panels. Release the deck pins and lift both plates together with the electronics. The four DE10 screws are accessible once the module is on the bench.
