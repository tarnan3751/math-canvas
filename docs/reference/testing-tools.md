# Tests and tools

How the build is put together, how tests run, what the gate checks, and how CI, releases and
packaging work. Read `CLAUDE.md` first; this file assumes its **Commands**.

## The build

Gradle 9.9.3 through the committed wrapper (`./gradlew`; never a system Gradle), Kotlin DSL
everywhere.

- **`settings.gradle.kts`** includes the five modules (`engine`, `render`, `canvas`, `app`,
  `cli`) and the site generator's project, `docs` (**The site**), applies the foojay toolchain resolver, and includes `build-logic` as a plugin build.
  The foojay plugin's version is written there because a settings `plugins {}` block cannot read
  the version catalog.
- **`gradle/libs.versions.toml`** is the version catalog: every other library, plugin and tool
  version. A comment beside a pin explains any version held back on purpose. `NOTICE` lists the
  test-time and build-time dependencies with their licences, in a section of their own, as not
  shipped; a dependency added to the catalog is added there too.
- **`gradle.properties`** holds the project `version` (a `-SNAPSHOT` between releases; the
  release workflow overrides it with `-Pversion=X.Y.Z`) and turns on the build cache, the
  configuration cache and parallel execution.
- **`build-logic/`** is an included build of precompiled Kotlin script plugins, one per
  convention, with the small Kotlin classes they use beside them:
  - `mathcanvas.java-conventions`, applied by every module: the `java-library` plugin, the
    Java 25 toolchain, UTF-8, `-Xlint:all -Werror` for main and test code (but the
    `requires-automatic` lint, below), the test
    dependencies, Spotless, the per-module test summary, and the `AutomaticModuleName` transform
    (below).
  - `mathcanvas.javafx-conventions`, applied by `render`, `canvas` and `app`: the OpenJFX
    `javafx-base`, `javafx-graphics` and `javafx-controls` jars for the platform running the
    build (`mac-aarch64`, `mac`, `win`, `linux`, `linux-aarch64`, chosen from `os.name` and
    `os.arch`). The OpenJFX Gradle plugin is not used.
  - `mathcanvas.javafx-free`, applied by `engine`, `cli`, `render` and `canvas`: the
    module-boundary check below, over the whole module or the packages its `javafxFree` block
    lists (`JavafxFreeExtension`).
  - `mathcanvas.ui-test-conventions`, applied by `canvas` and `app`: the `uiTest` source set and
    task (**UI tests**), with the `UiDisplay` build service that lets one module's UI tests hold
    the display at a time.
  - `GenerateHelp`, a cacheable task class `app` and `cli` each register as `generateHelp`
    through `generateHelp(resource)`, given the resource's path: it reads `docs/language.md` by
    its shape and writes `help.json` into a resource directory of the module
    (`docs/reference/app.md`, **Help**), so the in-app help and the CLI's `help(name)` come from
    the language reference alone.

**`java-library` and `api`.** A module's `requires transitive` in its `module-info.java` is
declared as an `api` dependency in its `build.gradle.kts` (`render` on `engine`, `canvas` on
`render`), which is why the conventions apply `java-library` rather than `java`. With
`implementation` the transitive module would be missing from the compile module path of the
modules further down.

**JavaFX jars are declared non-transitive.** The OpenJFX POMs name their platform jars through a
Maven profile property that Gradle does not evaluate, so transitively they contribute only the
empty platform-less jars (automatic modules named `javafx.baseEmpty` and so on), which would
land on the module path and break jlink. Each module therefore declares all three platform jars
itself, each with `isTransitive = false`.

**Jars without a module name.** Gradle puts a dependency on the module path only when its jar
holds a `module-info.class` or names its automatic module in the manifest
(`Automatic-Module-Name`); any other jar goes on the classpath, where a named module cannot read
it, so `requires hipparchus.core` in `engine` would not compile although the JDK itself would take
`hipparchus-core-4.1.jar` as the automatic module `hipparchus.core`. Hipparchus ships neither,
in Core or in ODE (`hipparchus-ode-4.1.jar`, the module `hipparchus.ode` since Phase 7).
`mathcanvas.java-conventions` therefore registers an artifact transform, `AutomaticModuleName`
(`build-logic/src/main/kotlin/`), on every resolvable configuration: a jar whose file name starts
with a listed prefix is copied with `Automatic-Module-Name` added to its manifest and every other
entry byte for byte the same, in its order and with its time, so the copy is the same on every run;
any other jar passes through. The patched jar lands on the module
path for compiling, testing, running and the CLI's distribution, and is still non-modular to the
jlink plugin, which merges it (**Packaging**). `mathcanvas.java-conventions` turns off javac's
`requires-automatic` lint, since requiring an automatic module is what a module that does means to
do; `NOTICE` says the distributed
jar's manifest gained the attribute. To add another such jar, add its file-name prefix and module
name to the transform's `modules` in `mathcanvas.java-conventions`.

**JDK 25 for the daemon and the toolchain.** `gradle/gradle-daemon-jvm.properties` requires the
daemon itself to run on an Adoptium JDK 25, and lists download URLs per platform so Gradle
provisions one when none is installed. This matters because google-java-format parses sources
with the running JVM's compiler, which must be at least as new as the sources. The JDK that
starts `./gradlew` only launches the wrapper client; any JDK 17 or newer does. The compile
toolchain is `languageVersion = 25` with no vendor constraint, found locally or provisioned
through foojay. Downloaded JDKs live under `~/.gradle/jdks`. To move to a new JDK, regenerate the
criteria with `./gradlew updateDaemonJvm --jvm-version=<N> --jvm-vendor=adoptium` and change the
toolchain in `mathcanvas.java-conventions`.

**The version resource.** `engine/src/main/resources/mathcanvas/engine/version.properties`
holds `version=${version}`; `engine`'s `processResources` expands it from the Gradle project
version and `mathcanvas.engine.Version.current()` reads it. No version string is written in
code.

## Formatting

Spotless runs as part of `check`, so `./gradlew build` fails on a formatting difference;
`./gradlew spotlessApply` fixes it.

- Java: google-java-format (default Google style) and unused-import removal. The version is
  pinned in the catalog; 1.37.0 is held back because Spotless 8.10.4 cannot drive it.
- `misc` (root project): Kotlin scripts and the `build-logic` Kotlin sources, `gradle/*.toml`,
  the GitHub workflow YAML, `tools/*.sh` and `.editorconfig` get trailing whitespace trimmed and
  a final newline. Its targets are explicit roots (`*.kts`, `*/*.kts`, `build-logic/src/**`, and
  so on), never a recursive glob from the project root: walking `.gradle/` and `build/` would
  make every build miss the configuration cache.
- `markdown` (root project): the root `*.md` files, `docs/*.md`, `docs/reference/**/*.md` and
  the site generator's `docs/src/**/*.md` get only a final newline, so two-space hard line breaks
  stay legal, matching `.editorconfig`. The directories are named rather than `docs/**`, which
  would walk the `docs` project's `build/`.
- The `misc` targets include the site's stylesheet and script (`docs/src/**/*.css`,
  `docs/src/**/*.js`).
- There are no per-file licence headers.

`.gitattributes` keeps every text file LF in the working tree on every platform (batch files
CRLF), so a Windows checkout does not trip the final-newline check. The golden corpora (`*.mc`),
the shell scripts (`*.sh`) and `gradlew` are pinned to LF by name rather than left to text
detection, so Windows runs and checks the same bytes.

## Tests

Tests run on the classpath: there is no `module-info.java` under any `src/test`, and a test in
package `mathcanvas.x` sees that module's main classes and resources as if they were on the
classpath. Every module gets JUnit Jupiter (through the JUnit BOM), jqwik for property tests,
AssertJ, and `junit-platform-launcher`, all on the JUnit Platform. jqwik property classes sit
beside the JUnit tests; by convention they are named `*Properties`.

- **The summary line.** When a module's tests finish, the build prints
  `<module>: N tests completed, M failed, K skipped`; the gate reports every module's count and
  the total. In a plain `./gradlew build` a test task that is up to date or comes from the build
  cache does not run and prints nothing; `./gradlew test --rerun` forces a run, which is what the
  gate does.
- **jqwik's database.** jqwik records failing and recent seeds in a database file, which the
  test task points at `build/jqwik-database` (the `jqwik.database` system property) so it never
  appears in a module's source tree. `./gradlew clean` discards it.
- **A 1 MB stack.** Every test JVM runs with `-Xss1m`, the smallest default thread stack among
  the supported platforms, so a recursion that fits the tests fits every platform's default
  (`docs/reference/engine.md`, **Parsing**).
- **An hour's timeout.** Every test task fails after 60 minutes, so a stalled test fails the gate
  and the CI job instead of running until someone kills it. The slowest module's tests (the
  engine's) take about 18 minutes on the CI runners, on Windows, so a healthy build never meets
  it.
- **Timing budgets.** Every timing assertion outside the performance tests is a whole-run budget
  of 120 s (`@Timeout(120)`, `120_000` ms, `Duration.ofSeconds(120)`), never a bound on a single
  call: typical runs take milliseconds to a few seconds, CI runners and a machine running other
  lanes' builds vary widely from one call to the next (a 30 s budget failed once in a 52-minute
  build under heavy load), and the budget fails only a regression of an order of magnitude or more
  (`docs/reference/engine.md`, **Algebra**, **Tests**, **Timing budgets**). A cancellation's latency, from
  the request to the return, is no whole run: `SessionCancellationTest` bounds it at 30 s, which
  catches a loop that does not check. The performance tests keep their own budgets, which assume an
  idle machine.
- **The performance tests run apart.** The wall-clock test classes, named `*PerformanceTest`, run
  in every module's own `perfTest` task (the java-conventions plugin), over the test source set,
  with their reports under `build/test-results/perfTest` and `build/reports/tests/perfTest`;
  `test` leaves them out, so `./gradlew build` and CI never run them. Their budgets assume an idle
  development machine: the slowest CI runner (Windows) and a machine under load failed them
  without a regression. The full gate runs `perfTest` after the build (**The gate**); by hand,
  `./gradlew :engine:perfTest --rerun`.
- **The engine's test tooling.** The numeric evaluator, the soundness points and checks, the
  termination probe and the random assumptions every rule set's properties use are described
  with the engine (`docs/reference/engine.md`, **Patterns and rules**, **Tests**, and
  **Simplification**, **Tests**).
- **No display in tests.** The unit tests never start the JavaFX toolkit; a test of a
  JavaFX-facing class checks what it can without it (the font test checks the resource's
  hash). Anything that needs a window is a UI test (**UI tests**).

`tools/run_tests.sh` runs the tests: every module, one module (`tools/run_tests.sh engine`), or
one module filtered by a Gradle `--tests` pattern (`tools/run_tests.sh engine '*Version*'`). A
pattern that matches `*PerformanceTest*` (`tools/run_tests.sh engine '*SolvePerformanceTest*'`)
runs the module's `perfTest` task instead of `test`, where those classes live.
Repeating a run to chase a random-seed failure needs `--rerun`
(`./gradlew :engine:test --tests '*LayoutProperties*' --rerun`, with the jqwik database cleared
before each run): `tools/run_tests.sh` alone is served from the up-to-date cache after the first
run.

**Failures are kept.** When the tests fail, `tools/run_tests.sh` (and the gate's build and perf
steps, **The gate**) copies every report this run wrote under the modules' `build/test-results/test/`
and `build/test-results/perfTest/`
that holds a `<failure` or `<error` element (a report older than the run, left by an earlier one,
is never taken for a new failure) into `build/gate-failures/<UTC timestamp>-<pid>/<module>/` at the
tree root, with every module's `build/jqwik-database` beside them, and prints that directory. When
no report of the run failed (a compilation error, say), it keeps and prints nothing. The next run
rewrites the reports and the database, so this copy is what keeps a property failure's sample and
seed; no run deletes these directories (only `./gradlew clean` does). The copying is
`keep_failures` in `tools/lib.sh`, which the scripts source for what they share (with the load
average the gate and `tools/measure.sh` report). A developer who sees a
property failure reports that directory and the failing seed (printed in the report as
`seed = …`) before any further run.

## UI tests

UI tests drive real windows with TestFX. They live in the `uiTest` source set of each module that
has them (`app/src/uiTest/java`, `canvas/src/uiTest/java`), which sees the main classes and every
unit-test dependency, plus `testfx-core` and `testfx-junit5`. Like the unit tests they run on the
classpath, so the `uiTest` task starts the JVM with `--enable-native-access=ALL-UNNAMED` for
JavaFX's native libraries, and JavaFX logs a one-line "Unsupported JavaFX configuration" warning,
which is expected.

- **The task.** `./gradlew :app:uiTest` (and `:canvas:uiTest`) is a `Test` task on the JUnit
  Platform with the same summary line (`app: N tests completed, M failed, K skipped`). It is not
  part of `check` or `build`, so `./gradlew build` and the gate never open a window, but `check`
  depends on `uiTestClasses`, so a compile error in a UI test fails the build and the gate
  headlessly. The task is never up to date or served from the build cache: every run opens the
  window and writes fresh screenshots. It passes `-Dmathcanvas.dataDir=<dir>` to the tests from the
  Gradle property `uiTestDataDir` (default `app/build/ui-test-data`); each test starts the app on a
  directory of its own under it, so tests never see each other's files.
- **Writing a test.** A test class is `@ExtendWith(ApplicationExtension.class)`. A worksheet test
  extends `WorksheetHarness`, whose `@BeforeEach` opens the app through the package-private
  `Main.start(stage, directory)` on a stage and a fresh data directory of its own (TestFX's
  `@Start` is not inherited, so the harness makes the stage) and whose `@AfterEach` calls
  `Main.stop()` on the FX thread, which flushes the files, and closes the stage; the harness holds
  the typing, key, click and wait helpers. `MathViewTest`'s `@Start` builds a harness window of its
  own instead, showing typeset expressions in a `VBox`. The test method runs on
  the test thread, so it reads and snapshots nodes on the FX thread through
  `WaitForAsyncUtils.asyncFx` and `waitFor`, and waits for the worker's results with `waitFor` on
  a condition read on the FX thread (30 s budgets). The rendering pipeline is the platform's real
  one (`prism.order` is not set).
- **Waiting for the layout.** One pass does not always lay a change out for good, so a test that
  reads a size or places a pointer straight after a change to the window's layout first calls the
  harness's `layoutSettled(shape)`, which reads `shape` on the FX thread after each pulse
  (`nextPulse()`) until it has been the same for four pulses in a row (about 10 s at most).
  Showing the canvas is the case that needs it: `WorksheetWindow` fits the stage's least width to
  the columns in a later runnable, about 1152 px with the canvas beside the worksheet, and on a
  narrower screen (the macOS CI runner's is 1024 px wide) the stage is then resized and laid out a
  second time, after the first pass has given the canvas view a size.
  `CanvasModeTest.showCanvas()` waits for the stage's and the scene's sizes, the stage's least
  width, the view's bounds and its viewport to settle; without the wait the first assertion on the
  viewport or the trace readout failed there about every second run. The wait is a quiet period,
  not a known end: it cannot tell when the platform has answered a resize.
- **Screenshots.** A test writes its screenshots as PNG under its module's `build/ui-screenshots/`
  (in `canvas`, `CanvasViewTest` writes `canvas-grid-light.png` and `canvas-grid-dark.png`, and
  `CanvasBenchmarkTest` `canvas-benchmark.png` with its figures in `canvas-benchmark.txt`; in `app`,
  `WorksheetWindowTest` writes `worksheet.png`, `worksheet-light.png`, `worksheet-dark.png` and
  `worksheet-cancelled.png`; the other worksheet tests `worksheet-typeset.png`,
  `worksheet-selected.png`, `editor-brackets.png`, `worksheet-define-hint.png`,
  `worksheet-keypad.png`, `worksheet-history.png`, `worksheet-inspector.png`, `worksheet-steps.png`,
  `worksheet-settings.png` and `worksheet-section6.png`; `MathViewTest` writes `math-view.png` and
  `math-view-selected.png`, the second with a subexpression selected; the four benchmarks write
  text, `StartupBenchmarkTest` `startup-benchmark.txt`, `StartupTypedLaterBenchmarkTest`
  `startup-typed-later.txt`, `CellLatencyBenchmarkTest`, which opens no window,
  `cell-latency.txt`, and `WorksheetBenchmarkTest` `worksheet-benchmark.txt`:
  **Measuring**), taken with
  `Scene.snapshot(null)` on the FX thread and converted through a `BufferedImage` and `ImageIO`,
  never with the robot's screen capture.
- **Input is synthetic.** An interaction test fires events at the node under test on the FX
  thread instead of driving the robot. The worksheet tests fire `KeyEvent`s with
  `Event.fireEvent` at the scene's focus owner (a `KEY_TYPED` per character, `KEY_PRESSED` and
  `KEY_RELEASED` for a key, Shortcut as Cmd on macOS and Ctrl elsewhere) and fires buttons with
  `Button.fire()` (menu items with `MenuItem.fire()`, since a system menu bar's accelerators never
  see a synthetic key); a field added by the last key has no skin until the next pulse, and without its
  skin's behaviour a key-typed event inserts nothing, so typing first waits for the focused
  field's skin. `MathViewTest` and `TypesetOutputTest` fire a `MouseEvent.MOUSE_CLICKED` at the
  view, in scene coordinates, which runs the view's own handler. Focus is read from the scene's
  focus owner, never a node's `focused` property, which stays false while the test window lacks
  the platform's focus.
- **macOS permissions.** None: snapshots need none, and synthetic events never move the real
  pointer or keyboard. The robot would need the Accessibility permission for the JVM that runs
  the tests, and its screen captures Screen Recording, which is why neither is used.

`tools/ui_tests.sh [--tests <pattern>] [gradle args]` is the way to run them: it runs the `uiTest`
task of every module with a `src/uiTest` directory (`canvas`, `app`, one module at a time) with any
extra arguments. `--tests <pattern>` is passed as `-PuiTestFilter=<pattern>`, which every module's
`uiTest` task applies with no failure when a module has no matching test (`tools/ui_tests.sh --tests
'*WorksheetWindow*'`), since Gradle's own `--tests` binds only to the last task named. It runs
Gradle with `--continue`, so a failing module's UI tests do not stop the next module's, and still
exits non-zero. It passes a fresh scratch data directory under `${TMPDIR:-/tmp}` as
`-PuiTestDataDir` and removes it afterwards, prints where the screenshots are, and exits with
Gradle's status. The test classes tagged `benchmark` (`@Tag("benchmark")`: `app`'s
`StartupBenchmarkTest`, `StartupTypedLaterBenchmarkTest`, `CellLatencyBenchmarkTest` and
`WorksheetBenchmarkTest`, which time rather than test) run only with
`-Pbenchmarks` (`tools/ui_tests.sh --tests '*StartupBenchmarkTest' -Pbenchmarks`), so an ordinary
run leaves them out; `canvas`'s benchmarks, which assert their budgets, always run. It holds a
machine-wide lock, `${TMPDIR:-/tmp}/math-canvas-ui.lock`, for the whole run, so two lanes never
drive the display at once: a second run waits for the first, for at most 30 minutes. macOS takes it with `lockf -k -t 1800` and Linux with `flock -w 1800`, both kernel locks
released when the process exits, so a crashed run leaves no stale lock; Windows (Git Bash) takes
none, since CI runners run one job at a time.

**Test-only dependencies.** TestFX is licensed under the EUPL 1.1, a copyleft licence. That is
acceptable because it is a test-only dependency (`uiTestImplementation`) that never enters the
distribution: test-only dependencies may carry any OSI licence, and nothing copyleft ships
(`PLAN.md` §11). `NOTICE` lists only the components that ship, so it does not name TestFX.
Monocle is not used: it is GPL-family and has no JavaFX 25 release, and JavaFX 25 itself has no
headless platform, so UI tests need a real display (or Xvfb on Linux).

## The module-boundary check

`checkJavafxFree`, registered by `mathcanvas.javafx-free` and run by `check`, fails the build
when a module that lists no packages (`engine`, `cli`):

- requires a `javafx.*` module in its `module-info.java`;
- has the token `javafx.` anywhere in a `.java` file under `src/main` or `src/test`, comments
  included;
- resolves any `org.openjfx` artifact on its main or test, compile or runtime classpath.

The failure names each offending line or configuration. `render` lists its
`mathcanvas.render.font` and `mathcanvas.render.typeset` packages in its `javafxFree` block, and
the check reads their main and test sources only, since the module itself depends on JavaFX: the
font reader and the typesetter stay pure Java. `canvas` lists its `mathcanvas.canvas.geom`,
`mathcanvas.canvas.paint`, `mathcanvas.canvas.hit`, `mathcanvas.canvas.model`,
`mathcanvas.canvas.sample`, `mathcanvas.canvas.tool` and `mathcanvas.canvas.space` packages, main
and test, in the same way: the viewport, the painter with its SVG backend, hit testing, the object
model, the sampler, the tools and the 3D view's camera and scene stay pure Java
(`docs/reference/canvas.md`). The gate's **boundary** step runs the same task, so its result is
reported even when the build fails.

## The gate

`tools/gates.sh` runs, in order, printing one line per step and the failing step's output:

1. **layout**: the five modules each have a `build.gradle.kts`.
2. **format**: `./gradlew spotlessCheck`.
3. **build**: `./gradlew build test --rerun`, which compiles every module and runs the Spotless
   check, the boundary check and every test but the performance tests. `--rerun` applies to the test tasks only, so
   compilation stays incremental and cached while the tests always run and their counts are
   always reported: every module's summary line, by module name, and the total, as in
   `gate build     ok (engine: N, render: M tests completed, T total)`.
4. **perf**: `./gradlew perfTest --rerun`, the `*PerformanceTest` classes (**Tests**), once the
   build passed, reported with their count and the load average, as in
   `gate perf      ok (32 tests completed, load average 2.10 1.85 1.60)`; Windows reports the load
   average as `unknown`. On a failure the line gives the load average and says that the budgets
   assume an idle development machine: run it again on one before reading a regression. It is
   skipped when the build failed.
5. **boundary**: `./gradlew checkJavafxFree` (**The module-boundary check**), up to date when
   the build passed and run here when it failed or the quick profile skipped it, so the boundary's
   result is a line of its own in every run. It runs with `--continue`, so every module's
   references are listed; a failure that lists none says the check did not run (a build script
   that does not configure).
6. **corpus**: `tools/run_corpus.sh`, the golden `.mc` corpora under `engine/src/test/corpus/`
   checked through the installed CLI (`docs/reference/cli.md`, **The corpus**), reported with the
   runner's last line, as in
   `gate corpus    ok (corpus: F files, S statements, 0 failures)`. The same files run
   in-process in the build, through `cli`'s `CorpusTest`, so the gate checks them twice. The corpora
   pin a numeric value's 16 printed digits on every CI platform, so the engine's numeric paths
   call `StrictMath`, never `Math` (**Statistics** in `engine.md`).

It exits non-zero when any step fails. When the build step fails with failing test reports, it
keeps them and every module's jqwik database in
`build/gate-failures/<UTC timestamp>-<pid>/<module>/` and names that directory in its failure
line, as in `gate build     FAILED (failing reports and seeds kept in build/gate-failures/…)`:
report it and the seed before any further run (**Tests**). It never runs the UI tests, which open
windows; the gate stays headless. It writes `build/` and `.gradle/` in the tree it runs in, so it
runs in a working clone, not in the main tree.

**The quick profile.** `tools/gates.sh --quick` (or `GATE_QUICK=1 tools/gates.sh`) is the
per-commit check: layout, format, every source set compiled (`testClasses` and `app`'s
`uiTestClasses`), the unit tests only, and the boundary; the perf and corpus steps print
`skipped (quick profile)`. `-PquickGate`, which it passes, makes
every module's `test` task exclude the property classes (`**/*Properties.class`, the
java-conventions plugin), so the classes that hold a few small properties among their unit tests
(`ProviderSeamTest`, `SolveSeamTest`, `SoundnessChecksTest`) still run. Its summary line is `gates: all passed (quick)` or
`gates: FAILED (quick)`, so it cannot pass for the full gate; reviews and `tools/land_series.sh`
run the full one. It takes about two minutes with a warm daemon.

## Measuring

`tools/measure.sh [--force] [--record]` measures every figure Phase 11 is judged by and
`docs/reference/performance.md` records them, with how to read them. It is run by hand at phase
boundaries, never by the gate, and takes twenty to thirty minutes, most of it in the UI runs and
the installer. Each timing is the median of five runs, with their range; the UI runs pass
`-Pbenchmarks` (**UI tests**):

1. **startup**: `app`'s `StartupBenchmarkTest` alone through `tools/ui_tests.sh`, five times, so
   five JVMs and five cold launches, each followed by five warm ones; and
   `StartupTypedLaterBenchmarkTest` alone the same way, the input typed a second after the cell
   is ready;
2. **cell latency**: `app`'s `CellLatencyBenchmarkTest` once, which runs its twenty inputs once
   unmeasured and five times measured; then `WorksheetBenchmarkTest` once, which runs its six
   actions on a hundred cells once unmeasured and five times measured;
3. **corpus**: `tools/run_corpus.sh` five times, timed, then the installed CLI once over the same
   files with `--stats` (`cli.md`), for the rule tries, the rewrites and the rules tried most;
4. **canvas**: `canvas`'s `CanvasBenchmarkTest` and `SpaceBenchmarkTest`, five times each, read
   from the reports they write;
5. **perf suite**: `./gradlew :engine:perfTest --rerun` five times, each class's time read from its
   JUnit report;
6. **sizes**: `./gradlew assemble jpackage` once, then the installer and the jars of the version
   in `gradle.properties` (not those an older build left in `build/`), the jlink image,
   the source lines of every module, the largest source files and the key count of every
   `.properties` file the modules ship.

It refuses to start when the one-minute load average is above 4, unless `--force`, and records
the load at the start and at the end. The raw output of every run goes to
`build/measure/<UTC timestamp>/`, the results to `build/measure/<UTC timestamp>.json`, and a
Markdown table to standard output; `--record` appends the table to `performance.md`, under its
**Recorded runs**, with a heading of the commit and the date, and the machine (CPU, cores,
memory, OS, JDK) and the load below it. The UI runs wait for `tools/ui_tests.sh`'s machine-wide lock. It needs `python3`, which
aggregates the runs.

## Landing

`tools/land_series.sh <patch-dir> <base-commit> <tree-hash> [--dry-run]` applies a delivered
`git format-patch` series to `main` in the repository it is run in. It refuses an unclean tree,
a HEAD other than the base on `main`, a subject that is not a Conventional Commit, a message
with a trailer, a patch that does not apply, and a final tree other than the reported one,
resetting to the base after any refusal once `git am` has started; then it runs the gate and
leaves the commits in place, unpushed. The subject is read through `git mailinfo` before
anything is applied, as `git am` will commit it: `git format-patch` folds a long `Subject:`
header over continuation lines (a 78-character subject's first line alone looks short enough)
and writes a non-ASCII one as RFC 2047 encoded-words (`x²` as `=?UTF-8?q?x=C2=B2?=`), so the
length, the Conventional Commit shape and the trailing period are checked on the unfolded,
decoded subject.

## Changelog

`CHANGELOG.md` holds one section per release, newest first, each generated from the
Conventional Commit log by `tools/changelog.sh <version> [<from-ref>|--] [<to-ref>]` and
committed as generated, never edited by hand. The script prints a heading
`## <version> — <date>` (the ISO date of `<to-ref>`'s commit), then one subsection per commit
type present: Features, Fixes, Performance, Refactoring, Build, CI, Documentation, Tests,
Maintenance (`chore` and `style`), Reverts, and Other for a subject that is not a Conventional
Commit by the rule `tools/land_series.sh` checks. Each commit is
``- **scope:** Summary (`sha`)``, oldest first; a subject with the `!` breaking marker gets
`**BREAKING:**` before its summary, as in ``- **engine:** **BREAKING:** Summary (`sha`)``.
`<to-ref>` defaults to `HEAD`; `<from-ref>` defaults to the previous tag reachable from
`<to-ref>`, or to the whole history when there is none (`--` keeps that default while naming a
`<to-ref>`). To add a release after tagging it, run, for example,
`tools/changelog.sh 0.2.0 v0.1.0 v0.2.0` and paste the output below the file's header, above
the previous release. The script is plain bash and git, so it runs in Git Bash on Windows.

## Running the app

`./gradlew :app:run` runs the application on the module path. A normal run opens the owner's
data directory (`docs/reference/app.md`, **The data directory**), so a working clone runs it only
with `--args="--data-dir=<dir>"` on scratch (a relative directory resolves against `app/`, the
run task's working directory), or through the UI harness. On first start the JavaFX runtime
extracts its own native libraries from the OpenJFX jars into `~/.openjfx/cache`; that is the
toolkit's cache, not application data, and it happens for the packaged app too. Both `:app:run`
and the jlink launcher start the JVM with `--enable-native-access=javafx.graphics`: JavaFX loads
those libraries through `System.load`, a restricted method in JDK 25 that otherwise prints a
warning at startup and will be blocked in a future release. If a fully self-contained image is
wanted, Gluon's platform jmods are the Phase 9 option.

## Packaging

The `org.beryx.jlink` plugin on `app` builds the runtime image and the installers locally:

- `./gradlew jlink` builds a runtime image holding only the needed JDK and JavaFX modules and
  ours, stripped (`--strip-debug --no-header-files --no-man-pages --compress zip-6`), at
  `app/build/image`; its launcher is `app/build/image/bin/math-canvas`. jlink cannot link an
  automatic module, so the plugin merges every non-modular jar (Hipparchus, **Jars without a
  module name**, and the Commons Geometry and Commons Numbers jars, which name their automatic
  modules in their own manifests) into one module, `math.canvas.merged.module`, with a descriptor
  of its own, and replaces each with a delegating module of the same name (`hipparchus.core`,
  `hipparchus.ode`) that
  requires it transitively; no `mergedModule {}` block is needed.
- `./gradlew jpackage` turns the image into the installer for the platform running the build,
  under `app/build/jpackage/`: a `.dmg` on macOS, an `.msi` on Windows (the WiX Toolset must be
  installed), a `.deb` on Linux (`fakeroot` must be installed). The launcher, image and package
  name is the Gradle property `appName` (default `math-canvas`; `app.md`, **The name**), the
  vendor Tahseen Arnan, the macOS bundle identifier `io.github.tarnan3751.` followed by the
  name's ASCII letters and digits, lowercased, or `app` when it has none
  (`io.github.tarnan3751.mathcanvas`). Every image and installer carries a one-line description
  (`--description`); the category is `public.app-category.education` in the macOS bundle's
  `Info.plist` (`--mac-app-category education`) and the Debian section `math` in the `.deb`
  (`--linux-app-category math`; Windows installers have no category). The installers take
  `LICENSE` as their licence file (`--license-file`): the `.dmg` shows it as a licence agreement
  when it is opened, the `.msi` as a page of the installer, and the `.deb` installs it as the
  package's copyright file. The `.msi` adds a Start menu entry in a folder named after the
  application and a desktop shortcut (`--win-menu`, `--win-menu-group <appName>`,
  `--win-shortcut`), and the `.deb` a desktop entry, so the application appears in the desktop's menus under the
  categories Education, Science and Math (`--linux-shortcut`, `--linux-menu-group
  "Education;Science;Math"`). `jpackage` takes `LICENSE` as an input.
- The icon is `app/icon/math-canvas.svg`, a hand-written two-colour mark, and the rasters
  `tools/make_icons.sh` draws from it: `app/icon/math-canvas.png` (512 px),
  `app/icon/png/math-canvas-<n>.png` (16 to 256 px), `app/icon/math-canvas.icns` and
  `app/icon/math-canvas.ico` (PNG entries of 16 to 256 px). They are committed, like the bundled
  font, so the build needs no rasteriser; after editing the SVG, run the script on macOS and
  commit what it writes. It draws the SVG at 1024 px with `rsvg-convert` when that is installed,
  else with Quick Look (`qlmanage`), scales with `sips`, packs the `.icns` with `iconutil`, and
  writes the `.ico` with Python 3's standard library; a missing tool stops it with its name.
  The committed rasters were drawn by Quick Look, so a run with `rsvg-convert` installed writes
  files that differ from them in anti-aliasing.
  jpackage takes the `.icns` on macOS, the `.ico` on Windows and the 512 px PNG on Linux (the
  plugin's `icon`), and `jpackageImage` takes it as an input; the macOS dock and the Linux
  desktop entry take it from the package. The window's icon list is the PNG set, copied into the
  module's resources by `processResources` (`app.md`, **The window**).
- Every image and installer carries `LICENSE`, `NOTICE` and the `legal/` directory of licence
  texts side by side, through jpackage's `--app-content`: in `Contents/Resources/` of the macOS
  bundle (staged there by `stageAppContent`, since `codesign`, which jpackage runs even for an
  unsigned bundle, rejects files directly in `Contents/`), in `lib/` of the Linux installation
  (`/opt/math-canvas/lib/`), and in the installation directory on Windows. `jpackageImage` takes
  them as inputs, so editing a licence text rebuilds the image.

**The package version.** jpackage (JDK 25) rejects a macOS app version whose first component is
0, and Windows needs two to four numeric components with major and minor at most 255. The
package version is the project version with any `-qualifier` stripped (`0.1.0-SNAPSHOT` packages
as `0.1.0`); on macOS only, while the major is 0, the bundle version is `1.<minor>.<patch>`, so
`0.1.0` gives `math-canvas-1.1.0.dmg`. The real version is always in the window title. The rule
is stated beside the code in `app/build.gradle.kts`.

## The site

The documentation site is built from the repository's Markdown by `docs`, a Gradle project in
the `docs/` directory beside the Markdown it reads: `mathcanvas.docs.SiteGenerator`, a small Java
program over commonmark-java (BSD 2-Clause; the core, the GitHub tables extension and the
heading-anchor extension, which gives each heading GitHub's anchor). commonmark-java is a
build-time dependency, so its licence text is not in `legal/`, which ships in the installers, but
beside the generator in `docs/src/main/resources/legal/COMMONMARK-LICENSE.txt`, where `NOTICE`'s
build-time section points. `./gradlew :docs:site`
writes it to `build/site/` at the root, replacing what was there; open `build/site/index.html` in
a browser. The pages:

- `index.html`: the README's title and lead paragraph, links to the other pages, and the
  README's **What it looks like** and **Installing** sections (the generator fails if either is
  missing).
- `getting-started.html`: an introduction (`getting-started.md` in the generator's resources:
  installing, the worksheet, the CLI) followed by every subsection of
  `docs/language.md` §17 **Worked examples**, with each input's parse and result as the language
  reference gives them, so the page cannot drift from it.
- `language.html`, and one page per `docs/reference/*.md`, named after the file (`engine.html`),
  in the order engine, render, canvas, app, cli, testing-tools, any other file after them by name.
- `screenshots.html`: every image the site holds, with a caption from its file name.

Every page shares `site.css` (light, and dark when the system asks for it; at phone width the
sidebar moves above the page) and a header with a search box: `search.js`, plain JavaScript,
matches every typed word against the headings of every page and their page names, listed in the
generated `search-index.js`. The sidebar lists the pages and, under the current one, its level-2
and level-3 headings. The Markdown is CommonMark with GitHub tables; raw HTML in it is shown as
text, so every page is well-formed XHTML. A relative link to a converted file becomes a link to
its page (`docs/reference/cli.md` → `cli.html`, `README.md` → `index.html`), with its anchor; one
into `docs/images/` a link to the copied image; any other relative link a link to the file on
GitHub. The images are `docs/images/*.png` (the README's), and when `app/build/ui-screenshots/`
holds the PNG files a UI test run left (**UI tests**), those are copied over them, a file of the
same name replacing the committed one, so the site shows the current UI. Nothing in the generator
reads a clock: the same sources give the same site.

The `docs` tests (`SiteGeneratorTest`, `LinkCheckTest`) build the site from the repository's own
docs into a temporary directory and check that every page parses as XML, that no page repeats an
id, that every internal link and anchor (`a href`, `img src`, `link href`, `script src`, and every
search entry) resolves to a file of the site and an id of its page, that no link points at
Markdown, and that every code span of every §17 row is on the getting-started page; so
`./gradlew build`, and the gate, fail on a broken link without writing `build/site/`. Links with a
scheme (`https:`) are external and not followed.

## CI and releases

`.github/workflows/build.yml` runs `./gradlew build`, which does not run the performance tests
(**Tests**; the full gate at landing checks their budgets), then `./gradlew :docs:site` (**The
site**), on `ubuntu-latest`, `windows-latest` and
`macos-latest` for every push to `main` and every pull request, with read-only permissions and
a newer push to the same ref cancelling the older run. `actions/setup-java` installs Temurin 25,
which satisfies both the daemon criteria and the toolchain; `gradle/actions/setup-gradle`
caches the Gradle home.

A second job, `ui-tests`, runs once `build` passes, on the same three runners, and runs
`tools/ui_tests.sh` in bash. On Linux it installs `xvfb`, `libgtk-3-0` and `libgl1` and runs
the script under `xvfb-run -a`, a virtual display; on macOS and Windows it runs on the runner's
own desktop session. Every leg uploads `app/build/ui-screenshots/**` as the artifact
`ui-screenshots-<os>`, even when the tests fail, so the screenshots can be fetched with
`gh run download <run-id> -n ui-screenshots-<os>` and read. A leg whose tests fail also uploads
the `uiTest` reports and results of every module as `ui-test-reports-<os>`: the console names
only the failing test and its line, and the assertion's message is in the report. All three legs
are required: a JavaFX window opens and snapshots correctly on the hosted Linux, macOS and
Windows runners (first seen on 2026-10-24, run 40094215974).

`.github/workflows/release.yml` runs on a pushed tag `vX.Y.Z`. Each platform runs
`./gradlew build jpackage -Pversion=X.Y.Z` (Linux installs `fakeroot` first), renames its
installer to `<name>-<version>-<os>-<arch>.<dmg|msi|deb>` from the runner's OS and
architecture, and uploads it as a workflow artifact; `<name>` is the stem of the file jpackage
wrote (before the last `-` of `<name>-<packageVersion>.dmg|msi`, before the first `_` of the
`.deb`), so the assets follow `appName` (**Packaging**). A job of its own, `site`, on Linux, runs
`./gradlew :docs:site :app:processResources -Pversion=X.Y.Z`, reads `name` from the expanded
`app.properties`, and zips `build/site/` as `<name>-<version>-site.zip`, whose single directory is
`<name>-<version>-site/`; with the default name, `math-canvas-<version>-site.zip`. A
final job downloads the four and runs `gh release create` with `--draft --prerelease
--generate-notes`: the release stays a draft until the owner publishes it. The installers are
unsigned; the README documents, per platform, how to install and the Gatekeeper and SmartScreen
workarounds.

`.github/workflows/pages.yml` publishes the site to GitHub Pages on a pushed tag `v*`, and when
run by hand (`workflow_dispatch`, from the Actions tab or `gh workflow run pages.yml`). Its `build`
job, on Linux with `contents: read` and `actions: read`, fetches the macOS UI-test screenshots
(`ui-screenshots-macos-latest`) of the latest successful `build` run on `main` into
`app/build/ui-screenshots/`, best effort (an expired or missing artifact leaves the committed
images), runs `./gradlew :docs:site` (with `-Pversion=X.Y.Z` on a tag), and uploads `build/site/`
with `actions/configure-pages` and `actions/upload-pages-artifact`; the `deploy` job, with
`pages: write` and `id-token: write`, deploys it to the `github-pages` environment with
`actions/deploy-pages`. Runs share the concurrency group `pages` and never cancel each other.
Two settings are made once in the repository: the Pages source is **GitHub Actions** (Settings →
Pages), and the `github-pages` environment, which GitHub creates allowing deployments from the
default branch only, also allows the tags `v*` (Settings → Environments → github-pages →
Deployment branches and tags); without the second a tag's deployment is refused, and a run by
hand on `main` still deploys.

`.github/dependabot.yml` proposes Gradle and GitHub Actions updates monthly. It ignores major
updates of `org.junit:junit-bom`, `org.junit.jupiter:*` and `org.junit.platform:*`: JUnit stays
on 5.x until jqwik supports JUnit Platform 6 (`PLAN.md` §11).
