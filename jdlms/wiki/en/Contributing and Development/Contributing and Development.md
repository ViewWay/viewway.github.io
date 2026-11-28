<meta charset="utf-8">
<style>
body{max-width:980px;margin:0 auto;padding:20px 24px 64px;font:16px/1.65 -apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei",Helvetica,Arial,sans-serif;color:#1f2328;background:#fff}
a{color:#0969da}
.wiki-nav{font-size:14px;color:#59636e;border-bottom:1px solid #d1d9e0;padding-bottom:8px;margin-bottom:20px}
.wiki-nav a{text-decoration:none}
pre,code{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
pre{background:#f6f8fa;padding:14px 16px;border-radius:8px;overflow:auto;font-size:14px}
code{background:#f6f8fa;padding:1px 5px;border-radius:4px}
pre code{background:none;padding:0}
table{border-collapse:collapse}th,td{border:1px solid #d1d9e0;padding:6px 10px}th{background:#f6f8fa}
blockquote{color:#59636e;border-left:4px solid #d1d9e0;margin:0;padding:0 1em}
img{max-width:100%}
</style>
<div class="wiki-nav"><a href="../../index.html">jDLMS Wiki</a> · <a href="../../zh/">中文</a> · <a href="../../en/">English</a> · <a href="../../../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# Contributing and Development

<cite>
**Referenced Files in This Document**
- [build.gradle](file://build.gradle)
- [configuration.gradle](file://configuration.gradle)
- [settings.gradle](file://settings.gradle)
- [settings.gradle.kts](file://settings.gradle.kts)
- [gradle-wrapper.properties](file://gradle/wrapper/gradle-wrapper.properties)
- [bnd.bnd](file://bnd.bnd)
- [BUILD_AND_RUN.md](file://BUILD_AND_RUN.md)
- [verify-migrated-tests.sh](file://verify-migrated-tests.sh)
- [package-info.java](file://src/main/java/org/openmuc/jdlms/package-info.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [ResponseQueueTest.java](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java)
- [HdlcAddressTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressTest.java)
- [UdpLayerTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java)
- [TestCosemClass.java](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Development Environment Setup](#development-environment-setup)
3. [Project Structure](#project-structure)
4. [Build System and Artifacts](#build-system-and-artifacts)
5. [Coding Conventions and License Requirements](#coding-conventions-and-license-requirements)
6. [Testing Framework](#testing-framework)
7. [Contribution Workflow](#contribution-workflow)
8. [Extending the Protocol Stack](#extending-the-protocol-stack)
9. [Adding New COSEM Objects](#adding-new-cosem-objects)
10. [Performance Considerations](#performance-considerations)
11. [Troubleshooting Guide](#troubleshooting-guide)
12. [Community and Support](#community-and-support)
13. [Conclusion](#conclusion)

## Introduction
This document explains how to contribute to jDLMS, a Java library implementing the DLMS/COSEM communication standard. It covers environment setup, Gradle build configuration, IDE guidance, coding conventions, testing expectations, contribution workflow, license requirements, artifact generation, and extension points for transport layers and COSEM objects.

jDLMS is organized as a multi-module Gradle project. The main client/server library lives under `src/main`, tests live under `src/test`, integration tests live under `src/itest`, and documentation sources are under `src/docs/asciidoc`. An optional ASN.1 code generator module exists under `asn1/axdr-compiler`.

## Development Environment Setup
- Java version:
  - The Gradle toolchain uses Java 21 for compilation.
  - Source and target compatibility default to Java 11 unless overridden by the `cfgJavaVersion` property.
  - Run-time targets are compatible with Java 11 or newer.
- Gradle wrapper:
  - Use the provided Gradle wrapper instead of installing Gradle manually.
  - Wrapper distribution is managed through `gradle/wrapper/gradle-wrapper.properties`.
- Recommended IDE setup:
  - Import the project as a Gradle project so that source sets, test tasks, coverage, and OSGi metadata are available.
  - Enable annotation processing if your IDE supports it; generated ASN.1 classes live under `src/main/java-gen`.
  - Ensure the IDE uses Java 21 for the Gradle toolchain while keeping bytecode compatibility at Java 11.

Key configuration references:
- Toolchain and compatibility are defined in the root build script.
- Source and test source directories are configured centrally.
- The `itest` source set extends the test runtime classpath so integration tests can exercise compiled main and test code.

**Section sources**
- [build.gradle:1-120](file://build.gradle#L1-L120)
- [configuration.gradle:1-60](file://configuration.gradle#L1-L60)
- [gradle-wrapper.properties:1-6](file://gradle/wrapper/gradle-wrapper.properties#L1-L6)
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)

## Project Structure
The repository is primarily a single logical Java application with one additional subproject for ASN.1/AxDR compilation.

```mermaid
graph TB
    Root["Root project<br/>org.openmuc:jdlms"] --> MainSrc["Main sources<br/>src/main/java"]
    Root --> TestSrc["Unit tests<br/>src/test/java"]
    Root --> ItestSrc["Integration tests<br/>src/itest/java"]
    Root --> SampleSrc["Samples<br/>src/sample/java"]
    Root --> DocsSrc["Documentation sources<br/>src/docs/asciidoc"]
    Root --> AsnCompiler["ASN.1 AxDR compiler<br/>asn1/axdr-compiler"]
    MainSrc --> ClientCode["Client API and protocol stack"]
    MainSrc --> ServerCode["Server API and sample server"]
    MainSrc --> Generated["Generated ASN.1 types<br/>src/main/java-gen"]
```

Important layout details:
- Main Java sources include both hand-written code and generated ASN.1 types.
- Server-side implementation is placed under `src/main/java-server`.
- Unit tests are under `src/test/java`, and server-side unit tests under `src/test/java-server`.
- Integration tests are under `src/itest/java`.
- Documentation is authored in AsciiDoc and published to HTML and PDF through Asciidoctor.
- OSGi bundle metadata is declared in `bnd.bnd`.

**Diagram sources**
- [settings.gradle:1-3](file://settings.gradle#L1-L3)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [configuration.gradle:60-120](file://configuration.gradle#L60-L120)
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)

**Section sources**
- [settings.gradle:1-3](file://settings.gradle#L1-L3)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [configuration.gradle:60-120](file://configuration.gradle#L60-L120)
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)

## Build System and Artifacts
### Core Tasks
- `./gradlew build`: Compiles sources, runs unit tests, runs integration tests, generates documentation, and produces distribution artifacts.
- `./gradlew test`: Runs JUnit Jupiter unit tests using the Gradle Test task.
- `./gradlew itest`: Runs integration tests from `src/itest`.
- `./gradlew jarAll`: Copies the produced JAR(s) into `build/libs-all`; when dependency copying is enabled, this also includes runtime dependencies.
- `./gradlew javadoc` / `./gradlew javadocAll`: Generates Javadoc for public APIs, excluding internal, generated, and application code.
- `./gradlew asciidoctor` / `./gradlew asciidoctorPdf`: Builds AsciiDoc HTML and PDF documentation.
- `./gradlew tar` / `./gradlew tarFull`: Creates compressed distribution archives containing built libraries, documentation, scripts, and selected sources.

### Versioning and Publishing
- Project version is centralized in `configuration.gradle`.
- Maven publishing is configured for release repositories. Credentials and repository URLs are supplied through Gradle properties.
- Signing can be enabled via `cfgSignPom` and Gradle signing configuration.
- OSGi manifest information comes from `bnd.bnd`.

### Dependency Management
- Runtime dependencies include ASN.1 utilities, serial communication support, Bouncy Castle cryptography, and JAXB API.
- Test dependencies use JUnit Jupiter and Mockito.
- Kotlin JVM target is configured for any Kotlin compilation tasks.

```mermaid
flowchart TD
    Start["Developer runs ./gradlew build"] --> Compile["Compile main, server, and generated sources"]
    Compile --> UnitTests["Run unit tests"]
    UnitTests --> IntegrationTests["Run integration tests"]
    IntegrationTests --> Coverage["Generate JaCoCo report"]
    Coverage --> Docs["Build AsciiDoc HTML and PDF"]
    Docs --> JarAll["Copy JARs to build/libs-all"]
    JarAll --> Distribution["Create tar/tarFull distributions"]
    Distribution --> End["Artifacts ready"]
```

**Diagram sources**
- [build.gradle:120-200](file://build.gradle#L120-L200)
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)

**Section sources**
- [build.gradle:1-200](file://build.gradle#L1-L200)
- [build.gradle:201-341](file://build.gradle#L201-L341)
- [configuration.gradle:1-169](file://configuration.gradle#L1-L169)
- [gradle-wrapper.properties:1-6](file://gradle/wrapper/gradle-wrapper.properties#L1-L6)

## Coding Conventions and License Requirements
### License
jDLMS is licensed under the Apache License, Version 2.0. Contributors must ensure new files carry an Apache-2.0 copyright header consistent with existing files.

Header presence is enforced by the license plugin configured against a header template. The plugin scans Java files and can be run as part of normal builds.

### File Header Style
Existing files use an Apache-2.0 header comment at the top of each file. When adding new files, follow the same style:
- Include the copyright notice.
- Reference the jDLMS project.
- Include the Apache-2.0 license statement.
- Do not remove or modify the license text.

Examples of header-bearing files:
- Package-level documentation in `package-info.java`.
- Public API classes such as `ConnectionBuilder.java`.
- Transport interfaces such as `StreamAccessor.java`.
- Tests and integration tests.

### Package and Naming Conventions
- Public client and server entry points live under `org.openmuc.jdlms`.
- Internal implementation details are under `org.openmuc.jdlms.internal`.
- Settings and configuration objects are under `org.openmuc.jdlms.settings.*`.
- Transport layer abstractions are under `org.openmuc.jdlms.transportlayer`.
- Session-layer implementations are under `org.openmuc.jdlms.sessionlayer.*`.
- Generated ASN.1 classes are under `src/main/java-gen`.
- Server-specific code is under `org.openmuc.jdlms.server.*` in `src/main/java-server`.

### API Stability and OSGi
- The package export policy excludes `*.internal.*` packages, indicating they are not part of the stable public API.
- OSGi imports are declared in `bnd.bnd`; optional dependencies such as Bouncy Castle are marked accordingly.

**Section sources**
- [package-info.java:1-29](file://src/main/java/org/openmuc/jdlms/package-info.java#L1-L29)
- [ConnectionBuilder.java:1-30](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L30)
- [StreamAccessor.java:1-25](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L25)
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)
- [build.gradle:20-30](file://build.gradle#L20-L30)

## Testing Framework
### Unit Tests
- Framework: JUnit Jupiter (JUnit 5).
- Execution: All `Test` tasks use the JUnit Platform.
- Mocking: Mockito is available for unit tests.
- Location: `src/test/java`.
- Server-side unit tests: `src/test/java-server`.

Example migrated tests demonstrate current conventions:
- `ResponseQueueTest.java` uses JUnit 5 assertions.
- `HdlcAddressTest.java` uses parameterized tests.
- `UdpLayerTest.java` combines JUnit 5 with Mockito.

### Integration Tests
- Location: `src/itest/java`.
- Classpath: Integration tests compile against and run on the main and test outputs.
- Task: `./gradlew itest`.
- Example integration test: `TestCosemClass.java`, which shows how custom COSEM classes participate in integration scenarios.

### Test Verification Script
The script `verify-migrated-tests.sh` helps validate migration progress:
- Checks that Gradle is configured correctly.
- Confirms JUnit Jupiter dependency is present.
- Verifies that known migrated test files import JUnit 5.
- Warns about PowerMock remnants in migrated files.
- Checks for deprecated JUnit 4 patterns such as `@Test(expected)`.

Run it before committing changes that touch tests:
```bash
./verify-migrated-tests.sh
```

### Coverage
JaCoCo is configured to generate XML and HTML reports after unit and integration tests. Reports are written under the build directory.

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Gradle as "Gradle"
    participant TestSuite as "JUnit 5 Tests"
    participant Coverage as "JaCoCo"
    participant Script as "verify-migrated-tests.sh"

    Dev->>Script: Run verification script
    Script->>Gradle: Validate Gradle configuration
    Script-->>Dev: Report migration status
    Dev->>Gradle: ./gradlew test
    Gradle->>TestSuite: Execute unit tests
    TestSuite-->>Gradle: Results
    Gradle->>Coverage: Generate coverage report
    Coverage-->>Dev: Reports in build directory
```

**Diagram sources**
- [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89)
- [build.gradle:120-200](file://build.gradle#L120-L200)
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)

**Section sources**
- [build.gradle:120-200](file://build.gradle#L120-L200)
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)
- [ResponseQueueTest.java:22-43](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L22-L43)
- [HdlcAddressTest.java:23-74](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressTest.java#L23-L74)
- [UdpLayerTest.java:22-156](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L22-L156)
- [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89)

## Contribution Workflow
### Branching Strategy
Use feature branches for changes:
- Create a branch from `master` for each feature, bug fix, or refactoring effort.
- Keep branch names descriptive, such as `feature/add-gbt-support`, `fix/hdlc-timeout-handling`, or `docs/update-contributing-guide`.
- Avoid pushing directly to `master`.

### Pull Requests
- Open a pull request against `master`.
- Ensure all unit and integration tests pass locally before opening the PR.
- Update documentation when changing public APIs or user-facing behavior.
- Add tests for new functionality and edge cases.
- Keep commits focused and message-driven.

### Code Review Guidelines
- Follow existing naming, package, and header conventions.
- Avoid introducing internal-only APIs into exported packages.
- Prefer small, reviewable changes.
- Include reasoning in commit messages when behavior differs from expectations.
- Confirm that generated code is not accidentally modified unless the ASN.1 definitions changed.

### Commit Hygiene
- Keep commits atomic.
- Rebase only private work-in-progress branches.
- Resolve conflicts locally before final submission.

[No sources needed since this section provides general workflow guidance]

## Extending the Protocol Stack
### Adding Transport Layers
The transport layer abstraction is defined by `StreamAccessor` and `TransportLayer`:
- `StreamAccessor` exposes timeout control, input/output streams, and lifecycle management.
- `TransportLayer` extends stream access with transport-specific operations.

Existing implementations:
- TCP transport: `TcpLayer`.
- UDP transport: `UdpLayer`.
- IEC 60870-5-104-like transport: `Iec21Layer`.

To add a new transport:
1. Implement `TransportLayer` in `src/main/java/org/openmuc/jdlms/transportlayer/client`.
2. Provide a `StreamAccessor` implementation if the underlying channel requires custom stream handling.
3. Wire the transport through connection builders or session-layer factories.
4. Add unit tests under `src/test/java/org/openmuc/jdlms/transportlayer/client`.
5. If the transport affects discovery or association, update relevant settings and configuration classes.

```mermaid
classDiagram
    class StreamAccessor {
        +setTimeout(timeout)
        +getInputStream()
        +getOutpuStream()
        +close()
    }

    class TransportLayer {
        <<interface>>
    }

    class TcpLayer {
    }

    class UdpLayer {
    }

    class Iec21Layer {
    }

    TransportLayer <|-- TcpLayer
    TransportLayer <|-- UdpLayer
    TransportLayer <|-- Iec21Layer
    StreamAccessor <|.. TransportLayer
```

**Diagram sources**
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [TransportLayer.java:33-33](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L33-L33)
- [TcpLayer.java:37-37](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L37-L37)
- [UdpLayer.java:38-38](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L38)
- [Iec21Layer.java:48-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L48-L48)

**Section sources**
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [TransportLayer.java:33-33](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L33-L33)
- [TcpLayer.java:37-37](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L37-L37)
- [UdpLayer.java:38-38](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L38)
- [Iec21Layer.java:48-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L48-L48)

### Adding New Protocol Features
For new DLMS/COSEM features:
- Place protocol-specific data structures under `src/main/java-gen` only when generated from ASN.1 definitions.
- Hand-written protocol logic should go under `src/main/java/org/openmuc/jdlms/internal` or related public packages where appropriate.
- Add tests covering encoding, decoding, state transitions, and error conditions.
- Update documentation sources under `src/docs/asciidoc` when exposing new user-visible behavior.

### Configuration Changes
New options should be modeled through the settings hierarchy:
- Extend or create settings classes under `org.openmuc.jdlms.settings.client`.
- Expose builder-style setters in connection builders.
- Keep defaults conservative and documented.

**Section sources**
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [ConnectionBuilder.java:1-120](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L120)

## Adding New COSEM Objects
Custom COSEM objects are represented through annotations and base classes:
- `CosemInterfaceObject` is the base type for COSEM interface objects.
- `CosemClass` identifies the COSEM class identifier.
- `CosemAttribute` declares readable/writable attributes.
- `CosemMethod` declares callable methods.

The integration test example demonstrates these patterns:
- A custom class annotated with `@CosemClass`.
- Attributes annotated with `@CosemAttribute`.
- Methods annotated with `@CosemMethod`.

Guidelines:
1. Create a new class extending `CosemInterfaceObject`.
2. Annotate the class with its COSEM class ID.
3. Declare attributes and methods with stable IDs and compatible data types.
4. Handle method access modes and error codes consistently.
5. Add unit tests for attribute access and method invocation.
6. Add integration tests that exercise the object through a full client/server flow.

```mermaid
classDiagram
    class CosemInterfaceObject {
        <<base>>
    }

    class TestCosemClass {
        +d1
        +d2
        +d3
        +hello()
        +hello2(datO)
    }

    CosemInterfaceObject <|-- TestCosemClass
```

**Diagram sources**
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)

**Section sources**
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)

## Performance Considerations
- Prefer streaming over loading large payloads into memory when possible.
- Use connection timeouts and response queues appropriately to avoid blocking indefinitely.
- Avoid unnecessary object creation inside hot paths.
- Use generated ASN.1 types for efficient serialization rather than ad-hoc byte manipulation.
- Measure coverage and behavior with integration tests before optimizing prematurely.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
### Common Build Issues
- Missing JAR when running console scripts:
  - Build first with `./gradlew jarAll`.
  - Console scripts expect artifacts under `build/libs-all`.
- ClassNotFoundException during early runs:
  - Usually indicates the project was not built or the wrong working directory is used.
- Slow first build:
  - Normal due to dependency resolution and Gradle initialization.
- Clean build:
  - Use `./gradlew clean` to remove previous outputs.

### Test Migration Issues
- If a migrated test still uses JUnit 4 imports or patterns, update it to JUnit Jupiter.
- Remove PowerMock usage from migrated tests.
- Replace `@Test(expected = ...)` with modern exception assertion styles.
- Run `./verify-migrated-tests.sh` to detect common issues quickly.

### Coverage and Documentation
- If JaCoCo reports appear empty, ensure both `test` and `itest` tasks have executed.
- If Javadoc excludes too much, check exclusion rules for internal, generated, and app packages.

**Section sources**
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)
- [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89)
- [build.gradle:120-200](file://build.gradle#L120-L200)

## Community and Support
- Project website and community information are referenced in package-level documentation.
- Use the repository’s issue tracker and pull requests for contributions and questions.
- For protocol-related questions, include minimal reproductions and reference relevant DLMS/COSEM concepts.
- Keep discussions respectful and focused on technical problems.

[No sources needed since this section provides general community guidance]

## Conclusion
Contributors should use Java 21 with Gradle wrapper, follow Apache-2.0 header conventions, write JUnit 5 tests, and keep integration tests passing. Extensions belong in clearly separated packages, and public API changes should be carefully reviewed. The build system produces JARs, documentation, and distribution archives, while the verification script helps maintain test quality during migration and ongoing development.

[No sources needed since this section summarizes without analyzing specific files]