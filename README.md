# Splorto

Splorto is a compact wireless split ortholinear keyboard with six columns per half, MX switches, and the controller tucked beneath the PCB. **Splorto-4** is my daily driver. **Splorto-5** adds the number row I wanted for gaming.

| Splorto-4 | Splorto-5 |
| --- | --- |
| ![Splorto-4 overview](docs/photos/splorto-4_overview.jpeg) | ![Splorto-5 overview](docs/photos/splorto-5_overview.jpeg) |
| [Back](docs/photos/splorto-4_back.jpeg) · [Detail](docs/photos/splorto-4_corner.jpeg) | [Front](docs/photos/splorto-5_front.jpeg) · [Back](docs/photos/splorto-5_back.jpeg) · [Detail](docs/photos/splorto-5_corner.jpeg) |

## Why I built it

I used a Preonic for years, but my wrists started bothering me. I tried a Sofle RGB and found that the cables, column stagger, and extra width from the controller beside the keys didn't suit me. The low-profile Boardsource Technik made my wrist discomfort worse. A wireless Corne got me closer, but it had too few keys for me and I missed the smooth MX switches from my Preonic.

After getting a 3D printer and watching [Joe Scotto's handwired keyboard builds](https://github.com/joe-scotto/scottokeebs), I made a simple wireless 4×6-per-half keyboard and was immediately sold on it. I designed a PCB for the next version and used Poron and EVA foam to get a sound I liked better. I missed the number row in some games, so I made a five-row version too.

I like the look of a straight grid and a cable-free split on my desk. Mounting the controller beneath the PCB keeps each half compact, and right-angle magnetic USB-C cables keep the charging setup tidy.

## The photographed builds

| | Splorto-4 | Splorto-5 |
| --- | --- | --- |
| Layout per half | 4 × 6 | 5 × 6 |
| Switches | Akko Rosewood, my preferred switch | Gateron Oil King |
| Keycaps | MT3 Black on White | MT3 White on Black |
| Printed case | Dark red, 100% infill | Bronze, 15% infill |

Both builds use Poron foam between the switch plate and PCB and EVA foam beneath the PCB. Each half has a Pro Micro-format nRF52840 controller, a 400 mAh LiPo about 3 mm thick, and a magnetic USB-C adapter for charging.

## Design files

| Part | Folder |
| --- | --- |
| Splorto-4 PCB and switch plate | [hardware/Splorto-4](hardware/Splorto-4) |
| Splorto-5 PCB and switch plate | [hardware/Splorto-5](hardware/Splorto-5) |
| Shared parametric case | [case](case) |
| ZMK shields and keymaps | [config/boards/shields](config/boards/shields) |

### KiCad

Open the relevant `.kicad_pro` file in KiCad 10. The project library tables point to the symbols and footprints included in `hardware/libraries`. Install the standard KiCad 3D model package for the standard models. For 3D previews of individual footprints in the library editor, set the KiCad path variable `SPLORTO_LIBRARIES` to the absolute path of `hardware/libraries`.

License texts for bundled components are in [hardware/libraries/licenses](hardware/libraries/licenses).

### FreeCAD

Open `case/Splorto-case-parametric.FCStd`. Set spreadsheet cell **B23** (alias `rows`) to **4** or **5**, recompute the model, and export the part you want to print as an STL.

The [diode bending jig](tools/Diode-jig.FCStd) helps form the diode leads before soldering. The [TL3342 push-button models](hardware/libraries/3dmodels/Splorto.3dshapes) are available in STEP and WRL formats.

## Firmware

### Download and flash

| Variant | Left half | Right half |
| --- | --- | --- |
| Splorto-4 | [Download left UF2](firmware/splorto-4_left-nice_nano_v2-zmk.uf2?raw=true) | [Download right UF2](firmware/splorto-4_right-nice_nano_v2-zmk.uf2?raw=true) |
| Splorto-5 | [Download left UF2](firmware/splorto-5_left-nice_nano_v2-zmk.uf2?raw=true) | [Download right UF2](firmware/splorto-5_right-nice_nano_v2-zmk.uf2?raw=true) |

Put each controller into its USB bootloader, then copy the matching UF2 onto the drive that appears. Flash both halves with the files for your variant.

### Build from source

The build matrix targets ZMK v0.3 and uses the `nice_nano_v2` board profile for both variants. On GitHub, go to **Actions → Build ZMK firmware → Run workflow** and download the UF2 for your variant and half from the build artifacts. The Splorto-5 left build enables ZMK Studio over USB. Splorto-4 uses the keymap in this repository.

## Future PCB revision

For a future Splorto revision with the MCU mounted directly on the PCB, use the [TR-60 KiCad design by hw-tinkerers](https://github.com/hw-tinkerers/TR-60) as a reference. Start with its schematic and PCB layout around the microcontroller.
