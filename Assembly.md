This firmware runs on the same hardware as the original
[fdc-sds-esp32](https://github.com/deltecent/fdc-sds-esp32) board — a DOIT ESP32
DEVKIT V1 with an RS-232 level shifter and a microSD module. If you already have an
assembled ESP32-FDC-SDS board, you only need to flash this firmware onto it
(see **[Firmware](Firmware)**).

## Pin map

| Function | Signal | ESP32 GPIO |
| --- | --- | --- |
| FDC+ UART (UART2) | RX (from FDC+ TXD) | GPIO16 |
| FDC+ UART (UART2) | TX (to FDC+ RXD) | GPIO17 |
| microSD (VSPI) | CS | GPIO5 |
| microSD (VSPI) | CLK | GPIO18 |
| microSD (VSPI) | MISO | GPIO19 |
| microSD (VSPI) | MOSI | GPIO23 |
| Status LED | FDC+ activity | GPIO2 |
| Drive LEDs | drives 0 / 1 / 2 / 3 | GPIO27 / 14 / 12 / 13 |
| Console | USB / UART0 @ 115200 | — |

## Bill of materials

| Qty | Mfg Part No | Description | Mouser Part No |
| :---: | --- | --- | --- |
| 1 | ADM3202ANZ | RS-232 Interface IC, 3 V | [584-ADM3202ANZ](https://www.mouser.com/ProductDetail/Analog-Devices-Inc/ADM3202ANZ?qs=BpaRKvA4VqGy3Fct1O6liQ%3D%3D) |
| 1 | 6E17C009PBF221 | D-Sub DE-9 connector | [523-6E17C009PBF221](https://www.mouser.com/ProductDetail/Amphenol/6E17C009PBF221?qs=2UEroHdFiHFb7qBbHly%252BOw%3D%3D) |
| 4 | SSL-LX3054IT | Red LED, 635 nm | [696-SSL-LX3054IT](https://www.mouser.com/ProductDetail/Lumex/SSL-LX3054IT?qs=UWUCXFQQ%252BdkEhC8Xaa4uvA%3D%3D) |
| 1 | BHR-14-VUA | 14-pin straight header | [737-BHR-14-VUA](https://www.mouser.com/ProductDetail/Adam-Tech/BHR-14-VUA?qs=Zix4r1UhwbW8CWl3rs8Caw%3D%3D) |
| 2 | M20-7821546 | 15-pin SIL vertical header | [855-M20-7821546](https://www.mouser.com/ProductDetail/Harwin/M20-7821546?qs=ulE8k0yEMYaXNbedAzK8cQ%3D%3D) |
| 1 | 4605X-101-221LF | Resistor network, 5-pin 220 Ω bussed | [652-4605X-1LF-220](https://www.mouser.com/ProductDetail/Bourns/4605X-101-221LF?qs=y2ToytHrPzhsB9XeiWC9CQ%3D%3D) |
| 5 | 1C10Z5U104M050B | 0.1 µF ceramic capacitor | [75-1C10Z5U104M050B](https://www.mouser.com/ProductDetail/Vishay/1C10Z5U104M050B?qs=2rshWTB%2FmZxIrslbYXpm1Q%3D%3D) |
| 1 | &nbsp; | TF microSD card module | [eBay](https://www.ebay.com/itm/203852249807) |
| 1 | &nbsp; | ESP32 DEVKIT V1 | [Amazon](https://www.amazon.com/gp/product/B07WCG1PLV) |
| 1 | &nbsp; | microSD card | [Amazon](https://www.amazon.com/PNY-Elite-microSDHC-Memory-P-SDU32GU185GW-GE/dp/B07R8GVGN9) |

## Assembly order

1. Install the capacitors.
2. Install the LEDs, short lead in the square hole (optional).
3. Install the resistor network (optional).
4. Install U1 (ADM3202) or a socket for it (socket recommended).
5. Install the 5 V header (optional).
6. Install the microSD card module.
7. Install the ESP32 headers.
8. Install the 14-pin header (optional).
9. Install the DE-9 connector.
10. Install U1 (ADM3202) if you used a socket.
11. Install the ESP32.
12. Insert the microSD card.

Notes:

- The LEDs and resistor network are only needed for the D1–D4 drive-activity
  indicators (drives 0–3). Each lights the selected drive while the FDC reports its
  head loaded (via STAT), and during any READ or WRIT to that drive regardless of
  head-load status — so the version of CP/M that issues only READ/WRIT, never STAT,
  still lights them. A drive LED turns off when the head unloads and, as a fallback,
  about 5 seconds after the FDC stops sending commands, so a lit LED doesn't stick on
  if the FDC powers off or disconnects.
- The IC socket is only needed if you prefer a socketed ADM3202.
- The 14-pin header is only needed to connect directly to the FDC+ 14-pin header.
