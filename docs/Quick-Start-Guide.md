---
title: XME0726 Quick Start Guide
product: XME0726
doc_id: OSSDRLAB-XME0726-QSG
version: 1.0
date: 2026-11-28
repo: https://github.com/OpenSourceSDRLab/ZYNQ7020-XME0726
---

<!-- ossl:header -->
<p><a href="https://www.opensourcesdrlab.com"><img src="../images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# XME0726 Quick Start Guide

| Product | Document | Version | Date |
|---|---|---|---|
| XME0726 | OSSDRLAB-XME0726-QSG | 1.0 | 2026-11-28 |
<!-- /ossl:header -->

## 1. Overview

The XME0726 is a 45 × 35 mm system module built around the Xilinx/AMD Zynq-7000 SoC in the CLG400 package. It carries 1 GB of DDR3 memory, a 256 Mbit QSPI flash and a Gigabit Ethernet PHY, and brings the remaining PS and PL I/O out to two 120-pin board-to-board connectors. The XME0726 carrier board adds power, USB JTAG/UART, microSD, USB host, HDMI output, CAN, RS-485, an FMC LPC connector and a 40-pin header.

| Item | XME0726-10 | XME0726-20 |
|---|---|---|
| SoC | XC7Z010 (CLG400), 28K logic cells | XC7Z020 (CLG400), 85K logic cells |
| Processor | dual-core Arm Cortex-A9, up to 667 MHz | dual-core Arm Cortex-A9, up to 766 MHz |
| PL I/O bank 13 | not available on the XC7Z010 | available |

> **Note:** read the marking on the SoC of your module and select exactly that device and speed grade in Vivado.

## 2. What you need

| Item | Notes |
|---|---|
| XME0726 module | |
| XME0726 carrier board, or your own carrier | steps 4 to 6 use the XME0726 carrier board |
| 12 V DC power supply | barrel connector J9 on the carrier |
| USB Type-C cable | JTAG and serial console (FT2232H on the carrier) |
| microSD card | only for SD-card boot |
| PC with Vivado and Vitis | from AMD: <https://www.xilinx.com/support/download.html> |
| Serial terminal | any terminal program |

No prebuilt boot image or reference design is included in this release.

## 3. Board resources

### 3.1 On the module

| Function | Part | Connection |
|---|---|---|
| DDR3, 1 GB, 32-bit | 2 × MT41K256M16TW-107, powered at 1.5 V | PS bank 502 |
| QSPI flash, 256 Mbit | W25Q256FVEI, 3.3 V | MIO1 to MIO6 |
| Gigabit Ethernet PHY | RTL8211F, PHY address 1, RGMII at 1.8 V | MIO16 to MIO27, MDIO on MIO52/53, reset on MIO7 |
| PS clock | 33.333333 MHz oscillator | PS_CLK, ball E7 |
| User LED (green) | D3, lights when the pin is low | MIO0 |
| DONE LED (green) | D2, lights after the PL is configured | DONE |
| Power LED (red) | D5 | 3.3 V |
| Reset supervisor | STM811, input `RESET_N` from the carrier (active low) | PS_POR_B |

### 3.2 Power and I/O voltage

- The module is powered with **5 V** on JM3 pins 111 to 120.
- The carrier supplies the PL bank voltages: VCCIO35 on JM1 pins 29/30, VCCIO34 on JM3 pins 29/30 and VCCIO13 on JM3 pins 89/90. These are HR banks (1.2 V to 3.3 V).
- MIO bank 500 works at 3.3 V (8 pins on the connector); MIO bank 501 works at 1.8 V (24 pins on the connector).
- Connector parts: AXK5A2137YG on the module, AXK6A2337YG on the carrier (Panasonic), 3 mm stacking height.

> **Warning:** on the XME0726 carrier board VCCIO13, VCCIO34 and VCCIO35 are connected to **3.3 V**. The separate VADJ regulator is not fitted by default. Check the I/O voltage of any FMC card or header module before you connect it.

## 4. Set the boot mode (carrier switch SW1)

| Boot mode | SW1-1 | SW1-2 |
|---|---|---|
| JTAG | ON | ON |
| QSPI flash | ON | OFF |
| SD card | OFF | OFF |

The switch drives the module signals MODE0 (SW1-1) and MODE1 (SW1-2); ON pulls the signal low. NAND boot is not supported. On your own carrier, leave a signal open for logic 1 and pull it to ground for logic 0.

## 5. First power-up

1. With the power off, fit the module on the carrier. Match the orientation shown in the photo below, then press both connectors down evenly.

    <p><img src="../images/XME0726-carrier.jpg" alt="XME0726 module on the carrier board" width="60%"></p>

2. Set SW1 to **JTAG** for development.

3. Connect the USB Type-C port (J5) to the PC. It provides two interfaces: JTAG and the PS UART.

4. Connect the 12 V supply to J9. The red power LEDs on the carrier and the module light up.

5. Open the new serial port in your terminal at **115200 baud, 8 data bits, no parity, 1 stop bit** (the default of the Zynq PS UART).

6. Open Vivado Hardware Manager and auto-connect. The Zynq device should appear on the JTAG chain.

> **Tip:** if no serial port or JTAG cable appears, install the FTDI driver (it is also offered by the Vivado installer's cable-driver option) and check that the cable carries data.

## 6. Create your first design

1. In Vivado, create a project for your device, for example `xc7z020clg400-2` or `xc7z010clg400-1`.

2. Create a block design, add the **ZYNQ7 Processing System** and set it up as follows:

    | Setting | Value |
    |---|---|
    | Input clock | 33.333333 MHz |
    | MIO bank 0 / bank 1 voltage | LVCMOS 3.3 V / LVCMOS 1.8 V |
    | DDR | DDR3 (1.5 V), MT41K256M16 RE-125 preset, 32-bit data width |
    | Quad SPI flash | single device, x4, MIO1 to MIO6 |
    | UART 0 | MIO14 (RX), MIO15 (TX) |
    | Ethernet 0 | MIO16 to MIO27, MDIO on MIO52/53 |
    | SD 0 (carrier microSD) | MIO40 to MIO45 |
    | USB 0 (carrier USB host) | MIO28 to MIO39, PHY reset on MIO46 |
    | CAN 0 | MIO10 (RX), MIO11 (TX) |
    | CAN 1 | MIO12 (TX), MIO13 (RX) |
    | I2C 0 (EEPROM, RTC) | MIO50 (SCL), MIO51 (SDA) |
    | GPIO | MIO0 module LED, MIO7 Ethernet PHY reset, MIO9 carrier PS LED |

3. Run block automation without applying a board preset, create the HDL wrapper, generate the bitstream and export the hardware (`.xsa`).

4. In Vitis, create a platform from the `.xsa`, create the **Hello World** application and run it over JTAG. The message appears on the serial console.

5. To boot from SD card, create `BOOT.BIN` (FSBL, bitstream, application) with *Create Boot Image*, copy it to a FAT32-formatted microSD card, set SW1 to **SD card** and power-cycle the board. For QSPI boot, program `BOOT.BIN` with *Program Flash Memory*, then set SW1 to **QSPI**.

> **Note:** the settings above were taken from the schematics. They have not been run on a board by OpenSourceSDRLab yet.

## 7. Carrier board reference

### 7.1 Connectors and devices

| Reference | Function |
|---|---|
| J1 | Gigabit Ethernet (RJ45) |
| J2 | USB 2.0 host, Type A (USB3320C PHY) |
| J3 | microSD (TXS02612 level shifter) |
| J4 | HDMI output, driven by the PL |
| J5 | USB Type-C: JTAG and UART (FT2232H) |
| J6 | two CAN ports (SN65HVD230) |
| J7 | two RS-485 ports (MAX3485), driven by the PL |
| J8 | FMC LPC connector (the gigabit transceiver pins are not used) |
| J9 | 12 V DC input |
| JP1 | 40-pin GPIO header |
| SW1 | boot mode |
| K1 / K3 | reset key / PL user key |
| U39 / U45 | I2C EEPROM, address 0x50 / RX8010SJ real-time clock, address 0x32, CR1220 battery |

### 7.2 PL clock, key, LEDs and HDMI

| Signal | Ball | Notes |
|---|---|---|
| 50 MHz PL clock | L16 | `FPGA_GCLK1` |
| PL key K3 | F16 | low when pressed; shared with JP1 `GPIO1_8P` |
| PL LED D8 | F17 | high = on; shared with JP1 `GPIO1_8N` |
| PS LED D7 | MIO9 | high = on |
| HDMI clock P / N | K17 / K18 | TMDS |
| HDMI data 0 P / N | N15 / N16 | TMDS |
| HDMI data 1 P / N | M17 / M18 | TMDS |
| HDMI data 2 P / N | F19 / F20 | TMDS |
| HDMI SCL / SDA | D19 / D20 | |
| HDMI hot-plug detect | L17 | inverted: low when a display is connected |

### 7.3 RS-485 (PL)

| Port | TXD | RXD | DE (driver enable) |
|---|---|---|---|
| RS-485 0 | V20 | T20 | W20 |
| RS-485 1 | N17 | P18 | U20 |

### 7.4 40-pin header JP1

| Pin | Signal | Ball | Pin | Signal | Ball |
|---|---|---|---|---|---|
| 1 | GPIO1_0P | L14 | 2 | GPIO1_0N | L15 |
| 3 | GPIO1_1P | M14 | 4 | GPIO1_1N | M15 |
| 5 | GPIO1_2P | H15 | 6 | GPIO1_2N | G15 |
| 7 | GPIO1_3P | K16 | 8 | GPIO1_3N | J16 |
| 9 | GPIO1_4P | J18 | 10 | GPIO1_4N | H18 |
| 11 | +5 V | - | 12 | GND | - |
| 13 | GPIO1_5P | K14 | 14 | GPIO1_5N | J14 |
| 15 | GPIO1_6P | E17 | 16 | GPIO1_6N | D18 |
| 17 | GPIO1_7P | H16 | 18 | GPIO1_7N | H17 |
| 19 | GPIO1_8P | F16 | 20 | GPIO1_8N | F17 |
| 21 | GPIO1_9P | K19 | 22 | GPIO1_9N | J19 |
| 23 | GPIO1_10P | G17 | 24 | GPIO1_10N | G18 |
| 25 | GPIO1_11P | C20 | 26 | GPIO1_11N | B20 |
| 27 | GPIO1_12P | E18 | 28 | GPIO1_12N | E19 |
| 29 | +3.3 V | - | 30 | GND | - |
| 31 | GPIO1_13P | B19 | 32 | GPIO1_13N | A20 |
| 33 | GPIO1_14P | G19 | 34 | GPIO1_14N | G20 |
| 35 | GPIO1_15P | J20 | 36 | GPIO1_15N | H20 |
| 37 | GPIO1_16P | M19 | 38 | GPIO1_16N | M20 |
| 39 | GPIO1_17P | L19 | 40 | GPIO1_17N | L20 |

<div style="page-break-before:always"></div>

### 7.5 FMC LPC (J8)

Bank 13 signals require the XC7Z020.

| FMC signal | Ball P / N | FMC signal | Ball P / N |
|---|---|---|---|
| LA00_CC | N18 / P19 | LA01_CC | U14 / U15 |
| LA02 | T12 / U12 | LA03 | V12 / W13 |
| LA04 | U13 / V13 | LA05 | T11 / T10 |
| LA06 | T14 / T15 | LA07 | W14 / Y14 |
| LA08 | P14 / R14 | LA09 | R16 / R17 |
| LA10 | P15 / P16 | LA11 | Y16 / Y17 |
| LA12 | V15 / W15 | LA13 | T16 / U17 |
| LA14 | T17 / R18 | LA15 | Y18 / Y19 |
| LA16 | V16 / W16 | LA17_CC | N20 / P20 |
| LA18_CC | U18 / U19 | LA19 | V17 / V18 |
| LA20 | W18 / W19 | LA21 | Y12 / Y13 |
| LA22 | V11 / V10 | LA23 | V6 / W6 |
| LA24 | U7 / V7 | LA25 | T5 / U5 |
| LA26 | W10 / W9 | LA27 | Y7 / Y6 |
| LA28 | U9 / U8 | LA29 | V8 / W8 |
| LA30 | W11 / Y11 | CLK0_M2C | Y9 / Y8 |
| CLK1_M2C | T9 / U10 |  |  |

The full connector pin tables are in `hardware/XME0726_Pinout_Table.xlsx`.

## 8. Support

- Product page: <https://opensourcesdrlab.com/products/opensourcesdrlab-fpga-core-board-xilinx-zynq7020-arm-industrial-grade-zynq-core-board-xme0726>
- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>

<!-- ossl:footer -->
---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
<!-- /ossl:footer -->
