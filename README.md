# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |JANADHYAKSHA G | **Reg. No.:** |26003462 |
|---|---|---|---|
| **Date:** |05/12/2008 | **Batch / Section:** |26ODJ153|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="764" height="1279" alt="WhatsApp Image 2026-12-07 at 12 00 53 AM" src="https://github.com/user-attachments/assets/49c6a83d-4c7a-4ba1-99e4-a9597829da8a" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="741" height="1280" alt="WhatsApp Image 2026-12-07 at 12 01 09 AM" src="https://github.com/user-attachments/assets/29128552-c206-42c9-9b70-57711a1ca4ea" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1038" height="397" alt="Ex5(1)" src="https://github.com/user-attachments/assets/7e767ef6-9e66-428a-9606-23f34feead07" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1038" height="420" alt="Ex5(2)" src="https://github.com/user-attachments/assets/b98294f3-1413-48df-aadb-18a2a6894337" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 10K Ω, constant)

<img width="643" height="1280" alt="WhatsApp Image 2026-12-07 at 12 01 56 AM" src="https://github.com/user-attachments/assets/abad0dbf-6fb0-4a94-be88-92d2c263433c" />


### B. Load regulation (Vin = 12 V, constant)

<img width="734" height="1280" alt="WhatsApp Image 2026-12-07 at 12 02 17 AM" src="https://github.com/user-attachments/assets/db6bc657-3930-431e-a661-e9f57cef4006" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="663" height="1280" alt="WhatsApp Image 2026-12-07 at 12 02 38 AM" src="https://github.com/user-attachments/assets/e0fa0fba-2474-4462-82a0-fc2701760aa3" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

   <img width="513" height="1280" alt="WhatsApp Image 2026-12-07 at 12 02 53 AM" src="https://github.com/user-attachments/assets/ea583f66-6117-4e1d-8d75-04c1c471713f" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
