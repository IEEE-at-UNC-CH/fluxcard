# FluxCard

FluxCard is a battery-free PCB business card from the IEEE Student Branch at UNC–Chapel Hill. Hold it near an active NFC reader and the copper coil around the edge powers two LEDs.

The white front is a blank canvas. Students drew directly on these original cards, turning the LEDs into eyes for a robot and a smiling cloud.

![Four student cards featuring a robot with LED eyes, a sailboat, a sunflower and a smiling cloud](docs/images/photos/student-cards.jpg)

## Board files

For v1.1, we refined the antenna routing and added a schematic. We haven’t verified the changes on a physical card yet.

Both layouts use the same circuit. Choose the blank back to [add your own artwork in EasyEDA Pro](docs/customize.md).

| Artwork | EasyEDA Pro | Gerbers |
| --- | --- | --- |
| Blank | [Blank project](hardware/v1.1/fluxcard-v1.1.epro) | [Blank Gerbers](hardware/v1.1/fluxcard-v1.1-gerbers.zip) |
| IEEE at UNC–CH | [Branch project](hardware/v1.1/fluxcard-v1.1-ieee-unc.epro) | [Branch Gerbers](hardware/v1.1/fluxcard-v1.1-ieee-unc-gerbers.zip) |

We used a [generic NFC chip](docs/build.md#parts) from AliExpress on the original cards.

[Build guide](docs/build.md) · [Parts list](hardware/bom.csv) · [License](LICENSE.md)
