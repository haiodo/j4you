# Maven and Gradle copy-paste configs

Load this file on demand. All blocks below were run together on 2026-12-31 unless marked "not runtime-tested".

Baseline rule: build release/toolchain > user-named version > 17. Every example below uses N = 17 (the default
baseline); for a project on 21 or 25, change the compiler release, the enforcer range, the Gradle toolchain and
release, and the CI matrix together so they all state the same N.

Test setup: Maven 3.9.16, Gradle 9.7.1, Temurin JDK 17.0.21, 21.0.12 and 26.0.2. Maven blocks were verified in one
pom with `surefire` + `failsafe` + `jacoco` + `spotless` + `enforcer` + `Error Prone` at release 17 on JDK 17, 21
and 26 (release 21 and 25 also compile on JDK 21 and 26), and a deliberate Error Prone violation failed the build.
Gradle blocks were verified with Kotlin and Groovy DSL at toolchain 17 and release 17 on a Temurin 17 toolchain
(class file major 61); Error Prone violation failed the build; JaCoCo report and the optional coverage gate ran.

## Versions verified on 2026-12-31

Latest stable on Maven Central / Gradle Plugin Portal on 2026-12-31. Use these as defaults; delete `<version>` when a
parent or BOM manages the artifact; when bumping, check that the new version exists first.

| Artifact | Version | Used for |
|---|---|---|
| `org.apache.maven.plugins:maven-compiler-plugin` | 3.16.0 | release, `-Xlint:all`, Error Prone |
| `org.apache.maven.plugins:maven-surefire-plugin` | 3.7.0 | unit tests (`*Test`) |
| `org.apache.maven.plugins:maven-failsafe-plugin` | 3.7.0 | integration tests (`*IT`) |
| `org.apache.maven.plugins:maven-enforcer-plugin` | 3.8.0 | `requireJavaVersion` |
| `org.apache.maven.plugins:maven-jar-plugin` | 3.5.1 | multi-release manifest |
| `org.apache.maven.plugins:maven-dependency-plugin` | 3.11.0 | `dependency:tree`, `dependency:analyze` |
| `org.codehaus.mojo:versions-maven-plugin` | 2.26.0 | outdated dependency report |
| `org.jacoco:jacoco-maven-plugin` | 0.8.16 | coverage agent and report |
| `com.diffplug.spotless:spotless-maven-plugin` | 3.12.0 | formatting |
| `com.google.errorprone:error_prone_core` | 2.42.0 (JDK 17); 2.54.0 (JDK 21+) | Error Prone; 2.43.0+ is compiled for Java 21 and fails on a JDK 17 build |
| `com.uber.nullaway:nullaway` | 0.14.4 | NullAway (optional, checked in its own test run) |
| `org.owasp:dependency-check-maven` | 13.1.0 | CVE scan (exists; runtime not tested) |
| `org.openrewrite.maven:rewrite-maven-plugin` | 6.46.1 | OpenRewrite runs |
| `org.openrewrite.recipe:rewrite-migrate-java` | 3.42.1 | `UpgradeToJava21`, `UpgradeToJava25` |
| `org.junit:junit-bom` | 6.1.3 | tests (Gradle example) |
| Gradle plugin `com.diffplug.spotless` | 8.12.0 | formatting |
| Gradle plugin `net.ltgt.errorprone` | 5.2.0 | Error Prone |

Note: `maven-compiler-plugin` release is 4.0.0-beta-5 and `maven-jar-plugin` has 4.0.0-beta-2; stay on the stable 3.x versions above.

## Maven

### 1. Baseline: compiler release, encoding, reproducible timestamp

```xml
<properties>
  <maven.compiler.release>17</maven.compiler.release> <!-- baseline 17; use 21 or 25 with the same change everywhere -->
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  <project.build.outputTimestamp>2026-01-01T00:00:00Z</project.build.outputTimestamp>
</properties>
```

`maven.compiler.release` is read by `maven-compiler-plugin` 3.6+. Remove `maven.compiler.source` and
`maven.compiler.target`; Spring Boot starters set `maven.compiler.release` from `java.version`.
To pin the release in the plugin instead of the property (same N):

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <version>3.16.0</version>
  <configuration>
    <release>17</release>
    <compilerArgs>
      <arg>-Xlint:all</arg>
    </compilerArgs>
  </configuration>
</plugin>
```

### 2. Enforcer: fail fast on an old build JDK

Set the range to match the release: `[17,)` for 17, `[21,)` for 21, `[25,)` for 25. The block below matches release 17.

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-enforcer-plugin</artifactId>
  <version>3.8.0</version>
  <executions>
    <execution>
      <id>enforce-java</id>
      <goals><goal>enforce</goal></goals>
      <configuration>
        <rules>
          <requireJavaVersion>
            <version>[17,)</version>
          </requireJavaVersion>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### 3. Surefire and Failsafe: unit tests vs integration tests

Surefire runs `*Test` / `*Tests` in the `test` phase. Failsafe runs `*IT` in `integration-test` and fails the build
in `verify`. Both goals are required: without `verify`, a failing `*IT` leaves a green build.

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-surefire-plugin</artifactId>
  <version>3.7.0</version>
</plugin>
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-failsafe-plugin</artifactId>
  <version>3.7.0</version>
  <executions>
    <execution>
      <goals>
        <goal>integration-test</goal>
        <goal>verify</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

Verified: `AppTest` ran under surefire, `AppIT` under failsafe during `./mvnw verify`.

### 4. JaCoCo

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.16</version>
  <executions>
    <execution>
      <id>prepare-agent</id>
      <goals><goal>prepare-agent</goal></goals>
    </execution>
    <execution>
      <id>report</id>
      <phase>verify</phase>
      <goals><goal>report</goal></goals>
    </execution>
  </executions>
</plugin>
```

Report lands in `target/site/jacoco/`. Add `<check>` with limits only when the project already enforces coverage.

### 5. Spotless with google-java-format

```xml
<plugin>
  <groupId>com.diffplug.spotless</groupId>
  <artifactId>spotless-maven-plugin</artifactId>
  <version>3.12.0</version>
  <configuration>
    <java>
      <googleJavaFormat/>
    </java>
  </configuration>
  <executions>
    <execution>
      <id>spotless-check</id>
      <phase>verify</phase>
      <goals><goal>check</goal></goals>
    </execution>
  </executions>
</plugin>
```

`./mvnw spotless:apply` formats; `./mvnw spotless:check` only checks. Run it on changed files only, or as a separate
commit for a repo-wide format. The formatter owns line wrapping.

### 6. Error Prone (Maven), optional NullAway

Complete compiler plugin block for release 17, verified on JDK 17, 21 and 26 (build passes, a deliberate violation
fails it). `error_prone_core` 2.43.0 and later are compiled for Java 21 (class file major 65) and fail on a JDK 17
build with `UnsupportedClassVersionError`; 2.42.0 is the newest version that runs on JDK 17. On a 21 or 25 baseline
use 2.54.0 (verified on JDK 21 and 26); change `<release>` and the Error Prone version together:

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <version>3.16.0</version>
  <configuration>
    <release>17</release>
    <fork>true</fork>
    <compilerArgs>
      <arg>-Xlint:all</arg>
      <arg>-XDcompilePolicy=simple</arg>
      <arg>-XDaddTypeAnnotationsToSymbol=true</arg>
      <arg>--should-stop=ifError=FLOW</arg>
      <arg>-Xplugin:ErrorProne</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.main=ALL-UNNAMED</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.model=ALL-UNNAMED</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.processing=ALL-UNNAMED</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED</arg>
      <arg>-J--add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED</arg>
      <arg>-J--add-opens=jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED</arg>
      <arg>-J--add-opens=jdk.compiler/com.sun.tools.javac.comp=ALL-UNNAMED</arg>
    </compilerArgs>
    <annotationProcessorPaths>
      <path>
        <groupId>com.google.errorprone</groupId>
        <artifactId>error_prone_core</artifactId>
        <version>2.42.0</version>
      </path>
    </annotationProcessorPaths>
  </configuration>
</plugin>
```

Why each non-obvious line is there:
- `<fork>true</fork>`: `maven-compiler-plugin` passes `-J` options to javac only when forking (stated in its help). Without it, Error Prone fails with `IllegalAccessError` on JDK 16+.
- `-J--add-exports` / `-J--add-opens`: Error Prone is a javac plugin and needs access to `jdk.compiler` internals.
- `--should-stop=ifError=FLOW` and `-XDaddTypeAnnotationsToSymbol=true`: required by `error_prone_core` 2.54.0 on JDK 21+ and accepted by 2.42.0 on JDK 17, 21 and 26; the plugin's error message names the option it wants if you change versions.
- `-Xlint:all`: plain javac lint alongside Error Prone. Drop it only if the project already sets compiler args elsewhere.

Optional NullAway (tested with 2.42.0 on JDK 17 and with 2.54.0 on JDK 21; detected a null dereference as an error):
change the `-Xplugin` line and add the `nullaway` path next to `error_prone_core`.

```xml
<arg>-Xplugin:ErrorProne -Xep:NullAway:ERROR -XepOpt:NullAway:AnnotatedPackages=com.example</arg>
```

```xml
<path>
  <groupId>com.uber.nullaway</groupId>
  <artifactId>nullaway</artifactId>
  <version>0.14.4</version>
</path>
```

Coordinate is `com.uber.nullaway:nullaway` (not `com.uber:nullaway`).

### 7. Multi-release JAR (Maven)

Base code at the lowest release (17), versioned code in `src/main/java21` with the same fully qualified class names,
`Multi-Release: true` in the manifest. Verified: `jar tf` showed `demo/App.class` and `META-INF/versions/21/demo/App.class`,
manifest contained `Multi-Release: true`, and the base compile stayed at release 17.

```xml
<properties>
  <maven.compiler.release>17</maven.compiler.release>
</properties>

<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <version>3.16.0</version>
  <configuration>
    <release>${maven.compiler.release}</release>
  </configuration>
  <executions>
    <execution>
      <id>compile-java21</id>
      <phase>compile</phase>
      <goals><goal>compile</goal></goals>
      <configuration>
        <release>21</release>
        <compileSourceRoots>
          <compileSourceRoot>${project.basedir}/src/main/java21</compileSourceRoot>
        </compileSourceRoots>
        <multiReleaseOutput>true</multiReleaseOutput>
      </configuration>
    </execution>
  </executions>
</plugin>

<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-jar-plugin</artifactId>
  <version>3.5.1</version>
  <configuration>
    <archive>
      <manifestEntries>
        <Multi-Release>true</Multi-Release>
      </manifestEntries>
    </archive>
  </configuration>
</plugin>
```

Gradle manifest part (verified: manifest contains `Multi-Release: true`):

```kotlin
tasks.jar {
    manifest {
        attributes["Multi-Release"] = "true"
    }
}
```

The versioned classes must be compiled into `META-INF/versions/21/` yourself (extra source set or task output);
Gradle has no one-line equivalent of Maven's `multiReleaseOutput`.

### 8. OWASP dependency-check profile (not runtime-tested)

Plugin version exists on Maven Central; the scan downloads the NVD database on first run, which is slow and needs
network access. Keep it out of the default `verify`.

```xml
<profile>
  <id>audit</id>
  <build>
    <plugins>
      <plugin>
        <groupId>org.owasp</groupId>
        <artifactId>dependency-check-maven</artifactId>
        <version>13.1.0</version>
        <configuration>
          <failBuildOnCVSS>7</failBuildOnCVSS>
        </configuration>
      </plugin>
    </plugins>
  </build>
</profile>
```

```bash
./mvnw -Paudit org.owasp:dependency-check-maven:check
```

Report: `target/dependency-check-report.html`.

## Dependency audit commands

Maven:

```bash
# conflicts and why a version was chosen
./mvnw dependency:tree
./mvnw dependency:tree -Dincludes=org.slf4j
# used-undeclared and unused-declared dependencies
./mvnw dependency:analyze
# outdated dependencies and plugins (versions-maven-plugin 2.26.0 exists; not runtime-tested here)
./mvnw org.codehaus.mojo:versions-maven-plugin:2.26.0:display-dependency-updates
./mvnw org.codehaus.mojo:versions-maven-plugin:2.26.0:display-plugin-updates
# CVE scan
./mvnw -Paudit org.owasp:dependency-check-maven:check
```

Gradle:

```bash
./gradlew dependencies --configuration runtimeClasspath
./gradlew dependencyInsight --dependency slf4j --configuration runtimeClasspath
```

Update policy: patch updates freely, minor with tests, major with a migration plan. Security fixes first.
`mvn versions:use-latest-releases` is aggressive; prefer one dependency at a time.

## OpenRewrite upgrade command

Verified: ran against the test pom, changed `maven.compiler.release` from 21 to 25, also rewrote `System.out` calls
to `IO.print` in source. Review the diff like any other change.

```bash
./mvnw -U org.openrewrite.maven:rewrite-maven-plugin:6.46.1:run \
  -Drewrite.recipeArtifactCoordinates=org.openrewrite.recipe:rewrite-migrate-java:3.42.1 \
  -Drewrite.activeRecipes=org.openrewrite.java.migrate.UpgradeToJava25
```

Use `org.openrewrite.java.migrate.UpgradeToJava21` for 21. Recipe names verified inside `rewrite-migrate-java-3.42.1.jar`.

## Gradle Kotlin DSL (complete, verified)

Gradle 9.7.1 with a Temurin 17 toolchain: `gradle build` passed; bytecode major version 61 (toolchain 17, release 17);
Error Prone failed the build on a deliberate violation; `jacocoTestReport` and `spotlessCheck` ran.

```kotlin
plugins {
    java
    jacoco
    id("com.diffplug.spotless") version "8.12.0"
    id("net.ltgt.errorprone") version "5.2.0"
}

group = "com.example"
version = "1.0.0"

val javaRelease = 17 // baseline 17; use 21 or 25 with the same change everywhere

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(javaRelease)
    }
}

tasks.withType<JavaCompile>().configureEach {
    options.release = javaRelease
    options.compilerArgs.add("-Xlint:all")
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation(platform("org.junit:junit-bom:6.1.3"))
    testImplementation("org.junit.jupiter:junit-jupiter")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    errorprone("com.google.errorprone:error_prone_core:2.42.0") // newest version that runs on JDK 17; 2.54.0 needs JDK 21+
}

tasks.test {
    useJUnitPlatform()
}

jacoco {
    toolVersion = "0.8.16"
}

tasks.jacocoTestReport {
    reports {
        xml.required = true
        html.required = true
    }
}

spotless {
    java {
        googleJavaFormat()
    }
}
```

- `testRuntimeOnly("org.junit.platform:junit-platform-launcher")` is required on Gradle 9 to run JUnit tests.
- `net.ltgt.errorprone` supplies the javac exports automatically; no `-J--add-exports` needed.
- JDK `javaRelease` must be installed (Gradle finds JDKs in `/Library/Java/JavaVirtualMachines`, SDKMAN, etc.); the toolchain and `options.release` use the same value, so they cannot disagree.
- `jacocoTestReport` is a separate task (`./gradlew jacocoTestReport`); `check` does not depend on it in this block.

## Gradle Groovy DSL (complete, verified)

Same test result as the Kotlin DSL above.

```groovy
plugins {
    id 'java'
    id 'jacoco'
    id 'com.diffplug.spotless' version '8.12.0'
    id 'net.ltgt.errorprone' version '5.2.0'
}

group = 'com.example'
version = '1.0.0'

def javaRelease = 17 // baseline 17; use 21 or 25 with the same change everywhere

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(javaRelease)
    }
}

tasks.withType(JavaCompile).configureEach {
    options.release = javaRelease
    options.compilerArgs << '-Xlint:all'
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation platform('org.junit:junit-bom:6.1.3')
    testImplementation 'org.junit.jupiter:junit-jupiter'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
    errorprone 'com.google.errorprone:error_prone_core:2.42.0' // newest version that runs on JDK 17; 2.54.0 needs JDK 21+
}

tasks.named('test') {
    useJUnitPlatform()
}

jacoco {
    toolVersion = '0.8.16'
}

tasks.named('jacocoTestReport') {
    reports {
        xml.required = true
        html.required = true
    }
}

spotless {
    java {
        googleJavaFormat()
    }
}
```

## Optional Gradle coverage gate

Base examples above keep `jacocoTestReport` as a separate task. Wire coverage verification into `check` only when the
project enforces coverage. Verified on Gradle 9.7.1: `./gradlew check` ran tests first, failed when instruction
coverage was below the limit, and passed when above.

Kotlin DSL:

```kotlin
tasks.jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = "0.80".toBigDecimal()
            }
        }
    }
}

tasks.check {
    dependsOn(tasks.jacocoTestCoverageVerification)
}
```

Groovy DSL:

```groovy
jacocoTestCoverageVerification {
    violationRules {
        rule {
            limit {
                minimum = 0.80
            }
        }
    }
}

tasks.named('check') {
    dependsOn tasks.named('jacocoTestCoverageVerification')
}
```

## GitHub Actions (syntax-checked only, not run on CI)

Maven, default baseline release 17. Matrix = oldest supported LTS (17) plus newest non-LTS (27 as of Dec 2026).
For a 21 or 25 target, change the matrix to `["21", "27"]` or `["25", "27"]` together with the release and enforcer range.

```yaml
name: build
on:
  push:
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        # oldest supported LTS (project baseline) and newest non-LTS (27 as of Dec 2026)
        java: ["17", "27"]
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: ${{ matrix.java }}
          cache: maven
      - run: ./mvnw -B verify
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: reports-java-${{ matrix.java }}
          path: |
            target/surefire-reports/
            target/failsafe-reports/
            target/site/jacoco/
```

Gradle variant of the job steps:

```yaml
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: ${{ matrix.java }}
          cache: gradle
      - run: ./gradlew build --no-daemon
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: reports-java-${{ matrix.java }}
          path: |
            build/reports/tests/
            build/reports/jacoco/
```

Majors used here (`checkout@v7`, `setup-java@v6`, `upload-artifact@v7`) were current as of Dec 2026. Check for a newer major before copying.
