# RTK GPS Correction: How It Works

How **RTK (Real-Time Kinematic)** positioning corrects GPS/GNSS errors and gets
from meter-level accuracy down to **about 1–2 cm**.

![RTK diagram](docs/rtk_diagram.svg)

> The high-resolution source is [`docs/rtk_diagram.svg`](docs/rtk_diagram.svg) (PNG: [`docs/rtk_diagram.png`](docs/rtk_diagram.png)).

---

## 1. Why plain GPS is only accurate to a few meters

A GPS receiver works out its distance to each satellite (the *pseudorange*)
from the signal's travel time, multiplied by the speed of light. With 4 or more
satellites it can solve for latitude, longitude, height and its own clock error.
Several error sources distort the timing:

| Error source | Typical size | What causes it |
|---|---|---|
| Ionosphere | 1–15 m | Free electrons (50–1000 km up) slow the signal |
| Troposphere | 0.5–3 m | Water vapour and air pressure (0–12 km) |
| Satellite clock | ~1–2 m | Atomic clock drift between uploads |
| Orbit / ephemeris | ~1–2 m | Broadcast orbit is slightly wrong |
| Multipath | 0.5–2 m | Reflections off buildings and the ground |
| Receiver noise | ~0.3 m | Electronics; coarse C/A code (1 chip ≈ 293 m) |

Together these give **standalone GPS about 2–5 m** of horizontal error.

## 2. The key idea behind correction

Two receivers close to each other see **almost the same errors**: the signals
pass through the same patch of ionosphere and troposphere, and they come from
the same satellites with the same clock and orbit errors.

So if one receiver is placed at a **precisely surveyed, known position** (the
**base station**), it can measure the error:

```
error = measured range − true range (known from base position + satellite orbit)
```

It then sends that information to the moving receiver (the **rover**), which
removes the same error from its own measurements.

```mermaid
flowchart LR
    S[("🛰️ GNSS satellites<br/>GPS · Galileo · BeiDou · GLONASS")]
    B["📍 Base station<br/>known position"]
    R["🚜 Rover<br/>unknown position"]
    S -- "code + carrier signals" --> B
    S -- "code + carrier signals" --> R
    B -- "RTCM 3.x corrections<br/>(UHF radio / LoRa / NTRIP over 4G)" --> R
    R --> P["✅ RTK FIXED<br/>~1–2 cm position"]
```

## 3. DGPS vs. RTK: code vs. carrier phase

* **DGPS** applies corrections to the **code** pseudorange, giving **about 0.5–1 m**.
* **RTK** also uses the **carrier phase**, the radio wave itself.
  * L1 carrier wavelength λ ≈ **19 cm** (L2 ≈ 24 cm, L5 ≈ 25 cm).
  * A receiver can measure the phase to about 1% of a cycle, which is **millimeter-level precision**.

The catch is that the receiver measures only the *fraction* of the current
cycle, not how many whole cycles lie between it and the satellite:

```
ρ = λ · (N + φ) + errors
      │    │   └── measured fractional phase
      │    └────── unknown integer number of cycles (the "ambiguity")
      └─────────── carrier wavelength
```

Solving for the integer **N** is the core of RTK.

## 4. Double differencing: how the errors cancel

The rover combines its own observations with the base's:

```
Single difference (between receivers):   Δφᵢ  = φᵢ(rover) − φᵢ(base)
  → removes satellite clock error, most orbit error,
    and (on short baselines) most ionosphere/troposphere delay

Double difference (between satellites):  ∇Δφ = Δφᵢ − Δφⱼ
  → also removes both receivers' clock errors
```

What remains is mainly **geometry + the integer ambiguity + small noise**.
The rover then uses an integer search (usually the **LAMBDA** method) to fix N.

## 5. RTK processing pipeline

```mermaid
sequenceDiagram
    participant Sat as 🛰️ Satellites
    participant Base as 📍 Base (known XYZ)
    participant Link as 📡 Radio / NTRIP
    participant Rover as 🚜 Rover

    Sat->>Base: Code + carrier phase (L1/L2/L5)
    Sat->>Rover: Code + carrier phase (same satellites, same epoch)
    Base->>Base: Compare measured vs. true ranges
    Base->>Link: RTCM 3.x messages (1005, 1074/1077, 1084, 1094, ...)
    Link->>Rover: Corrections (1–10 Hz, low latency)
    Rover->>Rover: Double-difference base + rover observations
    Rover->>Rover: Float solution (estimate N as real numbers) → ~20–50 cm
    Rover->>Rover: Integer ambiguity resolution (LAMBDA) + ratio test
    Rover-->>Rover: RTK FIXED → ~1 cm + 1 ppm × baseline
```

## 6. Solution states

```mermaid
stateDiagram-v2
    [*] --> Single: power on, no corrections
    Single --> DGPS: code corrections received
    DGPS --> Float: carrier phase used, N estimated as real numbers
    Float --> Fixed: integer N resolved and validated
    Fixed --> Float: cycle slip / satellites lost / corrections stale
    Float --> Single: correction link lost
```

| Mode | Horizontal accuracy | NMEA GGA quality |
|---|---|---|
| Standalone (Single) | 2–5 m | 1 |
| DGPS / SBAS | 0.5–1 m | 2 |
| RTK Float | 20–50 cm | 5 |
| **RTK Fixed** | **1–2 cm** | **4** |

## 7. Practical requirements and tips

* **Baseline length:** keep the rover within about 10–20 km of the base. Ionospheric and tropospheric errors decorrelate with distance; accuracy degrades by roughly **1 ppm**, which is 1 mm per km.
* **Dual- or multi-frequency receivers** (e.g. L1+L2 or L1+L5) fix much faster and more reliably than single-frequency ones.
* **Open sky view:** at least 5 satellites in common with the base. Trees, buildings and bridges cause cycle slips and multipath.
* **Low-latency link:** stale corrections (more than 1–2 s old) degrade the fix.
* **Correction sources:**
  * Your own base station, connected by radio or LoRa.
  * **NTRIP** casters over the Internet, such as CORS networks, RTK2go or commercial services.
  * **VRS / network RTK:** a network of bases builds a *virtual* base close to you.
* **Absolute vs. relative accuracy:** RTK is cm-accurate *relative to the base*. If the base's coordinates are off by 1 m, the whole solution is shifted by 1 m.

## 8. Related techniques

| Technique | Correction source | Accuracy | Convergence |
|---|---|---|---|
| SBAS (WAAS/EGNOS) | Geostationary satellites | ~1 m | instant |
| DGPS | Nearby base, code only | 0.5–1 m | instant |
| **RTK** | Nearby base, carrier phase | **1–2 cm** | seconds |
| PPP | Global precise orbits/clocks | 2–10 cm | 10–30 min |
| PPP-RTK | Regional atmospheric model + PPP | 2–5 cm | ~1 min |

## Repository layout

```
.
├── README.md              # This explanation (with Mermaid diagrams)
└── docs/
    ├── rtk_diagram.svg    # Main illustrated diagram (vector)
    └── rtk_diagram.png    # Rasterized version
```
