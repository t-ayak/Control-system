# PID Controller Parameters: Detailed Effects & Explanations

## Overview

A PID controller output is:

```
C(t) = Kp·e(t) + Ki·∫e(t)dt + Kd·de(t)/dt
```

Where `e(t) = SP - PV` = Set Point minus Process Value (the error).

Each gain term (Kp, Ki, Kd) addresses a different aspect of the error:
- **Kp** → reacts to the *current* error
- **Ki** → reacts to the *accumulated past* error
- **Kd** → reacts to the *rate of change* of error (predicts future)

---

## Quick Reference Table

| Parameter | Rise Time | Overshoot | Settling Time | Steady-State Error |
|-----------|-----------|-----------|---------------|--------------------|
| Kp ↑ | Decrease | Increase | Small change | Decrease (not gone) |
| Ki ↑ | Decrease | Increase | Increase | **Eliminated** |
| Kd ↑ | Small change | Decrease | Decrease | No change |

> Note: These are general guidelines for 2nd-order systems. Results may differ for 1st-order systems.

---

## Kp — Proportional Gain

### What it does
Kp multiplies the current error directly:
```
output_P = Kp × e(t)
```
A larger Kp means a stronger correction force for the same error.

### Effects on system response

**Rise time decreases:**
Higher Kp pushes the system harder toward the target, so it gets there faster.

**Overshoot increases:**
The system is pushed so hard that it overshoots the target before it can slow down. Think of pressing a car accelerator too hard — you overshoot your desired speed.

**Steady-state error decreases but never disappears:**
This is the key limitation of P-only control. As error shrinks, correction force also shrinks:
```
correction force = Kp × (small error) = small force
```
Eventually this small force balances against friction/resistance in the system, and motion stops — even though a small error remains. This leftover error is called **steady-state error**.

**When to increase Kp:**
- Rise time is too slow
- Steady-state error is too large (as a first step)

**When to decrease Kp:**
- Overshoot is too large
- System is oscillating or unstable

---

## Ki — Integral Gain

### What it does
Ki integrates (accumulates) the error over time:
```
output_I = Ki × ∫e(t)dt
```
Even a small persistent error keeps building up in the integrator, creating a growing correction force.

### Effects on system response

**Steady-state error is fully eliminated:**
Unlike Kp, the integral term doesn't weaken as error shrinks. As long as any error exists, the integral keeps growing and pushing. The system won't stop until error = 0.

**Rise time decreases:**
The accumulated correction adds extra push on top of Kp, helping the system reach the target faster.

**Overshoot increases:**
The integrator "doesn't know when to stop." By the time the system reaches the target, the integrator has built up a large value that keeps pushing — causing overshoot. This is called **integrator windup**.

**Settling time increases:**
After overshoot, the integrator needs time to "unwind" (discharge) before the system can stabilize. This back-and-forth leads to oscillation and longer settling time.

**When to add/increase Ki:**
- Steady-state error needs to be eliminated
- Use the minimum necessary value

**When to decrease Ki:**
- Too much oscillation
- Settling time is too long

---

## Kd — Derivative Gain

### What it does
Kd reacts to the rate of change of error:
```
output_D = Kd × de(t)/dt
```
It applies a braking force when error is changing rapidly.

### Effects on system response

**Overshoot decreases:**
Just before the system overshoots, the error is rapidly changing toward zero (and about to go negative). Kd detects this fast change and applies a braking force — slowing the system down before it overshoots.

**Settling time decreases:**
By reducing overshoot, the system doesn't need as many oscillation cycles to settle.

**Rise time: small change:**
During the initial rise, error is decreasing — which is the *desired* direction. Kd doesn't fight this strongly, so rise time is mostly unaffected.

**Steady-state error: no change:**
When the system has settled, de/dt = 0 (no change in error), so Kd contributes nothing. It can't correct static errors.

**When to add/increase Kd:**
- Overshoot is too large
- System is oscillating

**When to decrease Kd:**
- Too large Kd can make the system unstable or oscillatory (amplifies noise)

---

## Special Case: 1st-Order Systems

For a 1st-order system like `G(s) = 2/(2s+3)`:
- The system naturally has **no overshoot** without a controller
- Adding Kd can actually **introduce or increase overshoot** (opposite of the general rule)
- This is because Kd adds poles/zeros that change the system order

**Practical implication:** For 1st-order systems, PI control (Kp + Ki only) is often sufficient. Adding Kd may not help and can make things worse.

---

## PID Design Strategy (Step-by-Step)

```
1. Start with Ki=0, Kd=0 — tune Kp first
   → Adjust until rise time is acceptable
   → Accept some steady-state error for now

2. Add Kd to reduce overshoot
   → Increase Kd until overshoot is within spec
   → Check that rise time hasn't suffered too much

3. Add Ki to eliminate steady-state error
   → Use minimum Ki needed
   → Re-check overshoot and settling time

4. Fine-tune all three until all specs are met
```

---

## Reading stepinfo() Output

```matlab
stepinfo(T)
```

| Field | Meaning | Target |
|-------|---------|--------|
| `RiseTime` | Time to first reach target value | As small as possible |
| `SettlingTime` | Time to stay within ±2% of target | As small as possible |
| `Overshoot` | % above target at peak | Usually < 10% |
| `SteadyStateValue` | Final value | Should equal 1.0 (= target) |
| `Peak` | Maximum amplitude reached | Close to 1.0 |

---

## Common Problems & Fixes

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Too slow (large rise time) | Kp too low | Increase Kp |
| Too much overshoot | Kp too high, or Kd too low | Decrease Kp or increase Kd |
| Steady-state error remains | No Ki, or Ki too low | Add/increase Ki |
| Oscillates forever | Ki too high, or Kd too low | Decrease Ki or increase Kd |
| Unstable (diverges) | Gains too high overall | Reduce all gains |
