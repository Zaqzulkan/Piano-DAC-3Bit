# 3-Note Piano (3-bit DAC)

Three buttons that play Do, Re and Mi on a TM4C1294XL. I made this to practice SysTick and edge interrupts, and to learn how to get an analog signal out of digital pins.

[Demo video](3%20Notes%20DAC%20Piano%20(1).mp4)

![Schematic of the resistor ladder](https://github.com/user-attachments/assets/3871d191-b5ab-456a-bae0-855eff9a8801)

(The picture says 22k and 11k. I used 30k and 15k, which also works because only the ratio matters.)

## How it works

There's an array with 16 samples of a sine wave. Every time SysTick fires, the next sample goes to PK1-PK3 and the R-2R ladder turns it into a voltage. To change the note I just change the SysTick reload value when a button is pressed:

| Button | Note | Frequency | Reload |
|---|---|---|---|
| PC4 | Do | 261.63 Hz | 3822 - 1 |
| PC5 | Re | 293.66 Hz | 3405 - 1 |
| PC7 | Mi | 329.63 Hz | 3033 - 1 |

If you want another note: `reload = 16 MHz / (16 * frequency)`.

I skipped PC6 because that pin was faulty on my board.

## Parts

- TM4C1294XL
- 3 push buttons
- 5x 30k and 2x 15k resistors
- 3.5mm audio jack (female)
- Breadboard and jumper wires
- Speaker or headphones

## How to use

Open the project in Keil uVision, build it and flash it. Put the circuit together on a breadboard, plug in the speaker and press the buttons. Start with a low volume, a 3-bit sine wave sounds rough.

It uses the same DAC as [this lab](https://github.com/Zaqzulkan/3-Bit-DAC-R-2R-Project).
