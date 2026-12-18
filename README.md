# Clap-Controlled FPGA Image Effects

A Verilog system on an Intel DE1-SoC FPGA that listens for clap rhythms through a microphone and uses them to apply real-time effects to an image on a 640×480 VGA display.

Built with Deha Doganci as the final project for Digital Systems (ECE241), University of Toronto, Fall 2026.

**Demo video:** [on LinkedIn](https://www.linkedin.com/in/jordanwangengineering/) · **Slides:** [docs/slides.pdf](docs/slides.pdf)

> Source code is not published, per course policy. This repository documents the design, results and lessons learned.

![Image effects](docs/image-effects.png)

## What it does

| Clap pattern | Effect |
|---|---|
| Two fast claps (FF) | Invert colours |
| Two slow claps (SS) | Flip the image vertically |
| Slow, slow, slow, fast (SSSF) | Enter horizontal distortion mode |
| Fast, fast, fast, slow (FFFS) | Enter vertical distortion mode |
| Clapping speed while in a mode | Sets distortion strength (levels 1–3) |

A gap under 0.3 s counts as fast (F), a gap of 0.3–0.7 s counts as slow (S), and 0.7 s of silence ends a sequence.

## System overview

![System overview](docs/system-overview.png)

## Clap detection

![Clap detection pipeline](docs/clap-detection.png)

Each 24-bit audio sample is rectified and passed through a first-order IIR envelope follower:

$$\text{env}[n] = \text{env}[n-1] - \frac{\text{env}[n-1]}{256} + \frac{|x[n]|}{256}$$

A clap begins when the envelope rises above a threshold $T$ and ends only when it falls below $T/2$. This hysteresis keeps one loud clap from being counted twice.

## Challenge: detection in a changing acoustic environment

Once the design was on the board, the background noise kept changing between the lab, the demo room and different times of day. A low threshold let chatter trigger false claps, and a high one missed softer claps. No single value worked everywhere.

I made the threshold tunable on the spot by mapping it to six slide switches (SW9–SW4), giving 64 levels adjustable live without resynthesizing. The board itself provided the feedback: an LED lit on each detected clap, and the HEX displays showed the clap count and the fast/slow gap pattern. In each new room I clapped a few times, watched the displays, and adjusted the switches until detection was clean.

## Image pipeline

- 64×64 source image, 9-bit RGB, scaled 4× to 256×256 and centred on the 640×480 display
- Colour inversion, vertical flip, and horizontal and vertical band shifts with wrap-around
- A drawing state machine latches effect settings for each pass and queues a redraw if settings change mid-frame
- A one-cycle delay on screen coordinates matches the ROM read latency, so each pixel lands in the right place

## Verification

Modules were verified in ModelSim before synthesis, then debugged on hardware using the LEDs, HEX displays and the live monitor output.

## Next steps

- Automatic threshold calibration that tracks the noise floor
- On-screen display of the active effect and strength

## Tools

Verilog · Intel Quartus · ModelSim · Intel DE1-SoC (Cyclone V) · WM8731 audio codec · VGA
