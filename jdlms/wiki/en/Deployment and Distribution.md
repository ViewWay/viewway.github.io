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
<div class="wiki-nav"><a href="../index.html">jDLMS Wiki</a> · <a href="../zh/">中文</a> · <a href="../en/">English</a> · <a href="../../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# Deployment and Distribution

<cite>
**Referenced Files in This Document**   
- [build.gradle](file://build.gradle)
- [settings.gradle](file://settings.gradle)
- [settings.gradle.kts](file://settings.gradle.kts)
- [configuration.gradle](file://configuration.gradle)
- [bnd.bnd](file://bnd.bnd)
- [asn1/axdr-compiler/build.gradle](file://asn1/axdr-compiler/build.gradle)
- [gradle/wrapper/gradle-wrapper.properties](file://gradle/wrapper/gradle-wrapper.properties)
- [run-scripts/jdlms-console-client.bat](file://run-scripts/jdlms-console-client.bat)
- [run-scripts/jdlms-console-server.bat](file://run-scripts/jdlms-console-server.bat)
- [src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java)
- [src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java)
- [src/main/java-server/org/openmuc/jdlms/app/server/ConsoleServer.java](file://src/main/java-server/org/openmuc/jdlms/app/server/ConsoleServer.java)
- [BUILD_AND_RUN.md](file://BUILD_AND_RUN.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Gradle Build System Configuration](#gradle-build-system-configuration)
4. [OSGi Bundle Configuration](#osgi-bundle-configuration)
5. [Maven Publishing Setup](#maven-publishing-setup)
6. [Runtime Dependencies and Compatibility](#runtime-dependencies-and-compatibility)
7. [Packaging Strategies for Deployment Targets](#packaging-strategies-for-deployment-targets)
8. [Console Tools and Testing Scripts](#console-tools-and-testing-scripts)
9. [Configuration Management and Environment Settings](#configuration-management-and-environment-settings)
10. [Operational Monitoring](#operational-monitoring)
11. [Performance Tuning and Resource Allocation](#performance-tuning-and-resource-allocation)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction
This document explains how to build, package, distribute, and operate jDLMS projects. It covers the Gradle multi-project layout with the `axdr-compiler` subproject, OSGi bundle configuration, Maven publishing, runtime dependencies such as BouncyCastle, jASN1, and jRxTx, packaging strategies for standalone applications, embedded systems, and containerized deployments, console tool usage, environment configuration, monitoring, and production performance guidance.

## Project Structure
jDLMS is a Gradle multi-project:
- Root project provides the main DLMS/COSEM client library, server support, sample code, tests, documentation generation, and distribution artifacts.
- `asn1/axdr-compiler` is an independent subproject that generates ASN.1/AXDR model classes using ANTLR and JAXB.
- `run-scripts` contains Windows batch scripts used by the documentation’s quick-start instructions.
- Generated ASN.1 Java sources live under `src/main/java-gen`, while server-side application code lives under `src/main/java-server`.

```mermaid
graph TB
    Root["Root project<br/>Main DLMS library"] --> AxdrCompiler["Subproject axdr-compiler<br/>ANTLR + JAXB generator"]
    Root --> Docs["Asciidoctor documentation"]
    Root --> Tests["Unit and integration tests"]
    Root --> Scripts["Run scripts and samples"]
```

**Diagram sources**
- [settings.gradle:1-3](file://settings.gradle#L1-L3)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [configuration.gradle:23-32](file://configuration.gradle#L23-L32)

**Section sources**
- [settings.gradle:1-3](file://settings.gradle#L1-L3)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [configuration.gradle:23-32](file://configuration.gradle#L23-L32)

## Gradle Build System Configuration
### Multi-project setup
The root project includes the `axdr-compiler` subproject and maps it to `asn1/axdr-compiler`. Both Groovy (`settings.gradle`) and Kotlin (`settings.gradle.kts`) settings files are present and express the same structure.

Key behaviors:
- All Java projects receive common plugins: Java, Eclipse, Maven publishing, signing, bnd builder, and JaCoCo.
- The default Java toolchain uses JDK 21 at compile time, while source/target compatibility defaults to Java 11 unless overridden by `cfgJavaVersion`.
- Documentation builds (HTML and PDF) run through Asciidoctor tasks.
- A custom `jarAll` task copies the main JAR and optionally all runtime dependencies into `build/libs-all`.

```mermaid
flowchart TD
    Start(["Invoke Gradle"]) --> ApplySettings["Apply settings.gradle / settings.gradle.kts"]
    ApplySettings --> IncludeAxdr["Include :axdr-compiler"]
    IncludeAxdr --> ConfigureProjects["Configure all Java projects"]
    ConfigureProjects --> Plugins["Apply java, maven-publish, signing, bnd, jacoco"]
    Plugins --> Tasks["Build tasks: jar, jarAll, asciidoctor, test, itest"]
    Tasks --> Artifacts["Artifacts: JAR, sourcesJar, javadocJar, libs-all"]
```

**Diagram sources**
- [settings.gradle:1-3](file://settings.gradle#L1-L3)
- [build.gradle:1-20](file://build.gradle#L1-L20)
- [build.gradle:28-120](file://build.gradle#L28-L120)
- [configuration.gradle:1-22](file://configuration.gradle#L1-L22)

Important Gradle details:
- Repository list includes Maven Central and Maven Local.
- Test framework is JUnit Jupiter; Mockito is available for unit tests.
- Integration tests are defined in a dedicated `itest` source set and executed by a custom `itest` task.
- Sources and Javadoc archives are published alongside the main artifact.

**Section sources**
- [settings.gradle:1-3](file://settings.gradle#L1-L3)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [build.gradle:1-20](file://build.gradle#L1-L20)
- [build.gradle:28-120](file://build.gradle#L28-L120)
- [configuration.gradle:1-22](file://configuration.gradle#L1-L22)

### AXDR compiler subproject
The `axdr-compiler` module depends on ANTLR 2.7.7 and JAXB API, with a runtime-only dependency on GlassFish JAXB Runtime. It also declares a test dependency on the root project, allowing its tests to exercise generated models against the main library.

Recommended workflow:
- Run the full Gradle build from the repository root so both the main library and the AXDR compiler are built together.
- If you only need the generator, run Gradle tasks scoped to `:axdr-compiler`.

**Section sources**
- [asn1/axdr-compiler/build.gradle:1-6](file://asn1/axdr-compiler/build.gradle#L1-L6)

### Gradle wrapper version
The project pins Gradle 8.14.6 via the wrapper configuration.

**Section sources**
- [gradle/wrapper/gradle-wrapper.properties:1-6](file://gradle/wrapper/gradle-wrapper.properties#L1-L6)

## OSGi Bundle Configuration
The root project applies the `biz.aQute.bnd.builder` plugin, which reads `bnd.bnd` to generate OSGi manifest metadata during JAR creation.

Bundle behavior:
- Bundle name: `jDLMS`.
- Exported packages include every package except those under `*.internal.*`.
- Imported packages include `org.openmuc.jasn1.*`, `javax.net`, and `org.bouncycastle.crypto.*`.
- Optional imports are declared so the bundle can be resolved even when optional providers are absent.

```mermaid
classDiagram
    class OSGiBundle {
        "Bundle-Name: jDLMS"
        "Export-Package: !*.internal.*,*"
        "Import-Package: org.openmuc.jasn1.*, javax.net, org.bouncycastle.crypto,*;resolution:=optional"
    }
```

**Diagram sources**
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)
- [build.gradle:1-20](file://build.gradle#L1-L20)

Deployment notes:
- Use the generated bundle JAR in OSGi containers such as Apache Felix, Equinox, or Karaf.
- Because some imports are optional, the bundle may start without cryptographic providers if they are not installed; ensure the target runtime installs compatible BouncyCastle bundles where security features are required.
- Internal packages are intentionally hidden from consumers.

**Section sources**
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)
- [build.gradle:1-20](file://build.gradle#L1-L20)

## Maven Publishing Setup
The root project applies Maven publishing and signing. Publications are configured through Gradle’s `publishing` block, and the POM metadata names the artifact “jDLMS” and declares Apache-2.0 licensing.

Publishing characteristics:
- Group ID: `org.openmuc`.
- Version: `1.7.0` unless overridden by Gradle properties.
- Artifacts include the main JAR, sources archive, and Javadoc archive.
- Signing is enabled through `cfgSignPom`; credentials and repository URLs are read from Gradle properties such as `sonatypeRepository`, `sonatypeSnapshotRepository`, `sonatypeUser`, and `sonatypePass`.
- The build script references the legacy `uploadArchives` task but explicitly removes it in favor of modern Maven publishing.

To publish locally:
- Run the Gradle publish task targeting the local Maven repository.
- Verify that signed artifacts appear in `~/.m2/repository` or your configured local repository path.

To publish to remote repositories:
- Provide Sonatype credentials and repository URLs through Gradle properties.
- Ensure signing keys are configured according to your signing infrastructure.

**Section sources**
- [configuration.gradle:1-22](file://configuration.gradle#L1-L22)
- [configuration.gradle:140-169](file://configuration.gradle#L140-L169)
- [build.gradle:28-120](file://build.gradle#L28-L120)

## Runtime Dependencies and Compatibility
### Declared runtime dependencies
| Dependency | Purpose | Version in build |
|---|---|---|
| `org.openmuc:jasn1` | ASN.1 encoding and decoding utilities used by jDLMS | 1.8.2 |
| `org.openmuc:jrxtx` | Serial port access used by HDLC serial transport | 1.0.0 |
| `org.bouncycastle:bcprov-jdk18on` | Cryptographic primitives for DLMS security suites | 1.78.1 |
| `javax.xml.bind:jaxb-api` | XML binding API used by the AXDR compiler and related code | 2.3.1 |

The AXDR compiler additionally requires:
- `antlr:antlr:2.7.7` for grammar parsing.
- `org.glassfish.jaxb:jaxb-runtime:2.3.9` at runtime for JAXB unmarshalling.

### Java compatibility
- Compile-time toolchain: JDK 21.
- Source and target compatibility: Java 11 by default, configurable via `cfgJavaVersion`.
- Kotlin compilation targets the same JVM version as configured for Java.

### Version compatibility guidance
- Keep `bcprov-jdk18on` aligned with the Java runtime you deploy against. For Java 11–17 environments, verify provider availability and security policy settings in the target JVM.
- Ensure `jasn1` and `jrxtx` versions remain consistent with the jDLMS release being distributed.
- When embedding dependencies, prefer shaded or relocated libraries if your deployment target already ships conflicting versions.

**Section sources**
- [configuration.gradle:115-138](file://configuration.gradle#L115-L138)
- [asn1/axdr-compiler/build.gradle:1-6](file://asn1/axdr-compiler/build.gradle#L1-L6)
- [build.gradle:28-60](file://build.gradle#L28-L60)

## Packaging Strategies for Deployment Targets
### Standalone application packaging
Useful for testing, demos, and simple deployments:
- Run `./gradlew jarAll` to produce the main JAR and copy runtime dependencies into `build/libs-all`.
- Use the provided Windows batch scripts under `run-scripts` to launch the console client or server. These scripts expect the compiled classes and dependencies under `build/libs-all`.

Notes:
- The scripts use the deprecated `-Djava.ext.dirs` mechanism; this works for local testing but should not be relied upon in hardened enterprise environments.
- For cross-platform shell usage, create equivalent launcher commands that place the main JAR and dependencies on the application classpath.

**Section sources**
- [build.gradle:92-118](file://build.gradle#L92-L118)
- [run-scripts/jdlms-console-client.bat:1-6](file://run-scripts/jdlms-console-client.bat#L1-L6)
- [run-scripts/jdlms-console-server.bat:1-6](file://run-scripts/jdlms-console-server.bat#L1-L6)
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)

### Embedded system packaging
For constrained devices:
- Prefer the OSGi bundle produced by the bnd plugin because it exposes only public packages and declares optional imports cleanly.
- Exclude unnecessary modules by configuring your container or application classloader to load only required bundles.
- If building a minimal executable, consider creating a custom JAR that shades only the necessary transitive dependencies, excluding development tools and test scopes.
- Validate serial port support through `jrxtx` on the target OS; embed native drivers only where supported by the platform.

**Section sources**
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)
- [configuration.gradle:115-138](file://configuration.gradle#L115-L138)

### Containerized deployment
For Docker or Kubernetes deployments:
- Publish the Maven coordinates to your organization’s Maven repository.
- In container images, install a minimal JDK image matching the target compatibility (Java 11+) and download the published artifact along with its dependencies.
- Alternatively, build a container image from the Gradle distribution tarball produced by the custom Tar task, which includes build configuration, scripts, generated documentation, and selected source trees.
- Configure environment variables or configuration files outside the image and mount them into the container at runtime.

**Section sources**
- [configuration.gradle:34-113](file://configuration.gradle#L34-L113)
- [configuration.gradle:140-169](file://configuration.gradle#L140-L169)

## Console Tools and Testing Scripts
### ConsoleClient
The client console application:
- Entry point: `org.openmuc.jdlms.app.client.ConsoleClient`.
- Parses command-line arguments through `ConsoleClientCliParser`.
- Adds a shutdown hook to close resources gracefully.
- Exits with status code 1 when argument parsing or connection initialization fails.

Usage pattern:
- Invoke the batch script from `run-scripts` after running `./gradlew jarAll`.
- Pass protocol-specific arguments according to the client CLI parser.

```mermaid
sequenceDiagram
    participant User as "Operator"
    participant Script as "Windows batch script"
    participant JVM as "Java runtime"
    participant Client as "ConsoleClient"
    participant Parser as "ConsoleClientCliParser"

    User->>Script: "Run console client"
    Script->>JVM: "Start main class with dependency directory"
    JVM->>Client: "main(args)"
    Client->>Parser: "parse(args)"
    Parser-->>Client: "Action processor"
    Client->>Client: "Register shutdown hook"
    Client->>Client: "start()"
```

**Diagram sources**
- [run-scripts/jdlms-console-client.bat:1-6](file://run-scripts/jdlms-console-client.bat#L1-L6)
- [src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java:1-59](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java#L1-L59)
- [src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java:51-178](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L51-L178)

**Section sources**
- [src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java:1-59](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java#L1-L59)
- [src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java:51-178](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L51-L178)
- [run-scripts/jdlms-console-client.bat:1-6](file://run-scripts/jdlms-console-client.bat#L1-L6)

### ConsoleServer
The demo server console application:
- Entry point: `org.openmuc.jdlms.app.server.ConsoleServer`.
- Accepts parameters including listening port, short-name referencing flag, HDCL layer selection, password, device ID, manufacturer ID, logical device ID, logical device name, and inactivity timeout.
- Registers a sample COSEM object and supports logging through a `DlmsInterceptor`.

Typical testing workflow:
- Build the project so the server classes are available.
- Launch the server with a chosen port and authentication configuration.
- Connect with the console client to perform DLMS operations.

**Section sources**
- [src/main/java-server/org/openmuc/jdlms/app/server/ConsoleServer.java:40-120](file://src/main/java-server/org/openmuc/jdlms/app/server/ConsoleServer.java#L40-L120)
- [run-scripts/jdlms-console-server.bat:1-6](file://run-scripts/jdlms-console-server.bat#L1-L6)

## Configuration Management and Environment Settings
### Gradle-level configuration
Global build behavior is centralized in `configuration.gradle`:
- Version, group, dependency copying, signing, and repository properties are defined centrally.
- Distribution tarballs include selected source trees, build scripts, license files, changelog, run scripts, Gradle wrapper files, generated documentation, and the `axdr-compiler` source and generated output.
- Main and server source directories are explicitly configured, including generated ASN.1 code.

Environment-sensitive values should be supplied through:
- Gradle properties for repository credentials and signing flags.
- Application command-line arguments for console tools.
- External configuration files mounted into containers or deployed alongside the application.

```mermaid
flowchart TD
    Config["configuration.gradle"] --> Versions["Version and group"]
    Config --> Repos["Sonatype repository properties"]
    Config --> Tarball["Tarball contents and paths"]
    Config --> SourceSets["Source sets and server sources"]
    Config --> Deps["Declared runtime dependencies"]
```

**Diagram sources**
- [configuration.gradle:1-22](file://configuration.gradle#L1-L22)
- [configuration.gradle:34-113](file://configuration.gradle#L34-L113)
- [configuration.gradle:115-169](file://configuration.gradle#L115-L169)

**Section sources**
- [configuration.gradle:1-22](file://configuration.gradle#L1-L22)
- [configuration.gradle:34-113](file://configuration.gradle#L34-L113)
- [configuration.gradle:115-169](file://configuration.gradle#L115-L169)

## Operational Monitoring
### Built-in diagnostics
- The demo server logs incoming requests through a `DlmsInterceptor`.
- Connection state changes can be observed through `ServerConnectionListener`.
- The client registers a shutdown hook to close active connections gracefully.

### Recommended operational practices
- Capture standard output and error streams from console tools into structured log files.
- Integrate process health checks for long-running servers.
- Monitor network connectivity, serial port availability, and TLS/cryptographic provider errors.
- Track response times for DLMS operations and alert on repeated timeouts or failures.

**Section sources**
- [src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java:1-59](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java#L1-L59)
- [src/main/java-server/org/openmuc/jdlms/app/server/ConsoleServer.java:40-120](file://src/main/java-server/org/openmuc/jdlms/app/server/ConsoleServer.java#L40-L120)

## Performance Tuning and Resource Allocation
### Build performance
- Use the Gradle daemon for faster incremental builds.
- Cache dependencies through Maven Local or a shared Maven repository mirror.
- Skip tests when only producing distribution artifacts using Gradle’s task exclusion mechanisms.

### Runtime performance
- Avoid excessive logging in production; enable verbose logs only during troubleshooting.
- Tune thread pools and connection limits according to expected concurrent DLMS sessions.
- Minimize memory pressure by reusing connections where appropriate and avoiding unnecessary object allocations in interceptors.
- For serial communication, tune buffer sizes and timeouts based on device characteristics.
- For containerized deployments, set CPU and memory limits explicitly and monitor utilization.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
### ClassNotFoundException for console classes
Symptoms:
- Running the console client or server reports that the main class cannot be found.

Likely causes:
- The project has not been built yet.
- `build/libs-all` does not contain the expected JARs and dependencies.

Resolution steps:
- Run `./gradlew jarAll` to build and populate `build/libs-all`.
- Re-run the console script.

**Section sources**
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)
- [build.gradle:92-118](file://build.gradle#L92-L118)

### Gradle wrapper or toolchain issues
Symptoms:
- Build fails due to missing or incompatible Gradle or JDK versions.

Resolution steps:
- Use the bundled Gradle wrapper pinned to Gradle 8.14.6.
- Ensure JDK 21 is available for the toolchain, even if runtime compatibility remains Java 11+.

**Section sources**
- [gradle/wrapper/gradle-wrapper.properties:1-6](file://gradle/wrapper/gradle-wrapper.properties#L1-L6)
- [build.gradle:28-60](file://build.gradle#L28-L60)

### OSGi resolution problems
Symptoms:
- Bundle fails to resolve due to missing imports.

Resolution steps:
- Install required providers such as BouncyCastle in the OSGi container.
- Confirm that exported packages match consumer expectations and internal packages remain hidden.

**Section sources**
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)

**Section sources**
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)
- [gradle/wrapper/gradle-wrapper.properties:1-6](file://gradle/wrapper/gradle-wrapper.properties#L1-L6)
- [bnd.bnd:1-3](file://bnd.bnd#L1-L3)

## Conclusion
jDLMS provides a mature Gradle-based build with clear separation between the main library and the AXDR compiler subproject. Its OSGi bundle definition enables enterprise deployment, while Maven publishing supports distribution as a reusable library. Runtime dependencies on BouncyCastle, jASN1, and jRxTx are explicitly declared and versioned. Operators can choose between standalone console tools, OSGi bundles, embedded packaging, and containerized deployments. For production, apply careful configuration management, monitoring, and performance tuning to achieve reliable DLMS/COSEM communication.