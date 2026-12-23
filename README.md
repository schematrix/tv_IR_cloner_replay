# TV Remote IR Cloner and Replayer

Two Arduino sketches that capture the infrared signals of a TV remote as raw timings and send them again. One sketch receives, the other transmits.

## What it does

- **Receiver** prints every captured signal as a raw array and a ready `sendRaw(...)` line on the serial port
- **Transmitter** sends stored raw signals when you type in the serial monitor: `0` to `9` for the number keys and `ESC` for power
- Repeat count and carrier frequency are constants in the transmitter
- Small enough for the memory of an Uno

## Hardware

| Part | Qty | Note |
|---|---|---|
| Arduino Uno | 1 or 2 | One board is enough if you load the sketches in turn |
| IR receiver | 1 | VS1838B, TL1838 or TSOP1738 |
| IR LED | 1 | |
| NPN transistor | 1 | 2N2222 or BC547 |
| 1 kΩ resistor | 1 | Transistor base |
| 100 to 220 Ω resistor | 1 | In series with the IR LED |

## Wiring

| Arduino pin | Goes to |
|---|---|
| D2 | IR receiver OUT |
| D3 | 1 kΩ, then the transistor base |
| 5V | IR LED +, then the 100 to 220 Ω resistor, then the transistor collector |
| GND | Transistor emitter and IR receiver GND |

All grounds must be joined.

![Wiring](docs/wiring.png)

The pin order of IR receivers differs between types, so check the datasheet of yours. The TSOP parts want 5 V, the TL1838 used here also works at 3.3 V.

## Libraries

- [IRremote](https://github.com/Arduino-IRremote/Arduino-IRremote) **version 3.9.0**. The raw API changed in 4.x and these sketches do not build with it.

## Build and upload

    arduino-cli lib install "IRremote@3.9.0"
    arduino-cli compile --fqbn arduino:avr:uno firmware/ir_receiver
    arduino-cli upload -p <port> --fqbn arduino:avr:uno firmware/ir_receiver

Use `firmware/ir_transmitter` for the other sketch. The Arduino IDE works too.

Serial speed is 57600 baud for the receiver and 9600 baud for the transmitter.

## Usage

1. Upload `ir_receiver`, open the serial port and press a key on the remote. You get two lines like these.

       unsigned int raw[XX] = { ... };
       irsend.sendRaw(raw, XX, 38);

2. Copy the array into `ir_transmitter` for the key it belongs to. The repository already holds the arrays of my own TV.
3. Upload `ir_transmitter`, open the serial port and type `0` to `9` or press `ESC`. Each command is sent 3 times at 38 kHz.

## Notes

- **Frequency** 38 kHz is the default. Try 36 or 40 kHz if the TV does not react.
- **Repeats** Most TVs want 2 or 3 repeats. Raise `REPEAT_COUNT` if needed.
- **Range** Without the transistor the IR LED is too weak.
- **Memory** Many long arrays can fill the RAM of an Uno. Use fewer, or move them to `PROGMEM`.
- The serial messages of the sketches are in Turkish.
- Thanks to Ken Shirriff for IRremote, and to PJRC for their documentation.

## Responsible use

This is an educational project. Capture, read or replay only signals, cards and devices that are yours or that you have permission to test. Radio rules differ from country to country, and following them is up to you.

## License

MIT. See [LICENSE](LICENSE).

## Contact

Schematrix, independent electronics design studio.

- Email: theindustriesofengineering@gmail.com
- Instagram: https://www.instagram.com/schematrix.io/
- YouTube: https://www.youtube.com/@schematrix
- TikTok: https://www.tiktok.com/@schematrix
- Patreon: https://www.patreon.com/c/schematrix
- Buy Me a Coffee: https://buymeacoffee.com/schematrix

Issues and pull requests are welcome.
