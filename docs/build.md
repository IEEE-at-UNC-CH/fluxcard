# Build a FluxCard

## Parts

- 1 FluxCard PCB
- 2 generic 0805 LEDs (2012 metric)
- 1 generic NFC chip with two antenna contacts

Choose an NFC chip that fits two 3 × 1.5 mm pads spaced 4.572 mm center to center.

[Parts list](../hardware/bom.csv) · [Pad map](../hardware/pad-map.csv)

## Order the PCB

Upload one Gerber ZIP to your PCB manufacturer. Choose the [blank back](../hardware/v1.1/fluxcard-v1.1-gerbers.zip), the [IEEE at UNC–CH logo](../hardware/v1.1/fluxcard-v1.1-ieee-unc-gerbers.zip) or [your own design](customize.md).

| Setting | Value |
| --- | --- |
| Material | Two-layer FR-4, 1.0 mm thick |
| Size | 85.6 × 54 mm, 3.18 mm corner radius |
| Copper | 1 oz per side |
| Solder mask | White, both vias tented |
| Silkscreen | Black |
| Surface finish | Leaded HASL on the original cards |

The order preview should show a spiral on the back, two plated holes (0.305 mm drill) and six exposed pads on the front.

## Assembly

Lay the card face up with the two large NFC pads on the right. Before soldering, check continuity across those pads. A low reading is normal. An open circuit means you should check the coil and vias for a break.

![LED1 uses pads 1 and 2. LED2 uses pads 3 and 4. Cathodes face inward on pads 2 and 4. NFC pad 6 sits above pad 5.](images/assembly.svg)

Use the LED datasheet or a multimeter in diode mode to find the cathode (K). **Both cathodes face inward**, on pads **2 and 4**. The anodes (A) face outward.

Center the NFC chip over pads **5 and 6**, with one antenna contact on each pad.

| LED placement | NFC chip placement |
| --- | --- |
| ![Two 0805 LEDs soldered at opposite angles](images/photos/leds.jpg) | ![NFC chip spanning the two antenna pads](images/photos/nfc.jpg) |

### Soldering on a hotplate

Wear safety glasses and use fume extraction. Apply a small dab of solder paste to each pad and place the parts with tweezers. Set the card flat on the hotplate with the components facing up. Follow the heating profile for your solder paste.

**If the solder melts unevenly, check for a gap under the card.** Our cards sometimes lifted off the hotplate as they heated. Press gently on the bare PCB near the gap with closed, heat-resistant tweezers. Use just enough pressure to keep the card flat. Avoid the parts and solder joints, and keep your fingers off the hot board.

| Original card | Gentle pressure on the PCB |
| --- | --- |
| ![Undecorated card with two LEDs and an NFC chip](images/photos/board.jpg) | ![Tweezers holding the card flat against the hotplate](images/photos/reflow.jpg) |

Once the solder flows, lift the card by an edge with tweezers. Keep it level and let it cool on a heat-resistant surface before handling.

### Soldering by hand

Solder the NFC chip first and test it with a reader. Tack one end of each LED, check its alignment, then solder the other end.

### Test the card

Hold the card parallel to an active NFC reader and move it slowly across the reader. Look for both LEDs to flash and check that the reader detects the tag.

- **One LED stays dark.** Check its polarity and both solder joints.
- **The LEDs light but the tag won’t read.** Inspect the chip contacts for gaps or solder bridges. If the tag worked before you added the LEDs, try a different pair.

To share a link, write a URL to a writable NDEF tag with an NFC app and try it on another phone.

## Circuit

The reader induces an alternating voltage in the printed coil (L1). The NFC chip (U1) and both LEDs share the coil. The LEDs are wired in opposite directions, so each lights on a different half-cycle.

![Printed coil L1, two oppositely wired 0805 LEDs and NFC tag U1 connected in parallel](images/easyeda/circuit.png)

Do not connect a battery or bench supply to the antenna pads.

[PCB layout](../hardware/v1.1/fluxcard-v1.1.epcb) · [Schematic](../hardware/v1.1/fluxcard-v1.1.esch) · [Netlist](../hardware/v1.1/fluxcard-v1.1.tel)
