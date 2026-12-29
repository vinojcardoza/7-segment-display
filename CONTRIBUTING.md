# Contributing

Thanks for your interest in the 7 Segment LED Display. Bug reports, design fixes, documentation improvements and build reports are all welcome.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Reporting problems

Open an [issue](https://github.com/vinojcardoza/7-segment-display/issues) and choose the template that fits. Useful details include:

- the board version (from the silkscreen or the README)
- what you expected and what happened
- photos, scope captures or the code you used to drive the board

If you built the board and it worked, a short build report is welcome too.

## Changing the design

1. Fork the repository and create a branch for your change.
2. Open the project in KiCad 7 or later: `7Segment - 140mm x 60mm/7Segment.kicad_pro`.
3. Make your change, then run the **Electrical Rules Check** in the schematic editor and the **Design Rules Check** in the PCB editor. Fix or explain any new violations.
4. If the schematic changed, re-export `7-SEGMENT-LED-BASED-SPI-DISPLAY-USING-74HC595-SCHEMATIC.png` so the README stays accurate.
5. Update `README.md` if the pinout, segment mapping, bill of materials or specifications changed.
6. Open a pull request describing what changed and why.

Please keep each pull request to one change. KiCad files are hard to review as text, so screenshots of the affected area of the schematic or PCB help a lot.

Do not commit generated files such as backups, Gerbers or `fp-info-cache`; they are listed in `.gitignore`.

## Licensing

This design is licensed under the [CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0). By submitting a contribution you agree that it is licensed under the same terms.
