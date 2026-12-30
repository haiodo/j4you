---
name: java-javafx
description: 'JavaFX (OpenJFX) desktop UI on Java 17/21/25 LTS. Triggers: "JavaFX", "OpenJFX", "FXML", "Scene", "Stage", "Application", "Platform.runLater", "Task", "Service", "properties", "binding", "ObservableList", "TableView", "JavaFX CSS", "jlink", "jpackage", "TestFX", "JavaFX modules". Not for java, java-concurrency, java-swing, java-eclipse-swt.'
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  updated: "2026-12"
  sources: "OpenJFX 21/25 release notes and Javadocs; openjfx.io docs; OpenJFX Maven metadata (Nov 2026); compiled against OpenJFX 21"
---

# JavaFX (OpenJFX)

Match OpenJFX to the JDK, touch UI only on the FX thread, keep controllers thin.
Examples: `references/patterns.md`.

## Step 0 - Match OpenJFX to the JDK

JavaFX is not in the JDK since 11. Read `pom.xml`/`build.gradle(.kts)` for the
`org.openjfx` version and `maven.compiler.release`/`options.release`/toolchain.

| JDK | OpenJFX | Notes |
|---|---|---|
| **17** | 21 LTS (`21.0.x`, latest `21.0.13.1`) | min JDK 17; 17 LTS older (JDK 11) |
| **21** | 21 LTS | 25 is `--release 23`, needs JDK 23+ |
| **25** | 25 LTS (`25.0.x`, latest `25.0.5.1`) | min JDK 23; 21 LTS also runs |
| 26, 27 | non-LTS | 26 JDK 24+, 27 JDK 25+ |

- LTS 21/25 get updates, 26/27 do not. JavaFX 25 on JDK 17/21:
  `UnsupportedClassVersionError` (class file 67.0; needs JDK 23+). Java 17 features
  (records, sealed, switch, text blocks, `var`) work here.
- **Maven:** `org.openjfx:javafx-controls`, `javafx-fxml` (no classifier; POM OS profile
  picks the native jar). `javafx-maven-plugin:0.0.8`: `mvn javafx:run`,
  `mvn javafx:jlink`; cross-build `-Djavafx.platform=linux`.
- **Gradle:** `org.openjfx.javafxplugin` 0.1.0;
  `javafx { version = '21.0.13.1'; modules = ['javafx.controls', 'javafx.fxml'] }`;
  `./gradlew run`.
- **Modular:**
  `requires javafx.controls; requires javafx.fxml; opens <controller pkg> to javafx.fxml;`;
  export only for other modules.
- **Non-modular:** JavaFX on the plain classpath does not launch; use `--module-path` +
  `--add-modules javafx.controls,javafx.fxml`, or the plugins.
- **Detect:** `.fxml` -> controller (`fx:controller`; `setControllerFactory` = DI owns
  controllers); no FXML -> code layout.

## Step 1 - Threading rules

Only the **FX Application Thread** may create or mutate live `Node`, `Scene`, `Stage`,
control properties, or an `ObservableList` shown in a control.

- Never block it: no JDBC, file IO, HTTP, `Thread.sleep`, long compute; the window
  freezes.
- Background -> UI: `Platform.runLater(() -> ...)`; `Platform.isFxApplicationThread()`
  skips the hop. Exceptions in the lambda never reach the caller; catch and log.
- `Application.launch(args)` once per JVM from `main`; `init()` runs on the launcher
  thread, `start(Stage)` and `stop()` on the FX thread; no controls, `Scene` or `Stage`
  in `main`, constructors or `init()`; args via `getParameters()`.
- `setImplicitExit(true)` is default (exit when last window closes); `false` keeps JVM
  alive until `Platform.exit()`; `stop()` closes pools and timers; no `static Stage`.
- `Timeline`/`PauseTransition` run on the FX thread; keep handlers short; `INDEFINITE` +
  `play()` repeats, `playFromStart()` debounces; `stop()` at close.

| Mechanism | Use for | Rules |
|---|---|---|
| `Task<T>` | one job | `call()` on worker; `updateMessage`/`updateProgress` coalesced to FX; `setOnSucceeded/onFailed/onCancelled` on FX; `cancel(true)` interrupts, test `isCancelled()`; no `onFailed` = exception lost; one-shot |
| `Service<T>` | repeatable job | fresh `Task` per `start()`/`restart()`; `reset()`, `cancel()`; `setExecutor(...)`, else daemon thread; `value`, `progress`, `message`, `state` |
| Executor + `Platform.runLater` | plain blocking calls | catch on worker, then hop; close pool in `stop()`; `isFxApplicationThread()` |

Unbind controls in terminal handlers before manual sets.

## Step 2 - UI structure

- `start(Stage)`: `stage.setScene(new Scene(root, width, height)); stage.show();`; stage
  local or instance field; `setOnCloseRequest` only for unsaved data.
- **FXML:** `new FXMLLoader(url)`,
  `setResources(ResourceBundle.getBundle("app.messages"))` (`%key`), `load()`,
  `getController()` after load. `@FXML` fields never `final`, injected before
  `initialize()` on the FX thread.
- `fx:controller` fully qualified; public no-arg controller, or
  `setControllerFactory(type -> container.get(type))`.
- **Thin controller:** bind controls to view-model properties, forward events; no DB,
  HTTP, SQL or business rules; logic in a view model.
- **Layout:** `BorderPane`, `VBox`/`HBox`, `GridPane`, `StackPane`, `AnchorPane`,
  `FlowPane`; grow via `setVgrow`/`setHgrow` (`Priority.ALWAYS`), `prefWidth`; no
  absolute `setLayoutX/Y`.
- **Resources:** `getClass().getResource("/app/main.fxml")` (leading `/` = classpath
  root), `Objects.requireNonNull`; `new Image(url.toExternalForm(), true)` background;
  no blocking IO on FX thread.
- **CSS:** `scene.getStylesheets().add(getResource("/app/app.css").toExternalForm())`;
  `getStyleClass().add("card")` or FXML `styleClass`, not `setStyle`; pseudo-classes
  `:hover`/`:disabled` built-in, custom `PseudoClass.getPseudoClass("invalid")` +
  `node.pseudoClassStateChanged(pc, on)`; looked-up color `-app-accent: #2f6fd0;` on
  `.root`, used as `-fx-background-color: -app-accent;`.
- **Controls:** `ListView`/`TableView`/`ComboBox` take `ObservableList`; every
  `TableColumn` needs `cellValueFactory` (`ReadOnlyStringWrapper`,
  `ReadOnlyIntegerWrapper` for numbers; `PropertyValueFactory` reflects and fails
  silently); `FilteredList` + `SortedList` bound to `table.comparatorProperty()`;
  `setCellFactory`; `getSelectionModel().selectedItemProperty()`.

## Step 3 - Properties and bindings

- UI models: `SimpleStringProperty`, `SimpleIntegerProperty`, `SimpleBooleanProperty`,
  `SimpleObjectProperty`; read-only `ReadOnlyStringWrapper`/`ReadOnlyObjectWrapper`.
- `bind` one-way, `bindBidirectional` two-way (bind a pair once, one-way unless
  write-back); `Bindings.concat`, `createStringBinding`, `createBooleanBinding`,
  `isEmpty`, `not`, `equal`.
- No cycles, no double bind; remove listeners; unbind before manual `set`;
  `new WeakChangeListener<>(listener)` for long-lived models (view keeps listener).
- Records are DTOs mapped to properties; JavaFX properties are not `Serializable`, not
  thread-safe, carry listeners: never in JPA entities, REST DTOs or shared state.
- `FXCollections.observableArrayList(...)`, mutated on the FX thread only; extractor for
  in-place changes; `unmodifiableObservableList` for read-only views; replace a row with
  `list.set(i, newRow)`.

## Step 4 - Packaging and runtime

- **Modular:** `module-info.java` with
  `requires javafx.controls; requires javafx.fxml; opens <pkg> to javafx.fxml;`.
  `jlink`/`mvn javafx:jlink` builds a runtime image; `jpackage` (JDK 17+) makes
  installers; both need JavaFX jmods (SDK or `javafx-jmods`) and build for host OS only.
- **Run:** `mvn javafx:run`, `./gradlew run`; plain `java -jar` non-modular needs
  `--module-path` + `--add-modules javafx.controls,javafx.fxml`. Wrong native jar ->
  "Graphics Device initialization failed"; classifier must match OS and CPU.
- **Swing interop only if unavoidable:** `JFXPanel` (init on EDT, FX via
  `Platform.runLater`), `SwingNode` (Swing via `SwingUtilities.invokeLater`); never
  block one toolkit for the other.

## Step 5 - Testing

- Unit-test view models, services, converters, validation without a toolkit; keep
  controllers thin.
- Toolkit tests: `Platform.startup(latch::countDown)` once per JVM in `@BeforeAll`,
  `Platform.exit()` in `@AfterAll`; no restart after exit; never mix with TestFX.
- FX work via `Platform.runLater` + latch timeout (no `Thread.sleep`); capture
  values/exceptions in `AtomicReference`, assert on the test thread.
- TestFX 4.0.18 (`testfx-junit5`): `@ExtendWith(ApplicationExtension.class)`, `@Start`,
  `FxRobot`, `verifyThat`; needs a display (`xvfb-run` in CI) or Monocle; robot tests
  flaky, keep few.

## Pitfalls models hit

| Trap | Consequence and fix |
|---|---|
| Control, `Scene`, `Stage` off FX thread or before `start` | `IllegalStateException` or corruption; build in `start`/`initialize` or `Platform.runLater` |
| IO, sleep, HTTP, big loop on FX thread | freeze; move to `Task`, `Service` or executor, hop back |
| UI update without `Platform.runLater` | `Not on FX application thread` |
| No `onFailed` on `Task` | failure silent; set `onFailed`, read `getException()` |
| Rerunning a `Task` | `IllegalStateException`; use `Service` or new `Task` |
| `ObservableList` mutated off FX thread | corrupted table; mutate on FX thread |
| Controller not public/no-arg or `@FXML` field `final` | `IllegalAccessException` or null; fix or `setControllerFactory` |
| Missing `opens <pkg> to javafx.fxml` | `IllegalAccessException` in modular apps |
| JavaFX 25 on JDK 17/21 | `UnsupportedClassVersionError` (class file 67.0); use 21 LTS |
| Column without `cellValueFactory` | empty column |
| Listener/binding never removed | leak, stale updates; unbind, weak listener, no static `Stage` |
| JavaFX properties in DTOs or JPA entities | serialization/thread failures; records/POJOs + adapters |
| Swing and JavaFX threads mixed | deadlock; `JFXPanel`/`SwingNode`, each on its own thread |

## Self-check

- [ ] OpenJFX matches JDK (21 LTS on 17/21, 25 LTS on 23+).
- [ ] Scene graph and shown `ObservableList`s mutate only on the FX thread; no blocking.
- [ ] Every `Task` has `onFailed`; `cancel(true)` + `isCancelled()`; pools/timers closed
  in `stop()`.
- [ ] FXML: non-final fields, no-arg or factory, `opens ... to javafx.fxml`; thin
  controller.
- [ ] Bindings one-way, no cycles, listeners removed or weak, unbound before manual set.
- [ ] Records property-free; filtered/sorted tables use `FilteredList`/`SortedList`.
- [ ] Layout via panes and grow constraints; CSS via stylesheet and classes.
- [ ] Toolkit tests use latch + timeout, no sleeps; TestFX isolated from
  `Platform.startup`.

## References

| Load | When |
|---|---|
| `references/patterns.md` | Examples 1-11 and bug -> fix table |
