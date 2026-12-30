# j4you

Collection of Agent Skills for Java, targeting Java 17 and the later LTS releases (21, 25). The skills give coding agents (Claude Code, OpenCode and other Agent Skills clients) practical Java guidance: language features, standard libraries, build and quality tooling, frameworks, desktop UI and native interop. Each skill is a small `SKILL.md` with overview, rules and checklists; detailed material lives in `references/` and is loaded on demand.

## Skill map

| Skill | When to load | Contents |
|-------|--------------|----------|
| `java` | Any Java task: write, read, review, refactor, upgrade | Java 17/21/25 baseline, release detection, version gates, defaults, pitfalls, workflows; references: `modern-java.md`, `effective-java.md`, `idioms.md` |
| `java-concurrency` | Threads, executors, virtual threads, async, locks | Virtual threads, executors, `CompletableFuture`, locks and atomics, concurrent collections, deadlines, shutdown, context (`ThreadLocal`/`ScopedValue`); references split by executors vs async and locks |
| `java-testing` | Writing or fixing tests, flaky tests | JUnit 5/6 (Jupiter), AssertJ, Mockito, Testcontainers, Awaitility, deterministic and concurrency tests; references with worked examples |
| `java-build-quality` | Build files, compiler, analysis, coverage, CI | Maven and Gradle, compiler `release`/toolchains, Enforcer, Surefire/Failsafe, JaCoCo, Error Prone, Spotless, Checkstyle, dependency audit, upgrade workflow, CI; `references/pom-gradle.md` |
| `java-spring` | Spring Boot or Spring Framework code | Spring Boot 3.x/4.x, Spring Framework 6/7 on Java 17+: DI, MVC, transactions, JPA/Hibernate, WebFlux, Security, Actuator/logging, tests, Boot 3 vs 4 differences; references: setup, jpa, webflux, security, testing |
| `java-quarkus` | Quarkus apps and extensions | Quarkus 3.x (Java 17+) and 4.x (Java 21+): CDI, REST, Panache, Mutiny, config, logging, tests/Dev Services, native; references split REST/Panache vs reactive/testing |
| `java-architecture` | Design, packages, boundaries, API shape, refactoring | Pragmatic architecture: boundaries, domain modeling with records/sealed/enums, ports and adapters, API design, SOLID, patterns, refactoring; `references/solid.md`, `references/patterns.md` |
| `java-swing` | Swing/AWT desktop UI | EDT threading (`invokeLater`/`invokeAndWait`, `SwingWorker`, never block EDT), components/layouts, `JTable`/`TableModel`, dialogs/actions, resources/leaks, testing; `references/patterns.md` |
| `java-javafx` | JavaFX desktop UI | JavaFX 21 LTS on Java 17 (JavaFX 25 requires JDK 23+): Application/Stage/Scene, FXML/controllers, properties/bindings, `TableView`/`ObservableList`, `Task`/`Service`/`Platform.runLater`, CSS, jlink/jpackage, testing; `references/patterns.md` |
| `java-eclipse-swt` | SWT/JFace/Eclipse RCP | Display UI thread/asyncExec/syncExec, widget/resource lifecycle, layouts/viewers, Jobs/rules/families/cancel, IWorkspace, commands/handlers, e4 parts, Tycho/MANIFEST/API tooling, tests; `references/swt-jface.md`, `references/eclipse-rcp.md`. Eclipse 4.38-4.41 need Java 21, 4.42+ Java 25; Java 17 projects pin older target/BREE |
| `java-performance` | Benchmarks, profiling, GC/JVM tuning | JMH, JFR and async-profiler, GC choice (G1/ZGC/Shenandoah/Parallel/Serial) with 17/21/25/27 gates, heap/JVM flags, performance smells; `references/jmh.md`, `references/gc-tuning.md`, `references/profiling.md` |
| `java-native` | Native interop from Java | FFM API (final in Java 22, preferred on 22+), JNI (legacy/Java 17, `--enable-native-access` from 24), JNA 5.19.x (Java 17 simple calls), JNR-FFI, JNI Invocation API, decision table; `references/ffm.md`, `references/jni.md`, `references/jna.md` |

## How to use

Agents discover skills automatically from `~/.agents/skills` or `~/.claude/skills`. Install by symlinking each skill folder (repo convention for Claude uses the relative target `../../.agents/skills/<name>`):

```bash
for d in /Users/haiodo/Develop/private/j4you/skills/*; do
  ln -sfn "$d" "$HOME/.agents/skills/$(basename "$d")"
  ln -sfn "../../.agents/skills/$(basename "$d")" "$HOME/.claude/skills/$(basename "$d")"
done
```

Adjust if your `~/.claude/skills` layout differs.

## Design principles

- Detect the project baseline before writing code.
- Default to Java 17 when the baseline is unknown.
- Never use features above the declared `release`; preview features only with `--enable-preview` and the matching release.
- Progressive disclosure: small `SKILL.md`, detailed material in `references/` loaded on demand.
- Skills split by topic so each one stays cheap in context.
- Examples verified where possible with `javac --release 17`, `21` or `25`, or against real Spring, JUnit, OpenJFX, Eclipse and native jars; Quarkus examples are checked against docs/source, not compiled.
- BAD/GOOD pairs and checklists help weaker models avoid common mistakes.

## Sources and licenses

Content was rewritten, adapted and verified, not copied wholesale.

- `affaan-m/ECC` - `skills/java-coding-standards` (MIT)
- `jeffallan/claude-skills` - `java-architect` and its references (MIT)
- `adityamparikh/effective-modern-java` (Apache-2.0)
- `decebals/claude-code-java` skills (MIT)
- OpenJDK JEPs and docs, including JEP 454 and JEP 472 (FFM and native access); OpenJDK GC tuning guide; JMH docs; OpenJFX/Gluon docs
- Effective Java, 3rd edition (Bloch) concepts; Java Performance, 2nd edition (Scott Oaks), local PDF
- Local Java codebases mined for real examples: `eclipse.jdt.core`, `eclipse.jdt.ui`, `eclipse.platform`, `eclipse.platform.ui`, `eclipse.platform.swt` (SWT/JFace/RCP material, Java 17 and 21)
- `samber/cc-skills-golang` - inspiration for the skill family structure

## Layout

```text
skills/
  java/                 SKILL.md, references/{modern-java,effective-java,idioms}.md
  java-concurrency/     SKILL.md, references/{executors,async-locks}.md
  java-testing/         SKILL.md, references/{unit-patterns,integration-patterns}.md
  java-build-quality/   SKILL.md, references/pom-gradle.md
  java-spring/          SKILL.md, references/{setup,jpa,webflux,security,testing}.md
  java-quarkus/         SKILL.md, references/{rest-panache,reactive-testing}.md
  java-architecture/    SKILL.md, references/{solid,patterns}.md
  java-swing/           SKILL.md, references/patterns.md
  java-javafx/          SKILL.md, references/patterns.md
  java-eclipse-swt/     SKILL.md, references/{swt-jface,eclipse-rcp}.md
  java-performance/     SKILL.md, references/{jmh,gc-tuning,profiling}.md
  java-native/          SKILL.md, references/{ffm,jni,jna}.md
```
