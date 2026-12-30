# JavaFX 21 - Worked Examples

Compiled (`javac --release 17 -Xlint:all`, OpenJFX 21, JUnit 5.14.4); FXML/CSS loaded at runtime; TestFX compiled only; rules: `../SKILL.md`.

## Common bug -> fix

| Bug | Fix | Ex |
|---|---|---|
| Node touched off the FX thread | only the FX thread mutates live nodes | 4, 6 |
| IO, sleep or compute on the FX thread | move it to `Task`, `Service` or an executor | 4, 5, 6 |
| Task fails silently | set `onFailed`, read `getException()` | 4, 5 |
| Task run twice | `Task` is one-shot; use `Service.restart()` | 4, 5 |
| `UnsupportedClassVersionError` (67.0) | JavaFX 25 needs JDK 23+; use 21 LTS on 17/21 | 11 |
| FXML controller null or `IllegalAccessException` | no-arg controller, non-final `@FXML`, `opens ... to javafx.fxml` | 2 |
| TableView column empty | set `cellValueFactory` | 3 |
| Listener leak, stale update | unbind, `WeakChangeListener`, no static `Stage` | 4, 7 |
| JavaFX properties in entities or DTOs | records/POJOs outside, adapters in the view model | 3, 7 |
| `Toolkit not initialized` in a test | `Platform.startup` or TestFX once per JVM | 10 |
| Exception on FX thread | an event handler or `runLater` lambda threw; catch inside | 10 |

## 1. Minimal Application

`launch` starts the toolkit and calls `start(Stage)` on the FX thread; no scene graph code in `main`.

```java
package ex1;

import javafx.application.Application;
import javafx.application.Platform;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public final class HelloApp extends Application {
    @Override
    public void start(Stage stage) {
        Platform.setImplicitExit(true); // default; false keeps the JVM alive after the last window closes
        Label status = new Label("Ready");
        Button close = new Button("Close");
        close.setOnAction(e -> Platform.exit());
        stage.setTitle("Hello");
        stage.setScene(new Scene(new VBox(12, status, close), 320, 200));
        stage.show();
    }

    public static void main(String[] args) { launch(args); }
}
```

## 2. FXML, controller, module

Resources in package `ex2`. FXMLLoader injects non-final `@FXML` fields, runs `initialize()` on the FX thread; `getController()` works after `load()`. Bundle: `login.title`, `login.user`, `login.submit`.

`login.fxml`, `LoginController.java`, `App.java`, `module-info.java` (non-modular app: add `--add-modules javafx.controls,javafx.fxml`):

```xml
<?import javafx.scene.control.Button?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.TextField?>
<?import javafx.scene.layout.VBox?>
<VBox xmlns="http://javafx.com/javafx/21" xmlns:fx="http://javafx.com/fxml/1"
      fx:controller="ex2.LoginController" spacing="8" prefWidth="280">
    <Label fx:id="title" text="%login.title"/>
    <TextField fx:id="userField" promptText="%login.user"/>
    <Button fx:id="submitButton" text="%login.submit" onAction="#onSubmit" defaultButton="true"/>
</VBox>
```

```java
package ex2;

import javafx.fxml.FXML;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.TextField;

public final class LoginController {
    @FXML private Label title;
    @FXML private TextField userField;
    @FXML private Button submitButton;

    @FXML
    private void initialize() {
        submitButton.disableProperty().bind(userField.textProperty().isEmpty());
    }

    public void prefill(String user) { userField.setText(user); }

    @FXML
    private void onSubmit() {
        title.setText("Hello " + userField.getText().strip());
    }
}
```

```java
package ex2;

import java.io.IOException;
import java.net.URL;
import java.util.Objects;
import java.util.ResourceBundle;
import javafx.application.Application;
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;

public final class App extends Application {
    @Override
    public void start(Stage stage) throws IOException {
        URL fxml = Objects.requireNonNull(App.class.getResource("/ex2/login.fxml"), "missing /ex2/login.fxml");
        FXMLLoader loader = new FXMLLoader(fxml);
        loader.setResources(ResourceBundle.getBundle("ex2.messages"));
        Parent root = loader.load();
        LoginController controller = loader.getController(); // non-null only after load()
        controller.prefill("ada");
        stage.setScene(new Scene(root));
        stage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

```java
module demo.login {
    requires javafx.controls;
    requires javafx.fxml;
    opens ex2 to javafx.fxml; // FXMLLoader needs reflective access to controllers and @FXML fields
}
```

## 3. TableView + record

Row: `record Person(String name, int age) {}`. `cellValueFactory` returns an observable per cell; edit via `people.set(i, new Person(...))`, filter via `filtered.setPredicate(...)`. Prefer the lambda: `PropertyValueFactory` reflects and fails silently.

```java
package ex3;

import javafx.beans.property.ReadOnlyIntegerWrapper;
import javafx.beans.property.ReadOnlyStringWrapper;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.collections.transformation.FilteredList;
import javafx.collections.transformation.SortedList;
import javafx.fxml.FXML;
import javafx.scene.control.TableColumn;
import javafx.scene.control.TableView;

public final class PersonTableController {
    @FXML private TableView<Person> table;
    @FXML private TableColumn<Person, String> nameColumn;
    @FXML private TableColumn<Person, Integer> ageColumn;
    private final ObservableList<Person> people = FXCollections.observableArrayList(
            new Person("Ada", 36), new Person("Alan", 41), new Person("Grace", 45));

    @FXML
    private void initialize() {
        nameColumn.setCellValueFactory(cell -> new ReadOnlyStringWrapper(cell.getValue().name()));
        ageColumn.setCellValueFactory(cell -> new ReadOnlyIntegerWrapper(cell.getValue().age()).asObject());
        FilteredList<Person> filtered = new FilteredList<>(people, p -> true);
        SortedList<Person> sorted = new SortedList<>(filtered);
        sorted.comparatorProperty().bind(table.comparatorProperty());
        table.setItems(sorted);
    }
}
```

## 4. Task

`call()` runs on the worker; `updateProgress`/`updateMessage` are coalesced onto the FX thread, where terminal handlers run. Without `onFailed` the exception vanishes; the daemon thread does not keep the JVM alive.

```java
package ex4;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import javafx.concurrent.Task;
import javafx.fxml.FXML;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.ProgressBar;

public final class ExportController {
    @FXML private ProgressBar progress;
    @FXML private Label message;
    @FXML private Button cancelButton;

    @FXML
    private void onExport() {
        List<String> rows = List.of("1,Ada", "2,Alan", "3,Grace");
        Task<Path> task = new Task<>() {
            @Override
            protected Path call() throws IOException {
                Path output = Path.of("export.csv");
                try (var writer = Files.newBufferedWriter(output)) {
                    for (int i = 0; i < rows.size(); i++) {
                        if (isCancelled()) {
                            return null;
                        }
                        writer.write(rows.get(i));
                        writer.newLine();
                        updateProgress(i + 1, rows.size());
                        updateMessage("Exported " + (i + 1) + " of " + rows.size());
                    }
                }
                return output;
            }
        };
        progress.progressProperty().bind(task.progressProperty());
        message.textProperty().bind(task.messageProperty());
        cancelButton.disableProperty().bind(task.runningProperty().not());
        cancelButton.setOnAction(e -> task.cancel(true));
        task.setOnSucceeded(e -> finish("Done: " + task.getValue(), 1));
        task.setOnFailed(e -> finish("Failed: " + task.getException().getMessage(), 0));
        task.setOnCancelled(e -> finish("Cancelled", 0));
        Thread worker = new Thread(task, "export");
        worker.setDaemon(true);
        worker.start();
    }

    private void finish(String text, double value) {
        progress.progressProperty().unbind();
        message.textProperty().unbind();
        cancelButton.disableProperty().unbind();
        cancelButton.setDisable(true);
        progress.setProgress(value);
        message.setText(text);
    }
}
```

## 5. Service

`Service` creates a `Task` per `start()`/`restart()` and exposes `value`, `progress`, `message`, `state`. Capture inputs per task; pass an executor you shut down.

```java
package ex5;

import java.util.List;
import java.util.concurrent.Executor;
import java.util.stream.IntStream;
import javafx.concurrent.Service;
import javafx.concurrent.Task;

public final class SearchService extends Service<List<String>> {
    private static final System.Logger LOG = System.getLogger("ex5.SearchService");

    private String query = "";

    public SearchService(Executor executor) {
        setExecutor(executor);
        setOnFailed(e -> LOG.log(System.Logger.Level.ERROR, "search failed", getException()));
    }

    public void search(String newQuery) {
        query = newQuery;
        restart(); // cancels the running task, creates a new one and starts it
    }

    @Override
    protected Task<List<String>> createTask() {
        String captured = query; // one query per task; search() may change the field while this task runs
        return new Task<>() {
            @Override
            protected List<String> call() {
                return IntStream.range(0, 5).mapToObj(i -> captured + "#" + i).toList();
            }
        };
    }
}
```

## 6. ExecutorService + runLater

Plain blocking work: catch failures, then `Platform.runLater`, e.g. `loader.run(() -> repo.findAll(), this::showRows, this::showError)`. Close the pool in `Application.stop()`.

```java
package ex6;

import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.function.Consumer;
import javafx.application.Platform;

public final class BackgroundLoader implements AutoCloseable {
    private final ExecutorService pool = Executors.newSingleThreadExecutor(runnable -> {
        Thread thread = new Thread(runnable, "loader");
        thread.setDaemon(true);
        return thread;
    });

    public <T> void run(Callable<T> work, Consumer<T> onSuccess, Consumer<Throwable> onFailure) {
        pool.submit(() -> {
            try {
                T result = work.call();
                runOnFxThread(() -> onSuccess.accept(result));
            } catch (Exception error) {
                runOnFxThread(() -> onFailure.accept(error));
            }
        });
    }

    static void runOnFxThread(Runnable action) {
        if (Platform.isFxApplicationThread()) {
            action.run();
        } else {
            Platform.runLater(action);
        }
    }

    @Override
    public void close() {
        pool.shutdownNow();
    }
}
```

## 7. Properties, bindings

`bind` is one-way, `bindBidirectional` writes both sides; bind a pair once. `WeakChangeListener` stops a long-lived model pinning the view (the view holds the listener). Unbind before manual sets.

```java
package ex7;

import javafx.beans.binding.Bindings;
import javafx.beans.property.SimpleStringProperty;
import javafx.beans.property.StringProperty;
import javafx.beans.value.ChangeListener;
import javafx.beans.value.WeakChangeListener;
import javafx.scene.control.Label;
import javafx.scene.control.TextField;

public final class ProfileForm {
    private final StringProperty firstName = new SimpleStringProperty("");
    private final StringProperty lastName = new SimpleStringProperty("");

    public void bind(TextField firstField, TextField lastField, Label preview) {
        firstField.textProperty().bindBidirectional(firstName);
        lastField.textProperty().bindBidirectional(lastName);
        preview.textProperty().bind(Bindings.createStringBinding(
                () -> (firstName.get() + " " + lastName.get()).strip(), firstName, lastName));
    }
}

final class RowView {
    private final Label label = new Label();
    private final ChangeListener<String> onNameChange = (obs, old, value) -> label.setText(value);

    RowView(StringProperty modelName) {
        // view keeps the listener strongly; the model does not keep the view alive
        modelName.addListener(new WeakChangeListener<>(onNameChange));
    }
}
```

## 8. CSS

`-app-accent` is a looked-up color from `.root`. `:hover` comes from the skin; `:invalid` is toggled via `pseudoClassStateChanged`. Style via classes, not `setStyle`.

`app.css`, `StyledApp.java`:

```css
.root {
    -app-accent: #2f6fd0;
    -fx-background-color: #f4f6fa;
    -fx-font-size: 13px;
}
.card {
    -fx-padding: 16px;
    -fx-spacing: 8px;
    -fx-background-color: white;
    -fx-background-radius: 8px;
}
.primary {
    -fx-background-color: -app-accent;
    -fx-text-fill: white;
}
.primary:invalid {
    -fx-border-color: #c0392b;
    -fx-border-width: 2px;
}
```

```java
package ex8;

import java.net.URL;
import java.util.Objects;
import javafx.application.Application;
import javafx.css.PseudoClass;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.TextField;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public final class StyledApp extends Application {
    private static final PseudoClass INVALID = PseudoClass.getPseudoClass("invalid");

    @Override
    public void start(Stage stage) {
        TextField email = new TextField();
        Button save = new Button("Save");
        save.getStyleClass().add("primary");
        email.textProperty().addListener((obs, old, value) ->
                save.pseudoClassStateChanged(INVALID, !value.contains("@")));
        VBox card = new VBox(8, email, save);
        card.getStyleClass().add("card");
        Scene scene = new Scene(card, 320, 180);
        URL css = Objects.requireNonNull(StyledApp.class.getResource("/ex8/app.css"), "missing /ex8/app.css");
        scene.getStylesheets().add(css.toExternalForm());
        stage.setScene(scene);
        stage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

## 9. Timeline, PauseTransition

Handlers run on the FX thread, keep them short. `Timeline` repeats; `PauseTransition` fires once, `playFromStart` restarts the debounce. Stop at window close.

```java
package ex9;

import java.time.LocalTime;
import javafx.animation.KeyFrame;
import javafx.animation.PauseTransition;
import javafx.animation.Timeline;
import javafx.scene.control.Label;
import javafx.util.Duration;

public final class Ticker {
    private final Timeline timeline;
    private final PauseTransition debounce = new PauseTransition(Duration.millis(300));

    public Ticker(Label clock, Runnable save) {
        timeline = new Timeline(new KeyFrame(Duration.seconds(1),
                e -> clock.setText(LocalTime.now().withNano(0).toString())));
        timeline.setCycleCount(Timeline.INDEFINITE);
        debounce.setOnFinished(e -> save.run());
    }

    public void start() { timeline.play(); }

    public void stop() { timeline.stop(); debounce.stop(); }

    public void textChanged() { debounce.playFromStart(); } // restart the delay on every keystroke
}
```

## 10. Tests

`ViewModelFxTest` starts the toolkit once per JVM, runs work via `runLater` + latch, asserts outside the lambda (exceptions there bypass the test). `GreetingViewTest` needs `testfx-junit5:4.0.18` and a display or xvfb/Monocle; robot tests are flakiest.

`ViewModelFxTest.java`, `GreetingViewTest.java`:

```java
package ex10;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicReference;
import javafx.application.Platform;
import javafx.beans.property.SimpleStringProperty;
import javafx.beans.property.StringProperty;
import org.junit.jupiter.api.AfterAll;
import org.junit.jupiter.api.BeforeAll;
import org.junit.jupiter.api.Test;

class ViewModelFxTest {
    @BeforeAll
    static void startToolkit() throws InterruptedException {
        CountDownLatch started = new CountDownLatch(1);
        Platform.startup(started::countDown); // once per JVM; never alongside TestFX startup
        assertTrue(started.await(10, TimeUnit.SECONDS), "FX toolkit did not start");
    }

    @AfterAll
    static void stopToolkit() {
        Platform.exit(); // the toolkit cannot be restarted in this JVM
    }

    @Test
    void concatBindingUpdatesOnFxThread() throws InterruptedException {
        StringProperty name = new SimpleStringProperty("");
        AtomicReference<String> seen = new AtomicReference<>();
        CountDownLatch done = new CountDownLatch(1);
        Platform.runLater(() -> {
            name.set("Ada");
            seen.set(name.concat("!").get());
            done.countDown();
        });
        assertTrue(done.await(10, TimeUnit.SECONDS), "FX action did not finish");
        assertEquals("Ada!", seen.get());
    }
}
```

```java
package ex10;

import static org.testfx.api.FxAssert.verifyThat;
import static org.testfx.matcher.control.LabeledMatchers.hasText;

import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.control.TextField;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.testfx.api.FxRobot;
import org.testfx.framework.junit5.ApplicationExtension;
import org.testfx.framework.junit5.Start;

@ExtendWith(ApplicationExtension.class) // needs a display or xvfb/Monocle
class GreetingViewTest {
    @Start
    private void start(Stage stage) {
        Label greeting = new Label("Ready");
        greeting.setId("greeting");
        TextField name = new TextField();
        name.setId("name");
        Button greet = new Button("Greet");
        greet.setOnAction(e -> greeting.setText("Hello " + name.getText().strip()));
        stage.setScene(new Scene(new VBox(8, name, greet, greeting), 280, 160));
        stage.show();
    }

    @Test
    void greetsEnteredName(FxRobot robot) {
        robot.clickOn("#name").write("Ada");
        robot.clickOn("Greet");
        verifyThat("#greeting", hasText("Hello Ada"));
    }
}
```

## 11. Build and run

Maven resolves the native classifier via an OS profile in the OpenJFX POM (`-Djavafx.platform=linux` cross-builds); Gradle plugin 0.1.0 adds classifier and module path; versions in `../SKILL.md`.

```xml
<properties>
  <maven.compiler.release>17</maven.compiler.release>
  <javafx.version>21.0.13.1</javafx.version>
</properties>
<dependencies>
  <dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-controls</artifactId>
    <version>${javafx.version}</version>
  </dependency>
  <dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-fxml</artifactId>
    <version>${javafx.version}</version>
  </dependency>
</dependencies>
<plugin>
  <groupId>org.openjfx</groupId>
  <artifactId>javafx-maven-plugin</artifactId>
  <version>0.0.8</version>
  <configuration><mainClass>demo.HelloApp</mainClass></configuration>
</plugin>
```

`build.gradle`:

```groovy
plugins {
    id 'application'
    id 'org.openjfx.javafxplugin' version '0.1.0'
}
repositories {
    mavenCentral()
}

tasks.withType(JavaCompile).configureEach {
    options.release = 17
}
javafx {
    version = '21.0.13.1'
    modules = ['javafx.controls', 'javafx.fxml']
}
application {
    mainClass = 'demo.HelloApp'
}
```

```bash
mvn javafx:run      # mvn javafx:jlink builds a modular runtime image
./gradlew run       # or: gradle run
```

Modular apps add `module-info.java` (example 2). jlink/jpackage need JavaFX jmods (`javafx-jmods` or SDK); non-modular apps keep JavaFX on the module path.
