# Pointing model interfaces, and coefficients at runtime without an activation

Date: 2026-12-16, rewritten the same day around interfaces (first version: `d40c31b`). Status: **accepted, not started.**
No issue filed yet.
Repos: BROTLib (interfaces, models, MQTT command, persistent writer), HalfBROT (focus uses the shared writer), MONETcommon
(apply rule, persistence, telemetry), MONETN/MONETS (pins and a small `MAIN` edit),
pybrotlib and BROTgui or a pyobs module (sending a set).
Trigger: MONET/N first light after the Dec 2026 instrument change (new flange, focuser, KL4040). The old model no longer
fits, and a refit would otherwise need a code change and an activation every time.

Legend: **[read]** seen in the code (`origin/develop` of each repo as of 2026-12-16), **[inferred]** follows from the code,
not observed.

## 1. Problem

Changing the model needs an activation:

- [read] `FB_PointingModelForward` (BROTLib `POUs/Pointing`) keeps its 9 coefficients (`AOFF`, `BNP`, `AN_A`, `AE_A`, `NPAE`,
  `EOFF`, `AN_E`, `AE_E`, `TF`, degrees) as plain `VAR`, set only through `FB_init`, from hard-coded values in `MAIN`.
- [inferred] A new model = edit `MAIN`, build, activate (PLC restart, telescope down). Online change doesn't help: new
  `FB_init` values are not applied to existing instances.
- [inferred] An ADS write to `MAIN.fbPointing.<coeff>` works today, but is lost on the next PLC start, and nothing reports
  which values are active.

The model is telescope dependent, at three levels:

| | Differs in | Today [read] |
|---|---|---|
| MONET/N, MONET/S | values | same 9-term alt-az model, coefficients in each `MAIN` |
| a later refit | terms | e.g. the encoder eccentricity terms of the 2012 model (AES/AEC/ZES/ZEC): not in the block |
| IAG50cm (HA/Dec) | formulas, terms, inputs | 12 terms, also needs the latitude, gives velocities; own blocks in IAG50cm, and `FB_EqPointing` in BROTLib with two sets (`E_RefractionMode` OLD/NEW) |

[read] `FB_MonetTelescopeControl` takes `REFERENCE TO FB_PointingModelForward` and `REFERENCE TO FB_PointingModelInversion`,
so a MONET telescope cannot have another model without changing the library.

### What was wrong in the first version

- Coefficient names in the MQTT handler (`pm_aoff` ...) and a 9-field struct: alt-az terms in code shared with IAG50cm.
- "All 9 numbers in the same message" cannot work. [read] `_DispatchPass` takes at most 8 fields per message
  (`MAX_FIELDS`) and refuses the rest. The payload buffer is `STRING(255)`: the 9 coefficients with all digits from `MAIN`
  need 233 characters for MONET/N and 268 for MONET/S, without the id.
- The example had spaces between the fields. [read] Fields are separated by commas, text after a space is refused
  (BROTLib#79).
- A new method on `I_Telescope` would have to be implemented by every telescope, also those without a settable model.
- "Previous set in the log line": 9 coefficients do not fit the 255 character log line either.

## 2. Design

Rule: **only the model knows its terms and formulas.** MQTT, storage and telemetry handle names and values. The telescope
decides when a change is allowed.

```
MQTT  pm_<term>=..  ->  FB_Comm_MQTT_Influx   collects a set, does not know the names
                              | I_PointingSetup
                        FB_MonetTelescopeControl   when: apply rule, storage, telemetry
                              | I_AltAzPointingModel
                        FB_PointingModelForward    what: terms, limits, formulas
```

### 2.1 Types and interfaces (BROTLib)

```
TYPE ST_PointingTerm : STRUCT
    sName   : STRING(15);
    fValue  : LREAL;            // degrees
END_STRUCT

TYPE ST_PointingTermSet : STRUCT
    sModelType  : STRING(15);   // filled by the model ('ALTAZ9'); '' = not checked (a set from MQTT)
    sModelId    : STRING(31);   // free text of the sender, e.g. the fit date
    nTerms      : UINT;
    aTerms      : ARRAY[1..32] OF ST_PointingTerm;
END_STRUCT
```

One struct for the command, the storage and the telemetry. 32 entries because the array size must not change later (it is
persistent, see 4), and the two sets of the equatorial model are already 24 terms.

```
INTERFACE I_PointingModel                       // any mount
    PROPERTY TermSet : ST_PointingTermSet       // get: the active set
    METHOD ApplyTerms : E_PointingReject        // all terms or none; keeps the old set on a refusal
        VAR_IN_OUT CONSTANT stSet : ST_PointingTermSet;
        VAR_OUTPUT sTerm : STRING(15);          // the term that caused the refusal
    METHOD ResetToDefault                       // back to the FB_init values

INTERFACE I_AltAzPointingModel EXTENDS I_PointingModel
    METHOD Forward                              // sky -> offset to add
        VAR_INPUT  fAzimuth, fElevation : LREAL;
        VAR_OUTPUT fAzimuthOffset, fElevationOffset : LREAL;
    METHOD Inverse                              // axis -> offset to subtract, same signature

INTERFACE I_PointingSetup                       // what a client may ask the telescope for
    METHOD ApplyPointing : E_PointingReject     // (stSet, sTerm) as above, plus the state of the telescope
    METHOD ResetPointing : E_PointingReject
```

`E_PointingReject`: `none`, `unknown_term`, `missing_term`, `duplicate_term`, `out_of_range`, `wrong_model`, `busy`.

There is no `I_RaDecPointingModel` yet: the equatorial path has other inputs and outputs (latitude, refraction, velocities)
and nobody needs to swap it. `FB_EqPointing` can implement the common `I_PointingModel` later (step 7), without a change
to MQTT or the storage format.

### 2.2 Models (BROTLib)

- New `FB_BaseAltAzPointingModel` (`ABSTRACT`, implements `I_AltAzPointingModel`):
  - The term table: name, value, default, limit per term. `_DefineTerm(nIndex, sName, fDefault, fLimit)` is called by the
    derived `FB_init`. Values are read by index constant, no pointers (they would not survive an online change that
    moves the instance).
  - `ApplyTerms`: every term of the model exactly once, no unknown name, finite, `ABS(value) <= fLimit` (2 deg for the seven small terms, 10 deg for the zero points `AOFF` and `EOFF`). Checks
    everything first, then writes.
  - `Inverse`: the iteration of `FB_PointingModelInversion` over `THIS^.Forward`. It is not specific to a model.
  - Contract: a term with the value 0 has no effect. Needed for the restore rule in 2.4.
- `FB_PointingModelForward` extends it: the 9 terms and the existing formulas in `Forward`. `FB_init` keeps its parameters,
  and the body calls `Forward`, so `MAIN`, the tests and the rigs compile unchanged. Results must stay bit-identical.
- `FB_PointingModelInversion` stays as it is for one release, then goes.

A telescope with its own model derives from the base, defines its terms in `FB_init` and implements `Forward`. `MAIN`
declares that block instead. Nothing else changes.

### 2.3 MQTT (BROTLib `FB_Comm_MQTT`, `FB_Comm_MQTT_Influx`)

- New optional input `PointingSetup : I_PointingSetup`, as `Cabinet`. Not assigned (IAG50cm today): `pm_*` is refused with
  "no such device".
- Commands, over one or more messages, names exactly as in the telemetry (case sensitive):

  ```
  command pm_AOFF=0.0,pm_BNP=0.417995810,pm_AN_A=-0.000539924,pm_AE_A=0.001094370,pm_NPAE=0.354091596
  command pm_EOFF=0.0,pm_AN_E=-0.001538794,pm_AE_E=0.002838492,pm_TF=0.075393983,pm_id=2026-12-17a
  command pm_apply=1
  command pm_reset=1
  ```

- `pm_<term>` and `pm_id` only fill a `ST_PointingTermSet`. A repeated name overwrites. `pm_id`, `pm_apply` and `pm_reset`
  are therefore reserved names. Numbers go through `_ParseLREAL` (+-10 deg, garbage only); the real limit is in the model.
- A rejected number clears the collected set, so the following `pm_apply` is refused as incomplete.
- `pm_apply=1` hands the set over and always clears it. It belongs to the verb pass of `_DispatchPass` (with `track`/`slew`),
  so it runs after the terms of the same message. A set not applied within 60 s of its last term is dropped, so that old
  leftovers cannot complete a later, partial set.
- A message that fills the whole 255 character buffer may be cut in the middle of a number: no `pm_*` field of it is
  accepted, and the collected set is cleared.
- Refusals go through `_Refuse` with reason and term. `pm_apply` and `pm_reset` join `F_MqttVerbIsMotion`, so they are
  refused with the cabinet switch on Local, as the offsets are.
- [read] Commands use QoS 1, so `pm_apply` can arrive twice. The second one finds an empty set and is refused as incomplete:
  one extra WARNING line, no effect.

### 2.4 Telescope (MONETcommon `FB_MonetTelescopeControl`)

- Input `ipPointing : I_AltAzPointingModel` replaces `fbPointing` and `fbPointingInverse`. The three call sites
  (`_ComputeTargets` twice, `_SlewTelescope` once) use `Forward`/`Inverse`. Not assigned: software error on the first
  scan. Moving without a model would be up to 0.4 deg off on MONET/N and nobody would see why.
- Implements `I_PointingSetup`. Apply rule (decided 2026-12-16, Tim): refused with `busy`, not queued, while tracking or
  slewing, which avoids a target step in the middle of a track (BROTLib #193). Proposed condition, from the existing
  `_CommandState`: refused if any of `bMoveActive` (goto, slew, track, gohome, abort stop), `bParkPending`, `bPowering`,
  `bStop` is set. Same rule for `pm_reset`.
- After an accepted change, clear the elevation and azimuth offsets. They corrected the old model, and [read] a `track` to
  the same target keeps them, so they would be applied on top of the new one.
  Decided 2026-12-16 (Tim).
- Storage:
  - `VAR PERSISTENT stPointingStored : ST_PointingTermSet; bPointingStored : BOOL;`, next to the existing counters.
  - An accepted set is copied there and written to disk at once through the shared writer (2.5). Persistent data are
    otherwise only written on a clean TwinCAT shutdown.
  - If the write fails, the new set stays active, and the writer logs the failure and tries again.
  - `pm_reset` sets `bPointingStored := FALSE` and writes too, otherwise the old set would be back after a restart.
- Restore, once, on the first scan, also when the PLC starts with the switch on Local (`SuspendAutomatic` runs then, not
  the body):
  - `sModelType` differs, or a stored term is unknown to the model: keep the `FB_init` values, log an error.
  - A term of the model is missing in the stored set (the model got a new term): the value is **0, not the `FB_init`
    value**, and a warning is logged. The stored set was fitted without that term; a value from another fit must not be
    mixed in.
- **A stored set wins over `MAIN`.** After the first `pm_apply`, editing the values in `MAIN` and activating has no effect
  until `pm_reset=1`. The telemetry shows it (source), and it has to be in the README and as a comment in `MAIN`.
- Telemetry: every active term as `POINTING.MODEL.<term>`, plus `POINTING.MODEL.TYPE`, `.ID` and `.SOURCE`
  (`default`/`stored`/`mqtt`). Sent in `_PublishStaticTelemetry` (at start and every 30 s) and right after a change.
  pyobs can put them in the FITS header, so every frame records its model.
- Log: one line with the old and new id, and one line per changed term (`BNP 0.41799 -> 0.39210`), so the old set can be
  sent again.

### 2.5 Shared persistent writer (BROTLib, HalfBROT)

Decided 2026-12-16 (Tim): one writer per PLC runtime, used by the focus and the telescope. `FB_WritePersistentData` always
writes the whole persistent area, so one write serves everybody, and two can no longer overlap.

```
INTERFACE I_PersistentWriter
    METHOD Request : UDINT                      // ask for a write, returns a ticket
    METHOD IsSaved : BOOL                       // TRUE: a write that started after this request has succeeded
        VAR_INPUT nTicket : UDINT;
```

- `FB_PersistentWriter` (BROTLib) is the state machine of HalfBROT `FB_FocusControl._WritePersistentPosition`, moved: ADS
  timeout 30 s, watchdog 40 s, retry 10 min after a failure, log lines for a failed and a slow write, and the ADS port
  (851) as an input.
- A request during a running write gets another write afterwards, since that data may already have been copied. Any number
  of waiting requests become one write.
- A new request after a failure is tried at once and does not wait for the retry time.
- One instance in `MAIN`, called every cycle, also with the switch on Local. The focus and the telescope get it as
  `ipPersistentWriter`. Not assigned: an error is logged at the start, because nothing would be saved. A global instance in
  BROTLib would save the wiring, but could not be replaced by a stub in the tests.
- The focus keeps its own rules for **when** it asks: position changed, at rest, at most once a minute (HalfBROT #8). Only the
  writing moves out, with `nPersistentAdsPort` (no `MAIN` sets it today [read]).
- A write asked for by the telescope can now run while the focus moves. [inferred] Harmless: the stored focus position only
  changes while the focus is locked, so the file gets the last position at rest, the same as without that write.

### 2.6 MONETN / MONETS

Pins and `MAIN`: pass `ipPointing := fbPointing`, remove `fbPointingInverse`, wire `PointingSetup := TelescopeControl` on
`fbComm`, declare and call the `FB_PersistentWriter` and pass it to `FocusControl` and `TelescopeControl`. The coefficients in
`MAIN` stay as the default. One last activation per site.

## 3. What does not change

- The formulas and values: with the same coefficients the offsets are bit-identical.
- Home and park: [read] these are axis positions from `telescopeConfig`, the model is not used.
- MONET/N has `AOFF = EOFF = 0` [read], so the zero points currently sit in the axis calibration positions.
- IAG50cm: nothing, until it wants settable coefficients (step 7).

## 4. Risks

- **The focus position depends on the writer.** The focus calibrates from its stored position after a start, so a fault in
  the moved code, or a missing wire in `MAIN`, brings back HalfBROT #8 (old position after an unclean power-off). Hence the
  start-up error and the focus checks in section 5.
- **Slow writes.** [read] A focus write has taken longer than 5 s on MONET/N (ADS error 1861). Two separate writers could
  have overlapped, which is why there is only one.
- **Layout of the persistent data.** Restored by name and type [inferred]. New terms are now only new entries, so they
  don't lose the stored model. Changing `ST_PointingTermSet` itself would (as HalfBROT #49).
- **Wrong but valid set.** Sends the telescope to the wrong place; the limits only catch gross errors. The sender should
  read the telemetry back and compare.
- **ADS writes** to the term table bypass the checks and the apply rule, as today. The path changes from
  `MAIN.fbPointing.<coeff>` to the table entry.
- **Access.** The network is the only protection for MQTT commands. Same as for all the other commands.
- **Breaking change** in MONETcommon (renamed and removed input) and HalfBROT (the focus needs the writer). MONETN and MONETS
  must change `MAIN` together with the pins.

## 5. Tests

- TcUnit, BROTLib models: the existing `FB_PointingModel_Tests` unchanged (golden vector, round trip); `Forward`/`Inverse`
  bit-identical to the old blocks; `ApplyTerms` refuses unknown, missing, duplicate, NaN and out of range, and keeps the
  old set each time; `ResetToDefault`; a small second model in the test project, to prove that another telescope's terms
  and formulas need no library change.
- TcUnit, BROTLib MQTT, with a stub of `I_PointingSetup`: set over several messages, `pm_apply` in the same message, set
  dropped after 60 s, bad number clears the set, full buffer refused, refused on Local, refused without `PointingSetup`.
- TcUnit, BROTLib writer, with the ADS block behind an overridable method: one write for several requests, a request during
  a write gets a second one, failure and retry, new request after a failure, watchdog.
- TcUnit, focus, in MONETcommonTests: [read] the body of `FB_FocusControl` is not testable there (`FB_FocusMock` has none). So
  the rules for when to ask go into a small block of their own (as `FB_FocusManualHome`), tested with a stub of
  `I_PersistentWriter`: asks when changed and at rest, not while moving, at most once a minute, once after homing. The
  wiring in `FB_FocusControl` is only covered by the telescope check below.
- TcUnit, MONETcommon: refused in each busy state, accepted when idle; offsets cleared; restore of a stored set, of one
  with a missing term (0), of a wrong model (default and error); restore when starting suspended; reset clears the storage.
  The test project is near its memory limit of about 95.7 MB (see its README), so extend an existing rig or use a dynamic
  one.
- Telescope: send the current values first (nothing may move or change), check the telemetry, then a changed set; PLC
  restart, values still there. Focus: move it, wait for the write, restart, position still right. A restart without a clean shutdown only if Tim agrees. A slew to a known star before and
  after shows that the change takes effect.

## 6. Questions

Decided (Tim, 2026-12-16):

- A change is refused while tracking or slewing, not queued (2.4).
- Q1: one shared persistent writer in BROTLib (2.5).
- Q2: limit 2 deg for each of the 7 small terms, as a column in the term table (2.2). The largest value today is 0.42 deg (`BNP`,
  MONET/N).
  Changed 2026-12-17 (Tim): `AOFF` and `EOFF` are encoder zero points, not small corrections: the first zero points measured
  on MONET/N were -2.4 and -3.6 deg, and the 2 deg limit refused them (`out_of_range`). Their limit is 10 deg, the window of
  the `pm_*` number parser, per term in the table (`fZeroPointLimit` in `FB_PointingModelForward`); `ApplyTerms` is unchanged.
- Q3: the elevation/azimuth offsets are cleared after a model change (2.4).

No longer open: the term set, since adding terms later keeps the stored model.

Open:

- Q4: who sends the set: BROTgui or a pyobs module (Tim, 2026-12-16), which of the two is open. [read] Both talk to the PLC
  through pybrotlib (README), so the proposal is to put the sending there: split the set into messages, `pm_apply`, read
  `POINTING.MODEL.*` back and compare, report a refusal from the log topic. Then either can use it, and the choice does not
  affect the PLC side. pybrotlib was not looked at for this plan.
- Q5: does pyobs record the raw axis positions for the fit? [read] The PLC already publishes them, with the model not
  removed: `POSITION.INSTRUMENTAL.ALT.CURRPOS` and `.AZ.CURRPOS` (the sky position is `POSITION.HORIZONTAL.ALT`/`.AZ`, the
  requested offsets are `POSITION.INSTRUMENTAL.ALT.OFFSET`/`.AZ.OFFSET`). Whether they reach the FITS header has to be
  checked in pyobs. **Needed for the fit also without this change.**

## 7. Order of work

1. **BROTLib, models and interfaces** (2.1, 2.2) with tests. Not breaking.
2. **BROTLib, MQTT** (2.3) **and persistent writer** (2.5) with tests. Not breaking. Minor release together with 1.
3. **HalfBROT** (2.5): the focus uses the writer. Breaking, minor release.
4. **MONETcommon** (2.4) with tests, also those of the focus. Breaking, minor release.
5. **pybrotlib**: send a set and read it back (Q4), then BROTgui or the pyobs module on top. Can be done in parallel with 3
   and 4, against the MQTT format in 2.3. Until then `mosquitto_pub` is enough for the telescope test.
6. **MONETN** (2.6), telescope test (section 5). **MONETS** only after that.
7. Later, only if wanted: `FB_EqPointing` implements `I_PointingModel`, IAG50cm implements `I_PointingSetup`.

Also: README (interface table, MQTT commands, "a stored set wins over `MAIN`").

## 8. Handover (for the agent working on this at MONET/N)

Context: written 2026-12-16 during the MONET/N visit (Dec 11 to 22), the night before first light with the new instrument.
Visit log: wiki page `/reports/monetn_2026-12`. Tim is on site and observes from 02:00 CST.

Interim, until this is released: pointing zero point only through the elevation/azimuth offsets. Frames for the fit
are collected with the old model loaded. An ADS write to `MAIN.fbPointing.<coeff>` works for a quick test, but is
lost on every PLC start.

The design questions are settled (section 6). Q4 does not block the PLC work. Q5 should be checked before frames are taken.

Activate only with the telescope parked and Tim's OK, never during a night.

Workflow (Tim's rules): propose before changing files, wait for an explicit go-ahead, show the diff and test results after,
commit or push only when Tim asks. No Claude attribution in commits or PRs. The HalfBROT and MONETcommon release workflows
have no "already on develop" guard, so release PRs may have to be opened by hand.
