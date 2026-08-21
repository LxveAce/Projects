# Hardware Inventory - Purchased Items

All items purchased via Amazon and specialty PCB shops. Organized by category with links to manufacturer pages, datasheets, and setup guides where available.

**Estimated Total Spend: ~$2,850 - $3,200**

---

## Microcontrollers & Development Boards

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | CanaKit Raspberry Pi 5 Starter Kit PRO (8GB, 128GB) | [B0CRSNCJ6Y](https://amazon.com/dp/B0CRSNCJ6Y) | ~$260 | [CanaKit](https://www.canakit.com/canakit-raspberry-pi-5-starter-kit-turbine-black.html) | Project Nomad, Kismet, general |
| 2 | CanaKit Raspberry Pi Zero 2 W Starter Kit | [B0CT1Q3PCD](https://amazon.com/dp/B0CT1Q3PCD) | ~$75 | [CanaKit](https://www.canakit.com/raspberry-pi-zero-2-w.html) / [RPi Foundation](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) | Pwnagotchi |
| 3 | Meshnology N30 ESP32 LoRa V3 Kit (SX1262, 915MHz) | [B0F4XPYLXR](https://amazon.com/dp/B0F4XPYLXR) | ~$25-35 | [Meshnology](https://meshnology.com/) / [Heltec](https://heltec.org/project/wifi-lora-32-v3/) | Meshtastic |
| 4 | Lonely Binary ESP32 Gold Edition 3-Pack (IPEX antenna) **×2 packs (6 units)** | [B0FRXZD6VC](https://amazon.com/dp/B0FRXZD6VC) | ~$36/ea ($72 total) | [Lonely Binary](https://lonelybinary.com/en-us/products/esp32-ipex-kit) | Marauder, BLE, Flock, spares |
| 5 | ESP32 ESP-WROOM-32 Dev Board | [B07WCG1PLV](https://amazon.com/dp/B07WCG1PLV) | ~$7-10 | [Espressif](https://www.espressif.com/en/producttype/esp32-wroom-32) | Marauder, general |
| 6 | AEDIKO ESP32 GPIO Breakout Board 5-Pack | [B0D2HNT8ZR](https://amazon.com/dp/B0D2HNT8ZR) | ~$15-20 | AEDIKO | General prototyping |
| 7 | Waveshare ESP32-C5 WiFi 6 Dev Board (N16R8) | [B0G34WYL8M](https://amazon.com/dp/B0G34WYL8M) | ~$18-22 | [Waveshare](https://www.waveshare.com/esp32-c5-wifi6-kit-n16r4.htm) | **Cyberdeck: Dual-band Marauder C5 #1** (2.4+5GHz, IPEX antenna) |
| 8 | Waveshare ESP32-C5 WiFi 6 Dev Board (variant) | [B0G3Q1QS93](https://amazon.com/dp/B0G3Q1QS93) | ~$18-22 | [Waveshare](https://www.waveshare.com/product/arduino/boards-kits/esp32-c5.htm) | **Cyberdeck: Dual-band scanner C5 #2** (2.4+5GHz, IPEX antenna) |
| 9 | LILYGO T-Display-S3 ESP32-S3 1.9" TFT (ST7789, 170x320) | [B0B93NWL6G](https://amazon.com/dp/B0B93NWL6G) | ~$18-22 | [LILYGO](https://www.lilygo.cc/products/t-display-s3) | OUI-Spy, portable tools |
| 10 | DIGISHUO Raspberry Pi Zero 2 W Kit (w/ SD, cables, headers) | — | ~$35-45 | DIGISHUO / [RPi Foundation](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/) | **RaspyJack (Project 19)** |
| 11 | EC Buying BW16-Kit 3-Pack (RTL8720DN, dual-freq WiFi 2.4+5GHz, BT5.0) | — | ~$23 | EC Buying / [Realtek](https://www.realtek.com/en/products/communications-networking/item/rtl8720dn) | Dual-band WiFi/BLE projects |
| 12 | ESP32-S2U Dev Board 3-Pack (extended antennas, 4MB flash, Type-C, CP2102) | — | ~$20 | TOP DIY TECH / [Espressif](https://www.espressif.com/en/products/socs/esp32-s2) | USB-native ESP32 projects |

### Datasheets & Drivers
- **Raspberry Pi 5**: [Datasheet](https://www.raspberrypi.com/products/raspberry-pi-5/) | [Quick Start](https://www.canakit.com/quick-start/pi)
- **Raspberry Pi Zero 2 W**: [Product Brief](https://datasheets.raspberrypi.com/rpizero2/raspberry-pi-zero-2-w-product-brief.pdf) | [Documentation](https://www.raspberrypi.com/documentation/)
- **Heltec LoRa V3**: [Datasheet V3.2](https://resource.heltec.cn/download/WiFi_LoRa_32_V3/HTIT-WB32LA_V3.2.pdf) | [Wiki](https://wiki.heltec.org/docs/devices/open-source-hardware/esp32-series/lora-32/wifi-lora-32-v3/) | CP2102 driver required
- **ESP32-WROOM-32**: [Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-wroom-32_datasheet_en.pdf) | [CP2102 Driver](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
- **ESP32-C5**: [Module Datasheet](https://documentation.espressif.com/esp32-c5-wroom-1_wroom-1u_datasheet_en.pdf) | [Waveshare Wiki](https://www.waveshare.com/wiki/ESP32-C5-WIFI6-KIT-NXRX)
- **Lonely Binary ESP32**: [CH34X Driver](https://lonelybinary.com/en-us/products/esp32-ipex-kit) | [ESP32 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf)
- **Arduino IDE ESP32 Setup**: [Install Guide](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html) (Board URL: `https://dl.espressif.com/dl/package_esp32_index.json`)

---

## Displays

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | Waveshare 2.13" E-Ink Display HAT V4 (250x122, SPI) | [B071S8HT76](https://amazon.com/dp/B071S8HT76) | ~$13-20 | [Waveshare](https://www.waveshare.com/2.13inch-e-paper-hat.htm) | Pwnagotchi |
| 2 | ELECROW CrowPanel 5" HMI ESP32 Display (800x480, capacitive) | [B0DL5WB7RQ](https://amazon.com/dp/B0DL5WB7RQ) | ~$35 | [ELECROW](https://www.elecrow.com/esp32-display-5-inch-hmi-display-rgb-tft-lcd-touch-screen-support-lvgl.html) | IoT dashboards |
| 3 | Hosyond 7" Touchscreen IPS DSI Display for Pi x2 (800x480) | [B0D3QB7X4Z](https://amazon.com/dp/B0D3QB7X4Z) | ~$55 ea | [Hosyond](https://hosyond.com/) | Pi desktop, dashboards |
| 4 | ELECROW 5" Resistive Touch Screen TFT LCD (800x480, HDMI) | [B013JECYF2](https://amazon.com/dp/B013JECYF2) | ~$36 | [ELECROW](https://www.elecrow.com/hdmi-5-inch-800x480-tft-display-with-automatic-backlight-control.html) | Pi displays |
| 5 | ESP32 2.8" CYD Touchscreen 2-Pack (240x320, ILI9341) | [B0G4YZ7532](https://amazon.com/dp/B0G4YZ7532) | ~$15-18 | Generic (Sunton) | IoT panels, tools |
| 6 | AITRIP 4.0" ESP32 Touchscreen (320x480, ST7796) | [B0GGB5W5XK](https://amazon.com/dp/B0GGB5W5XK) | ~$15-20 | AITRIP | IoT panels, tools |
| 7 | Waveshare 1.44" LCD Display HAT (ST7735S, 128x128, SPI, joystick+3 buttons) | [B077Z7DWW1](https://amazon.com/dp/B077Z7DWW1) | ~$12-15 | [Waveshare](https://www.waveshare.com/1.44inch-lcd-hat.htm) | **RaspyJack (Project 19)** |
| 8 | Hosyond 1.3" OLED Display 5-Pack (SH1106, I2C, 128x64, blue) | — | ~$18 | Hosyond | ESP32 status displays, general |

### Datasheets & Drivers
- **Waveshare 2.13" E-Ink V4**: [Spec PDF](https://files.waveshare.com/upload/4/4e/2.13inch_e-Paper_V4_Specification.pdf) | [Wiki](https://www.waveshare.com/wiki/2.13inch_e-Paper_HAT_Manual) | [GitHub Demo Code](https://github.com/waveshareteam/e-Paper) | [Schematic](https://www.waveshare.com/wiki/File:2.13inch_e-Paper_HAT_Schematic.pdf)
- **ELECROW 5" HMI**: [User Manual](https://www.elecrow.com/download/product/ESP32_Display/ESP32_Display_HMI_User_Manual.pdf) | [Wiki](https://www.elecrow.com/wiki/ESP32_Display_5.0-inch_HMI_Arduino_Tutorial.html) | [GitHub](https://github.com/Elecrow-RD/CrowPanel-5.0-HMI-ESP32-Display-800x480)
- **ELECROW 5" HDMI**: [LCD-show driver](https://github.com/goodtft/LCD-show) | [Setup gist](https://gist.github.com/kaz-yos/992df9f479a2063cf33ab61d4660799c)
- **CYD 2.8"**: [Community GitHub](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display) | [Specs PDF](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display/blob/main/OriginalDocumentation/2-Specification/ESP32-2432S028%20Specifications-EN.pdf) | [Pinout](https://randomnerdtutorials.com/esp32-cheap-yellow-display-cyd-pinout-esp32-2432s028r/)
- **AITRIP 4.0" ST7796**: [LCD Wiki](https://www.lcdwiki.com/4.0inch_SPI_Module_ST7796) | Library: TFT_eSPI (Bodmer)

---

## Networking & Antennas

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | Panda Wireless PAU0F AXE3000 WiFi 6E USB 3.0 Adapter | [B0D972VY9B](https://amazon.com/dp/B0D972VY9B) | ~$60 | [Panda Wireless](https://www.pandawireless.com/pandaAXE3000dualant.html) | Kismet, pentesting |
| 2 | RT5370 WiFi USB Dongle (150Mbps, 2.4GHz) | [B0GVYVB8NR](https://amazon.com/dp/B0GVYVB8NR) | ~$8-12 | Generic (Ralink/MediaTek) | Pi WiFi, monitoring |
| 3 | 915MHz LoRa Antenna 3dBi 2-Pack + IPEX cables | [B0FRGD4MNB](https://amazon.com/dp/B0FRGD4MNB) | ~$8-12 | Generic | Meshtastic |
| 4 | Bingfu WiFi/BT Antenna 2-Pack (2.4/5.8GHz) | [B0GSTZZPWV](https://amazon.com/dp/B0GSTZZPWV) | ~$8-10 | [Bingfu](https://bingfushop.com/) | Meshtastic gateway |
| 5 | DIYmall 2.4G WiFi Antenna 2-Pack + U.FL cables | [B00ZBJNO9O](https://amazon.com/dp/B00ZBJNO9O) | ~$8 | [DIYmall](http://www.diymalls.com/) | ESP32 WiFi range |
| 6 | Boobrie RP-SMA to SMA Adapter 2-Pack | [B07D9JYMYJ](https://amazon.com/dp/B07D9JYMYJ) | ~$5-7 | [Boobrie](https://www.boobrie.net/) | Antenna adapting |
| 7 | Rydocyee IPEX U.FL to SMA Female Pigtail Cables (15cm) | — | ~$5-8 | Rydocyee | **Cyberdeck: ESP32-C5 IPEX→SMA bulkhead** |
| 8 | Cable Matters USB to Ethernet Adapter (AX88772, USB 2.0, 10/100) | — | ~$8-12 | [Cable Matters](https://www.cablematters.com/) | **RaspyJack (Project 19)** |
| 9 | Eifagur 315MHz SMA Male Antenna 2-Pack (for CC1101 / garage door openers) | — | ~$11 | Eifagur | **HaleHound (Project 18)** — CC1101 US band |

### Datasheets & Drivers
- **Panda PAU0F (MT7921A)**: [Specs](https://www.pandawireless.com/Specs%20|%20Panda%20Wireless.html) | [Windows Driver](https://www.pandawireless.com/pandaWiFi6E.htm) | [Linux in-kernel](https://github.com/morrownr/USB-WiFi)
- **RT5370**: [Drivers (Archive.org)](https://archive.org/details/ralink-rt-5370-usbwifi-drivers-manual) | [Windows Drivers](https://www.wireless-driver.com/ralink-usb-rt2870r-t2770-rt357x-rt5370-windows-drivers-ver3240/)

---

## Power & Battery

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | PiSugar S 1200mAh UPS Battery for Pi Zero | [B0GLYFCM2F](https://amazon.com/dp/B0GLYFCM2F) | ~$28 | [PiSugar](https://www.pisugar.com/products/pisugar-s-raspberry-pi-zero-battery) | Pwnagotchi |
| 2 | SunFounder BreadVolt Breadboard Power Supply (5V/3.3V) | [B0D31CWN3X](https://amazon.com/dp/B0D31CWN3X) | ~$10 | [SunFounder](https://www.sunfounder.com/products/sunfounder-breadvolt-breadboard-power-supply-module) | Prototyping |
| 3 | EEMB 3.7V 1000mAh LiPo Battery (JST 1.25mm, 503450) | [B08214DJLJ](https://amazon.com/dp/B08214DJLJ) | ~$8-12 | [EEMB](https://efriendsworld.com/) | **OUI-Spy** (LILYGO T-Display-S3 portable power) |

### Datasheets & Drivers
- **PiSugar S**: [Pwnagotchi Guide](https://docs.pisugar.com/docs/product-wiki/pwnagotchi/intro) | [GitHub](https://github.com/PiSugar/PiSugar) | NOTE: PiSugar S lacks I2C -- no software battery monitoring (need PiSugar 2/3 for that)
- **BreadVolt**: [Datasheet](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/8924/CN0459D%20%20%20BreadVolt%20Breadboard%20Power%20Supply%20Module%20.pdf) | [Docs](https://docs.sunfounder.com/projects/breadvolt/en/latest/) | [GitHub](https://github.com/sunfounder/breadvolt)

---

## Storage

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | 128GB Micro SD Card 6-Pack (U3/A1/V30) | [B0DDGSC3PT](https://amazon.com/dp/B0DDGSC3PT) | ~$35-45 | Lerdisk/Factory Wholesale | Pi projects, Meshtastic |
| 2 | KOOTION 10-Pack 16GB Micro SD Cards (Class 10) | [B07XJVFVSJ](https://amazon.com/dp/B07XJVFVSJ) | ~$19-25 | [KOOTION](https://shop.kootion.com/) | Bulk provisioning |
| 3 | INLAND 10-Pack 32GB USB 3.0 Flash Drives | [B09LLWTMXQ](https://amazon.com/dp/B09LLWTMXQ) | ~$24-30 | INLAND (Micro Center) | Bootable OS, firmware |
| 4 | Kiorafoto 54-Slot Micro SD Card Case | [B0CQLNC22P](https://amazon.com/dp/B0CQLNC22P) | ~$15-20 | [Kiorafoto](https://www.kiorafoto.com/) | Organization |
| 5 | JJC 36-Slot SD/Micro SD Card Wallet | [B07SYPYH5M](https://amazon.com/dp/B07SYPYH5M) | ~$14 | [JJC](https://jjcfoto.com/product/jcr-sdmsd36/) | Organization |

---

## Input Devices

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | ProtoArc XK01 TP Foldable Bluetooth Keyboard + Touchpad | [B0FYNPT7XF](https://amazon.com/dp/B0FYNPT7XF) | ~$46 | [ProtoArc](https://www.protoarc.com/products/xk01-tp-foldable-keyboard-with-touchpad) | Field work |
| 2 | Rii K06 Mini Bluetooth Keyboard x2 (backlit, IR learning) | [B0BML42L6X](https://amazon.com/dp/B0BML42L6X) | ~$27 ea | [Rii](https://www.riimall.com/) | Headless Pi control |

### Datasheets & Drivers
- **Rii K06**: [Manual PDF](http://www.riitek.com/upload/K06BT.pdf) -- no drivers needed (Bluetooth HID)

---

## Tools & Supplies

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | Fluke 17B+ Digital Multimeter | [B0779621KZ](https://amazon.com/dp/B0779621KZ) | ~$155-173 | [Fluke](https://www.fluke.com/en-us/product/electrical-testing/digital-multimeters/fluke-17b-plus) | All electronics work |
| 2 | Professional Silicone Soldering Pad (17.7" x 11.8") | [B0D7MF2MPZ](https://amazon.com/dp/B0D7MF2MPZ) | ~$10-15 | Generic | Soldering workspace |
| 3 | MYJOR Kapton Tape 4-Roll Assortment (1/4" - 1") | [B07RZYY2T1](https://amazon.com/dp/B07RZYY2T1) | ~$8-12 | MYJOR | PCB protection |
| 4 | Soldering Iron + Workstation | N/A (owned) | -- | -- | All soldering work |
| 5 | Haojiaho Anti-Static ESD Cleaning Brushes 10-Pack | — | ~$5-7 | Haojiaho | PCB/component cleaning |
| 6 | Sn42/Bi58 Lead-Free Solder Paste 30g (low-temp, 138°C) | — | ~$8-10 | Generic | SMD rework, fine-pitch soldering |

### Datasheets & Drivers
- **Fluke 17B+**: [Product Page](https://www.fluke.com/en-us/product/electrical-testing/digital-multimeters/fluke-17b-plus) | [Datasheet](https://profitools.az/wp-content/uploads/2022/12/Fluke-17B-Digital-Multimeter-datasheet.pdf) | [User Manual](https://pim-resources.coleparmer.com/instruction-manual/17785-13-14-15b-17b-digital-multimeters-manual.pdf)

---

## Components & Prototyping

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | REXQualis Electronics Component Fun Kit (500+ pcs) | [B073ZC68QG](https://amazon.com/dp/B073ZC68QG) | ~$14 | [REXQualis](https://www.rexqualis.com/) | Learning, prototyping |
| 2 | Glarks 190Pcs 2.54mm Pin Header Connector Kit | [B09BDX69VX](https://amazon.com/dp/B09BDX69VX) | ~$12-15 | [Glarks](https://glarkshardware.shop/) | PCB connections |
| 3 | ELEGOO 6PCS 170-Point Mini Breadboard | [B09ZQPRFTB](https://amazon.com/dp/B09ZQPRFTB) | ~$7-10 | [ELEGOO](https://www.elegoo.com/) | Circuit prototyping |
| 4 | CC1101 SubGHz Wireless Transceiver 2-Pack (315/433/868/915MHz, SMA antenna) | [B01DS1WUEQ](https://amazon.com/dp/B01DS1WUEQ) | ~$22 | Generic | **HaleHound (Project 18)** — SubGHz TX/RX |
| 5 | HiLetgo NRF24L01+PA+LNA 2-Pack (2.4GHz, 1100m range, SMA antenna) | [B00WG9HO6Q](https://amazon.com/dp/B00WG9HO6Q) | ~$8-10 | [HiLetgo](https://www.hiletgo.com/) | **HaleHound (Project 18)** — 2.4GHz RF |
| 6 | HiLetgo PN532 NFC/RFID Module V3 (I2C/SPI/HSU, 13.56MHz, incl. S50 cards) | [B01I1J17LC](https://amazon.com/dp/B01I1J17LC) | ~$6-8 | [HiLetgo](https://www.hiletgo.com/) | **HaleHound (Project 18)** — NFC read/write/emulate |
| 7 | Cylewet 10Pcs 5V Active Buzzer (electromagnetic, continuous tone) | [B01N7NHSY6](https://amazon.com/dp/B01N7NHSY6) | ~$5-7 | Cylewet | **OUI-Spy** alert buzzer, general |
| 8 | HiRCTR NRF24L01+ Wireless Transceiver 4-Pack (2.4GHz) | — | ~$8 | HiRCTR / XKD store | Spares, future RF projects |
| 9 | NRF24L01 Socket Adapter Board 5-Pack (8-pin breakout) | — | ~$9 | jumu | Easy NRF24 module mounting |
| 10 | NRF24L01+ Module (bare, from PCB order) | — | ~$1.20 | WRF24010R | Spare, low-power variant |
| 11 | ALLECIN 24-Value Electrolytic Capacitor Assortment Kit (0.1uF-1000uF) | — | ~$14 | ALLECIN | General prototyping, power filtering |

---

## Custom DIY PCBs

| # | Product | SKU | Price | Notes |
|---|---------|-----|-------|-------|
| 1 | ESP32-RF_Ebyte DIY-PCB | PDE25598P | $20.00 | Custom PCB for ESP32 + Ebyte RF module |
| 2 | WiFiX DIY-PCB | PDE25594P | $20.00 | Custom WiFi scanner PCB |
| 3 | ESP32-RF DIY-PCB | PIE25592P | $20.00 | Custom PCB for ESP32 + RF projects |
| 4 | C3Mini-RF | PDE25591P | $15.00 | Compact ESP32-C3 + RF PCB |

**Order Total: $157.77** (subtotal $76.20 + $46.14 shipping + $35.43 tariff)

---

## Accessories

| # | Product | ASIN | Price | Manufacturer | Project(s) |
|---|---------|------|-------|-------------|------------|
| 1 | JSAUX Micro HDMI to HDMI Adapter x3 (4K@60Hz) | [B09LYPXPH6](https://amazon.com/dp/B09LYPXPH6) | ~$9 ea | [JSAUX](https://jsaux.com/) | Pi 4/5 display |
| 2 | Meshnology Heltec V4 Case (antenna + charging cutouts) | [B0G2LQXSGY](https://amazon.com/dp/B0G2LQXSGY) | ~$8-12 | [Meshnology](https://meshnology.com/) | Meshtastic node |
| 3 | UGREEN Micro USB OTG Cable (Micro-B to USB-A female) | [B00LN3LQKQ](https://amazon.com/dp/B00LN3LQKQ) | ~$3-5 | [UGREEN](https://www.ugreen.com/) | **RaspyJack (Project 19)** — USB host mode |
| 4 | Orbic Speed RC400L (carrier unlocked, 4G LTE mobile hotspot) | [B0F45RXZCW](https://amazon.com/dp/B0F45RXZCW) | ~$75 | [Orbic](https://www.orbic.us/) | **RayHunter (Project 05)** — IMSI catcher detection |

---

## New arrivals (2026-08-21 order ingest)

Latest batch from the Amazon order history — including the content-creation and hardware-repair gear the owner uses (rows 15–17 reclassified included 2026-08-21).

| # | Product | ASIN | Price | Category | Use |
|---|---------|------|-------|----------|-----|
| 1 | RTL-SDR Blog V4 (RTL2832U/R828D, 1PPM TCXO, HF bias-tee, dipole kit) | [B0CD7558GT](https://amazon.com/dp/B0CD7558GT) | ~$60 | SDR / Radio | Wardriving/recon, ADS-B, sub-GHz survey, signal ID (RX only) |
| 2 | PINGEQUA 2-in-1 Expansion Module for Flipper Zero (GPIO dev board) | [B0HB4L8V9X](https://amazon.com/dp/B0HB4L8V9X) | ~$38 | Flipper Zero | GPIO / module expansion |
| 3 | CC1101 Devboard for Flipper Zero ×3 (sub-GHz GPIO, external SMA) | [B0HC6SRD6P](https://amazon.com/dp/B0HC6SRD6P) | ~$30 | Flipper Zero / SubGHz | Extended-range sub-GHz (CC1101) |
| 4 | Flipper Zero External CC1101 Antenna (sub-GHz SMA whip) | [B0CRHF8FMB](https://amazon.com/dp/B0CRHF8FMB) | ~$30 | Flipper Zero / SubGHz | Range antenna for the CC1101 board |
| 5 | Hosyond 0.96" OLED 5-Pack (SSD1306, I2C, 128×64) | [B09C5K91H7](https://amazon.com/dp/B09C5K91H7) | ~$15 | Displays | ESP32 / DIY status displays (distinct from the 1.3" SH1106 set) |
| 6 | Bingfu Dual-Band WiFi Antenna 9dBi 4-Pack (2.4/5/5.8GHz, RP-SMA) | [B07PFLXV2L](https://amazon.com/dp/B07PFLXV2L) | ~$12 | Networking & Antennas | ESP32 / dual-band Wi-Fi range |
| 7 | HiLetgo U.FL to SMA-Female Pigtail ×3 (5pc, 15cm) | [B01HXU1PKS](https://amazon.com/dp/B01HXU1PKS) | ~$8/ea | Networking & Antennas | U.FL ESP32 → external SMA antenna |
| 8 | BOJACK Resistor Kit (1000pc, 25 values, 1Ω–1MΩ) | [B08FHPKF9V](https://amazon.com/dp/B08FHPKF9V) | ~$14 | Components | Bench stock |
| 9 | EGSCST Slide-Switch Assortment (150pc, 2/3/4-pin) | [B0F9XFPWZC](https://amazon.com/dp/B0F9XFPWZC) | ~$14 | Components | Bench stock |
| 10 | Twippo Heat-Shrink Tubing Kit (355pc, waterproof) | [B0D2PRQKWL](https://amazon.com/dp/B0D2PRQKWL) | ~$20 | Tools & Supplies | Wire insulation |
| 11 | TICONN Heat-Shrink Wire Connectors (120pc) | [B086Z2Y1D6](https://amazon.com/dp/B086Z2Y1D6) | ~$10 | Tools & Supplies | Waterproof crimp terminals |
| 12 | WAGO 221 Lever Nuts (28pc, compact splicing) | [B0CJ5QF3VX](https://amazon.com/dp/B0CJ5QF3VX) | ~$21 | Tools & Supplies | Solderless wire splicing |
| 13 | haisstronica Crimping Tool (AWG 26–10, HS-8327) | [B0873Y19T7](https://amazon.com/dp/B0873Y19T7) | ~$20 | Tools & Supplies | Heat-shrink connector crimping |
| 14 | Poyiccot USB-C Splitter Cables ×2 SKUs (6-in-1) | [B0CF55VHHY](https://amazon.com/dp/B0CF55VHHY) / [B0CF54T6GG](https://amazon.com/dp/B0CF54T6GG) | ~$10 / $13 | Cables | Multi-device USB-C field connections |
| 15 | LET'S RESIN UV Resin Kit with Light (30g, fast-cure) | [B0BJ65T85R](https://amazon.com/dp/B0BJ65T85R) | ~$13 | Tools & Supplies | Hardware repair / enclosure work |
| 16 | DJI Osmo Pocket 3 Creator Combo (1" CMOS, 4K/120) + Osmo tripod | [B0CG19FGQ5](https://amazon.com/dp/B0CG19FGQ5) / [B0DYVFT2CD](https://amazon.com/dp/B0DYVFT2CD) | ~$549 / $20 | Content creation | Video capture for content / YouTube |
| 17 | CUKTECH 15 Air Power Bank (15,000mAh, 65W) — **broken** | [B0FNQK3VHZ](https://amazon.com/dp/B0FNQK3VHZ) | ~$80 | Power & Battery | Owned; currently non-functional |

> The RTL-SDR is the kit's first SDR (receive-only). The Flipper Zero items (2–4) extend sub-GHz range on the owner's own Flipper; transmit is that device's gated function under authorized use. No new ESP32/CYD flash targets in this batch.

---

## Inventory by Project

### Pwnagotchi
- [x] CanaKit Raspberry Pi Zero 2 W Starter Kit
- [x] Waveshare 2.13" E-Ink Display HAT V4
- [x] PiSugar S 1200mAh UPS Battery
- [x] Rii K06 Mini Keyboard #1 (dedicated to Pwnagotchi rig)
- [x] Fluke 17B+ Multimeter (for testing solder joints)
- [x] 16GB Micro SD Cards

### Meshtastic
- [x] Meshnology N30 ESP32 LoRa V3 Kit
- [x] 915MHz LoRa Antennas (2-pack)
- [x] Bingfu WiFi/BT Antennas (2-pack)
- [x] DIYmall WiFi Antennas (2-pack)
- [x] Meshnology Heltec V4 Case
- [x] Boobrie SMA/RP-SMA Adapters
- [x] 128GB Micro SD Cards

### ESP32 Marauder
- [x] Lonely Binary ESP32 Gold Edition (3-pack)
- [x] ESP32 ESP-WROOM-32 Dev Board
- [x] AEDIKO ESP32 GPIO Breakout Boards
- [x] ESP32 2.8" CYD Touchscreen (for GUI)
- [x] AITRIP 4.0" ESP32 Touchscreen (for GUI)
- [x] WiFi Antennas

### Project Nomad
- [x] CanaKit Raspberry Pi 5 (ARM -- incompatible, need x64)
- [ ] LattePanda or x64 SBC (not yet purchased)

### BLE Detection / Chasing Your Tail
- [x] Lonely Binary ESP32 Gold Edition
- [x] ESP32 ESP-WROOM-32

### Flock / Drone Detection
- [x] Lonely Binary ESP32 Gold Edition
- [x] ESP32 boards
- [x] WiFi antennas

### OUI-Spy
- [x] Lonely Binary ESP32 Gold #3 (WiFi-only Flock-You promiscuous mode)
- [x] CYD 2.8" Touchscreen #2 (WiFi-only with built-in display, needs custom firmware)
- [x] DIYmall 2.4G WiFi Antennas (for extended range)
- [x] Boobrie SMA/RP-SMA Adapters
- [x] LILYGO T-Display S3 (ESP32-S3, built-in 1.9" TFT, BLE+WiFi)
- [x] Cylewet 5V Active Buzzer 10-pack (note: active, not passive — user chose active)
- [x] EEMB 3.7V LiPo battery 1000mAh (JST 1.25mm)

### ESP32-C5 Dual-Band (Cyberdeck)
- [x] Waveshare ESP32-C5 WiFi 6 board #1 → **Dual-band Marauder** (2.4+5GHz, headless, controlled via Pi 5)
- [x] Waveshare ESP32-C5 WiFi 6 board #2 → **Dual-band scanner/wardriving** (2.4+5GHz, headless)
- [x] Bingfu dual-band antennas (2.4/5.8GHz) → C5 boards via IPEX→SMA
- [x] Rydocyee U.FL-to-SMA pigtail cables (for C5 IPEX → SMA bulkhead)

### HaleHound (Project 18)
- [x] ESP32 2.8" CYD Touchscreen #2 → **HaleHound multi-protocol toolkit**
- [x] Micro SD card (loot + custom creds)
- [x] CC1101 SubGHz module 2-pack (315/433/868/915MHz + included 433MHz SMA whip)
- [x] HiLetgo NRF24L01+PA+LNA 2-pack (2.4GHz, 1100m range, included RP-SMA duck antenna)
- [x] HiLetgo PN532 V3 NFC/RFID module (I2C/SPI/HSU, built-in PCB coil antenna, includes S50 cards)
- [x] 915MHz SMA whip antenna (for CC1101 — ISM band) — reuse spare from LoRa 2-pack (Networking #3)
- [x] 315MHz SMA whip antenna 2-pack (Eifagur, for CC1101 — US Tesla/garage frequency)

### RaspyJack (Project 19)
- [x] DIGISHUO Raspberry Pi Zero 2 W Kit (w/ SD, cables, headers)
- [x] Waveshare 1.44" LCD HAT (ST7735S, 128x128, joystick + buttons)
- [x] UGREEN Micro USB OTG Cable
- [x] Cable Matters USB-to-Ethernet Adapter (AX88772, Linux compatible)

### RayHunter (Project 05 — Cyberdeck Integrated)
- [x] Orbic Speed RC400L (carrier unlocked, 4G LTE hotspot) — $74.89
- [ ] Deactivated SIM card (any carrier, no active plan needed) — free/~$1

### Kismet Wardriving
- [x] CanaKit Raspberry Pi 5 Starter Kit PRO
- [x] Panda Wireless PAU0F WiFi 6E Adapter
- [x] RT5370 WiFi USB Dongle (secondary)
- [x] Hosyond 7" Touchscreen DSI Display #1 (dedicated dashboard)
- [x] Rii K06 Mini Keyboard #2 (field kit)
- [x] JSAUX HDMI Adapter #2 (Pi 5)
- [x] 128GB Micro SD Cards
- [ ] GPS Module (not yet purchased)

### General / Shared
- [x] Fluke 17B+ Multimeter
- [x] Soldering Iron + Workstation (owned, not from Amazon)
- [x] Silicone Soldering Pad
- [x] Kapton Tape
- [x] ESD Brushes (10-pack)
- [x] Solder Paste (Sn42/Bi58 low-temp)
- [x] REXQualis Component Kit
- [x] Pin Headers, Breadboards
- [x] ProtoArc Foldable Keyboard
- [x] JSAUX HDMI Adapters (3x — Pi 5, Pi Zero, spare)
- [x] USB Flash Drives (10-pack)
- [x] SD Card Cases

---

## Quantity Impact Analysis

Some items were purchased in multiples, allowing dedicated assignment to separate rigs:

| Item | Qty | Assignment |
|------|-----|-----------|
| Rii K06 Mini Keyboard | 2 | #1 → Pwnagotchi rig (headless Pi Zero setup/troubleshooting) · #2 → Field kit (Kismet wardriving / general) |
| Hosyond 7" DSI Display | 2 | #1 → Kismet wardriving dashboard (Pi 5) · #2 → General Pi desktop / Project Nomad (if LattePanda not used) |
| JSAUX Micro HDMI Adapter | 3 | #1 → Pi 5 · #2 → Pi Zero 2 W · #3 → Spare |
| Lonely Binary ESP32 Gold | 6 (2× 3-packs) | #1 → Marauder 2.4GHz + CYD #1 (cyberdeck SW1) · #2 → Flock detection (cyberdeck SW2) · #3 → BLE/CYT scanner (cyberdeck SW3) · #4-6 → Spares for future projects |
| ESP32 2.8" CYD Touchscreen | 2 | #1 → Marauder touchscreen (built) · #2 → HaleHound multi-protocol toolkit (cyberdeck SW8) |
| CC1101 SubGHz Transceiver | 2 | #1 → HaleHound (cyberdeck SW8) · #2 → Spare/future project |
| NRF24L01+PA+LNA | 2 | #1 → HaleHound (cyberdeck SW8) · #2 → Spare/future project |
| Cylewet Active Buzzer | 10 | #1 → OUI-Spy alert · #2-10 → Spares for future ESP32 projects |
| ESD Brushes | 10 | General PCB/component cleaning across all projects |
| Eifagur 315MHz SMA Antenna | 2 | #1 → HaleHound CC1101 (US Tesla/garage) · #2 → Spare |
| NRF24L01+ (HiRCTR basic) | 4 | Spares for future 2.4GHz RF projects |
| NRF24L01 Socket Adapter | 5 | Easy mounting for NRF24 modules across projects |
| Hosyond 1.3" OLED Display | 5 | Status displays for ESP32/Pi projects |
| EC Buying BW16-Kit (RTL8720DN) | 3 | Dual-band WiFi/BT5.0 dev boards |
| ESP32-S2U Dev Board | 3 | USB-native ESP32 projects |

---

## Photo-verified component detail (2026-07-27)

> Each in-hand device below was photographed and dissected at the component level — chip IDs read off the silkscreen where
> legible (otherwise inferred from board class and marked as such), plus connectors, antenna, and mapping to firmware
> targets. This is verified-from-photo detail beyond the purchase listings above.

### B&T BW16 (RTL8720DN) USB-C dual-band Wi-Fi + BLE development board, PCB-antenna variant
- **Chips / ICs:** B&T BW16 module = Realtek RTL8720DN (dual-band 2.4G/5.8G Wi-Fi + BLE 5.0, ARM Cortex-M4F KM4 + KM0) — lid etched 'B&T BW16 / WiFi RTL8720DN / ARM KM4 FN4 / 2.4G/5.8G/BT', WCH CH34x USB-to-UART bridge, wide SOP-16, marking 'CH34' + WCH (R) logo + lot code ~'M5695...'; wide SOP-16 suggests CH340C but last digit not fully legible, 3.3V LDO voltage regulator, black SOT-89-style package, vertical marking ending in '-3.3' (exact part number not confirmable), 2x SS8050 NPN transistors, marking 'J3Y' — auto-reset / auto-download (DTR/RTS) circuit, Small SMD parts marked 'S' (likely a diode) and 'SL' —
- **Connectors / antenna:** USB-C receptacle (center, top edge) — power + serial/flash, 2x 0.1in (2.54mm) through-hole pin header rows breaking out module GPIO (PA/PB pins, 3V3, 5V, GND), Onboard meandered PCB trace antenna at the bottom edge of the board (matches 'PCB antenna' label), No U.FL/IPEX connector on this variant, No microSD slot, No JST/battery connector, GPIO exposed: PB1/PB2/PB3, PA12-PA15, PA25/PA26/PA27/PA30,
- **Maps to our stack:** Directly relevant: the RTL8720DN/BW16 is our go-to dual-band board for the one thing ESP32 can't do — 5GHz Wi-Fi. It's a flashable Realtek Ameba-D target and is a first-class ESP32 Marauder companion: ESP32 Marauder supports the BW16 as a 5GHz co-processor add-on, and there's dedicated standalone BW16 Marauder firmware for 2.4G+5G scanning/attack detection. So in the CC firmware-target matrix this
- **Not confirmable from photo:** CH34x bridge: I can read 'CH34' + the WCH logo but not the final character, so I can't confirm CH340C vs another CH34x variant. The 3.3V LDO regulator's full part number is not legible — only the '-3.3' voltage suffix is readable; I did not guess AMS1117. The small SMD parts marked 'S' and 'SL' are 

### Biscuit Pro — a small, fully-enclosed round "puck"/disc-shaped device in a custom 3D-printed (FDM) matte-black plastic case. All four photos are exterior-only; the housing is closed, so no internal electronics are visible.
- **Chips / ICs:** NONE VISIBLE — the case is fully closed in all four images; no MCU, RF front-end, PMIC, crystal, or any IC can be seen or read. No part numbers claimed.
- **Connectors / antenna:** Charging/data port: one USB connector in a side cutout — appears to be micro-USB (trapezoidal opening, center tongue, gold contacts), but could be USB-C; flagged uncertain, Power switch: a small square slide/toggle actuator in a separate side cutout, Indicator LEDs: two small pinholes flanking the USB port (light-pipe / LED indicator holes); one may instead be a reset pinhole, Bottom service hatch
- **Maps to our stack:** Best-guess mapping (LOW confidence — internals not visible): the puck form factor with a single micro-USB/USB port, a physical power slide-switch, 1–2 status LEDs, and a screwed battery/PCB hatch is the classic pattern for a small battery-powered ESP32/nRF-class wireless SoC device in a printed case. Within our stack that most likely means one of: an ESP32 Marauder/GhostESP node, a Meshtastic/LoRa
- **Not confirmable from photo:** Cannot see or confirm ANY internal component — no MCU, RF chip, PMIC, radio, battery, or antenna is visible, so nothing about the electronics is confirmed (mapping to a CC firmware target is a guess, not a fact). USB port type is uncertain: leans micro-USB but could be USB-C — I did not read enough 

### CYD ("Cheap Yellow Display") — ESP32-WROOM-32E dev board with 320x480 resistive-touch LCD. Owner labeled it "CYD 3.5\"", but the board's own silkscreen prints "4.0\" LCD Display / ESP32-32E / 320x480 / Resistance Touch". 320x480 is the standard 3.5"/4.0" ILI9488-class panel; these cheap boards reuse the same PCB + silkscreen across sizes, so the exact diagonal can't be nailed from pixels alone. Front photos show it powered on and running ESP32 Marauder firmware.
- **Chips / ICs:** ESP32-WROOM-32E (generic/clone) — module silkscreen 'MODEL:ESP32-32E N4', 4MB flash; ESP32-D0WD-V3 dual-core + 2.4GHz WiFi b/g/n + BT/BLE; carries a plain 'Wi.Fi' shield rather than a genuine Espressif shield print, USB-to-UART bridge: WCH CH340C (16-pin SOIC; part number confirmed readable on the 2.8" sibling board, same package/position on this board), Resistive touch controller: XPT2046 (SSOP; confirmed readable on the 2.8" board), Audio amplifier: 8002-series class-D (8-pin SOIC by the SPEAKER header; '8002' legible on the 2.8" board), Addressable RGB LED: WS2812/SK6812-type (single onboar
- **Connectors / antenna:** USB-C (bottom-center, power + data through the CH340C), microSD card slot, push-push (red microSD card seated in the back photo), 4-pin JST I2C header: 3.3V / IO32(SDA) / IO25(SCL) / GND, 4-pin JST SPI header: IO23(MOSI) / IO19(MISO) / IO18(SCK) / IO21(CS) — note CS is IO27 on the 2.8" sibling, 2-pin JST SPEAKER header, 2-pin JST aux ADC/GPIO header: IO35 / IO39 (input-only pins) on the 3.5/4.0 bo
- **Maps to our stack:** First-class supported CC firmware target and universal-flasher/cyber-controller flashing target. The front photos are direct proof it's already flashed with ESP32 Marauder; the CYD family (ESP32-2432S028 / ESP32-3248S035 etc.) is also a documented GhostESP and Bruce target. It's an ESP32-WROOM-32E (2.4GHz WiFi b/g/n + BT/BLE Classic + BLE) with 4MB flash — plain Marauder/GhostESP workhorse, no onb
- **Not confirmable from photo:** Cannot confirm the true panel diagonal from pixels: owner says 3.5\" but the silkscreen prints 4.0\" (both share the 320x480 panel/PCB). Exact FCC ID characters ('2BB77-ESP32-32X') are my best read and may be off. The CH340C, XPT2046, and 8002 amp identities on THIS board are inferred from the legib

### Cheap Yellow Display (CYD), 2.8" ESP32 dev board — the JC ESP32-2432S028-class board — running ESP32 Marauder firmware
- **Chips / ICs:** Main MCU: ESP32 (WiFi + Bluetooth) — inferred from the 'ESP32 Marauder' firmware banner and the CYD board class; the module/RF can is present under the shield but its markings are NOT readable through the frosted acrylic, One small black SOP/SSOP SMD IC (~16 pins) at lower-left of the back — position/package is typical of a USB-UART bridge or the touch controller on this board class, but NO marking is legible, so the exact part is unconfirmed, Display driver + touch controller are on the panel/board of this class (commonly an ILI9341/ST7789-type TFT driver with an XPT2046 resistive-touch contr
- **Connectors / antenna:** USB connector on the left edge (metal shell visible through the case) — cannot confirm micro-USB vs USB-C from the frosted acrylic, White multi-pin JST-style connector on the right edge (CYD onboard expansion header, ~4-pin JST-1.25 class), No external RF/antenna connector (no U.FL/IPEX) visible — this board class uses the ESP32 module's onboard PCB trace antenna, SD: firmware shows a red SD-card 
- **Maps to our stack:** Directly one of our first-class firmware targets. This is a Cheap Yellow Display (CYD) — the ESP32-2432S028-family board — and it is CURRENTLY flashed with ESP32 Marauder (confirmed on-screen), so it is a supported Cyber Controller / universal-flasher CYD+Marauder device. The CYD build path (2.8" 240x320 TFT + resistive touch on an ESP32-WROOM, WiFi + Bluetooth Classic/BLE) is exactly the display 
- **Not confirmable from photo:** Cannot read ANY silicon part numbers — the ESP32 module/RF-can markings and the lower-left SOP IC marking are all obscured by the frosted acrylic, so ESP32 variant, USB-UART bridge, TFT driver, and touch controller are inferred from the board class, not confirmed. Cannot confirm the USB port type (m

### EMENSTA dual-nRF24L01 2.4 GHz RF board — a bare, unpopulated black PCB (carrier/shield style) designed to host two nRF24L01 radio modules plus a TP4056 LiPo charger module and JST-PH2 battery input. Shown standing on four pointed brass spike/standoff feet.
- **Chips / ICs:** NONE POPULATED — bare PCB, no ICs to read, TP4056 = silkscreen label for a Li-ion charger MODULE footprint (charger IC lives on that separate module, not on this board), nRF24 (x2) = footprints for nRF24L01 2.4GHz transceiver modules, not chips present on the board
- **Connectors / antenna:** 2x 2x4 (8-pin) headers for nRF24L01 modules — standard SPI pinout VCC/GND/CE/CSN/SCK/MOSI/MISO/IRQ, 1x 4-pin inline header top-center (likely UART/host-connect or programming), 2x long plated-through-hole rows spanning the board — appears to be a stacking/shield mount to a host MCU board, JST PH2 2-pin battery connector footprint (+/-), TP4056 charger MODULE footprint (6 pads: IN+/IN-/OUT+/OUT-/BA
- **Maps to our stack:** This is 2.4 GHz RF-emitter hardware, which lands squarely in our dual-use RF space, not in the standard CC firmware-target space. It is NOT a Marauder/GhostESP/CYD/Meshtastic target on its own — there's no ESP32 on this board; it's a dual-nRF24L01 carrier/shield that would stack onto a host MCU (the host, not shown, would be the firmware target). The most relevant mapping is BlueStress (our jammer
- **Not confirmable from photo:** Bare unpopulated board — I cannot identify any real chip/part numbers because none are placed; "TP4056" and "nRF24" are footprint labels for modules, not chips on this PCB, so do not treat them as verified populated silicon. No board revision or version number is visible/legible anywhere. No FCC ID 

### ESP32 DevKit v1 (30-pin DOIT / NodeMCU-32 style development board, ESP-WROOM-32 based)
- **Chips / ICs:** ESP-WROOM-32 module (silkscreen 'ESP-32', WiFi+BT SoC, ISM 2.4G 802.11 b/g/n) — houses the ESP32 dual-core MCU + flash, U1: SOT-223 3-terminal LDO voltage regulator (position/package consistent with AMS1117-3.3, 5V->3.3V) — exact marking not legible, U2: square QFN USB-to-serial UART bridge (package consistent with a CP2102; DOIT v1 boards commonly use CP2102, some use CH340) — marking not legible, NOT confirmed, Multiple small SMD LEDs (silkscreen 'LED'/'EN') — typically red power + blue GPIO2 status, Numerous 0402/0603 passive Rs/Cs
- **Connectors / antenna:** Micro-USB (micro-B) connector, bottom-center — power + data via the onboard USB-UART bridge (NOT USB-C), 2x 15-pin 2.54mm (0.1in) male GPIO header rows, through-hole, fully soldered, PCB meandered inverted-F trace antenna (on the ESP-WROOM-32 module, at top edge) — NO U.FL/IPEX connector, No JST/battery connector, no microSD slot, no display FPC visible, Rear: four brass threaded standoffs / heat-
- **Maps to our stack:** Directly in-scope for the CC stack. A bare ESP32 DevKit v1 (ESP-WROOM-32, dual-core, 2.4GHz WiFi + BT Classic/BLE) is a first-class supported firmware target: it runs headless ESP32 Marauder and GhostESP (no screen, driven over serial/CLI). This is exactly the kind of board universal-flasher / headless-marauder-gui / cyber-controller flash and control over the micro-USB via the onboard USB-UART br
- **Not confirmable from photo:** Cannot read the exact part number on U2 (USB-UART bridge) from the pixels — package looks like a CP2102-class QFN, but CP2102 vs CH340/CH9102 is NOT confirmed; do not treat CP2102 as certain. Cannot read U1's regulator marking; AMS1117-3.3 is an inference from the SOT-223 package and board position,

### Emensta "WiFiX" DualBand Deauther — bare DIY carrier/breakout PCB (unpopulated; front and rear of the same board). This is an open-source ESP32 + BW16 dual-band Wi-Fi deauther motherboard, not a finished device. GitHub URL is silkscreened on the rear: https://github.com/EmenstaNougat/WiFiX-DualBand-Deauther
- **Chips / ICs:** ESP32-WROOM-32U/E DevKitC (38-pin) — silkscreen only, host MCU + 2.4GHz Wi-Fi/BT, U-variant = external U.FL antenna, RTL8720DN via BW16 module — silkscreen only, Realtek dual-band 2.4GHz + 5GHz Wi-Fi (the 5GHz radio), TP4056 — silkscreen only, Li-ion 1-cell charger module footprint, Mini DC-DC Boost / Step-Up Converter — silkscreen only, module footprint (no part number given), NOTE: board is unpopulated — none of these ICs are physically present; names come from silkscreen footprint labels only
- **Connectors / antenna:** 2x U.FL / IPEX antenna connectors — one per band (5GHz + 2.4GHz), external whip antennas (footprints only), JST PH 2.0mm battery connector (labeled JST PH2), 4-pin I2C header for the 1.3" OLED (VCC/GND/SCL/SDA), Multi-pin PWR-SW header + a separate POWER slide-switch footprint, Two full-length through-hole GPIO/stacking header rows for the ESP32-WROOM-32U DevKitC and the BW16 module, No USB connec
- **Maps to our stack:** Directly relevant as a dual-band Wi-Fi audit hardware reference. The ESP32-WROOM-32U DevKitC is a first-class Marauder / GhostESP flashing target (2.4GHz Wi-Fi), so the ESP32 side maps cleanly onto our existing Cyber Controller ESP32 firmware stack. The differentiator is the BW16 / RTL8720DN, which adds 5GHz — something bare ESP32 CC targets cannot do — so this board is a good example of a dual-ba
- **Not confirmable from photo:** Board is fully unpopulated, so no actual part markings can be confirmed — every chip/module name is read off silkscreen footprint labels only, and I cannot verify the real ICs, resistor values (R1/R4/R5/R6/R7), or the specific boost-converter model. No board revision number and no FCC ID are visible

### Emenstas "C3Mini-RF" DIY carrier/shield PCB — a bare (unpopulated) custom board that hosts an ESP32-C3 0.42" OLED supermini as the MCU, an nRF24L01+ (GT24 mini) 2.4 GHz radio, and a TP4056 1S LiPo charger. Front = MCU + radio side; Rear = charging + battery side.
- **Chips / ICs:** SILKSCREEN-DESIGNATED ONLY (board is bare, no ICs physically present/confirmed), ESP32-C3 — footprint labeled 'ESP32-C3 0.42 OLED' (ESP32-C3 supermini dev board w/ 0.42-inch OLED; RISC-V single-core, WiFi + BLE), nRF24L01+ 2.4 GHz transceiver in the 'GT24 mini' module variant (footprint labeled 'NRF24L01+ GT24mini', appears on both sides), TP4056 single-cell Li-ion/LiPo charge controller (footprint labeled 'TP4056', rear)
- **Connectors / antenna:** Battery: JST-PH2 connector footprint (rear) for a 1S LiPo, with +/- silkscreen, Charging: TP4056 footprint with IN+/IN- (charge input) and OUT+/OUT-/BAT+/BAT- pads, GPIO: two inline header rows flanking the ESP32-C3 footprint (GPIO3-10 one side; 0/1/2/TX/RX/3V/GND/5V other side), Radio header: 8-pad castellated field for the nRF24L01+ GT24 mini module, Switch: 3-pad 'SW' footprint (top-right, fron
- **Maps to our stack:** Strong fit for the mobile/wardriving + portable-recon side of the stack. The ESP32-C3 "0.42 OLED" supermini is a well-supported CC firmware target — the ESP32-C3 family runs GhostESP and ESP32 Marauder (C3 builds), WiFi + BLE. This is NOT a CYD (that's the ESP32-2432S028 resistive-touch board) and NOT a LoRa/Meshtastic or GPS build — the radio here is an nRF24L01+, a 2.4 GHz transceiver (not sub-G
- **Not confirmable from photo:** Board is BARE — I cannot confirm any actual soldered ICs, module presence, or that it has ever been assembled; all part names are silkscreen intent only. No board revision, FCC ID, manufacturer PN, or date code is visible anywhere. "GD" is read as GND. Some power-pad labels (IN+/IN-) are partially g

### Emenstas ESP32-RF DIY-PCB — a DIY ESP32 + dual-nRF24 RF multitool board by @emensta, shown here as bare/unpopulated boards in two variants: the standard version (image 1 front) and the "Ebyte E01 version" (image 2 front, image 3 rear).
- **Chips / ICs:** NO physically-populated ICs on any board — all are bare PCBs, so no chip die markings/date codes are readable, ESP-WROOM-32 (silkscreen'd module footprint = main MCU + 2.4GHz Wi-Fi + Bluetooth/BLE) — exact sub-variant (WROOM-32/32D/32E/32U) NOT determinable from a bare footprint, nRF24L01-class 2.4GHz transceiver — TWO footprints, silkscreened 'nRF24' on the rear (dual-radio design), TP4056 (silkscreen'd Li-ion linear charger footprint) — labeled IN+/IN-/OUT+/OUT-/BAT+/BAT-, 'Ebyte E01 version' silkscreen indicates the board is dimensioned for Ebyte E01-series nRF24L01+PA+LNA high-power module
- **Connectors / antenna:** 4-pin I2C header for 0.96" OLED: GND/VCC/SCL/SDA, 'PWR' power pin header + 'POWER' pad set (right side), 'NRF' pin header + two 2x4 header blocks on front (near C1/C2) for nRF module wiring, Dual nRF24 module footprints on rear (each an 8-pin 2x4 socket field), ESP-WROOM-32 castellated/through-hole pin rows (two long rows), JST PH2 2-pin battery connector footprint (rear, + / -), NO onboard USB-C 
- **Maps to our stack:** Strong fit for the CC firmware-target side of the stack. ESP-WROOM-32 + 0.96\" I2C OLED + tactile buttons is the CLASSIC ESP32 Marauder / GhostESP hardware profile, so a populated board would be a supported flash target for our Marauder/GhostESP tooling (universal-flasher / cyber-controller). The distinctive feature is the DUAL nRF24L01 layout with an "Ebyte E01" high-power (PA+LNA) variant — that
- **Not confirmable from photo:** Because all three are BARE PCBs, I cannot read any real IC part numbers, date codes, or a board revision number — every component name is silkscreen intent, not a confirmed populated part. Specifics I cannot confirm from the pixels: (1) the exact ESP-WROOM-32 sub-variant (32 vs 32D/32E/32U); (2) the

### Handheld Meshtastic LoRa mesh node (HT / walkie-talkie form factor) in a custom 3D-printed enclosure. Owner calls it "Meshtastic V4."
- **Chips / ICs:** None visible — the mainboard is fully enclosed in the 3D-printed case; no ICs, MCU, LoRa transceiver, or PMIC can be seen or read in this front-only photo.
- **Connectors / antenna:** External whip / rubber-duck antenna on a threaded bulkhead connector (SMA or RP-SMA — polarity not determinable), gold/nickel hex base with a red band marker, This is the LoRa RF antenna port, No USB-C/micro-USB, SD, U.FL/IPEX, JST/battery, or GPIO headers visible in the front-only shot (all internal/on other faces)
- **Maps to our stack:** This is a Meshtastic node — Meshtastic is a supported Cyber Controller firmware target, so this maps directly to our LoRa mesh-comms lane rather than the WiFi/BT Marauder/GhostESP or CYD-screen lane. On-screen GPS ("6 sats") plus a single LoRa SMA antenna and OLED means it's a GPS-equipped LoRa mesh node — functionally the classic "Meshtastic handheld" build (typ. LILYGO T-Beam-class: ESP32 + SX12
- **Not confirmable from photo:** Front-only photo with the PCB fully enclosed, so a lot cannot be confirmed and I will not guess: no MCU/LoRa/PMIC part numbers, no board maker or revision, no FCC ID visible. Cannot confirm the exact board (T-Beam vs Heltec vs RAK vs custom), the LoRa chip (SX1276 vs SX1262), or the frequency band (

### LilyGO T-Display-S3 (ESP32-S3 dev board with an integrated 1.9-inch color LCD). The rear label and silkscreen confirm it outright: MODEL: T-Display-S3, FCC ID 2ASYE-T-DISPLAYS3. Owner-labeled "ESP32 Touch S3", consistent with the T-Display-S3 family; the "Touch" tag would be the capacitive-touch sub-variant, which I can note but cannot visually confirm from these pixels.
- **Chips / ICs:** ESP32-S3 (bare QFN, marking "ESP32-S3" legible; likely the ESP32-S3R8 / 8MB-PSRAM variant per T-Display-S3 spec and the "R8" lead on the second marking line; lower lines "R8MTI4832025 / FCC0MCX246" are lot/trace codes), 40.000 MHz crystal (marked "40.000 MHZ"), SPI flash on SOP-8 package (mid-lower board; T-Display-S3 = 16MB, exact part marking not readable), Small QFN/leadless IC center-right — unidentified, Discrete SMD power/charge components (codes N1RDI, 2U=SH4, S7, SL, 652629, IdMp-style) — no single large PMIC visible
- **Connectors / antenna:** USB-C receptacle (bottom edge, primary power + flashing), U.FL / IPEX coax antenna connector (gold, top-right corner) plus onboard PCB antenna + matching network, White 2-pin JST 1.25mm battery/LiPo connector (bottom), Second small gold-pin connector at bottom (JST or flex — purpose uncertain), Two rows of through-hole/castellated GPIO headers (left: 3V,1,2,3,10,11,12,13,NC,NC,G,+5V; right: G,43,4
- **Maps to our stack:** This is a first-class supported CC firmware target. The LilyGO T-Display-S3 is one of the most common ESP32-S3 handheld boards and has ready-made ESP32 Marauder and GhostESP builds that drive its onboard 1.9" ST7789 LCD for the UI — a strong candidate for a compact WiFi/BLE recon unit in the CC ecosystem (USB-C flashable, LiPo-capable via the JST). Important distinctions: it is NOT a CYD (Cheap Ye
- **Not confirmable from photo:** Cannot confirm the "Touch" variant: no CST816-style touch controller or touch-panel FPC is clearly visible, and the screen is off, so I can't verify capacitive touch from the pixels — treat "Touch S3" as the owner's label, not a visually verified fact. SPI flash part number is not legible (assumed 1

### Lonely Binary "Gold Edition" ESP32 DevKitC-style development board built around an Espressif ESP32-WROOM-32UE module (the U.FL/IPEX external-antenna variant of the classic dual-core ESP32). Front photo = top/component side (shown upside-down); back photo = solder side.
- **Chips / ICs:** ESP32-WROOM-32UE (Espressif) — dual-core Xtensa LX6 ESP32, 2.4GHz WiFi b/g/n + BT Classic + BLE, external-antenna 'UE' variant with on-module U.FL connector; module silkscreen reads 'ESP32-WROOM-32UE' + 'ESPRESSIF', 8-pin SOIC USB-to-UART bridge beside the BOOT button — CP2102/CP2102N-class (top marking NOT legible in these images; not confirmed), SOT-223 LDO 3.3V regulator — marking appears to read 'AMS1117-3.3' but is only partially legible, Addressable RGB LED silkscreened 'RGB 102' (WS2812/NeoPixel-style on a GPIO), Single red power/status LED
- **Connectors / antenna:** USB-C receptacle (top edge) — power + programming via onboard UART bridge, U.FL / IPEX RF connector on the WROOM-32UE module, Gray coax pigtail from U.FL to an external gold SMA bulkhead connector (external antenna not attached in photo), 2x rows of 0.1"/2.54mm male pin headers (38-pin ESP32-DevKitC layout), soldered, 5V, 3V3, GND power pins broken out on the headers, BOOT and EN tactile pushbutto
- **Maps to our stack:** Directly relevant: this is a bog-standard classic ESP32 (WROOM-32) dev board, so it is a first-class flashing target for our stack. It flashes cleanly with universal-flasher and runs ESP32 Marauder and GhostESP builds compiled for classic dual-core ESP32 (Wi-Fi + BT/BLE recon, deauth-detect, beacon/probe work). The key differentiator vs. a PCB-antenna WROOM-32D board is the U.FL + external SMA ant
- **Not confirmable from photo:** Cannot confirm the USB-UART bridge part number — the 8-pin SOIC top marking is not legible; I am inferring CP2102-class from the board family, not reading it. The LDO reads like 'AMS1117-3.3' but the marking is only partially resolvable — treat as probable, not confirmed. Flash size of the module (e

### Meshnology-branded Meshtastic LoRa mesh node (owner label "Meshtastic V3"), fully assembled in a black plastic enclosure with an external SMA whip antenna
- **Chips / ICs:** NONE VISIBLE — device is fully enclosed; no MCU, LoRa transceiver, PMIC, crystal, or flash can be seen or read in either image. No part numbers invented.
- **Connectors / antenna:** SMA-style RF bulkhead connector (brass/gold), bottom edge, Short black 'rubber duck' whip antenna on the SMA — US region UI implies ~915 MHz (902-928 MHz) LoRa tuning, Single square tactile push button below the display (front), Two molded keyhole/hook cutouts on the top edge = mechanical mount (lanyard/carabiner), NOT electrical connectors, USB port: NOT visible in these two views (likely top/sid
- **Maps to our stack:** Directly on-stack: this is a Meshtastic node, and Meshtastic is one of our supported/target firmware ecosystems. It's a 915 MHz LoRa mesh radio (US region) running Meshtastic 2.7.15 — relevant to the CC LoRa/mesh + off-grid comms track and any Meshtastic integration/interop work. The "V3" tag + Meshnology brand + blue ~0.96" OLED + single button + SMA strongly fit a Heltec WiFi LoRa 32 V3 build (E
- **Not confirmable from photo:** Cannot see or confirm ANY internal parts: no MCU, LoRa transceiver, PMIC, crystal, or flash is visible — no part numbers invented. Cannot confirm Heltec V3 / ESP32-S3 / SX1262; that is inference from case, OLED and the "V3" label only. Exact OLED size/driver (0.96" vs 1.3"; SSD1306 vs SH1106) not de

### Orbic Speed RC400L — Verizon 4G LTE mobile hotspot (MiFi / portable Wi-Fi router). Front shows the branded face, status LCD, and power button; rear shows the battery bay opened with the regulatory label, nano-SIM slot, and the removable Li-ion pack.
- **Chips / ICs:** No ICs visible or legible in either photo — main PCB is hidden by the battery-bay label and internal shielding; I cannot read any MCU/baseband/RF/PMIC part numbers from these images., By product class only (NOT read off the board, do not treat as confirmed): the RC400L is a Qualcomm-based Cat-4 LTE MiFi, so a Qualcomm modem SoC + companion PMIC + an RF front-end/PA and a small Wi-Fi radio would be expected internally — but none of that is verifiable from these two photos.
- **Connectors / antenna:** Charging/data port: micro-USB (confirmed by cable connector shape in both photos), NOT USB-C, nano-SIM slot/tray inside the battery bay with OPEN/LOCK arrows, Recessed RESET pinhole button on the left inner edge, Removable Li-ion battery — spring/pogo gold contacts on a small green sub-PCB at the bay floor (no wired JST connector; slide-in contact pack), Antenna: internal only in these photos — no
- **Maps to our stack:** NOT a Cyber Controller firmware target — this is a Qualcomm-class Verizon 4G LTE cellular hotspot, not an ESP32/ESP8266/CYD/RP2040 board, so nothing here flashes Marauder, GhostESP, Meshtastic, or a CYD build, and it is not a GPS/LoRa/sub-GHz module or a Pi. Where it fits the stack: (1) as a cellular backhaul / internet uplink for a field kit or a Pi/CC rig where there's no Wi-Fi — it provides a V
- **Not confirmable from photo:** Cannot read ANY internal IC/chip part numbers — the main PCB is completely hidden by the battery-bay label and shielding in both photos, so the specific modem SoC / PMIC / RF-PA / Wi-Fi part numbers are unverified (the Qualcomm-class guess is product-class inference only, not read off silicon). LCD 

### Panda Wireless PAU0F AXE3000 tri-band Wi-Fi 6E USB adapter (external product shot of the sealed dongle, antennas folded out)
- **Chips / ICs:** None readable — the enclosure is sealed and no PCB or ICs are exposed in this photo. I will NOT guess the Wi-Fi/RF chipset (commonly a MediaTek-class part on AXE3000-type 6E adapters, but that is unconfirmed from these pixels).
- **Connectors / antenna:** USB-A male plug, full size, Blue USB tongue = USB 3.0 / SuperSpeed (5 Gbps) host connector, Two integrated fold-out 'blade' antennas at the base (articulated/hinged, appear non-removable — no RP-SMA visible), No USB-C, no micro-USB, No external U.FL/IPEX visible, No pin headers / GPIO, No JST / battery connector, No microSD/SD slot
- **Maps to our stack:** Host-side USB Wi-Fi NIC for a PC/Pi — NOT an ESP32/CC firmware target (nothing to flash with Marauder/GhostESP/Meshtastic, and not a CYD screen). Where it could fit our stack is the Linux/Kali/Raspberry-Pi side of the "Crack Lab" / Wi-Fi audit and wardriving work: an external USB adapter that reaches the 6 GHz band and, if the chipset supports monitor mode + packet injection under Linux, could ser
- **Not confirmable from photo:** Cannot read or confirm ANY internal component: no Wi-Fi/RF SoC, no PMIC, no crystal, no PCB revision, no U.FL — the case is closed. Cannot confirm the chipset vendor/part number (deliberately not guessing). Cannot confirm whether the adapter supports Linux monitor mode / injection. No FCC ID, model 

### Raspberry Pi Zero-based Pwnagotchi (3-layer stack: e-ink display HAT + Raspberry Pi Zero + PiSugar 2 UPS/battery)
- **Chips / ICs:** No SoC/RF/PMIC part numbers are legibly readable - the Pi's BCM SoC and CYW43xxx WiFi chip are hidden between stacked boards, and the PiSugar PMIC/fuel-gauge marking is not resolvable in these shots (do NOT assume a specific IP5xxx part), Visible passives only on the PiSugar board: power inductor stamped '1R0' (1.0 uH), poly/tantalum cap '476k' (470 uF), small chip/resistor codes near R1-R3 read approximately '5765', '0660', '2990' (low confidence)
- **Connectors / antenna:** mini-HDMI (Raspberry Pi Zero video out), micro-USB x2 on the Pi Zero (PWR IN + USB/OTG data), micro-USB on the PiSugar board (charge input), 2x20 (40-pin) GPIO stacking header joining Pi Zero to the e-Paper HAT, gold spring/pogo pins on the PiSugar for battery/power contact, large ivory FPC/FFC ribbon socket on the display HAT + orange flat-flex tail to the e-ink panel, 2-wire JST-style red/black 
- **Maps to our stack:** This is a Raspberry Pi build, NOT an ESP32/CYD target - it is outside our flasher/firmware lane (no Marauder / GhostESP / Meshtastic / CYD applies). Pwnagotchi runs its own Pi OS image and does WiFi handshake capture / passive recon, so it maps to the portfolio's wardriving / mobile-recon and companion-device story rather than to any firmware we build. Reusable takeaways for our stack: (1) the PiS
- **Not confirmable from photo:** ["Cannot confirm the exact Pi Zero variant - mini-HDMI + dual micro-USB + CSI/FPC layout matches Pi Zero / Zero W / Zero 2 W, and Pwnagotchi requires WiFi (so W or 2 W), but the SoC and WiFi chip are hidden between boards; I did NOT read a model marking", "PiSugar generation not certain: micro-USB c

### Waveshare 1.44inch LCD HAT for Raspberry Pi (128x128 SPI TFT with joystick + 3 keys)
- **Chips / ICs:** ST7735S TFT/LCD display controller — named explicitly on the rear silkscreen ("ST7735S Controller"); physically a chip-on-glass / glob-top on the display FPC, not a discrete PCB IC, One 3-pin SOT-23 device on the rear near center — most likely a small-signal transistor for backlight/BL control; exact part marking NOT legible in the photo, No MCU, no RF chip, no PMIC — this is a passive HAT, all compute lives on the host Raspberry Pi
- **Connectors / antenna:** 2x20 (40-pin) 2.54mm female header = Raspberry Pi GPIO HAT connector (SPI interface used for the display), FPC/flex ribbon from PCB to the LCD glass panel, 5-way navigation joystick (4 directions + push) on front, 3x tactile pushbuttons KEY1/KEY2/KEY3 on front, 4x corner mounting holes with brass standoffs, NO antenna / U.FL / IPEX (no RF section), NO USB-C / micro-USB, NO JST / battery connector,
- **Maps to our stack:** Raspberry Pi accessory, NOT an ESP32 target — so it does not map to Marauder / GhostESP / CYD (those are ESP32; the CYD uses an ILI9341, not this). It maps to a Pi-based build in the stack: a status/menu UI screen for a Raspberry Pi recon device or handheld, or a Pi Meshtastic-style node, giving a 128x128 display plus a full nav surface (5-way joystick + 3 keys) for menu-driven control with no key
- **Not confirmable from photo:** Cannot read the 3-pin SOT-23 part marking on the rear (assumed backlight-control transistor, unconfirmed). The nearby SMD passive codes (471/122/103/1) are only partially legible — do not treat as exact values. No board revision number is clearly visible in either photo. No FCC ID is present (expect
