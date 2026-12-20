# ECE-201 — Op-Amp vs. Comparator Simulation

An interactive electronics learning tool that demonstrates the difference between a non-inverting operational amplifier and a voltage comparator using a live, three-channel oscilloscope and matching circuit schematics.

<img width="469" alt="image" src="https://github.com/user-attachments/assets/0878aa47-5303-4876-abe5-da432ab7a811" />

Link to live app: https://realityexpander.github.io/ECE-102-Op-Amp-vs-Comparator-Simulation/

## Features

- Real-time oscilloscope in roll mode: new samples appear on the right and move toward the left.
- Two seconds of signal history, with 10 horizontal divisions at 200 ms/div.
- Three independently selectable channels and a dashed 2 V reference line.
- DC voltage input or sine-wave input, with an adjustable DC offset from 0 to 4 V in 0.1 V increments.
- Adjustable sine-wave frequency from 0.5 to 5 Hz (default 1 Hz).
- Live voltage readings, comparator HIGH/LOW indicator, Pause/Resume, Reset, and Clear history.
- Embedded, scalable circuit schematics and output equations.
- Single HTML file with embedded CSS, JavaScript, and SVG; no dependencies, installation, or internet connection required to run the simulator.
- Conversation that built app: https://chatgpt.com/share/6b1edb20-1634-83ea-a32c-d98ca27ba60f

## Run locally

Download `index.html` and open it in a modern web browser. Alternatively, clone the repository:

```bash
git clone https://github.com/realityexpander/ECE-201-Op-Amp-vs-Comparator-Simulation.git
cd ECE-201-Op-Amp-vs-Comparator-Simulation
```

Open `index.html` directly in your browser. No build step or local server is required.

## Oscilloscope channels

| Channel | Color | Signal |
| --- | --- | --- |
| CH1 | White | Input voltage, V_in |
| CH2 | Blue | Non-inverting op-amp output, 2 × V_in |
| CH3 | Green | Comparator output, 0 V or 5 V |
| Reference | Dashed yellow | Comparator threshold, 2 V |

The voltage scale is 0–8 V, with 1 V divisions. All three traces share the same time and voltage axes.

## Circuit operation

### Non-inverting op-amp

The schematic uses a 10 kΩ feedback resistor (R_f) and a 10 kΩ resistor to ground (R_g). The closed-loop voltage gain is:

$$
A_v = 1 + \frac{R_f}{R_g} = 1 + \frac{10\,\mathrm{k}\Omega}{10\,\mathrm{k}\Omega} = 2
$$

$$
V_{out} = 2V_{in}
$$

The op-amp reproduces the shape of the input with twice its voltage.

### Comparator

The input signal is connected to the non-inverting (+) input and a 2 V reference to the inverting (−) input. The comparator has no negative feedback.

$$
V_{out}=\begin{cases}
5\,\mathrm{V}, & V_{in}>2\,\mathrm{V}\\
0\,\mathrm{V}, & V_{in}<2\,\mathrm{V}
\end{cases}
$$

At exactly 2 V, the simulation retains the previous output state for visualization purposes and displays **AT THRESHOLD**. This is a simulation convention, not a guarantee of real comparator behavior.

## Suggested experiments

| Mode | Input / offset | Expected result |
| --- | --- | --- |
| DC | 1.0 V | Op-amp: 2.0 V; comparator: 0 V |
| DC | 1.9 V | Op-amp: 3.8 V; comparator: 0 V |
| DC | 2.1 V | Op-amp: 4.2 V; comparator: 5 V |
| DC | 4.0 V | Op-amp: 8.0 V; comparator: 5 V |
| Sine | 2.0 V | Comparator converts the sine wave into a square wave |
| Sine | 1.5 V | Shorter comparator HIGH pulses |
| Sine | 2.5 V | Longer comparator HIGH pulses |

Move the voltage slider while the oscilloscope is running to observe changes enter at the right edge and travel across the display. Pause to inspect the history, or uncheck individual channels to isolate overlapping traces.

## Simulation assumptions

This is an idealized educational simulator rather than a SPICE model or hardware oscilloscope. The op-amp has sufficient supply voltage for its 0–8 V output; the comparator has ideal 0 V and 5 V logic levels and instantaneous switching. Neither device models bandwidth, slew rate, propagation delay, saturation, noise, input common-mode limits, or hysteresis. Power supply connections are omitted from the schematics for clarity.

In sine mode, the peak amplitude is limited to 1 V and reduced near the 0 V and 4 V input limits to keep the input within range.

## Deploy with GitHub Pages

1. Add `index.html` and `README.md` to the root of the repository's `main` branch.
2. Open **Settings → Pages** in GitHub.
3. Select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Open the site URL shown in the Pages settings after deployment.

## Files

- `index.html` — complete standalone simulator, including schematics and copyright footer.
- `README.md` — project documentation.

---

©2026 Chris Athanas

[Link to source](https://github.com/realityexpander/ECE-201-Op-Amp-vs-Comparator-Simulation)
