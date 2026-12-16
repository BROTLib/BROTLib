# Alt-az pointing coefficients at runtime, without an activation

Date: 2026-12-16. Status: **draft, not started.** No issue filed yet.
Repos: BROTLib (model FB, MQTT command), MONETcommon (persistence, apply rule, telemetry), MONETN/MONETS (pins only).
Trigger: MONET/N first light after the Dec 2026 instrument change (new flange, focuser, KL4040). The old model no longer
fits, and a refit would otherwise need a code change and an activation every time.

Legend: **[read]** seen in the code (`origin/develop` as of 2026-12-16), **[inferred]** follows from the code, not observed.

## 1. Problem

- [read] `FB_PointingModelForward` (BROTLib `POUs/Pointing`) keeps its 9 coefficients (`AOFF`, `BNP`, `AN_A`, `AE_A`, `NPAE`,
  `EOFF`, `AN_E`, `AE_E`, `TF`, degrees) as plain `VAR`, set only through `FB_init`.
- [read] MONETN and MONETS `MAIN` declare `fbPointing : FB_PointingModelForward(AOFF := ..., ...)` with hard-coded values and pass
  it by reference to `FB_MonetTelescopeControl` (MONETcommon). `FB_PointingModelInversion` holds a reference to the same
  instance, so forward and inverse always agree.
- [inferred] A new model = edit `MAIN`, build, activate (PLC restart, telescope down). Online change doesn't help: new `FB_init`
  values are not applied to existing instances.
- [inferred] An ADS write to `MAIN.fbPointing.<coeff>` works today, but is lost on the next PLC start, and nothing reports
  which values are active.
- [read] MONET/N has `AOFF = EOFF = 0`, so the zero points currently sit in the axis calibration positions.

## 2. Design

### BROTLib

- New `ST_AltAzPointingCoefficients`: the 9 LREALs, plus `sModelId : STRING(31)` (e.g. fit date) for the telemetry.
- `FB_PointingModelForward`:
  - `FB_init` stays as it is (API unchanged for MONETN/MONETS/tests), and also fills an internal `stDefault`.
  - `METHOD SetCoefficients(st : ST_AltAzPointingCoefficients) : BOOL`: refuses NaN/inf and any value outside
    `fCoefficientLimit` (default 2 deg, see Q2). Takes all 9 values or none.
  - `PROPERTY Coefficients : ST_AltAzPointingCoefficients` (get) and `ResetToDefault()`.
- `FB_Comm_MQTT_Influx`: new parameters in the `command` message, `pm_aoff=... pm_bnp=... ... pm_tf=... pm_id=...`.
  Staged like `track`/`slew` (buffer and consume). Applied only when all 9 numbers arrived in the same message, otherwise
  refused through `_Refuse` (visible on the log topic). Each number through `_ParseLREAL` with the range above.
  `pm_reset=1` goes back to the `FB_init` values. Goes to the telescope through a new `I_Telescope` method.

### MONETcommon (`FB_MonetTelescopeControl`)

- `VAR PERSISTENT stPointingStored : ST_AltAzPointingCoefficients; bPointingStored : BOOL;`
- First scan: if `bPointingStored`, `fbPointing.SetCoefficients(stPointingStored)`; if that is refused, log an error and keep
  the `FB_init` values.
- Apply rule (decided 2026-12-16, Tim): a new set is accepted only while not tracking or slewing, otherwise refused
  through `_Refuse`, not queued. Avoids a target step in the middle of a track, as in BROTLib #193.
- After a set: copy to `stPointingStored`, `bPointingStored := TRUE`, and write the persistent data at once with
  `FB_WritePersistentData`, the same pattern as HalfBROT `FB_FocusControl._WritePersistentPosition` (#8). Persistent
  data are otherwise only written on a clean TwinCAT shutdown.
- Telemetry: the 9 active coefficients, `sModelId`, and the source (`default` / `stored` / `mqtt`). pyobs can then put them in
  the FITS header, so every frame records which model it was taken with.

### MONETN / MONETS

- Only the pins. The `MAIN` values remain as the fallback. One last activation per site.

## 3. Risks

- `FB_WritePersistentData` writes the whole persistent area of the runtime, and the focus also uses it. Two writes at the same
  time may collide (ADS busy). Needs a shared write or a retry. [inferred, not checked]
- Persistent data are restored by name and type. Renaming the variable or changing the struct later loses the stored model
  (as HalfBROT #49). Settle the term set before the first release (Q3).
- A wrong but valid set sends the telescope to the wrong place. The range check only catches gross errors. Keep the
  previous set in the log line, so it can be resent.
- The PLC network is the only protection for the MQTT command. Same as all the other commands, so not a new hole.

## 4. Tests

- TcUnit (BROTLib): `SetCoefficients` refuses NaN, out of range, keeps the old set on refusal. Inversion round trip after a set.
  MQTT: incomplete set refused, complete set applied, `pm_reset`.
- TcUnit (MONETcommon): refused while tracking, restored from the persistent variable on the first scan, refused stored set
  falls back to the defaults.
- Telescope: set over MQTT, check the telemetry, PLC restart, values still there. Then a restart without a clean shutdown
  (only if Tim agrees). A slew to a known star before and after shows the model change takes effect.

## 5. Open questions

- Q1: decided, refuse while tracking or slewing (see 2).
- Q2: range per coefficient. Current MONET/N values go up to 0.42 deg (`BNP`), so 2 deg is a guess.
- Q3: are the 9 terms enough for the refit? The 2012 extended model had encoder eccentricity terms (AES/AEC/ZES/ZEC).
  Adding terms later changes the struct (see risks), so better decide now, even if the new terms start at 0.
- Q4: who sends the set: a small pyobs script, `mosquitto_pub`, or a pyobs module that also does the fit?
- Q5: does pyobs already get the raw axis positions (without the model) for the fit? Needed independent of this change.

## 6. Handover (for the agent working on this at MONET/N)

Context: written 2026-12-16 during the MONET/N visit (Dec 11 to 22), the night before first light with the new instrument.
Visit log: wiki page `/reports/monetn_2026-12`. Tim is on site and observes from 02:00 CST.

Decided:

- Coefficients become settable at runtime over MQTT and persistent. No more `MAIN` edit and activation per model.
- Refused while tracking or slewing, not queued (Q1).

Interim, until this is released: pointing zero point only through the elevation/azimuth offsets. Frames for the fit
are collected with the old model loaded. An ADS write to `MAIN.fbPointing.<coeff>` works for a quick test, but is
lost on every PLC start.

Before writing code, settle with Tim: Q3 (term set, it fixes the persistent struct), Q2 (ranges), Q4 (sender), Q5 (raw
axis positions in pyobs/FITS for the fit). Q5 matters for the fit even without this change.

Order of work:

1. BROTLib: struct, `SetCoefficients`/`Coefficients`/`ResetToDefault`, MQTT `pm_*` parameters, `I_Telescope` method,
   TcUnit tests. Minor release.
2. MONETcommon: persistence, first-scan restore, apply rule, telemetry, TcUnit tests. Minor release. Note: the MONETcommon
   test project hit a memory area limit of about 95.7 MB in Dec 2026 (see its README), so new suites may need dynamic rigs.
3. MONETN: pins only. Activate only with the telescope parked and Tim's OK, never during a night.
4. Telescope test (section 4) on MONET/N. MONET/S only after that.

Check first: `FB_WritePersistentData` is also used by the HalfBROT focus. Find out whether two writes can run at the same
time before choosing how MONETcommon writes.

Workflow (Tim's rules): propose before changing files, wait for an explicit go-ahead, show the diff and test results after,
commit or push only when Tim asks. No Claude attribution in commits or PRs. The HalfBROT and MONETcommon release workflows
have no "already on develop" guard, so release PRs may have to be opened by hand.
