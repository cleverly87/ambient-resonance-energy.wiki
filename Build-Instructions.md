# Build Instructions

## Step 1: Build the Resonant LC Tank

- Wind ~2000 turns of magnet wire on a PVC tube.
- Connect in parallel with 1000 µF capacitor.
- Use oscilloscope or function generator to tune to 7.83 Hz.

## Step 2: Prepare the Magnetic Core

- Wind ~500 turns on a ferrite toroid.
- Optional: use bifilar or caduceus winding.

## Step 3: Assemble the Pulse Driver

- Build 555 timer circuit for 7.83 Hz.
- Connect output to MOSFET gate.
- Use MOSFET to pulse the primary coil/core.

## Step 4: Connect Output Circuit

- Secondary coil output → bridge rectifier → capacitor → LED/test load.
- Optionally add LM7805 to stabilize voltage.

## Step 5: Testing

- Power the circuit with 9–12V DC.
- Monitor output with multimeter and oscilloscope.
- Record results in [[Testing and Results]].
