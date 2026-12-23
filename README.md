# 3-Note Piano with a 3-bit DAC

Do, Re and Mi. That is the whole instrument. I call it minimalism.

Three buttons, a handful of resistors and a TM4C1294XL that plays a sine wave through a normal 3.5 mm audio jack. No audio library and no DAC chip, only registers and Ohm.

[Watch the demo video](3%20Notes%20DAC%20Piano%20(1).mp4)

![Schematic of the resistor ladder](https://github.com/user-attachments/assets/3871d191-b5ab-456a-bae0-855eff9a8801)

The drawing uses 22k and 11k. I built it with 30k and 15k. Only the 2 to 1 ratio matters.

## How it works

A sine wave is stored as 16 numbers between 1 and 7. Every SysTick interrupt puts the next number on three pins, and the resistor ladder turns those bits into a voltage. How fast the interrupts come decides the note.

A button press fires an edge interrupt, and its handler loads a new value into SysTick:

| Button | Note | Frequency | SysTick reload |
|---|---|---|---|
| PC4 | Do | 261.63 Hz | 3822 - 1 |
| PC5 | Re | 293.66 Hz | 3405 - 1 |
| PC7 | Mi | 329.63 Hz | 3033 - 1 |

The formula is `16 MHz / (16 samples * note frequency)`. Let go of the button and the output goes to zero, which is the most requested feature of any piano.

## Parts

- TM4C1294XL LaunchPad
- 3 push buttons (the pull-ups are inside the chip)
- 5 resistors of 30k and 2 of 15k for the R-2R ladder on PK1, PK2 and PK3
- A 3.5 mm audio jack and a speaker or headphones
- A breadboard and some jumper wires

## Build it

1. Open the project in Keil uVision and flash it.
2. Build the ladder on the breadboard.
3. Plug in a speaker and press a button.
4. Apologise to everybody in the room.

Start with a low volume. Three bits are not gentle.

Want a fourth note? Put its frequency in the formula and give it a pin.

The ladder comes from an earlier lab: [3-Bit-DAC-R-2R-Project](https://github.com/Zaqzulkan/3-Bit-DAC-R-2R-Project).
