# Lentokenttänäyttö — segmented LCD display experiments

Tools and reverse-engineering notes for a segmented LCD display: inspect the
panel's shift-register layout, decode font ROM data, preview characters on a
computer and drive panels through an Arduino serial bridge.

This is a collection of hardware experiments, not a finished flight-information
display application. There is no flight-data feed, installer or hosted service.

## Start with the software preview

The preview needs Python 3, Pygame and pyserial. Pyserial is imported by the
shared pixel-mapping module even when no serial device is opened. From the
repository root:

```sh
cd utils/pixel_map
python3 pixel_gfx.py ../../rom/lentokenttanaytto_zel09101.bin
python3 pixel_gfx.py ../../rom/lentokenttanaytto_zel09101.bin Hello world
```

The first command displays the font, and the second displays the supplied text.
The program also writes `render.png` in its working directory. Escape or closing
the window exits. These are source-derived usage examples; this review did not
verify Pygame rendering or physical display operation.

## Find the relevant files

| Path | Purpose |
| --- | --- |
| [`utils/pixel_map/`](utils/pixel_map/README.md) | Python font/pixel mapping and preview tools, Arduino serial bridge and an alternative AVR C bridge. |
| [`utils/lcd_panel_explorer/`](utils/lcd_panel_explorer/README.md) | Arduino sketch for selecting individual shift-register bits over a 115200-baud serial connection. |
| [`utils/binfind/binpatterns.py`](utils/binfind/binpatterns.py) | Searches ROM bytes for hard-coded candidate glyph bit patterns. |
| [`rom/`](rom/) | Three preserved binary ROM images. The preview and examples use `lentokenttanaytto_zel09101.bin`. |
| [`docs/diagrams/segments.svg`](docs/diagrams/segments.svg) | Segment names and geometry used by the mapping code. |
| [`docs/lcd_panel/pad_bits.txt`](docs/lcd_panel/pad_bits.txt) | Recorded panel bit layout. |
| [`docs/photos/segments_closeup.jpg`](docs/photos/segments_closeup.jpg) | Close-up reference photo. |

## Using a physical panel

Read the [pixel-map instructions](utils/pixel_map/README.md) or the
[panel-explorer instructions](utils/lcd_panel_explorer/README.md), then inspect
the selected sketch's pin definitions against the actual wiring. The two
bridges are alternatives, not steps to run together. The scripts
`utils/pixel_map/build.bash` and `program.bash` intentionally stop because their
pin definitions changed; that guard is part of the checked-in source.

The source targets an Arduino Uno/ATmega328P bridge. `pixel_map.py` takes the
serial device, ROM file and panel count, shows the font, and then loops through
demos until interrupted. Panel electrical connections and a complete wiring
procedure are not documented here, and current hardware compatibility is
unverified. No firmware is flashed by the software-preview commands above.
