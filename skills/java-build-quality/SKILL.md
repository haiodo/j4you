---
name: java-build-quality
description: Build, tooling and code-quality rules for Maven and Gradle Java projects (17, 21, 25 LTS). Use when a task mentions Maven, Gradle, pom.xml, build.gradle, build config, compiler release, toolchain, upgrade Java to 21/25, lint, format, Error Prone, Spotless, Checkstyle, JaCoCo, dependencies audit or CI. Not for writing Java code; use the java skill.
license: MIT
user-invocable: true
metadata:
  version: "1.0.0"
  sources: "emj effective-modern-java (SKILL.md, modern-java.md); decebals maven-dependency-audit.md; decebals java-migration.md corrected against emj; jeffallan spring-boot-setup.md"
---

# Java Build and Quality

Build tooling and quality gates for Java 17, 21 and 25 LTS.
Read Step 1 before editing any build file.
Copy-paste configs: `references/pom-gradle.md`.

## Step 1 - Find the Java baseline

| Where | What to read |
|---|---|
| `pom.xml` | `maven.compiler.release`, `<release>` in `maven-compiler-plugin`, `java.version` (Spring Boot parent; 4.x sets `maven.compiler.release`), `maven.compiler.source/target` |
| `build.gradle(.kts)` | `java.toolchain.languageVersion`, `options.release`, `sourceCompatibility` / `targetCompatibility` |
| Repo and CI | `.java-version`, `.sdkmanrc`, `.tool-versions`, CI `setup-java`, `Dockerfile` |
| Compiler args | `--enable-preview` in Maven `<compilerArgs>` or Gradle `options.compilerArgs` |

**Precedence:** explicit `release` (`maven.compiler.release`, `options.release`) beats the toolchain (`languageVersion`), which beats `JAVA_HOME`.
Toolchain 21 with `options.release = 17` means Java 17.

- `--enable-preview` allows preview features only when present in both compile and run config.
  Absent: preview is off, whatever the JDK.
- MUST use `--release`, never `-source`/`-target` alone: `--release` also rejects APIs newer than N
  (e.g. `List.getFirst()` under 17).
- NEVER raise the declared release of a library other teams consume to use a feature.
  Use a multi-release JAR (`META-INF/versions/N/`) or a `Runtime.version().feature()` check.
- No build file: use the version the user named; else assume Java 17 and say so.

## Maven rules

- **Release:** set `<maven.compiler.release>N</maven.compiler.release>` or `<release>N</release>` on `maven-compiler-plugin`.
  Never let `source/target` drift above `release`.
- **Wrapper:** commit `mvnw`, `mvnw.cmd`, `.mvn/wrapper/`. CI runs `./mvnw -B verify`; locally `./mvnw -q verify`.
- **Enforcer:** `maven-enforcer-plugin` `requireJavaVersion` range `[N,)` matching the release.
- **Tests:** surefire runs `*Test` in `test`; failsafe runs `*IT` in `integration-test` and fails the build in `verify`.
  Name integration tests `*IT`. MUST bind failsafe to both goals, or a failing IT passes the build.
- **JaCoCo:** `prepare-agent` + `report` at `verify`; coverage minimums only when already enforced.
- **Dependencies:** versions come from a BOM (`dependencyManagement` import or Spring Boot parent).
  NEVER `LATEST`, `RELEASE`, version ranges or `SNAPSHOT` in releases.
- **Diagnose:** `./mvnw dependency:tree -Dincludes=groupId:artifactId` shows conflicts;
  `./mvnw dependency:analyze` shows used-undeclared and unused-declared.
- **Audit:** OWASP `dependency-check-maven` in a profile or scheduled job (slow: downloads NVD data), or Dependabot/Renovate.
  SHOULD NOT gate every `verify`.
- **Reproducible builds:** `<project.build.outputTimestamp>` (ISO-8601 or `${SOURCE_DATE_EPOCH}`); without it jars differ.

## Gradle rules

- **Toolchain:** `java { toolchain { languageVersion = JavaLanguageVersion.of(N) } }`.
  Set `options.release = N` on `JavaCompile` tasks (`tasks.withType(JavaCompile).configureEach`).
  `sourceCompatibility` alone does not reject newer APIs.
- **Wrapper:** commit `gradlew`, `gradlew.bat`, `gradle/wrapper/`. CI runs `./gradlew build --no-daemon`.
- `./gradlew test` runs unit tests; `./gradlew check` is the gate; `./gradlew build` includes `check` and `assemble`.
- Version catalog (`gradle/libs.versions.toml`) and dependency locking: optional, use when present, do not migrate.
- JaCoCo plugin: `jacoco { toolVersion = ... }`; `jacocoTestReport` stays a separate task; wire `jacocoTestCoverageVerification` into `check` only when coverage is a gate (snippet in references).
- Error Prone: plugin `net.ltgt.errorprone` plus `errorprone("com.google.errorprone:error_prone_core:...")`.

## Static analysis and formatting

- **Error Prone:** SHOULD for new projects, MUST keep when present.
  Findings fail compile. `error_prone_core` 2.43.0+ needs a JDK 21 compiler; on a 17 toolchain pin 2.42.0.
  **NullAway** optional, only when asked.
- **Checkstyle, SpotBugs, PMD:** only if the project already uses them.
  NEVER add a linter stack unasked; new projects: Error Prone + formatter only.
- **Spotless:** `google-java-format` or the project's existing formatter.
  MUST run on changed files only; repo-wide `spotless:apply` only as a separate commit.
  NEVER reformat unrelated code. The formatter owns line wrapping.
- **Warnings:** add `-Xlint:all` to new compiler config; fix deprecation/removal warnings on upgrades.
  `-Werror` ONLY when the project already has it or the user asks.
- Preview features and preview APIs are off-limits without `--enable-preview`.

## Upgrade workflow (Java 17 / 21 / 25)

Target the next LTS: 17 -> 21 -> 25 stepwise, or direct 17 -> 25.
Direct skips a test round and takes 18-25 at once; choose it unless a framework pins the intermediate LTS.
Libraries consumed by other teams keep their release; raise only the test/runtime JDK
and use a multi-release JAR for newer APIs.

1. Raise `maven.compiler.release` / toolchain / `options.release` in every module, plus CI matrix, Dockerfile, `.java-version`, `.sdkmanrc`.
2. Compile with `-Xlint:all`; fix compile errors, then new warnings. Record each `--add-opens`; drop ones no longer needed.
3. Remove deleted and withdrawn APIs:

| API | Status | Replace with |
|---|---|---|
| `javax.xml.bind`, `javax.xml.ws`, `javax.activation`; Java EE annotations `javax.annotation.Generated`, `PostConstruct`, `PreDestroy`, `Resource` | Removed from the JDK in 11; fail at runtime. `javax.annotation.processing.*` and `javax.annotation.processing.Generated` stay in the JDK | Jakarta artifacts (`jakarta.xml.bind-api` + `jaxb-runtime`, `jakarta.annotation-api`) |
| Security Manager (`AccessController`, `setSecurityManager`) | Permanently disabled in 24 (JEP 486) | OS or container sandboxing |
| `Thread.stop/suspend/resume` | `suspend`/`resume` gone in 23, `stop` in 26 | Interruption, `ReentrantLock` |
| Nashorn (`getEngineByName` returns null) | Removed in 15 | `org.openjdk.nashorn:nashorn-core` or GraalJS |
| `sun.misc.Unsafe` memory access | Deprecated for removal in 23; warns from 24 | `VarHandle`, FFM API (22) |
| `finalize()` | Deprecated for removal in 18 | `AutoCloseable`, `Cleaner` |
| `STR."..."` string templates | Withdrawn, removed in 23 | `formatted`, `String.format` |

4. Scan the built jar and dependency jars with JDK tools (a JDK whose tool knows release N):

   ```bash
   jdeps --multi-release N --jdk-internals target/app.jar
   jdeprscan --release N target/app.jar
   jdeprscan --release N --for-removal target/app.jar
   ```

5. Mechanical idioms: run the java skill's idiom sweep (records, switch expressions, text blocks, `instanceof` patterns)
   apart from the release bump.
6. Large codebase: OpenRewrite `org.openrewrite.java.migrate.UpgradeToJava21` / `UpgradeToJava25` (`rewrite-migrate-java`).
   It also edits build files; review the diff. Command in references.
7. CI MUST run on the minimum supported JDK and on the newest non-LTS JDK (27 as of Dec 2026),
   so removals and new warnings surface early.

**Multi-release JAR (libraries only):** base classes at the lowest release; versioned classes in `META-INF/versions/N/`.
The manifest MUST contain `Multi-Release: true`, or the JVM ignores the versioned classes.
Test the jar on the oldest and newest JDK.

## CI checklist

- [ ] Wrapper committed and used: `./mvnw -B verify` or `./gradlew build --no-daemon`
- [ ] JDK matrix: project baseline (oldest supported LTS, default 17) plus newest non-LTS (27)
- [ ] `setup-java` with `distribution: temurin`, `cache: maven` or `gradle`
- [ ] Unit and integration tests run (`verify` runs failsafe; `build` runs `check`)
- [ ] Warnings fail the build only where `-Werror` or Error Prone is configured; never add `-Werror` in CI only
- [ ] Test and coverage reports published (surefire, failsafe, JaCoCo, Gradle)
- [ ] Dependency audit on a schedule plus Dependabot or Renovate; not blocking every build unless already
- [ ] Reproducible build (`project.build.outputTimestamp`)

## Review checklist (build and tooling changes)

- [ ] `release` unchanged unless the task is an upgrade; `--release` used, no `-source`/`-target` mismatch
- [ ] No preview feature or API without `--enable-preview`
- [ ] Plugin versions pinned and verified to exist; no dynamic versions or snapshots
- [ ] No new tool, coverage gate or `-Werror` added unasked; existing conventions kept
- [ ] Formatter and linter touched changed files only; no unrelated reformat
- [ ] Enforcer range matches the release; wrapper files present
- [ ] Integration tests named `*IT`; failsafe bound to both goals
- [ ] Library release not raised for consumers; multi-release manifest correct
- [ ] CI matrix updated with the release

## Self-check before finishing

- [ ] `./mvnw -B verify` or `./gradlew build` passes at the baseline (or no build exists)
- [ ] Compile ran at the project's release, not the local JDK default
- [ ] Changed build files are valid XML or Gradle; every version verified or left to the parent/BOM
- [ ] State what was skipped or not checked

## References

- `references/pom-gradle.md`: copy-paste Maven and Gradle configs, verified plugin versions, multi-release JAR, dependency audit, OpenRewrite, GitHub Actions.
- java skill: language features and mechanical idioms per release.
