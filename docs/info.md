## How it works

This is a transistor-level Chua circuit, the classic chaotic "double scroll" oscillator. It is built
from operational transconductance amplifiers (OTAs) and MOS gate capacitors. All signals are
voltages around an on-chip common mode `vcm` of 2/3 × VDPWR (2.20 V at 3.3 V).

- **C1, C2:** MOS capacitors of 4 pF and 40 pF.
- **Inductor:** a gyrator made of two OTAs (transconductance product 361 µS²) and a 4 pF
  capacitor. The capacitor voltage `VL` is proportional to the inductor current.
- **Coupling resistor R:** two cross-connected OTAs. Their conductance G = 1/R is set by the bias
  current, which comes from an 8-bit binary-weighted current DAC driven by `ui_in[7:0]`. The DAC
  adds 144 always-on unit cells, so the bias current is proportional to 144 + code. At code 128,
  G is about 15.4 µS. Every DAC cell is built from the same unit transistor, so the bit weights
  are matched.
- **Chua diode:** two OTAs with positive feedback. Together they give an inner slope of about
  −21.5 µS, an outer slope of about −3.3 µS and a breakpoint at about 0.16 V.
- **V2 current limiter:** a dead-zone conductance from V2 to `vcm`. It draws almost no current
  while |V2 − `vcm`| stays below about 0.1 V, which covers the double scroll, and pulls V2 back
  hard beyond that. It removes the large, nearly square limit cycle that a five-segment Chua
  circuit can otherwise lock into; that cycle did not appear in any simulation of this circuit.
- **Outputs:** three unity-gain buffers drive V1, V2 and VL to the analog pins.

**No clock is required; the DAC is static.** Each `ui_in` bit drives an NMOS current-steering
pair directly. A static inverter drives the complementary transistor, so the cell current always
flows somewhere. There is no latch and no register. A code change takes effect at once. In
simulation the oscillator keeps running through code changes, including glitchy multi-bit
transitions.

`rst_n` low connects V1, V2 and VL to `vcm` through CMOS transmission gates. When `rst_n` is
released, the circuit starts from the origin and grows into the attractor. A reset is not
needed at power-up: in simulation the circuit reached the double scroll or a small periodic
orbit from power-up without a reset in all 135 runs (15 corners × 9 codes from 96 to 160, at 3.3 V).

## How to test

The chaotic window depends on the chip, but it is wide. In simulation, code 128 was a double
scroll in all 15 process and temperature corners at 3.0, 3.3 and 3.6 V, and on 63 of 64
mismatch dice. Every simulated die had a double scroll within 128 ± 8. If code 128 does not
show one on your chip, step the code.

1. Connect `ua[0]` (V1) and `ua[1]` (V2) to an oscilloscope in X-Y mode. Use 10× probes.
2. Set `ui_in` to 128 (0x80).
3. Hold `rst_n` low for at least 20 µs, then release it.
4. Look for the double scroll: two spirals, with V1 about ±0.33 V around 2.20 V (0.66 Vpp) and
   V2 about 0.18 Vpp. The spiral frequency is about 176 kHz at room temperature, and 141–237 kHz
   over process and temperature at 3.3 V. The supply current is about 310 µA.
5. If you see a single spiral or a small closed loop, change the code by 4 or 8 and do steps 3
   and 4 again. Typical behavior against code at 27 °C:

   | Codes | Behavior |
   |---|---|
   | 0..48 | fixed point or a periodic single-lobe oscillation |
   | 64..152 | double scroll. A few codes can be small periodic windows, depending on the chip and the temperature |
   | 160..255 | periodic orbit |

   These ranges come from simulation of the schematic netlist with the extracted wiring
   capacitances, in steps of 4 to 16 codes. Over the 15 corners the low edge of the double scroll
   is between codes 64 and 80. Inside the window, isolated codes can be periodic windows; the next
   code 4 or 8 away is a double scroll again. On a real chip the edges move by several codes.

6. To restart the circuit from the origin, pulse `rst_n` low again.

Use `ua[2]` (VL) for the inductor-current projection, for example V1 against VL.

### Output load limits

The analog pins are driven by small on-chip followers through the Tiny Tapeout analog multiplexer
(about 500 Ω). They cannot drive a heavy load.

- Use 10× probes (10 MΩ, about 15 pF). The gain to the pad is then 0.99.
- Do not load a pin with less than about 1 MΩ. A 1× probe (1 MΩ, 100 pF) reduces the V2 amplitude
  to about 0.83 of the internal value. A 10 kΩ load collapses the output.
- Keep the cable capacitance low.

### Bias pin ua[3]

`ua[3]` is the bias node `vbn` (about 0.82 V). Leave it open, or observe it with a high-impedance
probe. A current of a few µA into or out of `ua[3]` scales all currents, and with them the
frequency and the breakpoints. Never drive `ua[3]` above VDPWR or below VGND.

## External hardware

An oscilloscope with X-Y mode and 10× probes on `ua[0]` and `ua[1]`. Optionally a third channel
on `ua[2]`.
