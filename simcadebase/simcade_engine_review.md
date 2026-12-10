# Simcade — Engine Physics Review & Improvement Plan

**Scope:** combustion engine, forced induction and engine/drivetrain interface.  
**Source:** `simcade_addons.zip`, November 20, 2026 snapshot.  
**Status:** static source review; proposed changes are not implemented or tested.

## 1. Design constraints

Simcade runs inside StarfallEx on Source/VPhysics. Preserve the existing hybrid solver, configurable vehicles and compatibility with current engine specifications. The reported CPU usage is approximately 2,000–4,000 µs depending on server conditions; the reported network allowance is approximately 5 kB/s (burst versus sustained rate not independently verified). Avoid extra network messages, per-substep allocations, expensive iterative models and unnecessary traces. Prefer scalar state, cached coefficients and precomputed curves.

## 2. Existing architecture — retain

- `simcade_engine.txt:54–226`, `SimcadeEngine.synthesizeSpec`: generated or custom torque curves, nine compatibility samples and 33 generated runtime samples; custom curves also evaluate horsepower maxima between samples. Torque is stored in kN·m internally. Mechanical horsepower conversion `HP = Nm * RPM / 7127` is correct.
- `simcade_vehicle_physics.txt:832–851`: engine angular velocity is integrated from net torque and rotational inertia (`dEng = (self:torque() + E.tload) / c[127]`). Retain this physical foundation and audit unit conversions before changing it.
- `simcade_engine.txt:201–205`: configurable flywheel inertia and engine braking with displacement/cylinder-count heuristics. These are useful defaults, not measured engine properties.
- `simcade_engine.txt:232–298`: ignition and timed cranking state machine.
- `simcade_engine.txt:304–336`: persistent turbo shaft-speed proxy, spool inertia, pressure ratio and wastegate target.
- `simcade_engine.txt:342–365`: Roots, twin-screw and centrifugal supercharger pressure profiles.
- `simcade_core.txt:1052–1077`: induction states updated before physics; boost ratios converted to engine torque multipliers.
- `simcade_vehicle_physics.txt:985–1001,1094–1112,1148 onward`: RPM bounds, limiter hysteresis, mechanical over-rev allowance, torque production and clutch/converter coupling.

This is a dynamic torque-map engine, appropriate for a driving simulator. Individual combustion cycles are not necessary to achieve convincing vehicle dynamics.

## 3. Priority improvements

### P1 — Make turbo spool load-dependent

**Location:** `SimcadeEngine.stepTurbo`, lines 304–336.

Current turbine drive is based on engine RPM above `Turbo_StartRPM` and existing boost. Throttle changes drag but does not directly reduce exhaust drive. At high RPM, a closed-throttle engine can therefore sustain or build boost depending on calibration.

Suggested minimal change (illustrative Lua, not a drop-in patch):

```lua
local load = math.clamp(throttle or 0, 0, 1)
local exhaustLoad = coastFlow + (1 - coastFlow) * load ^ loadExponent
local flow = math.max(0, engineRPM - startRPM) * boost / maxFlow
flow = flow * exhaustLoad
```

Use a small configurable coast-flow fraction; calibrate against existing full-throttle spool behavior. Later, use estimated combustion load rather than pedal position if available. Keep shaft speed as persistent state and distinguish compressor pressure from manifold pressure if a manifold model is added. Consider allowing zero shaft speed rather than the current minimum of 1.

**Acceptance:** full-load boost builds progressively; lifting at high RPM reduces boost; shifts retain plausible residual spool; no instability across server tick rates.

### P1 — Separate reference pressure from tuning constants

**Locations:** `simcade_engine.txt:313,353`, `simcade_core.txt:1063–1066`, `simcade_vehicle_config.txt:514,530`.

Current reference pressure is 18.4 PSI. Standard sea-level atmospheric pressure is approximately 14.696 PSI. The configuration describes this as reference pressure, so it may be an intentional tuning constant rather than literal atmosphere.

If switching to physical atmospheric pressure, migrate existing torque gains or preserve a legacy mode. At 12 PSI boost, the ideal pressure ratio changes from 1.652 to 1.817; this is not a harmless constant change. Keep pressure units and gauge/absolute conventions explicit. `Turbo_MaxRPM = 9000` is best treated as a calibrated spool proxy unless all related coefficients are rescaled; do not simply replace it with 150,000 RPM.

### P1 — Improve partial-throttle torque and engine losses

**Location:** `Chassis:torque()`, lines 1094–1112.

Current effective throttle `T = E.mult * E.T` (zero at limiter) scales positive torque; engine braking is proportional to `1 - T`. Negative torque also receives gear-dependent scaling (0.65 in gear 1, 0.90 otherwise, outside limiter).

A cheap first improvement is an optional nonlinear throttle-to-load mapping, e.g. a configurable exponent or small RPM/load lookup table. Preserve existing full-throttle dyno curves and shift torque cuts. For a deeper model, distinguish combustion torque, friction and pumping losses. A possible formulation is:

```text
T_net = load * (T_WOT + loss_WOT) - friction - pumping - accessory_loss
```

Here `T_WOT` is measured net full-load torque; adding back the calibrated full-load losses prevents double-counting. Do not apply a new pumping-loss model on top of the old brake curve without recalibration. Keep gear-dependent braking corrections until their purpose in the hybrid solver is understood.

**Acceptance:** WOT torque remains unchanged for legacy vehicles; progressive pedal response; plausible coastdown and engine braking in each gear.

### P2 — Refine supercharger parasitic losses (already implemented approximately)

**Location:** `simcade_core.txt:1070–1075`, `simcade_vehicle_config.txt:534`.

The existing `Supercharger_DriveLoss` (default 0.08) reduces the supercharger torque multiplier according to boost fraction. This is already a parasitic-loss approximation; the earlier review's claim that no loss existed was incorrect.

Optional refinement: represent compressor drive as a separate crankshaft torque loss dependent on shaft speed, pressure ratio and estimated airflow. Account for bypass operation and residual mechanical drag. A more physical compressor-power approximation is `P = massFlow * cp * inletTemp * (PR^((gamma-1)/gamma)-1) / efficiency`, with `T = P / omega` guarded at low speed. A calibrated scalar approximation is preferable if airflow is not modeled. Remove or disable the old multiplier loss when using the new model to avoid double-counting.

### P2 — Dynamic idle and optional stalling

**Location:** `Chassis:postEngine()`, lines 985–1001.

The running engine is clamped to at least idle RPM. This guarantees stability but can inject angular momentum when load would otherwise stall the engine. Introduce a bounded idle torque controller (proportional first, integral only if needed), then allow RPM to fall below idle in an opt-in physical-idle mode. Add stall hysteresis and coordinate with the ignition state machine, clutch, torque converter and automatic clutch logic. Preserve legacy anti-stall behavior by default until tested. The existing `Chassis:stalled()` helper is not itself proof of combustion shutdown.

### P2 — Validate generated peak horsepower

**Location:** `SimcadeEngine.synthesizeSpec`, lines 54–200.

The generated curve targets torque at `peakPowerRPM`, but the target torque is clamped and the upper powerband can retain enough torque that power peaks later. Report actual sampled peak horsepower/RPM and warn when requested torque and power targets conflict. Reuse the existing piecewise-linear segment maximum calculation for the generated runtime curve. Optionally constrain generated torque to the requested power envelope, without changing custom dyno curves. Perform this at configuration time, not each physics step.

### P3 — Optional intake manifold state

Maintain one manifold absolute-pressure scalar, approaching a throttle- and compressor-dependent target with a timestep-aware filter (`alpha = 1 - exp(-dt / tau)`). Use pressure ratio and calibrated volumetric efficiency to estimate charge/load. Separate pre-throttle compressor boost from post-throttle manifold pressure, particularly on lift-off. Avoid applying both the old throttle/boost multiplier and a new charge multiplier to the same torque. This is a larger calibration change; implement only after the simpler load-dependent spool model is validated.

### P3 — Starter and limiter refinement

The current starter is a timed state machine; limiter uses torque cut, hysteresis and an RPM ceiling. These are acceptable for the target platform. Optional starter torque, combustion catch threshold and softer limiter behavior can improve transitions. Preserve manual mechanical over-rev behavior and existing audio/ignition interfaces. Avoid removing hard bounds without checking numerical stability.

## 4. Implementation order and budget

| Change | Priority | Expected incremental cost (not measured) |
|---|---|---|
| Turbo exhaust-load factor | P1 | A few scalar operations per outer update |
| Reference pressure migration | P1 | Configuration only |
| Partial-throttle mapping | P1 | Small lookup or scalar operation per torque evaluation |
| Generated curve peak validation | P2 | Configuration only |
| Supercharger loss refinement | P2 | Small scalar model per outer update |
| Idle controller and stall behavior | P2 | Small state update; integration risk |
| Manifold pressure | P3 | One persistent scalar; calibration risk |
| Starter/limiter refinement | P3 | Small state update; integration risk |

Cache configuration-derived values outside hot loops where practical. `Chassis:torque()` is called from several solver paths; keep it side-effect-free and update persistent states only once per intended timestep. Do not add network fields unless existing telemetry cannot serve the feature. Preserve current public configuration names and internal kN·m/rad/s conventions.

## 5. Validation checklist

- [ ] Record baseline CPU average, peak and solver substeps on representative servers before changes.
- [ ] Compare generated/custom WOT torque and horsepower curves before/after.
- [ ] Test unloaded RPM rise/fall, idle under clutch load, engine braking and manual over-rev.
- [ ] Test turbo spool at equal RPM under full, partial and closed throttle; test lift-off and shifts.
- [ ] Test all three supercharger types, bypass/closed throttle, and twin-charged configurations.
- [ ] Compare acceleration and coastdown against a known vehicle with measured data where possible.
- [ ] Repeat at different server physics rates; verify stable behavior and no increased network traffic.
- [ ] Verify ignition, audio, HUD, Wire outputs and existing configurations remain compatible.

## 6. Non-goals

Do not add per-cylinder combustion, detailed gas dynamics, compressor maps requiring unavailable calibration data, or thermal simulation merely for complexity. A calibrated averaged torque model with consistent inertia, load response and drivetrain coupling is the appropriate target. Thermal effects can be considered later if they serve a specific gameplay requirement.

**Review limitation:** findings are based on the supplied snapshot, not the live VS Code workspace. Proposed CPU costs are estimates and all changes require in-game validation. No source files were modified.
