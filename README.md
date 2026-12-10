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

## 4. GNSS frequencies: L1, L2 (and L5)

GPS satellites transmit on several radio frequencies (bands) at once. Each band
carries different signals:

| Band | Frequency | Wavelength λ | Signals | Notes |
|---|---|---|---|---|
| **L1** | 1575.42 MHz | 19.0 cm | C/A (civil, since 1978), L1C (modern civil), P(Y) (military) | Used by every GPS receiver |
| **L2** | 1227.60 MHz | 24.4 cm | P(Y) (encrypted, military), **L2C** (civil, since 2005) | The classic second band for survey and RTK |
| **L5** | 1176.45 MHz | 25.5 cm | L5 (civil, safety-of-life) | Newer satellites only; used in phones and aviation |

Other constellations have matching bands: Galileo **E1** / E5a / E5b / E6,
BeiDou **B1** / B2a / B3, and GLONASS **G1** / G2. A "multi-band" receiver
usually means an L1-type band plus an L2- and/or L5-type band.

### Why a second frequency matters for RTK

1. **It removes the ionosphere.** The ionospheric delay depends on frequency
   (it scales with 1/f²), so L1 and L2 are delayed by *different* amounts.
   Measuring both lets the receiver calculate the delay and remove it:

   ```
   delay ∝ TEC / f²

   ionosphere-free range:  P_IF = (f1²·P1 − f2²·P2) / (f1² − f2²)
   ```

   With L1 only, the receiver has to rely on the base station seeing the
   same ionosphere. That works only on short baselines (under about 10 km).

2. **It fixes the integer ambiguity much faster.** Combining L1 and L2 gives
   a "wide-lane" signal with a long virtual wavelength:

   ```
   λ_WL = c / (f1 − f2) ≈ 86 cm     (vs. 19 cm for L1 alone)
   ```

   With 86 cm cycles, the receiver can pick the correct whole-cycle count N
   much more easily. Dual-band RTK typically reaches **FIXED in a few seconds**
   and re-fixes quickly after losing satellites (e.g. under a bridge). L1-only
   RTK can take **minutes** and loses the fix more easily.

3. **More measurements make it more robust.** Twice as many observations
   help to detect cycle slips and reduce multipath effects.

| | L1-only RTK | L1 + L2 (multi-band) RTK |
|---|---|---|
| Time to first fix | 1–10+ min | ~5–30 s |
| Usable baseline | < ~10 km | up to ~20–40 km |
| Fix reliability | Lower; drops in trees or near buildings | Higher; re-fixes quickly |
| Cost | Low | Higher |

### Why some antennas can only receive L1

Many GNSS antennas, especially cheap ones and those in phones, drones and
hobby modules, receive only L1. There are several reasons:

1. **The antenna is tuned to one frequency.** Most GNSS antennas are *patch
   antennas*. A patch is a resonant element whose size is set by the
   wavelength (about λ/2 inside the ceramic). It works well only within a
   narrow band around the frequency it is cut for. L2 is about 350 MHz below
   L1, which is far outside an L1 patch's bandwidth. To cover both, the antenna
   needs **two stacked patches**, a **helix**, or a wideband design. These are
   larger, heavier and more expensive.

2. **Filters block the other bands.** An active antenna contains a low-noise
   amplifier (LNA) and SAW filters that pass only a narrow band around
   1575 MHz. This keeps out strong nearby signals such as LTE and other
   cellular bands. An L1-only filter rejects L2 even if the patch could pick
   it up.

3. **The receiver chip must support it too.** The antenna is only half of the
   system. Many common receiver chips (e.g. u-blox NEO-6/M8 and many older or
   low-cost modules) have only an L1 radio front-end. A multi-band antenna on
   an L1-only receiver gains nothing, and the reverse also gives no L2.

4. **History: L2 was not open to civilians.** Until 2005, L2 carried only the
   **encrypted military P(Y) code**. Civilian survey receivers could track it
   only with complex "semi-codeless" techniques, so mass-market products stayed
   on L1. The open **L2C** signal is still being rolled out to newer
   satellites.

5. **Cost, size and power.** For navigation in phones, watches, cars and
   hobby drones, L1 at 2–5 m accuracy is good enough. The extra band would add
   cost, size and battery drain for no visible benefit.

> **Phones use L1 + L5, not L2.** Modern smartphones add **L5/E5a** as their
> second band instead of L2. L5 has a stronger signal, a protected aviation
> band, and the same frequency on GPS, Galileo and BeiDou.

### Practical checklist

* For RTK, use **a multi-band receiver *and* a multi-band antenna**, for example
  a u-blox ZED-F9P with an L1/L2 survey or helical antenna.
* Read the antenna datasheet: it should list **"L1/L2"** or **"L1/L2/L5"**,
  and preferably also E1/E5b, B1/B2 and G1/G2 for multiple constellations.
* Use a ground plane under patch antennas (about 10 cm metal disk or more).
  This improves phase-center stability and reduces multipath.
* The base and the rover should track the **same bands**. Otherwise the extra
  band on one side cannot be used in double differencing.

## 5. Double differencing: how the errors cancel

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

## 6. RTK processing pipeline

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

## 7. Solution states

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

## 8. Practical requirements and tips

* **Baseline length:** keep the rover within about 10–20 km of the base. Ionospheric and tropospheric errors decorrelate with distance; accuracy degrades by roughly **1 ppm**, which is 1 mm per km.
* **Dual- or multi-frequency receivers** (e.g. L1+L2 or L1+L5) fix much faster and more reliably than single-frequency ones.
* **Open sky view:** at least 5 satellites in common with the base. Trees, buildings and bridges cause cycle slips and multipath.
* **Low-latency link:** stale corrections (more than 1–2 s old) degrade the fix.
* **Correction sources:**
  * Your own base station, connected by radio or LoRa.
  * **NTRIP** casters over the Internet, such as CORS networks, RTK2go or commercial services.
  * **VRS / network RTK:** a network of bases builds a *virtual* base close to you.
* **Absolute vs. relative accuracy:** RTK is cm-accurate *relative to the base*. If the base's coordinates are off by 1 m, the whole solution is shifted by 1 m.

## 9. Related techniques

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
