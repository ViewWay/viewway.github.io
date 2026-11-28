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

# Migration and Compatibility

<cite>
**Referenced Files in This Document**
- [MIGRATION_GUIDE.md](file://MIGRATION_GUIDE.md)
- [MIGRATION_SUMMARY.md](file://MIGRATION_SUMMARY.md)
- [MIGRATION_COMPLETE.md](file://MIGRATION_COMPLETE.md)
- [MIGRATION_PROGRESS.md](file://MIGRATION_PROGRESS.md)
- [RUST_MIGRATION_PLAN.md](file://RUST_MIGRATION_PLAN.md)
- [TEST_VERIFICATION.md](file://TEST_VERIFICATION.md)
- [VERIFICATION_RESULTS.md](file://VERIFICATION_RESULTS.md)
- [VERIFICATION_SUMMARY.md](file://VERIFICATION_SUMMARY.md)
- [doc/CHANGELOG.txt](file://doc/CHANGELOG.txt)
- [build.gradle](file://build.gradle)
- [configuration.gradle](file://configuration.gradle)
- [settings.gradle.kts](file://settings.gradle.kts)
- [verify-migrated-tests.sh](file://verify-migrated-tests.sh)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document provides migration and compatibility guidance for upgrading jDLMS across versions. It consolidates the repository’s migration documentation, build configuration, dependency matrix, and verification procedures into a single practical guide. The focus areas are:

- Upgrading from older jDLMS releases to the current release (version 1.7.0).
- Migrating test code from JUnit 4 to JUnit 5 and replacing PowerMock with Mockito.
- Understanding breaking changes documented in the changelog and migration summaries.
- Managing Java, Gradle, DLMS protocol, and third-party dependency compatibility.
- Planning future migration activities such as the Rust implementation and Kotlin DSL adoption.
- Defining rollback strategies and testing practices to validate migrations safely.

The current repository snapshot represents a modernized build environment with JUnit 5, Mockito, JaCoCo, updated BouncyCastle, and an active Rust migration plan. Backward compatibility for runtime remains configured for Java 11 while compilation uses JDK 21.

## Project Structure
The project is a multi-module Gradle build containing:

- Core jDLMS library under `src/main/java`.
- Server-side sources under `src/main/java-server`.
- Unit tests under `src/test/java` and `src/test/java-server`.
- Integration tests under `src/itest/java`.
- ASN.1 tooling under `asn1/axdr-compiler`.
- Documentation under `doc`.
- Migration-related guides and scripts at the repository root.

```mermaid
graph TB
    Root["Repository Root"]
    SrcMain["src/main/java<br/>Core client library"]
    SrcServer["src/main/java-server<br/>Server implementation"]
    SrcTest["src/test/java + src/test/java-server<br/>Unit tests"]
    SrcItest["src/itest/java<br/>Integration tests"]
    Asn1Compiler["asn1/axdr-compiler<br/>ASN.1 compiler module"]
    Doc["doc/<br/>Changelog, javadoc, user guide"]
    MigrationDocs["Migration guides<br/>MIGRATION_*.md"]
    BuildCfg["build.gradle<br/>Gradle build configuration"]
    ConfigGradle["configuration.gradle<br/>Shared settings and dependencies"]
    SettingsKts["settings.gradle.kts<br/>Kotlin DSL module inclusion"]
    VerifyScript["verify-migrated-tests.sh<br/>Migration validation script"]

    Root --> SrcMain
    Root --> SrcServer
    Root --> SrcTest
    Root --> SrcItest
    Root --> Asn1Compiler
    Root --> Doc
    Root --> MigrationDocs
    Root --> BuildCfg
    Root --> ConfigGradle
    Root --> SettingsKts
    Root --> VerifyScript
```

**Diagram sources**
- [build.gradle:1-200](file://build.gradle#L1-L200)
- [configuration.gradle:1-169](file://configuration.gradle#L1-L169)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)

**Section sources**
- [build.gradle:1-200](file://build.gradle#L1-L200)
- [configuration.gradle:1-169](file://configuration.gradle#L1-L169)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)

## Core Components
The migration surface includes these core components:

- **Build and Dependency Configuration**: Defines Java toolchain, source/target compatibility, plugin versions, and third-party dependencies.
- **Testing Framework Migration**: Guides and evidence for moving from JUnit 4 to JUnit 5 and PowerMock to Mockito.
- **Changelog and Breaking Changes**: Historical API changes that affect upgrades from older jDLMS versions.
- **Verification Scripts and Reports**: Automation artifacts used to validate migration correctness.
- **Future Migration Plans**: Rust implementation planning and optional Kotlin DSL migration.

Key responsibilities:

| Component | Responsibility | Relevant Sources |
|---|---|---|
| Build configuration | Configure JDK 21 toolchain, Java 11 target compatibility, JUnit 5 platform, Mockito, JaCoCo, and production dependencies | [build.gradle:1-200](file://build.gradle#L1-L200), [configuration.gradle:1-169](file://configuration.gradle#L1-L169) |
| Test migration guide | Provide import, annotation, exception-testing, and mocking replacement rules | [MIGRATION_GUIDE.md:1-133](file://MIGRATION_GUIDE.md#L1-L133) |
| Migration summary | Record completed upgrade phases, remaining work, and key configuration changes | [MIGRATION_SUMMARY.md:1-128](file://MIGRATION_SUMMARY.md#L1-L128) |
| Completion status | Report full migration completion metrics and validation outcomes | [MIGRATION_COMPLETE.md:1-185](file://MIGRATION_COMPLETE.md#L1-L185) |
| Progress tracking | Track migrated files and categorize migration complexity | [MIGRATION_PROGRESS.md:1-115](file://MIGRATION_PROGRESS.md#L1-L115) |
| Verification documentation | Describe how to verify build, tests, coverage, and migration patterns | [TEST_VERIFICATION.md:1-180](file://TEST_VERIFICATION.md#L1-L180) |
| Verification results | Summarize static checks, dependency configuration, and migration quality indicators | [VERIFICATION_RESULTS.md:1-154](file://VERIFICATION_RESULTS.md#L1-L154) |
| Verification summary | Present check results, known issues, and next steps | [VERIFICATION_SUMMARY.md:1-149](file://VERIFICATION_SUMMARY.md#L1-L149) |
| Changelog | Document historical breaking changes relevant to older version upgrades | [doc/CHANGELOG.txt:1-240](file://doc/CHANGELOG.txt#L1-L240) |
| Rust migration plan | Outline planned Rust architecture and relationship to existing jDLMS | [RUST_MIGRATION_PLAN.md:1-200](file://RUST_MIGRATION_PLAN.md#L1-L200) |
| Validation script | Check Gradle tasks, JUnit 5 usage, PowerMock absence, and expected-test absence | [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89) |

**Section sources**
- [build.gradle:1-200](file://build.gradle#L1-L200)
- [configuration.gradle:1-169](file://configuration.gradle#L1-L169)
- [MIGRATION_GUIDE.md:1-133](file://MIGRATION_GUIDE.md#L1-L133)
- [MIGRATION_SUMMARY.md:1-128](file://MIGRATION_SUMMARY.md#L1-L128)
- [MIGRATION_COMPLETE.md:1-185](file://MIGRATION_COMPLETE.md#L1-L185)
- [MIGRATION_PROGRESS.md:1-115](file://MIGRATION_PROGRESS.md#L1-L115)
- [TEST_VERIFICATION.md:1-180](file://TEST_VERIFICATION.md#L1-L180)
- [VERIFICATION_RESULTS.md:1-154](file://VERIFICATION_RESULTS.md#L1-L154)
- [VERIFICATION_SUMMARY.md:1-149](file://VERIFICATION_SUMMARY.md#L1-L149)
- [doc/CHANGELOG.txt:1-240](file://doc/CHANGELOG.txt#L1-L240)
- [RUST_MIGRATION_PLAN.md:1-200](file://RUST_MIGRATION_PLAN.md#L1-L200)
- [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89)

## Architecture Overview
The migration architecture can be viewed as a pipeline from legacy state to modernized state:

```mermaid
flowchart TD
    LegacyState["Legacy State<br/>JUnit 4, PowerMock, older dependencies,<br/>older jDLMS versions"] --> BuildUpgrade["Build Upgrade<br/>JDK 21 toolchain, Java 11 target,<br/>Gradle plugins, Maven-Publish, JaCoCo"]
    BuildUpgrade --> DependencyUpgrade["Dependency Upgrade<br/>BouncyCastle, JUnit 5, Mockito,<br/>jasn1, jrxtx, JAXB"]
    DependencyUpgrade --> TestMigration["Test Migration<br/>JUnit 4 to JUnit 5<br/>PowerMock to Mockito"]
    TestMigration --> Verification["Verification<br/>Static checks, test runs,<br/>coverage reports, validation script"]
    Verification --> ModernState["Modern State<br/>jDLMS 1.7.0, JUnit 5, Mockito,<br/>JaCoCo, updated dependencies"]
    ModernState --> FutureWork["Future Work<br/>Optional Kotlin DSL<br/>Rust implementation planning"]
```

**Diagram sources**
- [MIGRATION_SUMMARY.md:1-128](file://MIGRATION_SUMMARY.md#L1-L128)
- [MIGRATION_COMPLETE.md:1-185](file://MIGRATION_COMPLETE.md#L1-L185)
- [build.gradle:1-200](file://build.gradle#L1-L200)
- [configuration.gradle:1-169](file://configuration.gradle#L1-L169)

**Section sources**
- [MIGRATION_SUMMARY.md:1-128](file://MIGRATION_SUMMARY.md#L1-L128)
- [MIGRATION_COMPLETE.md:1-185](file://MIGRATION_COMPLETE.md#L1-L185)
- [build.gradle:1-200](file://build.gradle#L1-L200)
- [configuration.gradle:1-169](file://configuration.gradle#L1-L169)

## Detailed Component Analysis

### Version Compatibility Matrix
The current repository defines explicit compatibility boundaries:

| Category | Current Value | Notes |
|---|---:|---|
| Library version | 1.7.0 | Defined in shared configuration |
| JDK toolchain | 21 | Used to compile the project |
| Source compatibility | Java 11 | Ensures runtime compatibility |
| Target compatibility | Java 11 | Ensures generated bytecode targets Java 11 |
| Gradle plugins | Asciidoctor PDF/HTML 4.0.2, License 0.16.1, JaCoCo 0.8.11, Kotlin JVM 1.9.24 | Updated plugin ecosystem |
| Production dependencies | bsnbcprov-jdk18on 1.78.1, jasn1 1.8.2, jrxtx 1.0.0, jaxb-api 2.3.1 | Security and protocol stack dependencies |
| Test dependencies | junit-jupiter 5.10.2, mockito-core 5.11.0, mockito-inline 5.11.0 | Modern testing framework |
| DLMS protocol support | Client/server implementation with HDLC, TCP, UDP, SN/LN connections | Protocol behavior driven by COSEM/ASN.1 definitions |

Compatibility implications:

- **Java runtime**: Applications must run on Java 11 or later because bytecode is compiled for Java 11.
- **Build environment**: Developers should use JDK 21 because the toolchain enforces it.
- **Dependencies**: BouncyCastle moved to the `jdk18on` artifact while maintaining Java 11 compatibility through the library.
- **Testing**: JUnit 4 tests will not run unless explicitly retained; the default test execution uses the JUnit Platform.

**Section sources**
- [configuration.gradle:1-40](file://configuration.gradle#L1-L40)
- [build.gradle:40-120](file://build.gradle#L40-L120)
- [build.gradle:120-200](file://build.gradle#L120-L200)
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)

### Breaking Changes and Deprecated APIs
The changelog documents several significant historical changes that act as migration checkpoints when upgrading from older jDLMS versions:

| Version Change | Breaking or Significant Change | Migration Impact |
|---|---|---|
| v0.10.0 | License changed from LGPL to GPLv3; API completely revised; merged api/client/sample into one library; removed UDP support in this release | Major API rewrite required; licensing considerations; older UDP-only clients need adaptation |
| v1.0.0 | Renamed `ClientConnection` to `DlmsConnection`; replaced varargs get/set/action with `java.util.List`; moved authentication/encryption arguments; reorganized HDLC layer; added server capabilities | Update connection class names, method signatures, and security configuration |
| v1.1.0 | Renamed `Authentication` to `SecuritySuite` with builder; changed `ConnectionBuilder` methods; added interceptors and system classes | Replace authentication references with security suite configuration |
| v1.2.x–v1.5.x | Added compact array, raw message listener, UDP client support, HDLC fragmentation, SN capabilities, console improvements | Generally additive but may affect message handling and configuration expectations |

When upgrading from pre-v1.0.0 or early v1.x releases, expect:

- Connection object renaming.
- Method signature changes for attribute access.
- Security configuration moving from constructor/static parameters to builder-based setup.
- Potential adjustments for HDLC and transport-layer behavior.

**Section sources**
- [doc/CHANGELOG.txt:1-240](file://doc/CHANGELOG.txt#L1-L240)

### Migration Strategy from MIGRATION_GUIDE.md
The migration guide establishes transformation patterns for test code:

- Import replacements from JUnit 4 to JUnit 5.
- Annotation replacements such as lifecycle and disabled annotations.
- Exception testing migration from `@Test(expected = ...)` to `assertThrows`.
- PowerMock replacement with Mockito and reflection utilities.
- Batch replacement commands using shell tools.
- Identification of files requiring manual migration due to complex testing patterns.

Recommended approach:

1. Apply automated import and annotation replacements where safe.
2. Manually update exception assertions.
3. Replace PowerMock usage with Mockito or reflection helpers.
4. Validate each migrated test file individually.
5. Run the full test suite after batch updates.

```mermaid
flowchart TD
    Start(["Start Migration"]) --> Identify["Identify affected test files"]
    Identify --> Automated["Apply automated replacements<br/>imports, annotations, assertions"]
    Automated --> Manual["Manually handle complex cases<br/>exception assertions, mocking"]
    Manual --> ValidateSingle["Validate individual test files"]
    ValidateSingle --> FullSuite["Run full test suite"]
    FullSuite --> Issues{"Issues found?"}
    Issues -->|Yes| Fix["Fix migration problems"]
    Fix --> ValidateSingle
    Issues -->|No| Complete(["Migration verified"])
```

**Diagram sources**
- [MIGRATION_GUIDE.md:1-133](file://MIGRATION_GUIDE.md#L1-L133)

**Section sources**
- [MIGRATION_GUIDE.md:1-133](file://MIGRATION_GUIDE.md#L1-L133)

### Migration Summary and Completion Status
The migration summary records completed phases:

- Base upgrade from Java 7-compatible configuration to Java 11 target with JDK 21 toolchain.
- Plugin and buildscript upgrades including Asciidoctor, license plugin, JaCoCo, and Kotlin support.
- Dependency upgrades including BouncyCastle, JUnitParams removal, and JUnit 5/Mockito addition.
- Test framework migration with JUnit Platform configuration.
- Partial-to-full migration of test files to JUnit 5.

Completion documentation indicates:

- All tracked test files reached 100% migration according to completion notes.
- Static checks confirmed no remaining JUnit 4 imports, PowerMock, or JUnitParams patterns in migrated files.
- Build configuration reflects modern dependencies and publishing setup.

Use this information to confirm whether your local copy matches the repository state before attempting further migrations.

**Section sources**
- [MIGRATION_SUMMARY.md:1-128](file://MIGRATION_SUMMARY.md#L1-L128)
- [MIGRATION_COMPLETE.md:1-185](file://MIGRATION_COMPLETE.md#L1-L185)

### Testing Strategy for Migration Validation
The repository provides layered validation:

- Static checks for JUnit 5 imports, PowerMock absence, and expected-test absence.
- Execution of unit tests through the JUnit Platform.
- Coverage generation via JaCoCo.
- A reusable shell script to validate migration hygiene.

Recommended validation sequence:

1. Inspect Gradle configuration and Java version.
2. Run selected migrated tests first.
3. Run all tests.
4. Generate JaCoCo reports.
5. Run the migration validation script.
6. Review test reports and failure reasons.

```mermaid
sequenceDiagram
    participant Dev as "Developer"
    participant Script as "verify-migrated-tests.sh"
    participant Gradle as "Gradle Test Task"
    participant JaCoCo as "JaCoCo Reporter"

    Dev->>Script: Execute migration validation
    Script->>Gradle: Check available test tasks
    Script->>Script: Inspect JUnit 5 usage
    Script->>Script: Inspect PowerMock absence
    Script-->>Dev: Validation result
    Dev->>Gradle: Run tests
    Gradle-->>Dev: Test results
    Dev->>JaCoCo: Generate coverage report
    JaCoCo-->>Dev: Coverage output
```

**Diagram sources**
- [TEST_VERIFICATION.md:1-180](file://TEST_VERIFICATION.md#L1-L180)
- [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89)

**Section sources**
- [TEST_VERIFICATION.md:1-180](file://TEST_VERIFICATION.md#L1-L180)
- [VERIFICATION_RESULTS.md:1-154](file://VERIFICATION_RESULTS.md#L1-L154)
- [VERIFICATION_SUMMARY.md:1-149](file://VERIFICATION_SUMMARY.md#L1-L149)
- [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89)

### Known Incompatibilities and Interoperability Notes
The changelog contains interoperability notes that are important when upgrading against real DLMS devices:

- AP title field behavior changed in association requests depending on HLS level, with a specific note about Iskraemeco meter compatibility.
- HDLC address decoding bugs were fixed historically.
- Object ID string conversion bugs were fixed.
- Various encoding fixes affected float types, datetime behavior, and data block handling.

Interoperability guidance:

- Validate device-specific behavior after upgrading, especially around association, HDLC framing, and security negotiation.
- Use raw message listeners and logging where available to inspect protocol exchanges.
- Treat device-specific failures separately from library migration failures.

**Section sources**
- [doc/CHANGELOG.txt:201-240](file://doc/CHANGELOG.txt#L201-L240)

### Future Migration Activities
Two forward-looking migration tracks exist:

1. **Rust Implementation Plan**: A detailed technical specification outlines a Rust-based DLMS/COSEM implementation, including module structure, error model, OBIS codes, transport layers, session handling, ASN.1 processing, security, interface classes, server implementation, and code generation. This is architectural planning rather than a direct API migration path for Java consumers.
2. **Kotlin DSL Migration**: The repository adds Kotlin support and a Kotlin DSL settings file, but the main build still uses Groovy DSL. Kotlin DSL migration is marked optional and staged.

Implications:

- Do not treat the Rust plan as a drop-in replacement for the Java library without evaluating public API mapping and integration needs.
- Kotlin DSL migration is optional and does not break current builds.

**Section sources**
- [RUST_MIGRATION_PLAN.md:1-200](file://RUST_MIGRATION_PLAN.md#L1-L200)
- [MIGRATION_SUMMARY.md:1-128](file://MIGRATION_SUMMARY.md#L1-L128)
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)

## Dependency Analysis
The dependency graph shows how the build and test layers depend on external libraries and internal configuration.

```mermaid
graph TB
    App["Application Using jDLMS"]
    Jdlms["jDLMS Library<br/>org.openmuc:jdlms"]
    Jasn1["jasn1<br/>ASN.1 handling"]
    Jrxtx["jrxtx<br/>Serial transport"]
    Bc["BouncyCastle<br/>Security primitives"]
    Jaxb["JAXB API"]
    Junit5["JUnit Jupiter"]
    Mockito["Mockito"]
    Jacoco["JaCoCo"]

    App --> Jdlms
    Jdlms --> Jasn1
    Jdlms --> Jrxtx
    Jdlms --> Bc
    Jdlms --> Jaxb
    App --> Junit5
    App --> Mockito
    App --> Jacoco
```

**Diagram sources**
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)
- [build.gradle:80-160](file://build.gradle#L80-L160)

Key observations:

- The library depends on `jasn1`, `jrxtx`, BouncyCastle, and JAXB API.
- Tests depend on JUnit Jupiter and Mockito.
- JaCoCo is configured as a build-time and reporting dependency.
- Publishing uses Maven-Publish rather than the deprecated uploadArchives task.

**Section sources**
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)
- [build.gradle:80-200](file://build.gradle#L80-L200)

## Performance Considerations
Migration performance considerations are primarily related to build time, test execution stability, and protocol handling:

- **Build time**: Updating plugins and dependencies may increase initial dependency resolution time. Use dependency caching and incremental builds.
- **Test execution**: JUnit Platform can execute many small tests efficiently. Avoid unnecessary heavy initialization in test setup.
- **Protocol overhead**: Larger messages, encryption, and fragmentation can impact throughput. Use appropriate buffer sizes and avoid excessive logging in production paths.
- **Coverage generation**: JaCoCo instrumentation adds runtime overhead; generate reports during CI or dedicated validation runs rather than every development iteration.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Migration Issues

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Cannot find JUnit 5 classes | Missing JUnit Jupiter dependency or wrong import | Add `junit-jupiter` and use `org.junit.jupiter.api.Test` |
| Tests do not run | Test task not configured for JUnit Platform | Ensure `useJUnitPlatform()` is configured |
| PowerMock errors after migration | PowerMock dependency removed but old code remains | Migrate to Mockito or remove unneeded test code |
| Parameterized tests fail | Incorrect parameter provider | Use `@ParameterizedTest` with `@MethodSource` returning `Stream<Arguments>` |
| Build fails with JDK mismatch | Toolchain requires JDK 21 | Install and configure JDK 21 |
| Runtime fails on Java 8 or 10 | Bytecode targets Java 11 | Upgrade runtime to Java 11 or later |

### Rollback Procedures
To roll back a migration safely:

1. Commit the pre-migration state before applying changes.
2. Restore the previous `build.gradle` and `configuration.gradle`.
3. Revert test files to their original JUnit 4/PowerMock state if necessary.
4. Re-run the previous build and test commands.
5. Validate against known-good devices or fixtures before redeploying.

### Migration Validation Checklist
- Confirm Gradle version and Java toolchain.
- Confirm JUnit 5 and Mockito dependencies.
- Confirm JUnit Platform configuration.
- Confirm no PowerMock imports in migrated files.
- Confirm no `@Test(expected)` in migrated files.
- Run selected tests.
- Run full test suite.
- Generate JaCoCo report.
- Run `verify-migrated-tests.sh`.

**Section sources**
- [TEST_VERIFICATION.md:1-180](file://TEST_VERIFICATION.md#L1-L180)
- [VERIFICATION_SUMMARY.md:1-149](file://VERIFICATION_SUMMARY.md#L1-L149)
- [verify-migrated-tests.sh:1-89](file://verify-migrated-tests.sh#L1-L89)

## Conclusion
Upgrading jDLMS involves both library version migration and build/test modernization. The repository’s migration documentation shows a clear path from older configurations to a modernized state:

- Upgrade from older jDLMS releases by addressing API changes recorded in the changelog.
- Adopt the current build configuration: JDK 21 toolchain, Java 11 target compatibility, updated plugins, and modern dependencies.
- Migrate tests from JUnit 4 to JUnit 5 and replace PowerMock with Mockito.
- Validate migrations using the provided verification documentation and scripts.
- Plan future work carefully: Kotlin DSL migration is optional, and the Rust implementation is a separate architectural effort.

Backward compatibility guarantees are expressed through Java 11 target bytecode, while runtime environments must meet that requirement. For device interoperability, validate against real DLMS equipment after upgrades, particularly around association, HDLC framing, and security negotiation.

[No sources needed since this section summarizes without analyzing specific files]