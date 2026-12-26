# Gesture-Controlled Tabletop Interface

I turned my Grade 11 Java game into a webcam-controlled version of *Guess Who*. I can point at a character with my index finger and pinch my thumb and finger together to flip the card. Holding the pinch counts as one click.

![The Java game board with one character crossed out after a selection](screenshots/game-selection.png)

[Windows setup](docs/setup.md) · [Breadboard wiring](hardware/breadboard/README.md) · [Tests](docs/testing.md)

## Demo

Click a thumbnail to watch the video on Google Drive.

[![Video: Guess Who title screen; click to watch the hand tracking demo](screenshots/demo/title-demo.jpg)](https://drive.google.com/file/d/1ZWxYlc3erB5WgYECsagjWxM-hWfhC-0c/view)

**Hand tracking during a game.** The preview draws the hand landmarks and calibrated play area beside the board.

| [![Video: a pinch tracked in the camera preview](screenshots/demo/pinch-tracking.jpg)](https://drive.google.com/file/d/1wFvPHXVT2Bbh91l8pyO3IP406h2XLSjl/view) | [![Video: the Choose Your Agent screen with some characters excluded](screenshots/demo/choose-agent.jpg)](https://drive.google.com/file/d/1jRBs8R7FX8z7t71bWwJgLmFhlGUFhoJt/view) |
| :---: | :---: |
| **Tracking a pinch** | **Choosing agents** |
| [![Video: the calibrated tracker running over the title screen](screenshots/demo/calibrated-start.jpg)](https://drive.google.com/file/d/1WNXhJK0-6fReU8zR98qHUTdI8uqZIWPi/view) | [![Photo: four calibration corners marked in the camera preview](screenshots/demo/calibration.jpg)](screenshots/demo/calibration.jpg) |
| **Calibrated and connected to Java** | **The four calibration corners** (photo) |

[All demo files on Google Drive](https://drive.google.com/drive/folders/11WTAvljABb2RCU20W887P1rQv4z4SQlM?usp=sharing)

## Why I brought the game back

I spent much of Grade 11 building *Guess Who*, from drawing the characters and designing the interface to making the music. When the assignment ended, I still wanted to do something with it. I kept thinking about the way Tony Stark moves things around with his hands in the JARVIS scenes. Could I project my game onto a table and let players point directly at the cards?

I started with my laptop’s built-in webcam. It lets me use a patch of space in front of the camera as a virtual game board. The game runs on the laptop screen while I test the controls.

## How a pinch becomes a click

1. **Calibrate the play area.** I mark four corners in the camera preview. The software maps that area to the game window, so pointing near the top-left corner targets the top-left of the board.
2. **Aim with one finger.** OpenCV captures the webcam feed. MediaPipe tracks 21 hand landmarks, and the position of my index fingertip determines where I’m pointing.
3. **Pinch to select.** Python sends the mapped coordinates over a local TCP connection. The Java Swing game runs the same button action it uses for a mouse click.
4. **Release to select again.** The detector waits for my fingers to separate before it accepts another pinch.

### Getting one click per pinch

A webcam sees a single pinch across several frames. If every frame triggered a click, I could flip a card and immediately flip it back.

I solved this in the [gesture detector](computer-vision/gesture_detector.py) by comparing the gap between my fingertips with the distance from my wrist to my middle knuckle. That ratio accounts for changes in how large my hand appears as it moves closer to the camera. The detector registers a pinch below 30% and waits for the gap to widen past 45% before it resets. The space between those thresholds helps keep small finger movements from triggering another click.

## Hardware feedback

The game works with just a laptop and webcam. I added an **ELEGOO Mega 2560** to give players a physical response when they select a character. Java sends a command over USB serial, and the Mega flashes its onboard LED.

I also built a transistor circuit on a breadboard to drive a 5 V active buzzer from pin D8. I tested the buzzer with the standalone `BUZZ` command. Game actions currently trigger only the LED.

![Wiring diagram for the Mega 2560 and the transistor-driven breadboard buzzer](hardware/breadboard/tabletop-wiring.png)

[Wiring diagram and connections](hardware/breadboard/README.md) · [Parts list](docs/hardware-bom.md)

### Buzzer-driver PCB

I designed this PCB in KiCad to bring the working breadboard buzzer circuit onto a dedicated board. The [editable schematic and routed PCB files](hardware/kicad/buzzer-driver-pcb/) include the components, footprints and copper traces. The board has not been fabricated yet.

| 3D render | Copper layout |
| :---: | :---: |
| [![KiCad 3D render of the buzzer-driver PCB](hardware/kicad/buzzer-driver-pcb/images/pcb-isometric.png)](hardware/kicad/buzzer-driver-pcb/images/pcb-isometric.png) | [![Front copper traces and component footprints](hardware/kicad/buzzer-driver-pcb/images/pcb-layout.png)](hardware/kicad/buzzer-driver-pcb/images/pcb-layout.png) |
| **Top** | **Bottom** |
| [![Top view of the PCB render](hardware/kicad/buzzer-driver-pcb/images/pcb-top.png)](hardware/kicad/buzzer-driver-pcb/images/pcb-top.png) | [![Bottom view of the PCB render with its ground plane](hardware/kicad/buzzer-driver-pcb/images/pcb-bottom.png)](hardware/kicad/buzzer-driver-pcb/images/pcb-bottom.png) |

*These are KiCad renders, not photos of a built board. Click an image to see it full size.*

The two-layer, 54 × 38 mm board takes D8, 5 V and GND from the Mega. A transistor switches the buzzer, a 470 Ω resistor feeds its base, a 10 kΩ pull-down keeps the buzzer off by default, and a 1N4007 diode protects against voltage spikes.

[Schematic](hardware/kicad/buzzer-driver-pcb/images/buzzer-driver.svg) · [KiCad files and design notes](hardware/kicad/buzzer-driver-pcb/README.md)

## Try it on Windows

Follow the [Windows setup guide](docs/setup.md) for the full PowerShell commands. Run them from the repository root so Java can find the artwork and audio.

1. Install **JDK 17** and **64-bit Python 3.12**. Set up the Python environment and download the hand tracking model.
2. Build the game with `build-phase7a.ps1` and launch Java. You can try the game with a mouse immediately.
3. Leave Java running and start the [Python tracker](computer-vision/README.md) in a second terminal with `--connect-java --calibrate`.
4. In the preview, click **top left → top right → bottom right → bottom left** around an area you can comfortably reach. Open your fingers, aim, then pinch and release.

With the preview focused, press **S** to save calibration, **C** to recalibrate or **Q** to quit tracking.

## From laptop to tabletop

I’ve tested mouse and webcam controls on my laptop with the Mega’s LED responding to card selections. My next step is to [project the board onto a table](docs/projector-setup.md) and mount an external webcam above it. I’ll check whether pointing at cards along the edges and in the corners selects the right character, then connect the buzzer to game actions.
