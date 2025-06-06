# 🛠 Build Instructions

This guide walks through assembling the Ambient Resonance Energy prototype, focusing on pulse-driven resonance, MOSFET switching, data logging, and sensor instrumentation. Ensure safety precautions are followed when dealing with inductive circuits and exposed wiring.

---

## 📋 Prerequisites

- Familiarity with basic electronics and soldering
- Arduino Uno/Nano or similar microcontroller
- Bitscope (or compatible oscilloscope/data logger)
- Breadboard, jumper wires, and perfboard (optional for final build)
- Ferrite toroid, MOSFETs, capacitors, inductors, diodes
- Sensors (EMF/Magnetometer, optional: Temp, Humidity)
- SD Card module for data logging
- 9V–12V regulated power supply

---

## 🧩 Step 1: Prepare Key Components

| Component        | Description                                           |
|------------------|-------------------------------------------------------|
| Ferrite Toroid   | Core material for magnetic flux and resonance         |
| 555 Timer IC     | Square wave generator to excite pulse driver          |
| IRF540N MOSFET   | For high-speed, high-efficiency switching             |
| Capacitors       | For timing, tuning and voltage smoothing              |
| Inductors/Coils  | Hand-wound or pre-fabricated, tuned for resonance     |
| Flyback Diode    | Prevents voltage spikes during switching              |
| Arduino          | Controls pulse timing, reads sensor & logs data       |
| Bitscope         | Oscilloscope-style analysis of waveform/resonance     |

---

## 🧱 Step 2: Assemble the Pulse Driver

A 555 timer circuit will be used to generate a pulsed square wave at a target frequency near 7.83 Hz.

#### Basic 555 Timer Astable Configuration:

```
        +Vcc
         |
        [R1]
         |
        [R2]-----+
         |       |
        C1       |
         |       |
        GND     Discharge --> Pin 7
                 |
             555 Timer
         Pins: 2 (Trigger), 6 (Threshold), 3 (Output)
```

Use:
- R1 = 1 MΩ  
- R2 = 1 MΩ  
- C1 = 10 µF  
These values target ~7.8 Hz. Fine-tune with a potentiometer or trimmer cap.

---

## 🔁 Step 3: Connect the MOSFET Switching Circuit

- 555 output connects to the **gate** of the MOSFET.
- Drain goes to **primary coil** of toroidal core.
- Source connects to **GND**.
- Use a flyback diode across the coil to protect the MOSFET.

**Note:** Add a small resistor (~10Ω) in series with the gate to prevent ringing.

---

## 🧠 Step 4: Add Arduino Microcontroller

Wire Arduino to:
- Monitor voltages across the primary and secondary coils
- Read timing and signal feedback
- Optionally pulse the coil directly via PWM or digital output

Use analog/digital pins for:
- EMF sensor
- Coil voltage sensing via voltage dividers
- SD logger module
- Pulse signal feedback

---

## 📊 Step 5: Logging and Sensing Integration

Use a magnetometer, EMF detector, or simple coil pickup + op-amp to log background ELF signal.

### Suggested Arduino Wiring:

- A0: Secondary coil voltage via divider  
- A1: EMF sensor analog out  
- D2: 555 trigger read  
- D10–13: SPI interface to SD card module

### Data Logging Code Snippet:

```cpp
#include <SPI.h>
#include <SD.h>

File logFile;

void setup() {
  Serial.begin(9600);
  SD.begin(10);
  logFile = SD.open("log.csv", FILE_WRITE);
  logFile.println("Time(ms),EMF,Voltage");
}

void loop() {
  int emf = analogRead(A1);
  int coilV = analogRead(A0);
  logFile.print(millis());
  logFile.print(",");
  logFile.print(emf);
  logFile.print(",");
  logFile.println(coilV);
  delay(100);
}
```

---

## 📈 Step 6: Use Bitscope or Oscilloscope

Attach the Bitscope across:
- Primary coil to observe switching frequency
- Secondary coil to detect resonance or induced current
- Monitor square wave from 555 or Arduino PWM

Save scope captures regularly for visual validation.

---

## 🧪 Step 7: Safety Tips and Troubleshooting

- **Always** disconnect power before rewiring.
- MOSFETs can heat up — use a heat sink or TO-220 clip.
- Watch for ringing or spikes — consider adding snubber networks.
- If no resonance is detected, try:
  - Increasing capacitance
  - Reducing core losses (change material)
  - Improving coil winding or shielding

---

## 🔄 What’s Next?

- Try different core materials: ferrite, powdered iron, permalloy
- Tune circuits for 7.83 Hz ± harmonics
- Add real-time Bluetooth telemetry (HC-05 module)
- Record ambient ELF data at different locations

---



