<p><a href="https://www.opensourcesdrlab.com"><img src="images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# ZYNQ7020-XME0726

Schematics, pinout table, mechanical drawings and a Quick Start Guide for the **OpenSourceSDRLab XME0726**, a compact Zynq-7000 (XC7Z010 / XC7Z020) core board, and its carrier board.

<p align="center">
  <img src="images/XME0726-top.jpg" alt="XME0726 core board, top" width="45%">
  <img src="images/XME0726-bottom.jpg" alt="XME0726 core board, bottom" width="45%">
</p>
<p align="center">
  <img src="images/XME0726-carrier.jpg" alt="XME0726 core board on the carrier board" width="60%">
</p>

## Product link

<https://opensourcesdrlab.com/products/opensourcesdrlab-fpga-core-board-xilinx-zynq7020-arm-industrial-grade-zynq-core-board-xme0726>

## About the board

- SoC: Xilinx/AMD **Zynq-7000** in CLG400, XC7Z010 (XME0726-10) or **XC7Z020** (XME0726-20), dual-core Arm Cortex-A9
- Memory: 1 GB DDR3 (32-bit) and 256 Mbit QSPI flash
- Network: Gigabit Ethernet PHY (RTL8211F) on the module
- I/O: two 120-pin board-to-board connectors with 32 PS MIO and up to 120 PL I/O (60 differential pairs; bank 13 needs the XC7Z020)
- Size: 45 × 35 mm, powered with 5 V from the carrier
- Operating temperature: -40 °C to +85 °C (as listed on the product page)
- Carrier board: Gigabit Ethernet, USB host, USB Type-C JTAG/UART, microSD, HDMI output, 2 × CAN, 2 × RS-485, FMC LPC, 40-pin header, EEPROM, real-time clock, 12 V input

The photos show a module and the carrier board; check the product page for what is included in your order.

## Quick start

1. Fit the module on the carrier, set the boot switch SW1 to JTAG (both ON).
2. Connect the USB Type-C port to your PC and the 12 V supply to the carrier.
3. Open the serial port at 115200 8N1 and connect with Vivado Hardware Manager.

The full steps, the processing-system settings and the pin tables are in the **[Quick Start Guide](docs/Quick-Start-Guide.md)** ([PDF](docs/Quick-Start-Guide.pdf)).

## Repository layout

| Path | Contents |
|---|---|
| `hardware/XME0726_Schematic.pdf` | Core board schematic |
| `hardware/XME0726-Carrier_Schematic.pdf` | Carrier board schematic |
| `hardware/XME0726_Pinout_Table.xlsx` | Connector JM1 / JM3 pin tables with SoC ball numbers and carrier signal names |
| `hardware/XME0726_Mechanical_and_Trace_Lengths.pdf` | Core board dimensions and PCB trace lengths |
| `hardware/mechanical/` | DXF drawings: core board (bottom side) and carrier board |
| `docs/` | Quick Start Guide (Markdown and PDF) |
| `images/` | Product photos |

## Downloads (Releases)

The same hardware files are also bundled on the [Releases](../../releases) page:

| File | Contents |
|---|---|
| `ZYNQ7020-XME0726_hardware-files.zip` | Everything in `hardware/` and the Quick Start Guide PDF |

Check a download with `shasum -a 256 -c SHA256SUMS.txt` (macOS / Linux) or `certutil -hashfile <file> SHA256` (Windows).

## Licence

Files created by OpenSourceSDRLab are released under the [Apache License 2.0](LICENSE); see [NOTICE.md](NOTICE.md) for the file list and trademarks.

## Support

- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>
- Blog and user manuals: <https://blog.opensourcesdrlab.com>

---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
