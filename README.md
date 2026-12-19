# Pure-Analog Humidity Measurement & LED Bar-Graph Display Circuit (HR202)

**Course:** BENG 317 — Biomedical Instrumentation (3rd-Year Biomedical Engineering)  
**Architecture:** 100% Pure Analog Signal Chain (Zero Microcontroller / Zero Code)  
**EDA Tools:** Proteus (Schematic & Simulation) + KiCad 10 (2-Layer PCB Layout)

---

## 1. Project Overview

Commercial analog humidity modules typically hide an embedded MCU or proprietary ASIC. This project implements a **complete, standalone pure-analog humidity sensing and visualization system** built entirely from discrete analog ICs around a bare **HR202** humidity sensing element:

- Because the **HR202** cannot be excited with DC (DC causes sensor polarization and permanent degradation), this circuit generates its own **~1 kHz AC excitation** using a 555 astable oscillator, attenuates and AC-couples it across the HR202 sensing divider, converts the humidity-dependent AC amplitude into a smooth DC voltage via a dual-diode rectifier, amplifies it with an **LM358N** op-amp stage, and visualizes relative humidity changes in real time on a **10-LED bar graph** driven by an **LM3914N**.

---

## 2. Analog Signal-Chain Architecture

```mermaid
flowchart LR
    PWR["12V DC Input (J1)"] --> REG["LM317T Regulator (U1)\n5.04 V Regulated Rail"]
    PWR --> AMP["LM358N Dual Op-Amp (U2)\n12V Powered"]
    REG --> OSC["NE555 / TLC555 Oscillator (U4)\n~986 Hz AC Square Wave"]
    OSC --> ATT["Attenuator & AC Coupling\nR10=15k, R11=10k, C6=100nF"]
    ATT --> SENS["HR202 Sensor (J2) +\nR13=470k Divider"]
    SENS --> RECT["AC-to-DC Converter\nC7=1uF, D11/D12 1N4148,\nC8=100nF, R14=1M"]
    RECT -->|"HOUT (DC)"| AMP
    AMP -->|"U2A: Av = 4x (LED_SIG)"| DRV["LM3914N Bar-Graph Driver (U3)\nMode: Bar | I_LED ~8.3 mA"]
    AMP -->|"U2B: RHI = 2.79V Buffer"| DRV
    CAL["RV1 (10k RLO CAL Trimmer)"] -->|"Dry Baseline"| DRV
    DRV --> LEDS["10x 5mm LED Bar Graph\n(D1–D10)"]
```

---

## 3. Stage-by-Stage Circuit Design & Equations

### Stage 1 — Dual Power Rails (`J1`, `U1` LM317T)
- **Input:** `12V DC` (`J1` screw terminal, decoupled by `C1 = 220 nF` and `C11 = 100 nF`). Powers the `LM358N` (`U2`) directly for wide output voltage headroom and feeds the `LM317T` linear regulator (`U1`).
- **Regulated 5V Rail:** Set by `R2 = 330 Ω` and `R1 = 1 kΩ`:
  $$V_{\text{out}} = 1.25\,\text{V} \left(1 + \frac{R_1}{R_2}\right) = 1.25 \left(1 + \frac{1000}{330}\right) \approx 5.04\,\text{V}$$
- **Minimum Load & Decoupling:** `R15 = 680 Ω` provides ~`7.4 mA` minimum load current to keep the `LM317T` in regulation, supported by `C2 = 10 µF`, `C12 = 10 µF`, `C9 = 1 µF`, and `C3, C10 = 100 nF`.

### Stage 2 — ~1 kHz AC Excitation Oscillator (`U4` NE555 / TLC555)
- Configured in astable mode on the regulated `5V` rail with `R8 = 10 kΩ`, `R9 = 68 kΩ`, `C4 = 10 nF`, and `C5 = 10 nF` (control-voltage bypass):
  $$f = \frac{1.44}{(R_8 + 2 R_9)\,C_4} = \frac{1.44}{(10\,\text{k}\Omega + 2 \times 68\,\text{k}\Omega)\times 10\,\text{nF}} \approx 986\,\text{Hz}$$
- **Duty Cycle:** $\frac{R_8 + R_9}{R_8 + 2 R_9} \approx 53.4\%$ (near-symmetric AC drive).
- **Attenuation & DC Blocking:** `R10 = 15 kΩ` and `R11 = 10 kΩ` scale the drive signal to `40%` (`~2 Vpp`), keeping the HR202 within its low-voltage AC operating limit, and `C6 = 100 nF` blocks any DC offset across the sensor.

### Stage 3 — HR202 Impedance Divider & AC-to-DC Converter (`J2`, `R13`, `C7`, `D11`, `D12`, `C8`, `R14`)
- **Humidity Sensing Divider:** The **HR202** (`J2`) is connected in series with `R13 = 470 kΩ` to `GND`. As ambient relative humidity rises, the HR202 impedance drops, increasing the AC amplitude at node `HR_B`.
- **Rectifier / Peak-to-DC Conversion:** `C7 = 1 µF` (non-polar), clamp diode `D12` (`1N4148` to `GND`), rectifier diode `D11` (`1N4148` to `HOUT`), smoothing capacitor `C8 = 100 nF`, and discharge resistor `R14 = 1 MΩ` ($\tau = R_{14} C_8 = 100\,\text{ms}$) convert the AC amplitude into a clean DC voltage `HOUT`.

### Stage 4 — Amplification & Reference Buffering (`U2` LM358N)
- **Op-Amp A (`U2A`, Non-Inverting Amplifier):** Amplifies `HOUT` using `R4 = 30 kΩ` and `R3 = 10 kΩ` to produce `LED_SIG`:
  $$A_v = 1 + \frac{R_4}{R_3} = 1 + \frac{30\,\text{k}\Omega}{10\,\text{k}\Omega} = 4\times$$
- **Op-Amp B (`U2B`, Reference Buffer):** Buffers the `R5 = 33 kΩ` / `R6 = 10 kΩ` divider from `12V` to provide a low-impedance upper reference `RHI` for the `LM3914N`:
  $$V_{\text{RHI}} = 12\,\text{V} \times \frac{10\,\text{k}\Omega}{33\,\text{k}\Omega + 10\,\text{k}\Omega} \approx 2.79\,\text{V}$$

### Stage 5 — 10-LED Bar-Graph Visualization & Baseline Calibration (`U3` LM3914N, `RV1`, `D1–D10`)
- **Bar-Graph Mode:** Pin 9 (`MODE`) is tied to `5V`, lighting LEDs `D10` → `D1` sequentially as humidity increases.
- **Constant LED Current:** `R7 = 1.5 kΩ` on pin 7 (`REF OUT`) with pin 8 (`REF ADJ`) grounded programs constant LED current $I_{\text{LED}} \approx 10 \times \frac{1.25\,\text{V}}{1.5\,\text{k}\Omega} \approx 8.3\,\text{mA}$ per LED without external LED resistors.
- **Dry-Baseline Calibration (`RV1`):** A `10 kΩ` multi-turn Bourns `3296W` trimmer sets `RLO` (pin 4) between `GND` and `RHI`, letting the user align the lowest LED threshold to ambient dry conditions.

---

## 4. Bill of Materials (BOM)

| Ref | Qty | Value / Part | Footprint / Package | Role |
| :--- | :-: | :--- | :--- | :--- |
| `U1` | 1 | **LM317T** | TO-220-3 | Adjustable linear regulator (`12V → 5.04V`) |
| `U2` | 1 | **LM358N** | DIP-8 | Dual op-amp (`4×` signal amplifier + `RHI` buffer) |
| `U3` | 1 | **LM3914N** | DIP-18 | 10-step linear analog LED bar-graph driver |
| `U4` | 1 | **NE555 / TLC555** | DIP-8 | ~986 Hz AC excitation oscillator |
| `J1` | 1 | **12V DC IN** | 2-pin 5.08 mm Terminal Block | Main DC power input |
| `J2` | 1 | **HR202 (2-pin)** | 2-pin 5.08 mm Terminal Block | Bare HR202 humidity sensing element |
| `RV1` | 1 | **10 kΩ Trimmer** (`RLO CAL`) | Bourns 3296W Vertical | Lower bar-graph calibration (`RLO`) |
| `D1–D10` | 10 | **5 mm LEDs** | LED D5.0 mm | 10-level humidity bar-graph display |
| `D11, D12` | 2 | **1N4148** | DO-35 | Fast switching diodes (AC-to-DC rectifier) |
| `R1, R3, R6, R8, R11` | 5 | **10 kΩ** | Axial 0207 | Feedback, dividers, oscillator timing |
| `R2` | 1 | **330 Ω** | Axial 0207 | LM317T reference resistor |
| `R4` | 1 | **30 kΩ** | Axial 0207 | LM358A gain feedback (`Av = 4×`) |
| `R5` | 1 | **33 kΩ** | Axial 0207 | `RHI` reference divider |
| `R7` | 1 | **1.5 kΩ** | Axial 0207 | LM3914N LED current programming (~8.3 mA) |
| `R9` | 1 | **68 kΩ** | Axial 0207 | 555 oscillator timing resistor |
| `R10` | 1 | **15 kΩ** | Axial 0207 | Oscillator attenuator |
| `R13` | 1 | **470 kΩ** | Axial 0207 | HR202 impedance divider load |
| `R14` | 1 | **1 MΩ** | Axial 0207 | Rectifier DC bleed resistor |
| `R15` | 1 | **680 Ω** | Axial 0207 | LM317T minimum-load resistor |
| `C1` | 1 | **220 nF** | Ceramic Disc | 12V input decoupling |
| `C2, C12` | 2 | **10 µF** | Electrolytic Radial | 5V rail bulk decoupling |
| `C3, C6, C8, C10, C11` | 5 | **100 nF** | Ceramic Disc | Decoupling, AC coupling, rectifier smoothing |
| `C4, C5` | 2 | **10 nF** | Ceramic Disc | 555 timing & control-voltage bypass |
| `C7, C9` | 2 | **1 µF** (non-polar) | Film / Rect 5 mm | Rectifier AC coupling (`C7`) & 5V decoupling (`C9`) |
| `H1–H4` | 4 | **M3 Mounting Holes** | 3.2 mm Drill | PCB enclosure mounting |

---

## 5. Repository Structure

```text
humidityMeasurementCircuit/
├── README.md                                  # Circuit design, math, signal-chain diagram & BOM
├── .gitignore                                 # Excludes KiCad/Proteus lock & backup files
├── pcb/
│   ├── HR202_humidity_beng317.kicad_pcb       # KiCad 10 2-layer PCB layout
│   ├── HR202_humidity_beng317.kicad_pro       # KiCad 10 project configuration
│   └── outputs/
│       ├── HR202_humidity_beng317.pdf           # Composite PCB plot
│       ├── HR202_humidity_beng317-B_Cu.pdf      # Bottom copper layer plot
│       └── HR202_humidity_beng317-Edge_Cuts.pdf # Board outline plot
└── simulation/
    └── beng317_project_scheme.pdsprj          # Proteus schematic & simulation file
```

---

## 6. Calibration & Operation

1. Apply **`12V DC`** to terminal block `J1` and confirm the regulated `5V` rail measures `~5.0 V`.
2. Connect the **HR202** humidity element to `J2`.
3. In dry ambient air, adjust **`RV1` (`10 kΩ RLO CAL`)** until the lowest LED (`D10`) just turns on (or stays just below threshold).
4. Expose the HR202 to increased humidity (e.g., warm breath or humid air): the AC amplitude at `HR_B` rises, `HOUT` and `LED_SIG` increase proportionally, and the 10-LED bar graph illuminates progressively from `D10` toward `D1` in real time.
