# Compatible Donor Wheels

## Overview

rp2040-ffb is designed to work with Logitech wheel bases that share the same dual-motor platform.

## Compatibility Chart

| Wheel | Sensor Type | Firmware | Cost (Used) | Availability |
|-------|-------------|----------|-------------|--------------|
| **G920** | MLX90363 hall | ✅ Out-of-box | $150-300 | High |
| **G923** | MLX90363 hall | ✅ Out-of-box | $200-350 | High |
| **G29** | Optical encoder | ⚠️ Needs modification | $100-200 | High |
| **G27** | Optical encoder | ⚠️ Needs modification | $100-200 | Medium |
| **G25** | Optical encoder | ⚠️ Needs modification | $100-200 | Medium |
| **DFGT** | Optical encoder | ⚠️ Needs modification | $80-150 | High |

## Recommended: G920/G923

**Best for:**
- First-time builders
- Want plug-and-play firmware
- Prefer absolute position sensing

**Pros:**
- Works with stock firmware
- No modifications needed
- MLX90363 hall sensor (no wear)
- Well documented

**Cons:**
- More expensive than older models
- G923 TrueForce feature not used

## Budget Option: DFGT (Driving Force GT)

**Best for:**
- Budget builds ($80-150 used)
- Comfortable with firmware modifications

**Pros:**
- Cheapest option available
- Same motors as expensive models
- Widely available (GT5 bundle)
- Easy to find used

**Cons:**
- Requires encoder firmware modification
- 2-pedal set only (no clutch)
- Less community documentation

## Mid-Range: G25/G27/G29

**Good balance for:**
- Already own one
- Want 3-pedal set
- Budget-conscious

**Pros:**
- 3-pedal set (clutch included)
- More buttons than DFGT
- Good availability used
- Same dual-motor platform

**Cons:**
- Requires encoder firmware modification
- More expensive than DFGT
- G29 pedals not as good as G27

## Where to Buy

### eBay
- Largest selection
- Best prices for used units
- International shipping
- Check seller ratings carefully

### Facebook Marketplace / Craigslist
- Local pickup (no shipping cost)
- Can test before buying
- Negotiate price in person
- Best for finding deals

### Amazon
- New units available
- Fast shipping with Prime
- Easy returns if DOA
- Higher prices than used market

## What to Check Before Buying (Used)

### ✅ Must Check

**Motors:**
- Should spin freely by hand
- No grinding or clicking noises
- Test force feedback if seller allows
- Both motors should work

**Pedals:**
- All potentiometers work smoothly
- No jitter or sudden jumps
- Springs intact and functional
- Connectors not damaged

**Physical Condition:**
- No broken plastic on base
- Mounting holes intact
- Gear teeth not stripped
- No obvious abuse/damage

### ⚠️ Don't Worry About

**These don't matter (you're replacing):**
- Original PCB/electronics (replacing with Picos)
- Broken USB connection (rewiring anyway)
- Missing buttons on rim (building custom rim)
- Broken wheel rim (not needed)
- Non-working LED panel (replacing)

**Minor issues OK:**
- Scratched plastic (cosmetic only)
- Missing shift paddles (building custom)
- Worn rubber grips (not using rim)

## Testing Tips

**If seller allows testing:**

1. **Plug in and check motors:**
   - Should initialize with centering
   - Feel for smooth resistance
   - No grinding or loud noises

2. **Test pedals:**
   - Open Windows Game Controller settings
   - Press each pedal fully
   - Should show 0-100% smoothly
   - No dead spots or jitter

3. **Check for damage:**
   - Spin wheel by hand (should be smooth)
   - Look inside for broken gears
   - Check for stripped threads

## Price Negotiation

**Leverage for lower price:**
- "I'm planning to modify it heavily"
- "Just need the motors and base"
- "Broken rim/buttons not a problem"
- "Buying for parts/project"

**Fair prices (2024):**
- DFGT: $60-100 (good deal), $80-150 (fair)
- G25/G27: $80-150 (good deal), $100-200 (fair)
- G29: $100-150 (good deal), $150-250 (fair)
- G920: $120-200 (good deal), $150-300 (fair)
- G923: $180-250 (good deal), $200-350 (fair)

## Shipping Considerations

**Wheels are heavy (~10-15 lbs):**
- Expect $30-50 shipping cost
- Factor into total price
- Local pickup saves money
- Check packaging quality

## Details

For detailed compatibility information:
- [[G25 G27 G29 DFGT Compatibility]] - Encoder modification guide
- [[Complete Build Guide]] - Assembly instructions
- [[FAQ]] - Common questions

---

*All models use the same dual-motor platform and mechanics!*
*Primary difference is angle sensor (hall vs. encoder)*
