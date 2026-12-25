# A9000 — An Amiga-inspired keyboard case for MiSTer FPGA

[![License CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[![A9000 with a cream case, a mechanical keyboard and three dedicated MiSTer buttons above the keys](A9000.png)](https://www.youtube.com/watch?v=YXQAk5DalSM)

**[Watch the A9000 build on YouTube](https://www.youtube.com/watch?v=YXQAk5DalSM)**

I’ve always loved the Amiga. I never had one of my own.

There’s a moment in a great Amiga demo when the music and the pixels lock together and you find yourself wondering, *How on earth did they get that out of this machine?* Then the next part kicks in.

I loved the shape of those machines, too. The low, sloping case, the long rows of vents behind the keys, the whole computer right there under your hands. When I sat down to design a case for my MiSTer, I knew exactly what I wanted on my desk.

Back in the ’90s, I was a member of the demogroup **PROXiUM**. On the scene, I went by *Dr. Longman*.

The golden age of the demoscene may be behind us, but **the scene is forever**. So I’m proud to fly the **PROXiUM** flag again, this time over the A9000.

*This is my gift to all sceners, past and present.*

## The A9000

A9000 brings the keyboard, MiSTer FPGA and MT-32 Pi together in a single 3D-printed case. The ports face the rear, and RESET, MENU and USER sit just above the keyboard.

**Keep the frame and tray. Change the parts that fit your hardware.** Separate mounting plates, rear panels and a two-piece keyboard surround let you adapt the same base to a different set of boards, connectors or keys.

[Build instructions](making-instruction.md) · [Assembly drawings](assembling.pdf) · [Customization guide](customization.pdf) · [Print list](print-list.csv)

## Make it your own

### Move a port

The two [rear panels](STL/05-rear/) slide into grooves in the frame. To move the HDMI socket or fit a different USB hub, keep the panel’s edge grooves and bottom rib, then draw the cutouts you need. You only have to reprint the affected panel.

Sheets **05–06** of the [customization guide](customization.pdf) show the profiles and full-size panel templates. Try the layout on paper with the plugs connected so you can check the space behind each socket.

### Rearrange the electronics

The boards sit on [mounting plates](STL/04-internals/) above the case floor. To change the layout, reposition the bonded supports and print new plates to suit your boards. In the reference build, the DE10-Nano and both plates lift out together for servicing.

The lid slopes down towards the keyboard. Use the clearance map on sheet **04** to see how much room you have above a heatsink, fan or cable before you glue the supports in place.

### Use a different keyboard

The supplied parts fit the **89-key HAVIT KB487L**. Another mechanical keyboard can work if its plate, PCB and key travel fit the available space. This is the most involved adaptation, but you can keep the frame, tray and rear grille.

Start with the full-size patterns on sheets **10–11**. Lay the donor assembly over them, compare the mounting points and check where the keys fall. Adapt the **D1/D2** supports and the key openings in the **L1/L2** [upper surround](STL/03-lid/). Sheets **07–09** show the 15.15° slope, mounting heights and the joint with the grille.

## Reference build

| Component | Hardware |
| --- | --- |
| MiSTer FPGA | DE10-Nano, Analog I/O board v6.1 with fan, 128 MB SDRAM |
| MIDI | Raspberry Pi Zero 2 W running MT-32 Pi |
| Keyboard | HAVIT KB487L switch plate, PCB, keycaps and original mounting screws |
| MiSTer controls | Custom PCB, three Cherry MX switches and resin-printed RESET, MENU and USER keycaps |
| Rear panel | Three external USB ports, HDMI, VGA, Ethernet, stereo audio, DC input and power switch |

The fourth port of the internal USB hub connects to the keyboard. The [build instructions](making-instruction.md) include the full parts and fastener lists, wiring tables and checks for the donor hardware.

## Before you print

The case measures approximately **386 × 284 mm**. The large parts print in sections on an Ender 3–size bed and are bonded together. The widest section is **214.64 mm**. Check your usable bed width with clips and brim included.

1. Compare your keyboard and rear connectors with the [full-size templates](customization.pdf). Print on landscape A4 at **100%** and measure the 50 mm bars.
2. Use the [print list](print-list.csv) to select files and quantities from the [STL folders](STL/). The reference build uses **62 ABS parts and 3 resin keycaps**. Each keycap prints in one piece.
3. Order the [two-layer control PCB](PCB/A9000-controls-Gerber.zip) and source the switches separately. Solder the switches and header before installing the board.
4. Follow the [illustrated assembly guide](assembling.pdf) alongside the [written instructions](making-instruction.md). The step numbers and part IDs match the drawings and STL filenames.

The 3D models are supplied as print-ready STL files in millimetres. The [customization guide](customization.pdf) gives the dimensions you need to design replacement parts.

## Support the project

If you build an A9000, I’d love to see a photo of it on your desk.

If you enjoyed the build and would like to support my next project, you can [leave a tip on Boosty](https://boosty.to/realspinner/donate).

## Greetings

No PROXiUM release would be complete without greetings to my old friends **Asman**, **Dsteuz** and **Markoos**!

Special greetings to **Manwe of SandS**. You wrote so much of the music for our intros, and it’s great to see you still active on the demoscene today.

And to all sceners, past and present, wherever you are — greetings from *Dr. Longman / PROXiUM*!

## License

Copyright © 2020–2026 Oleg Kochetov (Dr. Longman / PROXiUM).

The A9000 case design, 3D models, PCB design and documentation are licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-nc-sa/4.0/). The [full license text](LICENSE) is included in this repository.

You're welcome to build your own A9000 and adapt it to your hardware. If you share the files or your modifications, credit Oleg Kochetov, link to the license and indicate any changes. Share adaptations under the same license.

You may pay a 3D printing service or PCB manufacturer to make parts for your personal, non-commercial use. Those services have permission to make the parts on your behalf.

For commercial manufacturing, distribution or sale of A9000 cases, parts or kits, please contact the author for a separate commercial license.

---

Designed by Oleg Kochetov, 2020–2022. Inspired by Amiga. Powered by MiSTer FPGA.
