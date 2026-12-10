# GlideClick

GlideClick is a wired mouse controller built around an RP2040, a Cirque trackpad,
and physical mouse buttons. The first prototype reuses a JOMMA mouse shell and
its button boards. A standalone enclosure is a possible future revision.
This repository currently holds the **stage 1 schematic draft**.

## Status

| Item | State |
| --- | --- |
| Schematic (`kicad/glideclick.kicad_sch`) | Draft 0.1, KiCad 9 format, one A3 sheet |
| Electrical rules check | Passes except for 24 intentionally open placeholder pins (see [Verification](#verification)) |
| Design review by a second person | Not done |
| PCB layout, board outline, mounting holes, mechanical data | Not started; nothing here makes a mechanical claim |
| Fabrication or assembly outputs | None; not released for manufacturing |
| Licence | Not chosen; that decision belongs to the repository owner |

The schematic is a sourceable USB 2.0, bus-powered, 3.3 V controller core plus the
trackpad interface. It does **not** include a battery, charging, LED drivers or
wireless, and it makes no claim of compatibility with the mouse's original
electronics.

## Files

| Path | Purpose |
| --- | --- |
| `kicad/glideclick.kicad_pro` | KiCad project |
| `kicad/glideclick.kicad_sch` | The schematic (editable source of truth) |
| `kicad/glideclick.kicad_sym` | Project-local symbol library (one symbol: the TM040040 12-pin interface) |
| `kicad/sym-lib-table` | Registers the project-local library |

All other symbols are unmodified KiCad 9 standard-library symbols, embedded in the
schematic by KiCad as usual, so the project opens without extra setup.

## Design summary

| Block | Parts | Basis |
| --- | --- | --- |
| USB-C receptacle | J1 16-pin USB 2.0 receptacle (candidate GCT USB4105-GF-A), R1/R2 5.1 kΩ Rd on CC1/CC2, U1 USBLC6-2SC6 ESD array on D+/D− and VBUS | USB Type-C sink termination; D+/D− pairs tied at the connector; SBU unused |
| 3.3 V supply | U2 NCP1117ST33T3G, C1/C2 10 µF | Raspberry Pi minimal design, §2.1.1 |
| RP2040 power | C6–C13 100 nF (one per IOVDD, USB_VDD, ADC_AVDD pin), C14/C15 1 µF on VREG_VIN/VREG_VOUT, C16/C17 100 nF on DVDD; VREG_VOUT feeds DVDD (+1V1) | §2.1.2–2.1.3. The guide recommends one 100 nF per supply pin; its own board shares one capacitor between pins 48 and 49 for space, this draft does not |
| Boot flash | U4 W25Q128JVSIQ, C5 100 nF, R6 1 kΩ to the BOOTSEL switch, R7 10 kΩ QSPI_SS pull-up (not fitted) | §2.2 |
| Clock | Y1 Abracon ABM8-272-T3 12 MHz, C3/C4 15 pF, R5 1 kΩ in series with XOUT | §2.3 |
| USB data | R3/R4 27 Ω series resistors at the MCU | §2.4.1 |
| Reset and debug | SW2 on RUN with R8 10 kΩ pull-up; J2 optional 3-pin SWD (SWCLK, GND, SWDIO); TESTEN tied to ground | RP2040 datasheet pin descriptions; the pull-up and switch are additions to the minimal design |
| Trackpad | J3 Cirque TM040040 12-pin interface on SPI0 | See below |
| Original daughterboard cables | J4 (14-way) and J5 (10-way) placeholders | See below |

Section numbers refer to *Hardware design with RP2040*. Component values are taken
from that guide; the schematic itself was drawn from scratch and does not copy
Raspberry Pi's CAD files.

### Trackpad interface

A Cirque 40 mm TM040040 in SPI mode has been run successfully from an RP2040
development board with QMK. The schematic reproduces that wiring:

| J1 pin (Cirque Table 1) | Function | Connection |
| --- | --- | --- |
| 1 | SCK | GPIO2 (RP2040 pin 4, SPI0 SCK) |
| 2 | MISO | GPIO4 (pin 6, SPI0 RX) |
| 3 | SS | GPIO5 (pin 7, SPI0 CSn) |
| 5 | MOSI | GPIO3 (pin 5, SPI0 TX) |
| 11 | GND | GND |
| 12 | VDD | +3V3 |
| 4, 6, 7, 8, 9, 10 | DR, BTN2, BTN3, BTN1, SCL, SDA | Unused (no-connect) |

This is a logical connection only. No footprint is assigned to J3.

### Reading the sheet

- **✕ no-connect flag**: a deliberate decision for this stage. On the unassigned
  RP2040 GPIOs (GPIO0–1, GPIO6–29) the flags are provisional and will be replaced
  when functions are assigned.
- **Bare pin on J4/J5** (no wire, no label, no flag): an open placeholder whose
  connection is unknown.
- **Crossed-out part**: kept in the design but not fitted (R7).

## Unknowns and open issues

Not verified, and therefore not drawn:

1. **Original 14-way and 10-way cables.** The 14-way cable is understood to carry
   the primary clicks, middle/scroll press, mechanical encoder, two side keys and
   four status LEDs; the 10-way carries the DPI and lighting switches. No complete
   pinout, pitch, contact orientation, return net or LED polarity has been
   measured. J4 and J5 are isolated placeholders: no nets, no power or ground, no
   footprint, excluded from board and BOM. Their pin numbers are arbitrary. A
   working guess that left click is on position 4 of the 14-way connector (counted
   left to right on a component-side photo) is unmeasured and is not in the
   schematic.
2. **GPIO assignment** for buttons, encoder, LEDs and switches waits on item 1. The
   prototype firmware's key-scan pins are a development-board setting, not a
   verified cable mapping, and are not drawn.
3. **Trackpad connector.** The connector part, cable mating side, contact face and
   orientation are unverified. Pin functions were checked against an available
   copy of the Cirque product specification for the 12-pin module. The spec could not be
   retrieved from a public manufacturer URL while preparing this draft. The
   TM040040 specification Cirque links today describes a different, 6-pin
   I2C-only "Gen6s" module and does not apply.
4. **USB-C receptacle variant.** J1's part and footprint are a candidate. Mounting
   style, height and position depend on case measurements that do not exist yet.
5. **Status LEDs.** How the original LEDs are wired and whether they can be driven
   directly is unknown; LED drive is out of scope for this stage.

Design decisions to revisit before layout:

6. **Regulator.** The NCP1117 is the reference-design part, but it is a SOT-223
   with up to 1.2 V dropout at full load, which leaves little headroom on a
   sagging 5 V bus and takes board area. A smaller low-dropout regulator may suit
   the mouse better.
7. **Flash size.** 16 MB is the reference part; a smaller compatible QSPI device
   is acceptable per the guide.
8. **BOOTSEL, RESET and SWD** have no footprints: switch, header or test pads is a
   layout decision.
9. **Crystal pads.** Y1 uses a generic 3.2 × 2.5 mm four-pad footprint with pads
   1/3 as the crystal and 2/4 grounded; confirm against the Abracon drawing.
10. **Shield and VBUS.** The receptacle shell is tied straight to ground and VBUS
    has no fuse or ferrite; revisit for EMC and fault protection.
11. **Sourcing.** Manufacturer part numbers are given for the ICs, crystal and
    connector; passives are generic values with a `Spec` field. No board-house
    part numbers have been assigned.
12. **KiCad version at layout.** The KiCad 10 standard library renames the USB-C
    receptacle's shell pin and pad from `S1` to `SH`. This schematic embeds the
    KiCad 9 symbol (`S1`), which matches the KiCad 9 footprint. If layout is done
    with KiCad 10 libraries, update J1 from the library first; otherwise the shell
    pads will not join GND.

## Verification

Checked with KiCad 9.0.9 (`kicad-cli`):

- **ERC**: 24 violations, all `pin_not_connected` on J4 (14) and J5 (10). These are
  the open placeholder pins and are left visible on purpose; no severities were
  changed and no exclusions were added. Everything else is clean, including
  symbol-library resolution.
- **Netlist**: the exported netlist was compared pin by pin with an independently
  written list of the intended connections (27 nets, 34 no-connect pins).
- **Pin numbers**: all 57 RP2040 symbol pins were compared with Figure 3 of the
  RP2040 datasheet.
- **Export**: PDF, netlist and BOM export complete without errors.

KiCad 10.0.8 opens the same file with the same results plus one
`lib_symbol_mismatch` warning on J1, caused by the library change described in
open issue 12. Every assigned footprint name exists in both the KiCad 9 and
KiCad 10 standard libraries.

Not checked: nothing has been built or powered, and footprints have not been
compared with manufacturer land patterns.

To repeat the checks (writing output outside the tracked files):

```sh
mkdir -p out
kicad-cli sch erc --severity-all -o out/erc.rpt kicad/glideclick.kicad_sch
kicad-cli sch export pdf -o out/schematic.pdf kicad/glideclick.kicad_sch
kicad-cli sch export netlist -o out/controller.net kicad/glideclick.kicad_sch
```

Without a local install, the official `kicad/kicad:9.0` container image provides the
same `kicad-cli`.

## Sources

- Raspberry Pi Ltd, *Hardware design with RP2040*, release 2 (build date
  20/08/2026), chapter 2 "Minimal design example":
  <https://datasheets.raspberrypi.com/rp2040/hardware-design-with-rp2040.pdf>
- Raspberry Pi Ltd, *RP2040 Datasheet*, release 13 (build date 19/11/2026),
  §1.4.1 Figure 3 "RP2040 Pinout for QFN-56 7×7 mm" and §1.4.2 pin descriptions:
  <https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf>
- USB Implementers Forum, *USB Type-C Cable and Connector Specification* (Rd sink
  termination): <https://www.usb.org/document-library/usb-type-cr-cable-and-connector-specification-release-24>
- onsemi NCP1117 datasheet: <https://www.onsemi.com/pdf/datasheet/ncp1117-d.pdf>
- Winbond W25Q128JV datasheet: <https://www.winbond.com/resource-files/W25Q128JV%20RevI%2008232021%20Plus.pdf>
- STMicroelectronics USBLC6-2 datasheet: <https://www.st.com/resource/en/datasheet/usblc6-2.pdf>
- Abracon ABM8 series datasheet: <https://abracon.com/Resonators/abm8.pdf>
- GCT USB4105 drawing: <https://gct.co/files/drawings/usb4105.pdf>
- Cirque *TM040040 Trackpad Specification*, version 1.2, Table 1 (12-pin J1).
- KiCad 9 standard symbol libraries. Their licence (CC BY-SA 4.0 with the KiCad
  design exception) permits embedding symbols in a design without affecting the
  design's own licence: <https://www.kicad.org/libraries/license/>
