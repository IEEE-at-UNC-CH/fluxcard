# Add artwork to the back of FluxCard

Start with the [blank EasyEDA Pro project](../hardware/v1.1/fluxcard-v1.1.epro) and a high-contrast PNG or SVG. This example uses the [IEEE at UNC–CH logo](../hardware/v1.1/artwork/IEEE-UNC-CH.png). You can also open the [finished project](../hardware/v1.1/fluxcard-v1.1-ieee-unc.epro) to see the placement.

The screenshots show JLCEDA Pro 2.2.37.3 on macOS.

## 1. Import the project

On the **Start Page**, go to **Quick Start** and click **Import Professional** (the blue cloud marked **PRO**).

![Import Professional in the second row of Quick Start](images/easyeda/start.png)

Select **fluxcard-v1.1.epro**. Keep **Import Document** selected and leave both automatic association boxes unchecked. Click **Import**, give the copy a name and choose **Save → Yes**.

![Import Document selected with automatic footprint and 3D model association off](images/easyeda/import.png)

In the **Page** panel, expand **Board1** and double-click **PCB1**.

![PCB1 selected under Board1](images/easyeda/tree.png)

Edit **PCB1** directly. The six pads are separate objects, so the component list can be empty. Avoid **Import Changes from Schematic** because the [printed coil](build.md#circuit) forms one continuous trace.

## 2. Select the back silkscreen

Click **Flip Board** just to the right of the dashed zoom box.

![Flip Board on the top toolbar](images/easyeda/toolbar.png)

Select the green **Bottom Silkscreen** tab. The blue **Bottom** tab edits the antenna copper.

![Green Bottom Silkscreen tab in the layer strip](images/easyeda/layer.png)

## 3. Import the image

Choose **Place → Image(G)…** and open your artwork.

![Image option under Place](images/easyeda/menu.png)

For **IEEE-UNC-CH.png**, turn on **White As Background Color**. Leave **Antiphase** and color processing off, with the sliders at zero. Make sure you can read both lines of the logo in the black preview.

Select **mm**, enter **36** for the width and press **Tab**. The height updates automatically. A size of 35.999 × 19.062 mm is the rounded result. Click **Confirm**.

![Insert Image dialog showing the logo, conversion options and size](images/easyeda/size.png)

## 4. Position the logo

Click inside the board outline, press **Esc**, then select the image. In **Property**, set the rotation before entering X and Y. Press **Enter** after each value.

| Property | IEEE at UNC–CH logo |
| --- | --- |
| Layer | Bottom Silkscreen Layer |
| Mirror | No |
| Rotation | 90° |
| Start X | 8.393 mm |
| Start Y | −18 mm |

| Image properties | Back of PCB1 |
| --- | --- |
| ![Image layer, dimensions, mirror setting, coordinates and rotation](images/easyeda/properties.png) | ![Branch logo centered inside the coil](images/easyeda/layout.png) |

These coordinates assume a 36 mm logo and the original board origin. For other artwork, adjust X and Y to keep the image inside the outline and clear of both vias.

## 5. Preview both sides

Save the project and click **2D**.

![2D preview button next to 3D](images/easyeda/preview-toolbar.png)

In **Property**, set **Board Side** to **Bottom Side**, **Board Color** to **white** and **Silkscreen** to **Visible**. If the text reads backward, check the board side and **Mirror** setting. Switch to **Top Side** and look for all six pads.

![Bottom Side preview settings with a white board and visible silkscreen](images/easyeda/preview.png)

| Front | Back |
| --- | --- |
| ![Front of the blank board with four LED pads and two NFC pads](images/easyeda/top.jpg) | ![Back with the IEEE at UNC–CH logo](images/easyeda/back.jpg) |

## 6. Save and export

Return to **PCB1**. Open the **DRC** tab and click **Check DRC**. Review any errors before exporting.

![Check DRC button and results panel](images/easyeda/drc.png)

Choose **File → Save As → Project Save as (Local)** to save an editable copy.

![Project Save as (Local) in the File menu](images/easyeda/save.png)

Choose **Export → PCB Fabrication File (Gerber)**.

![PCB Fabrication File option in the Export menu](images/easyeda/export.png)

Select **One Key Export**, leave colorful silkscreen off and click **Export Gerber**. Accept the DRC check and save the ZIP under a new name.

![One Key Export dialog with Export Gerber at the bottom](images/easyeda/gerber.png)

Open the ZIP in a Gerber viewer and read the logo from the back. Only the bottom silkscreen should differ from the [blank board](../hardware/v1.1/fluxcard-v1.1-gerbers.zip). Compare the copper and drill locations before you [order the PCB](build.md#order-the-pcb).
