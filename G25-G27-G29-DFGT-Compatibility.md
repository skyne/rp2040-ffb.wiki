# G25/G27/G29/DFGT Compatibility

**How to use older Logitech wheels with rp2040-ffb**

This guide explains how to adapt the firmware for G25, G27, G29, and DFGT wheels that use optical encoders instead of the MLX90363 hall sensor.

---

## Overview

### Why These Wheels Need Modifications

| Wheel | Angle Sensor | Compatibility Status |
|-------|-------------|---------------------|
| **G920/G923** | MLX90363 hall sensor (SPI) | ✅ Works out-of-box |
| **G25/G27/G29/DFGT** | Optical rotary encoder (quadrature) | ⚠️ Requires firmware modification |

**Main difference:** These older wheels use an incremental optical encoder instead of an absolute hall sensor.

---

## What's the Same

✅ **Everything else is identical:**
- Dual motors (same models)
- Motor drivers (BTS7960) - same wiring
- Gearbox (~18:1 ratio)
- Pedals - same DE-9 pinout (3.3V)
- Rim MCU - no changes needed
- Power supply - same requirements
- FFB algorithms - same code
- USB HID - same descriptor
- Settings system - same EEPROM

**You're only changing the angle sensing method!**

---

## Firmware Changes Needed

### 1. Angle Sensing (Main Change)

**Current (G920/G923):**
```cpp
// MLX90363 hall sensor over SPI
#include "mlx90363.h"

void setup() {
    Mlx90363::init();  // Initialize hall sensor
}

float getAngle() {
    return Mlx90363::readAngle();  // Returns 0-360°
}
```

**For G25/G27/G29/DFGT:**
```cpp
// Optical rotary encoder (quadrature A/B)
volatile int32_t encoderCount = 0;

void encoderISR_A() {
    // Quadrature decoding
    if (digitalRead(ENCODER_A) == digitalRead(ENCODER_B)) {
        encoderCount++;
    } else {
        encoderCount--;
    }
}

void setup() {
    pinMode(ENCODER_A, INPUT_PULLUP);  // GP16
    pinMode(ENCODER_B, INPUT_PULLUP);  // GP17
    attachInterrupt(digitalPinToInterrupt(ENCODER_A), encoderISR_A, CHANGE);
}

float getAngle() {
    // Convert encoder counts to angle
    // G25/G27/G29/DFGT: ~2048 pulses per revolution (measure yours!)
    const float PULSES_PER_REV = 2048.0f;
    float wheelAngle = (encoderCount / PULSES_PER_REV) * 360.0f;
    return wheelAngle;
}
```

### 2. Pin Assignments

**Change in `firmware-base/src/config.h`:**

```cpp
// Before (G920/G923):
#define HALL_MISO_PIN   GP16
#define HALL_CS_PIN     GP17
#define HALL_SCLK_PIN   GP18
#define HALL_MOSI_PIN   GP19

// After (G25/G27/G29/DFGT):
#define ENCODER_A_PIN   GP16
#define ENCODER_B_PIN   GP17
// GP18, GP19 now freed up for other uses
```

### 3. Homing Procedure

Since encoders are incremental (not absolute), you need homing on startup.

**Option A: Index Magnet (Recommended)**

Keep the index hall sensor (A3144 on GP20):

```cpp
void homeWheel() {
    Serial.println("Homing wheel...");
    Serial.println("Slowly rotate wheel until index detected");
    
    // Wait for index magnet
    while (digitalRead(INDEX_HALL_PIN) == HIGH) {
        delay(10);
    }
    
    // Zero encoder at index position
    encoderCount = 0;
    Serial.println("Homed! Encoder zeroed.");
}

void setup() {
    // ... encoder setup ...
    pinMode(INDEX_HALL_PIN, INPUT_PULLUP);
    homeWheel();
}
```

**Option B: Manual Homing**

User centers wheel manually:

```cpp
void setup() {
    // ... encoder setup ...
    Serial.println("Center the wheel and press any key");
    while (!Serial.available()) {
        delay(100);
    }
    encoderCount = 0;
    Serial.println("Zeroed!");
}
```

### 4. Calibration Changes

Gear ratio calibration works the same:

```cpp
// Still measures encoder counts per wheel rotation
// Just uses encoder pulses instead of hall angle changes
void calibrateGearRatio() {
    int32_t startCount = encoderCount;
    
    Serial.println("Rotate wheel 360°");
    waitForUserRotation();
    
    int32_t endCount = encoderCount;
    int32_t pulsesPerRev = abs(endCount - startCount);
    
    // Calculate gear ratio from pulses
    float gearRatio = pulsesPerRev / PULSES_PER_REV;
    Serial.printf("Gear ratio: %.2f\n", gearRatio);
}
```

---

## Encoder Specifications

### Typical Values (Verify Yours!)

| Wheel | Estimated PPR | Notes |
|-------|--------------|-------|
| **DFGT** | ~2048 | Most common, but verify |
| **G25** | ~2048 | Similar to G27 |
| **G27** | ~2048 | Well documented |
| **G29** | ~2048 | Same as G27 |

**PPR = Pulses Per Revolution** (quadrature mode)

### How to Measure Your Encoder

```cpp
void measureEncoder() {
    encoderCount = 0;
    Serial.println("Rotate wheel exactly 1 full turn (360°)");
    Serial.println("Press any key when done");
    
    while (!Serial.available()) {
        delay(100);
    }
    
    int32_t pulses = abs(encoderCount);
    Serial.printf("Pulses per revolution: %d\n", pulses);
    Serial.printf("Resolution: %.2f degrees per pulse\n", 360.0f / pulses);
}
```

### Wiring

```
Encoder Board → Pico Base
─────────────────────────
Channel A → GP16 (with INPUT_PULLUP)
Channel B → GP17 (with INPUT_PULLUP)
VCC       → 3V3 or 5V (check your encoder)
GND       → GND
```

Most Logitech encoders are open-collector outputs:
- Pull high with internal INPUT_PULLUP
- Or add external 4.7kΩ resistors to 3V3

---

## Performance Comparison

| Aspect | MLX90363 (G920/G923) | Encoder (G25/G27/G29/DFGT) |
|--------|---------------------|---------------------------|
| **Resolution** | 0.09° (14-bit) | 0.18-0.7° (depends on PPR) |
| **Absolute position** | Yes (survives power cycle) | No (needs homing on startup) |
| **Drift** | None | Can drift if pulses missed |
| **Latency** | ~1ms (SPI reads) | ~100µs (interrupt-based) |
| **Wiring** | SPI (4 wires) | 2 GPIOs + pullups |
| **Code complexity** | Simple SPI reads | Interrupt handling |
| **Initialization** | Instant | Needs homing (~5-10 seconds) |
| **Cost to add** | $15-20 (if buying sensor) | $0 (already in wheel) |

**Verdict:** Both work well for sim racing. MLX90363 is slightly better (absolute position), but encoder is free and adequate.

---

## Implementation Difficulty

**Estimated effort:**
- Code changes: **2-3 hours** (if experienced with interrupts)
- Testing: **1-2 hours**
- Calibration: Same as G920/G923

**Skill level:**
- Moderate (requires understanding interrupts and quadrature encoding)
- Need to read encoder datasheet
- Debug timing issues if pulses missed
- Handle interrupt priority carefully

**Debugging tips:**
- Print encoder count regularly to verify it's counting
- Test both rotation directions
- Check for missed pulses (rapid rotation)
- Verify interrupt is firing (toggle debug LED)

---

## Advantages of Each Platform

### Use G920/G923 (MLX90363) if:
- ✅ Starting from scratch (no wheel yet)
- ✅ Want out-of-box firmware (no modifications)
- ✅ Prefer absolute position (no homing needed)
- ✅ Want most tested platform (primary development target)
- ✅ Don't mind spending $150-300 used

### Use G25/G27/G29/DFGT (Encoder) if:
- ✅ You already own one
- ✅ Comfortable modifying firmware (2-3 hours work)
- ✅ Want to save $15-20 (no MLX90363 purchase)
- ✅ Don't mind homing on power-on (5-10 seconds)
- ✅ Want cheapest option (DFGT: $80-150)
- ✅ Enjoy learning about quadrature encoding

---

## Community Contributions Wanted!

### If You Build with G25/G27/G29/DFGT:

**Please share:**
- Your exact encoder PPR measurement
- Pin wiring diagram (photos help!)
- Modified firmware code (GitHub PR)
- Build photos showing encoder location
- Any gotchas or tips you discovered

**Help others by documenting:**
- Which model you used (G25/G27/G29/DFGT)
- Encoder part number (if visible)
- Homing method that worked best
- Any timing issues or solutions

### Potential Firmware Addition

**What we need:**
```cpp
// Compile-time option in config.h
#define USE_ENCODER      // For G25/G27/G29/DFGT
// #define USE_MLX90363  // For G920/G923

// Or auto-detect at runtime:
if (encoderDetected()) {
    useEncoder();
} else {
    useMlx90363();
}
```

**Want to contribute?** See [[Contributing Guidelines]]

---

## Troubleshooting

### Encoder Count Not Changing

**Check:**
- Pullup resistors enabled (INPUT_PULLUP)
- Encoder VCC connected (3.3V or 5V)
- GND connected
- A/B channels not swapped
- Wheel actually rotating (encoder physically working)

**Test:**
```cpp
void loop() {
    Serial.printf("Count: %d\n", encoderCount);
    delay(100);
}
// Rotate wheel, count should change
```

### Wrong Direction

If encoder counts backward when rotating forward:

```cpp
// Swap the comparison:
void encoderISR_A() {
    if (digitalRead(ENCODER_A) != digitalRead(ENCODER_B)) {  // Changed == to !=
        encoderCount++;
    } else {
        encoderCount--;
    }
}
```

### Missed Pulses (Drift)

If encoder loses counts during fast rotation:

**Causes:**
- Interrupt latency too high
- Other interrupts blocking encoder ISR
- Polling in ISR (should be fast!)

**Solutions:**
- Increase interrupt priority
- Make ISR faster (no Serial.print!)
- Use hardware quadrature decoder if available
- Limit wheel rotation speed (not practical!)

### Homing Fails

**Index magnet not detected:**
- Magnet too far from sensor (>5mm)
- Sensor not powered (check 3.3V)
- Wrong pin (check INDEX_HALL_PIN)
- Sensor wiring backward (swap)

---

## Example: Complete Encoder Code

```cpp
// firmware-base/src/encoder.cpp
#include "encoder.h"
#include "config.h"

volatile int32_t Encoder::count_ = 0;
bool Encoder::homed_ = false;

void Encoder::init() {
    pinMode(ENCODER_A_PIN, INPUT_PULLUP);
    pinMode(ENCODER_B_PIN, INPUT_PULLUP);
    pinMode(INDEX_HALL_PIN, INPUT_PULLUP);
    
    attachInterrupt(digitalPinToInterrupt(ENCODER_A_PIN), isrA, CHANGE);
    
    Serial.println("Encoder initialized");
}

void IRAM_ATTR Encoder::isrA() {
    // Quadrature decoding
    if (digitalRead(ENCODER_A_PIN) == digitalRead(ENCODER_B_PIN)) {
        count_++;
    } else {
        count_--;
    }
}

void Encoder::home() {
    Serial.println("Homing: Rotate wheel slowly until index detected");
    
    // Wait for index magnet
    uint32_t startMs = millis();
    while (digitalRead(INDEX_HALL_PIN) == HIGH) {
        if (millis() - startMs > 30000) {  // 30 second timeout
            Serial.println("ERROR: Homing timeout!");
            return;
        }
        delay(10);
    }
    
    // Zero at index position
    count_ = 0;
    homed_ = true;
    Serial.println("Homed successfully!");
}

float Encoder::getAngle() {
    if (!homed_) return 0.0f;
    
    const float PULSES_PER_REV = 2048.0f;  // Measure yours!
    return (count_ / PULSES_PER_REV) * 360.0f;
}

int32_t Encoder::getCount() {
    return count_;
}

void Encoder::reset() {
    count_ = 0;
}
```

---

## Related Pages

- [[Complete Build Guide]] - Assembly instructions
- [[FAQ]] - Common questions
- [[Compatible Donor Wheels]] - Which wheel to buy
- [[Firmware Development Guide]] - Code structure

---

## Summary

**G25/G27/G29/DFGT are fully compatible** with firmware modifications:
- Change angle sensing from SPI hall to quadrature encoder
- Add homing procedure (index magnet or manual)
- Measure encoder PPR for your specific unit
- Everything else remains identical

**Total effort:** 2-3 hours of firmware work for experienced developers

**Savings:** $15-20 (no MLX90363) + potentially cheaper donor wheel

---

*Community contributions and testing reports are greatly appreciated!*
*Please share your encoder PPR measurements and build experiences.*

*Last updated: 2024-09-12*
