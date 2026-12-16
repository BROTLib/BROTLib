# BROTLibTests

TcUnit tests for BROTLib. A separate PLC project, so no test code ends up in the shipped library. It
references the *installed* BROTLib (`BROTLib, * (BROT)`), exactly like a telescope project does.

## What is covered

| Suite | Tests | What it checks |
|---|---|---|
| `FB_IsNumericValue_Tests` | `F_IsNumericValue` | which strings the Influx publisher writes as numbers: signs, exponents, malformed input, text |
| `FB_EscapeInfluxString_Tests` | `F_EscapeInfluxString` | `"` and `\` are escaped, nothing else is, length doubles for all-quote input |
| `FB_YREAL_Tests` | `F_YREAL` | linear scaling, offset ranges, clamping with `cut`, zero-width input range |
| `FB_Tracking_Tests` | `F_Azimuthvelocity`, `F_Elevationvelocity`, `F_Derotatorvelocity`, `F_DerotatorPosition2` | hand-checkable anchors, golden values, zenith guard, result stays in [0, 360) |
| `FB_PointingModel_Tests` | `FB_PointingModelForward`, `FB_PointingModelInversion` | every one of the nine terms on its own, the zenith clamp, a combined golden vector, inversion round trip |
| `FB_PointingModelTerms_Tests` | `FB_BaseAltAzPointingModel`, `FB_PointingModelForward` (with `FB_PointingModelStub`) | `ApplyTerms` takes a whole set in any order and refuses unknown, missing, duplicate, out of range, NaN and infinity and another model type, keeping the old set; `ResetToDefault`; bit-identical to the blocks before the interfaces (frozen copies); a second model with its own terms and formulas |
| `FB_Axis_Tests` | `FB_Axis` (no NC axis) | actual position (plain and modulo), `isTracking` envelope, move ignored and home request kept without calibration, a repeated `Stop()` ignored, modulo-wrap limitation pinned. Homing completion and the setpoint generator need an NC and are not covered |
| `FB_AxisCommand_Tests` | `FB_AxisCommand` | the request -> `Execute` logic behind `FB_Axis.Move/Home/Stop`: rising edge once allowed, release on Done or CommandAborted, `RequestIfIdle` and the join for a repeated stop, a scan model of the MONETcommon#96 stop loop |
| `FB_MoveChannel_Tests` | `FB_MoveChannel` (with `FB_NcMoveMock`) | the two-instance move channel of `FB_Axis` (HalfBROT#103): the slots alternate, `Done`/`Aborted` only from the active slot, a retarget waits for a free slot; scenario tests run the real follower and command against a mock NC that ignores a rising `Execute` on a busy instance (MS-73) |
| `FB_Blink_Tests` | `FB_BLINK` | off/on modes, timing per mode, measured high/low durations (real time, +-60 ms) |
| `FB_InfluxLineProtocol_Tests` | `F_InfluxFieldValue`, `F_EscapeInfluxTag`, `F_TruncateInfluxEscaped` | integer / float / boolean / quoted typing (exponents are floats), escaping of tag values, field keys and measurement names, cutting an escaped string without splitting an escape pair |
| `FB_AstroClockSync_Tests` | `FB_AstroClockSync` | the sync and validity logic behind `FB_AstroClock`: no sync and no validity before the first good read, no sync on a failed read, error counting, recovery |
| `FB_InfluxMessage_Tests` | `FB_InfluxMessage` | the MQTT command parser: single pair, numbers, tags dropped, trailing timestamp dropped, quotes stripped, several pairs walked via `remaining` (BROTLib#39), tags and timestamp kept in `remaining`, no space gives empty outputs, outputs reset between calls, text after a space reported as `trailing` unless it is a timestamp (BROTLib#79) |
| `FB_Comm_MQTT_Influx_Tests` | `FB_Comm_MQTT_Influx._handleMQTTMessage` (with `FB_TelescopeStub`) | single-field messages as pyBROT and BROTgui send them, one-message `track`/`slew` with the data in any order, same-message data beats a stale buffer, incomplete pair dropped, buffer cleared after `track`, trailing timestamp, other measurement ignored, at most 8 fields, `focus` applied only at READY_STATE 1 and rejected when parked, parking, starting up, in error, not operational or without a telescope (BROTLib#74, with `FB_FocusStub`) |
| `FB_Comm_MQTT_Refusal_Tests` | `FB_Comm_MQTT_Influx._Refuse` (with `FB_CommLogProbe`) | refused commands reach the log topic as `WARNING` (focus while not online, incomplete `track`, value out of range, unknown `power` value, space-separated fields, `dome_open` without dome or roof), a repeated refusal is sent once per `tRefusalRepeat` and then counted, an accepted command writes nothing |
| `FB_Comm_MQTT_Pointing_Tests` | `pm_*` fields of `FB_Comm_MQTT_Influx` (with `FB_PointingSetupStub`) | a set over several messages, `pm_apply` in the same message, bad value, spaces or full buffer drop the set, stale set, refused on Local and without `PointingSetup` |
| `FB_PersistentWriter_Tests` | `FB_PersistentWriter` (with `FB_PersistentWriterProbe`) | one write for several requests, a request during a write gets another, failure, retry, new request after a failure, watchdog |
| `FB_EventLog_Tests` | `FB_EventLog` (with `FB_CommStub`) | a failed `PublishLog` is retried until delivered, gives up after `nMaxRetries` (0 = no limit) with a count, a falling trigger does not cancel a pending ON, ON and OFF keep their own text and level and their order, a new edge replaces a pending one and is counted, the retry waits for `RetryInterval`, no `Comm` is harmless (BROTLib#130) |

96 test cases in total.

Expected values are either hand-derivable (sin/cos of 0, 45, 60, 90 degrees) or golden values printed by
[`testing/golden_vectors.py`](../testing/golden_vectors.py). That script first checks the tracking formulas
against numerical derivatives of an independent HA/Dec -> Az/El transform (they agree to about 4e-10 deg/s), so
the golden values are not just the ST code compared with itself. Re-run it after changing a formula.

### Deliberately not covered

Tests that would fail today are left out rather than written red. Add them when the code is fixed.

- `F_YREAL` with an inverted output range and `cut = TRUE` returns a constant (code review L2).
- `FB_Horn` never pauses (L1).
- The velocity functions return 0 above 89.943 deg elevation, where the true rate is not 0 (L3). The current
  behaviour is pinned by `Azimuthvelocity_Near_Zenith_Guard`; update it together with the fix.

## Running the tests

A build only compiles, so running the tests needs a TwinCAT runtime that executes the PLC, plus a (trial) license for it. CI does this on the self-hosted runner, see [In CI](#in-ci) below.

**Windows 11 note.** The TwinCAT 3.1 Build 4024 *real-time* runtime does not run on Windows 11
([Beckhoff system requirements](https://infosys.beckhoff.com/content/1033/tc3_overview/6162419083.html)); Run mode
fails with `Init4\RTime: Start Interrupt: Ticker started >> AdsError: 6 (port 200)`. XAE and tctool are fine.
Use the beta **user-mode runtime** that ships with TwinCAT instead (`C:\TwinCAT\3.1\Runtimes\UmRT_Default`, see
the `Readme.txt` there for its terms of use). It has no real-time guarantees, which is why the timing test has a
tolerance.

One-time setup on a machine:

0. Get `tctool` (one exe, [BROTLib/TcTool](https://github.com/BROTLib/TcTool), private) and put it on `PATH`, e.g.
   `gh release download v0.3.1 --repo BROTLib/TcTool --pattern tctool.exe --dir C:\Tools\tctool`. CI downloads the version pinned in
   `.github/tctool-version` itself.
1. Install TcUnit into the local library repository. This starts a hidden XAE instance:
   ```powershell
   .\BROTLibTests\tools\Install-TcUnit.ps1
   ```
2. Make sure the current BROTLib is installed too (the tests use the *installed* copy, not the source tree):
   ```powershell
   tctool BROTLib.sln library --xae BROTLib --plc BROTLib --out BROTLib.library --install
   ```

Every run:

1. Start the user-mode runtime **from its own folder** (`Start.bat` uses the current directory for its config):
   ```powershell
   cd C:\TwinCAT\3.1\Runtimes\UmRT_Default; .\Start.bat
   ```
   On the CI machine this is done at boot by the scheduled task `TwinCAT UmRT_Default` (runs `Start.bat` as
   SYSTEM, hidden, restarted up to 3 times if it fails), so there is nothing to start by hand there.
2. Build, deploy and run. Exit code 0 = all passed (1 = passed with warnings), 2 = compile errors, 10 = a test failed or none ran, 11 = timeout, 13 = license or runtime missing (the tests are skipped), 14 = TwinCAT stayed in Config:
   ```powershell
   tctool BROTLibTests.sln build run --require-license TC1200,TF6701
   ```
   It overwrites whatever boot project is on the target runtime (default `192.168.4.1.1.1`, override with
   `--target`). The counters are printed; the individual failing assertions are in the TwinCAT ADS log
   (XAE error list) when you open the project in XAE and connect to the target.

To debug interactively instead: open `BROTLibTests.sln` in XAE, choose the user-mode runtime as target, activate
the configuration, log in and start the PLC. TcUnit prints every result to the error list.

## In CI

`.github/workflows/tcbuild.yml` runs on every push (never on pull requests: the runner is self-hosted) and does, in
order: install the checked-out BROTLib into the machine's library repository (`tctool BROTLib.sln library --install`),
then `tctool BROTLibTests.sln build run --require-license TC1200,TF6701`, which builds the tests and, in the same XAE session, checks
that the trial license is valid and contains TC1200 and TF6701 and that the user-mode runtime is running (if not it returns 13: the tests
are skipped with a warning, the build stays green), deploys, and reads the TcUnit result. Installing BROTLib is
the compile check, so there is no separate build step. It is one job called `build`, so a failing test blocks the
required `build` check on `main`. Runs are queued and not cancelled, because a cancelled run leaves a stray hidden XAE
behind. It also runs on demand.

The runner and the runtime share the machine with whoever works in XAE there. `tctool` and `Install-TcUnit.ps1`
only quit and kill the XAE instance they started themselves, so an XAE you open meanwhile is left alone. `tctool run` and the script do
overwrite the boot project on the target runtime (`192.168.4.1.1.1`) and restart TwinCAT, so do not be connected to
that runtime while a run is going, and expect the library repository to change after a run.

## Things to know

- **Trial license.** The trial license (TC1000, TC1100, TC1200 and TF6701) lasts 7 days and is renewed by hand
  (captcha): XAE > SYSTEM > License > Manage Licenses > 7 Days Trial License. TF6701 (TC3 IoT Communication, MQTT) is
  needed because `FB_Comm_MQTT_Influx_Tests` instantiates `FB_Comm_MQTT_Influx`, which contains the `Tc3_IotBase`
  MQTT client (#39). The trial covers only the licenses in the list when it is generated, so check that TF6701 is
  there; without it TwinCAT stays in Config after the restart and `tctool run` returns 14 with a message saying so.
  The license is bound to the machine's System ID (shown on
  the Order Information (Runtime) tab; it stays the same across a runtime restart and a reboot) and its expiry is
  in `C:\TwinCAT\3.1\Runtimes\UmRT_Default\3.1\Target\License\TrialLicense.tclrs`. `tcbuild.yml` warns and skips
  the tests (without failing the build) once it has expired or lacks TC1200 or TF6701. Permanent TC1200 and TF6701 licenses are needed for
  unattended CI.
- **TcUnit sizing.** TcUnit's defaults (1000 suites x 100 tests x 1000 assertions) allocate about 78 MB of PLC
  data, which the user-mode runtime cannot start. The project overrides them to 32 / 32 / 256 in the
  `TcUnit` reference (`Parameters` in `BROTLibTests.plcproj`). TcUnit needs tests-per-suite <= suites, or it does
  not compile. If you add a suite with more than 32 tests or 256 assertions, raise the numbers together.
- **Every test method is called every PLC cycle.** Multi-cycle tests (see `Timing_Follows_Mode`) therefore guard
  their own state and call `TEST_FINISHED()` once.
- **Library functions and `FB_init` need every argument.** Defaults declared in BROTLib do not apply at the call
  site from another project, so `F_YREAL`, `F_DerotatorPosition2` and `FB_PointingModelForward(...)` are called
  with all inputs spelled out.
- **Identifier pitfall.** ST is case-insensitive: a parameter named `sIn` collides with the `SIN` operator and
  produces a wall of parse errors.
- `.tmc`, `_Boot/`, `_CompileInfo/` and `_Libraries/` are generated and ignored by git.

## Startup readiness

`FB_StartupControl_Tests` covers the controller glue around it (repeated-request guard, `Init()` gate,
suspend, single-scan events, publish decision). TcUnit only: the IronPLC runner below does not call methods.

`FB_StartupReadiness_Tests` covers preparation, calibration/automatic-home handoff,
completion, abort/error/park precedence, repeated requests and loss of operational
readiness, suspended automatic mode, and the rule that a new Start discards a completed
startup (so controllers must not issue one while `Initialized`), without NC axes. These scenarios can also run against the actual FB
with IronPLC (not a replacement for the NC controller build/tests):

```sh
python3 tools/test-startup-readiness.py --compiler ironplcc --vm ironplcvm
```

Run this command from the repository root. Concrete controllers must supply the
terminal completion event only after their own startup actions finish.
