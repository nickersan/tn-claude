# Acceptance suite standard

Applies to `acceptance-suite` components (`okayat-acceptance`). Builds on
[`conventions/`](../conventions/README.md). The Android specifics are in
[`android-emulator.md`](android-emulator.md); this file is what holds for any platform the
suite drives.

## What finishes a change

- **A change finishes on its own scenarios, not the whole suite.** The bar is the smoke scenarios plus every scenario of the
  capabilities the change touched, on every platform the suite drives, run on the final code; a change to one front end alone runs
  fewer (below). The full suite runs only when the user asks for it for that change. (The user's rule since 2026-11-11: a full web
  and Android run took hours per change and found nothing the change's own scenarios did not.)
- **A platform the change cannot reach runs nothing; one it reaches only through the back end runs only the smoke scenarios.** Where
  the steps are written once for every platform and the platforms' apps share one back end:
  - a change to a repo both platforms' apps are built from (their shared screens' state, their client) runs the touched capabilities
    on each;
  - a back-end change (a service, a BFF, deployment config) reaches every platform: the touched capabilities on one, and only the smoke
    scenarios on the others;
  - a change to one platform's app alone (its web front end, its mobile app, and the web front end's own server config) cannot reach
    the others, so they run no scenarios at all, not even smoke, for the change or for that app's release.
  The project's finishing document lists which repos reach each platform, and the nightly runs the rest. (The user's rules since
  2026-11-28, an Android scenario taking about seven times a web one and a back-end change showing the same on both; and since
  2026-12-02, after Android smoke ran for a change to the web app's nginx alone, which the mobile app never goes through.)
- **A change to one front end alone finishes on smoke, its own scenarios and representative ones.** A change to a single platform's
  app (its screens, or the suite's helpers for that platform) runs on that platform the smoke scenarios, the scenarios it added or
  changed, and a few representative scenarios through every helper it changed, not every scenario of the capabilities it touched.
  A screen element other capabilities also use (a menu, a header, a form field, a list's layout) breaks for every caller if it breaks
  for one, so one or two scenarios per path through it show it, run before the front end is released. They are found from the runs,
  not guessed: the suite records which helpers each scenario calls, and the project's tool (its finishing document names it) picks the
  fewest scenarios that go through every changed helper and those locating the elements the app actually changed (not ones that only
  sit on the changed screen). A helper with no scenario-level record brings its capabilities in full; with nothing recorded at all,
  the full suite on that platform is the bar. The nightly is the full backstop. (The nightly found the reach gap four times: OK AT
  11-12, 11-13, 11-21, 11-23, each a UI change released green on its own capabilities that broke scenarios of others using the same
  element. The user's rule since 2026-12-04 narrows it to representative scenarios, after a mobile-only layout change pulled in 84
  Android scenarios of the ~576 its reach offered, one of which checked the change.)
- **The full suite runs every night.** A scheduled run of the whole suite on every platform, from the checkouts as they are, catches
  what a change's scenarios could not see, and names the commits that could have caused each new break. Read its report at the
  start of a session. A project without a nightly run says so, and its changes finish on the full suite until it has one.
- **Scenarios that take the environment down run only at night.** Outage scenarios (a service stopped mid-scenario) disturb
  everything around them; a change's run leaves them out, even where they are tagged with a touched capability.
- **Say what was left to the nightly run.** A finish reports which scenarios ran on which platforms (by capability, or for a
  front-end change by scenario, with how many its reach left), and that the rest of the suite is the nightly run's. "Green" is only for what ran.

## A failing run is a finding, and a restarted run teaches nothing

- **Read the failure's own message before changing anything.** A suite run takes an hour or
  more, and every change made on a guess costs another. Open the failing scenario's artifacts
  (error context, screen dump, device and service logs) first; if they do not say why, change the
  harness so the next failure does, and wait for it. A harness helper that times out reports what
  it saw and how long each call took, not "timed out".
- **Do not restart a run on partial evidence, or edit the harness while one is going.** A worker
  started after the edit runs different code from the one before it, so the run proves nothing
  about either. Stop the run, fix, and start one that is a single piece of code throughout.
- **Measure a configuration; do not infer it from suite runs.** Whether an environment comes up
  working is a rate (how many of N starts), so it is measured by starting it N times and counting
  (`scripts/emulator-boot-test.ts`), not by whether a suite happened to pass. A suite run mixes the
  environment's reliability with every defect in the scenarios and helpers, and cannot separate them.
- **Profile every run.** The harness writes a sample every few seconds of what the host, the
  container VM and the device were doing (CPU, memory, load, swap) beside the scenario timings, so
  that a slow or failing scenario can be set against what the machine was doing. A slowdown
  nobody can see is argued about; one in a CSV is read.
- **No workarounds for an unreliable environment.** Watchdogs that kill a hung device, restart
  loops, snapshot restores and "is the screen alive" probes each hide a cause and add a way to fail.
  Start a configuration that works (measured, above), and let a failure fail. A probe belongs in
  the measuring script, not in the run.

## One setup on every machine

- **The same defaults everywhere.** The suite runs on a developer's laptop and on the machine that
  runs the nightly build; both use the same configuration unless one is shown to need otherwise.
  What can differ per machine (GPU mode, cores, memory) is a setting with a default, never a
  constant in code: an environment variable for one run, then the machine's own file in the home
  folder (outside the repo), then the default. Say in the README how to override and how to measure
  that a different value works on that machine.
- **Prerequisites are checked, not discovered.** What a run needs (a JDK for the app build, an SDK,
  logged-in registries, a free emulator) is checked before it starts and named in the failure.

## Platforms are tested by the scenarios that use them

- **A helper that no scenario reaches on its platform is untested.** When a scenario has several
  people and only the first uses the device (the others using the web), a device helper for
  something only a later person does is never run on the device. It can be wrong for months. Each
  helper has at least one scenario where the device is the one that does it, and a change of a
  selector or a helper is checked on the device it is for, not assumed from the web's passing.
- **A selector built from the app's words matches every form of them.** The helper that gathered
  "spaces" text never saw "1 of 1 space taken", so every scenario with a limit of one timed out
  with the screen showing exactly what was wanted. Match the stem (`space`), or each count
  (`1 space`, `2 spaces`), and give the scenarios a case for one.
- **Waits are polls of cheap reads.** Each poll of a wait reads once, and scrolls or searches only
  as far as is bounded. A poll that can outlast the wait never gets a second look, and reports
  nothing. Every wait that can time out says, in its error, what was there and what was wanted.

## Time is unit-tested, never waited for

- **A scenario never waits for the wall clock or sleeps for time to pass.** A rule that depends on the current time (the current
  hour, now rounded up, an expiry) is unit-tested with an injected clock, in the repo that owns the rule; acceptance checks only
  what does not depend on the minute, and a spec scenario left to the unit test gets a coverage exclusion naming it. Two
  spot-concurrency scenarios waited for the clock to clear a five-minute mark so "now rounded up" would not move under them: up
  to five minutes each per platform (290 s seen in one Android scenario), to prove what okayat-app's freeTimes tests already
  proved on a fixed clock in milliseconds. (The user's rule since 2026-11-11.)

## Services under test

- **Heap sizes are left alone until measured.** In a measured comparison on nine Android
  scenarios, a 512 MB to 1 GB heap on the services did not make them faster (it was slightly slower
  than the JVM defaults). Collections are logged instead: the `local` and
  `acceptance` overlays carry GC logging for every JVM service (see
  [`kubernetes/`](../kubernetes/README.md)), so memory behaviour is seen in each pod's log.
- **The container VM competes with the device.** On a laptop, the Docker (WSL2) VM and the
  emulator share the same memory and cores, and the VM takes up to half the memory and every core
  by default. The profile CSV records the VM's CPU and memory beside the emulator's; cap the VM only
  from what it shows (a machine-wide setting, to be agreed, not changed in passing).
