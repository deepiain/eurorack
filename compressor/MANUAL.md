# Clouds Stereo Compressor — User Manual

Firmware replacement for the Mutable Instruments Clouds (STM32F405).
Turns the module into a 4-model stereo compressor/limiter with CV control,
external sidechain, and autopump.

---

## Power-up

On power-up, all four LEDs run a green → orange → red chase sequence for
three seconds. The compressor starts in bypass (IN button unlit). Press **IN**
to engage.

---

## Panel Layout

```
┌─────────────────────────────────────────┐
│  [INPUT]  [THRESH]  [RATIO]             │  Knobs row 1
│  [ATTACK] [RELEASE] [FILTER] [OUTPUT]   │  Knobs row 2
│                                         │
│  ● ● ● ●   LEDs (L-in, R-in, L-GR, R-GR)│
│                                         │
│  [IN]  [SC]  [SHIFT]   Buttons          │
│  ○ Freeze LED                           │
│                                         │
│  IN-L  IN-R  SC1  SC2                   │  Jacks
│  OUT-L OUT-R                            │
│  CV-BYP CV-ATK CV-REL                  │
│  VCA-L  VCA-R                           │
└─────────────────────────────────────────┘
```

---

## Controls

### Knobs

| Knob | Label | Range | Notes |
|------|-------|-------|-------|
| 1 | Input | −12 to +12 dB | Pre-compressor gain. Unity at centre. |
| 2 | Threshold | −40 to 0 dBFS | Signal level above which compression begins. |
| 3 | Ratio | 1:1 to ∞:1 | Compression slope. Quadratic taper — most useful range is in the first half. |
| 4 | Attack | 0.1 ms to 300 ms | How quickly the compressor grabs. Exponential taper. |
| 5 | Release | 10 ms to 3 s | How quickly gain returns after signal drops. Exponential taper. |
| 6 | Filter | 20 Hz to 500 Hz | Sidechain high-pass filter. Removes low-frequency content from the detector — useful to prevent bass from pumping. |
| 7 | Output | −20 to +20 dB | Make-up gain. Unity at centre. |

> **Note:** Attack and Release knob ranges are overridden per model — see
> the model descriptions below for actual times.

### Buttons

| Button | Press | Shift + Press |
|--------|-------|---------------|
| **IN** | Toggle compressor in/out | — |
| **SC** | Toggle stereo link | Cycle through models |
| **SHIFT** | Hold for secondary functions | — |

**SHIFT held** activates a model-specific alternate mode (see Models section).
With SC2 unpatched, tapping SHIFT also enters tap-tempo for autopump.

### Freeze LED

Lit continuously when the compressor is **engaged**. Off = bypass (audio
passes through at unity).

---

## LEDs

Four bicolour (red/green) LEDs, fixed assignment:

| LED | Channel | What it shows |
|-----|---------|---------------|
| 1 | Left | Input level (post Input knob) |
| 2 | Right | Input level (post Input knob) |
| 3 | Left | Gain reduction |
| 4 | Right | Gain reduction |

**Input level colour:**

| Colour | Level | Meaning |
|--------|-------|---------|
| Green | < 0 dBFS (approx) | Nominal |
| Yellow | Moderate | Approaching clip |
| Red | Hot | Clipping |

**Gain reduction colour:**

| Colour | GR | Meaning |
|--------|----|---------|
| Off | < ~1 dB | No compression |
| Green | Light | Moderate compression |
| Red | Heavy | Significant compression |

When the compressor is **bypassed**, all metering LEDs are off.

**Model change indicator:** When you cycle models, all four LEDs flash red.
Count the flashes to identify the model: 1 = SSL Bus, 2 = 1176, 3 = Opto,
4 = Distressor.

---

## Compressor Models

Cycle through models with **SHIFT + SC**. The current model is preserved
across power cycles (via default parameters at boot — see Power-up Defaults).

---

### 1 — SSL Bus

Inspired by the compressor on the SSL 4000G master bus.

**Character:** Smooth, musical, works on almost anything. Program-dependent
release means the compressor automatically speeds up its release during
sustained heavy gain reduction, preventing the classic "stuck down" problem.

**Detection:** RMS
**Attack:** 0.1 ms to 300 ms
**Release:** 10 ms to 3 s (automatically shortened when GR > 3 dB)

**SHIFT held — Soft Knee:** Toggles a 6 dB soft knee around the threshold.
With soft knee on, compression begins gently 3 dB below the threshold and
reaches full ratio 3 dB above. Recommended for mastering and bus use.

**Tips:**
- Set threshold until the GR LEDs just start flickering green during loud
  passages. 2–4 dB of GR is a good starting point.
- Slower attack (9–12 o'clock) lets transients through before compression
  grabs — preserves punch.
- Try ratio 4:1–8:1 for transparent glue, higher for obvious effect.

---

### 2 — 1176

Inspired by the Urei 1176 FET compressor.

**Character:** Fast and punchy. Classic FET sound with aggressive transient
control. The discrete ratio steps are characteristic of the original hardware.

**Detection:** Peak
**Attack:** 0.02 ms to 800 ms (20 μs to 800 μs — much faster than other models)
**Release:** 50 ms to 1.1 s

**Ratio steps** (set by the Ratio knob position):

| Knob range | Ratio |
|------------|-------|
| 0 – 25% | 4:1 |
| 25 – 50% | 8:1 |
| 50 – 75% | 12:1 |
| 75 – 100% | 20:1 |

**SHIFT held — All-Buttons Mode:** Forces ratio to ∞:1 regardless of the
Ratio knob. This recreates the infamous "British mode" of the original 1176,
where all ratio buttons were pressed simultaneously — an aggressive, coloured
limiting sound with fast attack and complex release behaviour.

**Tips:**
- Very fast attack with moderate ratio (4:1–8:1) for drum buses.
- All-buttons mode for aggressive parallel compression — blend with dry signal
  externally.
- Peak detection means it responds faster to transients than RMS-based models.
  Set attack conservatively if the GR LEDs are slamming constantly.

---

### 3 — Opto (LA-2A / LA-3A)

Two optical compressor voicings selectable via SHIFT.

---

#### Default — LA-2A

Inspired by the Teletronix LA-2A electro-optical compressor.

**Character:** Slow, smooth, very musical. The photocell simulation means the
release time is program-dependent: the cell "warms up" during sustained
compression and takes longer to release — a naturally musical behaviour that
works well on vocals, bass, and acoustic instruments.

**Detection:** RMS
**Attack:** 10 ms to 50 ms (slow by design — part of the LA-2A character)
**Release:** Dual time constant — blends from fast (~40 ms – 400 ms) to slow
(~500 ms – 5 s) as compression continues. The longer the compressor is active,
the slower the release.

---

#### SHIFT held — LA-3A Mode

Inspired by the Teletronix LA-3A, the solid-state sibling of the LA-2A.

**Character:** Faster and more consistent than the LA-2A. Single fixed
time constant — more predictable behaviour, works better on material with
large dynamic variations.

**Detection:** RMS (4 dB soft knee — slightly tighter than LA-2A's 5 dB)
**Attack:** 1.5 ms to ~23 ms
**Release:** 80 ms to 1.2 s (single time constant, no program-dependence)

---

**Tips (both Opto modes):**
- Ratio knob still controls compression slope, even though the originals had
  only a single "Peak Reduction" control. Keep ratio low (20–40%) for
  transparent optical compression, higher for more obvious effect.
- Use LA-2A on vocals, bass, acoustic guitar — anything where you want the
  compressor to "breathe."
- Use LA-3A when you need predictable gain control — room microphones,
  synth pads, anything with long sustained material.

---

### 4 — Distressor

Inspired by the Empirical Labs Distressor.

**Character:** Versatile modern compressor with variable harmonic saturation.
Compression and saturation interact — the harder the compressor works, the
more harmonic colour is added to the signal.

**Detection:** RMS, tight 2 dB knee
**Attack:** 0.1 ms to 300 ms
**Release:** 10 ms to 3 s

**Harmonic saturation** is always active and scales automatically with gain
reduction. No compression = no saturation. Heavy compression = audible colour.
The saturation state has a ~5 ms attack and ~200 ms release, so it builds up
naturally under sustained compression and fades on release.

**Default — Dist 2:** Asymmetric half-wave shaper. Positive peaks are driven
and soft-clipped; the negative half passes clean. Generates predominantly
**even harmonics** (2nd, 4th) — warm, tube-like.

**SHIFT held — Dist 3:** Symmetric soft saturation via tanh waveshaping.
Both halves are processed equally, generating predominantly **odd harmonics**
(3rd, 5th) — brighter, more aggressive edge.

**Tips:**
- Set a low threshold and moderate ratio (6:1–10:1) for heavy use of the
  saturation. Watch the GR LEDs — red = maximum colour.
- Light compression with Dist 2 adds subtle warmth without obvious limiting.
- Dist 3 with a fast attack and high ratio approaches a hard-clip limiter
  with harmonic edge — useful on drum buses.
- The harmonic effect is post-VCA, so it tracks the output level after all
  gain reduction is applied.

---

## Stereo Link

Press **SC** (without SHIFT) to toggle stereo link.

- **Linked (default):** Both channels share the same detector signal —
  whichever is louder drives gain reduction on both. Ensures stereo image
  is not affected by gain difference between channels.
- **Unlinked:** Each channel is compressed independently based on its own
  level. Can cause the stereo image to shift under hard compression — useful
  as a creative effect or for dual-mono processing.

There is no LED indication for link state. Link state is not stored across
power cycles (resets to linked on boot).

---

## CV Control

| Jack | Function |
|------|----------|
| CV Bypass | Gate input. Signal > 0.5 V disengages the compressor immediately. |
| CV Attack | Adds to the Attack knob (additive, up to +50% of full range). |
| CV Release | Adds to the Release knob (additive, up to +50% of full range). |
| VCA L | Post-compressor VCA, Left channel. 0 V = silence, 5 V = unity. |
| VCA R | Post-compressor VCA, Right channel. 0 V = silence, 5 V = unity. |

> **VCA jacks:** The stock Clouds hardware cannot independently detect whether
> the VCA jacks are patched, so they default to unity (fully open) when
> nothing is connected.

---

## Sidechain Jack Logic

| SC1 | SC2 | Mode |
|-----|-----|------|
| Empty | Empty | **Internal** — compressor keys from the main audio input |
| Patched | Empty | **External Mono** — SC1 feeds the detector on both channels equally |
| Empty | Patched | **Autopump / Clock** — SC2 clock drives a synthetic transient envelope |
| Patched | Patched | **Dual Mono** — SC1 keys Left channel, SC2 keys Right independently |

The sidechain HPF (Filter knob) is applied to the detector signal in all
modes. Use it to roll off low frequencies so bass content does not
disproportionately trigger the compressor.

> **Hardware note:** The Clouds codec has a single stereo input pair.
> Sidechain jacks are normalled to the main inputs on the PCB, so patching
> SC1 replaces the main left input signal for that channel. True parallel
> sidechain requires external mixing.

---

## Autopump / Clock Mode

Patch a gate or trigger signal into **SC2** with SC1 empty.

The trigger drives a synthetic transient envelope into the compressor's
detector. Each trigger fires the envelope to 0 dBFS, which then decays at
the rate set by the Release knob. The result is a sidechained pumping effect
without requiring a separate audio kick drum source.

**Controls in autopump mode:**

| Control | Effect |
|---------|--------|
| Threshold | Pump depth — lower threshold = more gain reduction = deeper duck |
| Ratio | Pump slope — higher ratio = more abrupt duck |
| Attack | How sharply the pump hits on the trigger |
| Release | Pump decay time — the main character control |
| Filter | HPF on the pump envelope — roll off low frequency pumping |

---

## Tap Tempo

With **SC2 unpatched**, tap the **SHIFT** button in time to set the autopump
clock period.

- The module averages the last 4 taps.
- Tapping resets after a 2-second gap between taps.
- Range: 0.1 s to 4 s (15 BPM to 600 BPM).

Tap tempo only takes effect when SC2 is unpatched and the module is in
autopump mode. Patching SC2 overrides tap tempo with the external clock.

---

## Signal Path

```
Audio In (L/R)
  │
  ▼
Input Gain ──────────────────────────────────────────┐
  │                                                   │
  ├──→ Sidechain HPF → Detector (RMS or Peak)         │
  │         ↑                                         │
  │    SC1/SC2 jacks / clock envelope                 │
  │         │                                         │
  │         ▼                                         │
  │    Gain Computer (model-specific)                 │
  │         │ (gain reduction in dB)                  │
  │         ▼                                         │
  └──→ VCA (gain reduction applied) ◄─────────────────┘
          │
          ▼
     [Distressor only: harmonic waveshaping]
          │
          ▼
     Output/Make-up Gain
          │
          ▼
     Post VCA (VCA L/R CV jacks)
          │
          ▼
     Audio Out (L/R)
```

---

## Building

### Requirements

- `arm-none-eabi-gcc` (version 9 or later)
- This repository cloned to a local directory

### Compile

```bash
cd eurorack
make -f compressor/makefile
```

Output files are written to `build/compressor/`:

```
clouds_compressor.bin   ← flash this file
clouds_compressor.hex   ← alternative format
clouds_compressor.map   ← symbol map for debugging
```

---

## Flashing

The original Clouds bootloader is preserved. The firmware flashes at
`0x08008000`, leaving the bootloader at `0x08000000` intact.

### Via DFU bootloader (no programmer required)

1. Hold the Clouds button while applying power → module enters DFU mode
2. Flash:

```bash
dfu-util -a 0 -s 0x08008000:leave -D build/compressor/clouds_compressor.bin
```

### Via ST-Link

```bash
st-flash write build/compressor/clouds_compressor.bin 0x08008000
```

### Restoring original Clouds firmware

Flash the original `clouds.bin` at `0x08008000` the same way. The bootloader
is untouched throughout.

---

## Power-up Defaults

| Parameter | Default | Notes |
|-----------|---------|-------|
| Compressor | **OFF** | Press IN to engage |
| Model | SSL Bus | |
| Stereo link | Linked | |
| Soft knee | Off | (SSL model — toggle with SHIFT) |
| Threshold | −20 dBFS | Knob centre |
| Ratio | ~3.7:1 | Knob at 30% |
| Attack | ~23 ms | Knob at 30% |
| Release | ~310 ms | Knob at 40% |
| Input gain | 0 dB | Knob centre |
| Output gain | 0 dB | Knob centre |
| SC HPF | 20 Hz | Knob fully left (off) |

---

## Reference: Model Comparison

| | SSL Bus | 1176 | Opto LA-2A | Opto LA-3A | Distressor |
|--|---------|------|-----------|-----------|------------|
| Detection | RMS | Peak | RMS | RMS | RMS |
| Attack range | 0.1–300 ms | 0.02–0.8 ms | 10–50 ms | 1.5–23 ms | 0.1–300 ms |
| Release range | 10 ms–3 s | 50 ms–1.1 s | 40 ms–5 s* | 80 ms–1.2 s | 10 ms–3 s |
| Knee | Hard / 6 dB soft | Hard | 5 dB soft | 4 dB soft | 2 dB tight |
| Ratio steps | Continuous | 4, 8, 12, 20:1 | Continuous | Continuous | Continuous |
| Program-dependent | Release | — | Release | — | — |
| Harmonic colour | — | — | — | — | 2nd or 3rd |
| SHIFT mode | Soft knee | All-buttons ∞:1 | → LA-3A | → LA-2A | Dist 3 |

*LA-2A release blends between fast and slow time constants as compression
continues — can reach several seconds under sustained heavy compression.

---

## File Structure

```
compressor/
├── MANUAL.md               This document
├── README.md               Quick reference
├── compressor_engine.h     DSP — parameters, state, engine class
├── compressor_engine.cc    DSP — all 4 compressor models
├── ui.h                    UI — buttons, LEDs, tap tempo, CV scaling
├── clouds_compressor.cc    Main entry point — hardware wiring
└── makefile                Build system
```
