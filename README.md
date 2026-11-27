# Hand Detection Counter

A **purely digital-logic hand counter** built on a breadboard with no microcontroller and no code. Every time a hand passes over the light sensor, the system counts it and shows the total on a 7-segment display. When the count reaches a preset threshold, a buzzer sounds a short beep sequence.

Designed and simulated in **Proteus**, then built and tested on a breadboard.

<p align="center">
  <img src="Images/Breadboard_Implementation.jpeg" width="650" alt="Breadboard implementation showing the count on the 7-segment display">
</p>

## Demo

A short video of the circuit counting hand passes is in [`Images/Demo.mp4`](Images/Demo.mp4).

## How It Works

The design is split into seven stages, matching the labelled blocks in the schematic:

| # | Stage | Main parts | What it does |
|---|-------|------------|--------------|
| 1 | **Optical hand detection** | LDR, 10 kΩ potentiometer, LM339 comparator | A hand shadows the LDR and changes its voltage. The comparator compares it with a reference set by the potentiometer, so the trigger sensitivity is adjustable. |
| 2 | **Signal conditioning & cycle detection** | 74LS14 Schmitt inverters, 7474 D flip-flop | Cleans up the comparator output and detects one full detection cycle per hand pass. |
| 3 | **Main counting** | 555 timer (monostable), 74161 counter | The 555 produces one clean, debounced clock pulse per detection. The 74161 4-bit counter increments on each pulse. A push button resets the count. |
| 4 | **Count display** | 4511 BCD-to-7-segment decoder, 7-segment display, 330 Ω resistors | Decodes the counter output and drives the display. |
| 5 | **Threshold detection** | 7400 NAND, 7432 OR, 74LS14 inverter | Watches the counter outputs and raises a signal when the target count is reached. |
| 6 | **Buzzer sequencing** | 555 timer (astable), 74161 counter, 7400 NAND | Generates a train of beeps and a second counter stops the sequence after a fixed number of beeps. |
| 7 | **Buzzer driver** | 2N2222 transistor, 1 kΩ resistor, buzzer | Switches the buzzer from the logic signal. |

### Signal Flow

```
LDR + Pot → LM339 → Schmitt/7474 → 555 (monostable) → 74161 → 4511 → 7-segment
                                                         │
                                                         └→ Threshold logic → 555 (astable) → 74161 → 2N2222 → Buzzer
```

## Components

| Qty | Part | Role |
|-----|------|------|
| 1 | LM339 | Comparator |
| 1 | 7474 | Dual D flip-flop |
| 1 | 74LS14 | Hex Schmitt-trigger inverter |
| 1 | 7400 | Quad NAND |
| 1 | 7432 | Quad OR |
| 2 | 74161 | 4-bit synchronous counters |
| 2 | NE555 | Monostable pulse shaper and astable beeper |
| 1 | CD4511 | BCD to 7-segment decoder |
| 1 | 2N2222 | Buzzer driver transistor |
| 1 | LDR | Light sensor |
| 1 | 10 kΩ potentiometer | Sensitivity adjustment |
| 1 | 7-segment display | Count output |
| 1 | Buzzer | Alert output |
| 1 | Push button | Reset |
| – | Resistors, capacitors, 1N4007 diode, jumper wires, breadboards | Supporting parts |

Exact values are visible in the schematic image.

## Repository Structure

```
Hand-Detection-Counter/
├── Proteus/
│   └── Simulation.pdsprj        # Proteus project file
├── Images/
│   ├── Proteus Schematic.png    # Full circuit schematic
│   ├── Breadboard_Implementation.jpeg
│   └── Demo.mp4                 # Working demo
└── README.md
```

## Schematic

![Proteus schematic](<Images/Proteus Schematic.png>)

## Getting Started

### Simulate
1. Open `Proteus/Simulation.pdsprj` in Proteus.
2. Run the simulation.
3. Vary the LDR value to mimic a hand passing over the sensor and watch the display count up.

### Build
1. Wire the circuit on a breadboard following the schematic, stage by stage.
2. Power the circuit from a regulated 5 V supply.
3. Turn the potentiometer to adjust detection sensitivity for your room lighting.
4. Wave a hand over the LDR. The display should increment once per pass.
5. Press the reset button to return the count to zero.

## Notes

- The 74161 is a 4-bit counter, and the 4511 blanks inputs above 9, so the display only shows digits 0 to 9.
- Detection depends on ambient light, so re-tune the potentiometer if the lighting changes.


## Author

**Ali Moussa**, Electrical & Electronics Engineering student 


