# 7 Segment LED Display

A large single-digit 7-segment display built from 35 discrete 5 mm LEDs, designed in KiCad. A 74HC595 shift register and a ULN2003A driver let a microcontroller control it with three signal lines, and boards can be daisy-chained to make multi-digit displays.

## Specifications

| | |
|---|---|
| Version | 1.0 (2023-11-28) |
| Board size | approx. 137 mm × 61 mm, 2 layers, 1.6 mm thick |
| Mounting | 6 × M3 holes, connected to GND |
| LEDs | 35 × 5 mm through-hole, 5 in series per segment |
| Supply | 12 V (LEDs) and 5 V (logic) |
| Interface | Serial data, clock and latch (SPI-compatible) |

There is no decimal point.

## How it works

Data is shifted into the 74HC595 and appears on its outputs when the latch goes high. Each output drives one ULN2003A channel, which sinks current through one segment. A `1` bit turns a segment on. Segments are driven statically, so no multiplexing is needed.

## Schematic

![Schematic of the 7 segment LED display](7-SEGMENT-LED-BASED-SPI-DISPLAY-USING-74HC595-SCHEMATIC.png)

## Connectors

J1 (input) and J2 (output) are 6-pin, 2.54 mm headers.

| Pin | J1 Input | J2 Output |
|---|---|---|
| 1 | SDI | SDO |
| 2 | CLK | CLK |
| 3 | LAT | LAT |
| 4 | 12V | 12V |
| 5 | 5V | 5V |
| 6 | GND | GND |

To add digits, connect J2 of one board to J1 of the next, pin for pin. The controller must share a ground with the display.

> **Warning:** 12 V is next to the 5 V and latch pins. Check the wiring before applying power.

## Segment mapping

Bit numbers assume data is sent most significant bit first.

| Bit | 74HC595 output | Segment | LEDs |
|---|---|---|---|
| 0 | QA | Not connected | – |
| 1 | QB | A | D1–D5 |
| 2 | QC | B | D6–D10 |
| 3 | QD | C | D11–D15 |
| 4 | QE | D | D16–D20 |
| 5 | QF | E | D21–D25 |
| 6 | QG | F | D26–D30 |
| 7 | QH | G | D31–D35 |

## Example (Arduino)

This untested example counts from 0 to 9 on one board. The pin numbers can be changed to suit your controller.

```cpp
const int DATA_PIN  = 11;  // SDI
const int CLOCK_PIN = 13;  // CLK
const int LATCH_PIN = 10;  // LAT

const byte DIGITS[10] = {
  0x7E, 0x0C, 0xB6, 0x9E, 0xCC,  // 0-4
  0xDA, 0xFA, 0x0E, 0xFE, 0xDE   // 5-9
};

void showDigit(byte n) {
  digitalWrite(LATCH_PIN, LOW);
  shiftOut(DATA_PIN, CLOCK_PIN, MSBFIRST, DIGITS[n]);
  digitalWrite(LATCH_PIN, HIGH);
}

void setup() {
  pinMode(DATA_PIN, OUTPUT);
  pinMode(CLOCK_PIN, OUTPUT);
  pinMode(LATCH_PIN, OUTPUT);
}

void loop() {
  for (byte n = 0; n < 10; n++) {
    showDigit(n);
    delay(1000);
  }
}
```

For chained boards, send one byte per board before raising the latch. The first byte sent ends up on the board farthest from the controller.

## Bill of materials

| Qty | Reference | Part |
|---|---|---|
| 35 | D1–D35 | 5 mm LED |
| 7 | R1–R7 | 100 Ω axial resistor |
| 1 | U1 | 74HC595, DIP-16 |
| 1 | U2 | ULN2003A, DIP-16 |
| 2 | J1, J2 | 1×6 pin header, 2.54 mm |

### Choosing LEDs

Five LEDs in series must fit within the 12 V supply, less roughly 1 V dropped by the ULN2003A. LEDs with a forward voltage of about 2 V (typically red or yellow) give around 10 mA per segment with the 100 Ω resistors. LEDs of about 3 V (typically blue or white) need around 15 V for five in series, so they will not light properly at 12 V.

## Opening the project

Open `7Segment - 140mm x 60mm/7Segment.kicad_pro` in KiCad 7 or later. Gerber files are not included in the repository; generate them from the PCB editor with **File → Fabrication Outputs**.

## Contributing

Bug reports, fixes and build reports are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). To report a safety or security problem privately, see [SECURITY.md](SECURITY.md).

## Author

Designed by Vinoj Cardoza.

## License

Copyright Vinoj Cardoza 2023.

This source describes Open Hardware and is licensed under the CERN-OHL-S v2. You may redistribute and modify this source and make products using it under the terms of the [CERN-OHL-S v2](LICENSE).

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. Please see the CERN-OHL-S v2 for applicable conditions.

Source location: https://github.com/vinojcardoza/7-segment-display

As per CERN-OHL-S v2 section 4, should you produce hardware based on this source, you must where practicable maintain the Source Location visible on the external case of the product, or in its documentation.
