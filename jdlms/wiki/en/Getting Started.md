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

# Getting Started

<cite>
**Referenced Files in This Document**
- [jdlms-doc.adoc](file://src/docs/asciidoc/jdlms-doc.adoc)
- [build.gradle](file://build.gradle)
- [configuration.gradle](file://configuration.gradle)
- [settings.gradle.kts](file://settings.gradle.kts)
- [ConsoleClient.java](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java)
- [ConsoleClient.bat](file://run-scripts/jdlms-console-client.bat)
- [ConsoleServer.bat](file://run-scripts/jdlms-console-server.bat)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
- [SampleClass.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java)
- [SampleClientServer.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClientServer.java)
- [BUILD_AND_RUN.md](file://BUILD_AND_RUN.md)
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
jDLMS is a Java implementation of the DLMS/COSEM protocol used for smart metering and utility device communication. It supports both client and server roles, allowing you to connect to real or simulated meters as a DLMS/COSEM client/master, or expose COSEM objects as a DLMS/COSEM server/slave. The library covers transport options such as HDLC over serial, HDLC over TCP, and Wrapper/TCP, and it integrates security mechanisms including authentication and encryption.

In the DLMS/COSEM ecosystem:
- A **logical device** represents a logical endpoint inside a physical meter.
- **COSEM objects** are organized by interface classes and exposed through attributes and methods.
- **OBIS addressing** identifies logical names (instance IDs) of COSEM objects.
- Clients typically use GET to read attributes and ACTION to invoke methods.
- Servers register COSEM classes and respond to attribute access and method invocations.

This guide helps you install jDLMS, build your first client and server, and explore the provided console tools for quick testing.

**Section sources**
- [jdlms-doc.adoc:1-20](file://src/docs/asciidoc/jdlms-doc.adoc#L1-L20)

## Project Structure
The repository contains:
- Core library source code under `src/main/java`.
- Server-side source code under `src/main/java-server`.
- Sample applications under `src/sample/java`.
- Console application entry points for immediate testing.
- Gradle build configuration files that assemble the distribution and copy dependencies into `build/libs-all`.
- Documentation sources under `src/docs/asciidoc`.

```mermaid
graph TB
    Root["Repository root"] --> SrcMain["src/main/java<br/>Library core"]
    Root --> SrcServer["src/main/java-server<br/>Server core"]
    Root --> Samples["src/sample/java<br/>Sample client and server"]
    Root --> Docs["src/docs/asciidoc<br/>User guide sources"]
    Root --> Scripts["run-scripts<br/>Console tool scripts"]
    Root --> BuildCfg["build.gradle<br/>Build tasks and plugins"]
    Root --> ConfigGradle["configuration.gradle<br/>Dependencies and source sets"]
```

**Diagram sources**
- [build.gradle:1-120](file://build.gradle#L1-L120)
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)

**Section sources**
- [build.gradle:1-120](file://build.gradle#L1-L120)
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)

## Core Components
Key components for getting started:
- **DlmsConnection**: Represents a DLMS/COSEM connection to a remote logical device. You create it using builders such as TcpConnectionBuilder.
- **TcpConnectionBuilder**: Builds a TCP-based DLMS connection with settings like port, security suite, and optional raw message listeners.
- **SecuritySuite**: Encapsulates authentication and encryption configuration, including passwords, keys, and mechanism selection.
- **AttributeAddress**: Identifies a COSEM object’s attribute using class ID, OBIS instance ID, and attribute ID.
- **AssociationLnAttribute**: Standard association logical name attribute, commonly used to enumerate available objects on a device.
- **GetResult**: Holds the result of a GET request, including access result codes and returned data.
- **DataObject**: Wraps DLMS data values such as octet strings, integers, dates, arrays, and enumerations.
- **DlmsServer**: Starts a DLMS/COSEM server, registers logical devices, and handles incoming requests.
- **LogicalDevice**: Represents a logical device on the server, including its identity and security restrictions.
- **CosemClass**, **CosemAttribute**, **CosemMethod**: Annotations and base types for defining server-side COSEM objects and their behavior.

These APIs allow you to read attributes like the object list, invoke methods, set attribute values, and handle events and notifications.

**Section sources**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [SampleClientServer.java:1-196](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClientServer.java#L1-L196)
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)

## Architecture Overview
At a high level, jDLMS sits between your application and the DLMS/COSEM protocol stack:

```mermaid
graph TB
    App["Your Application"] --> ClientApi["DLMS Client API<br/>DlmsConnection, AttributeAddress"]
    App --> ServerApi["DLMS Server API<br/>DlmsServer, LogicalDevice, CosemClass"]
    ClientApi --> Transport["Transport Layer<br/>TCP, HDLC, Wrapper"]
    ServerApi --> Transport
    Transport --> Protocol["DLMS/COSEM Protocol<br/>GET, SET, ACTION, Security"]
    Protocol --> Device["Smart Meter or Simulated Device"]
```

This diagram shows how your application uses jDLMS client and server APIs to communicate over transport layers while jDLMS handles protocol details such as association, security, and COSEM object addressing.

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### Installation and Build Setup
To work with jDLMS locally:
- Use Gradle to build the project.
- The main build task generates artifacts and copies all runtime dependencies into `build/libs-all`, which the console scripts expect.
- The project defines a Java toolchain target and source/target compatibility configured centrally.

Recommended steps:
1. Run the full build to compile sources, generate documentation, and assemble the distribution:
   - `./gradlew build`
2. If you only need the assembled JARs with dependencies:
   - `./gradlew jarAll`
3. Clean previous builds if necessary:
   - `./gradlew clean`

The build configuration includes:
- Central version and group metadata.
- Dependency declarations for ASN.1, serial transport, and cryptographic libraries.
- Source set definitions that include both client and server code.
- Tasks that package user guide HTML/PDF output and Javadoc.

**Section sources**
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)
- [build.gradle:1-120](file://build.gradle#L1-L120)
- [configuration.gradle:120-169](file://configuration.gradle#L120-L169)

### Maven Dependency Configuration
If you integrate jDLMS as a dependency in another Maven project, publish or consume it through the configured Maven publication. The central metadata includes:
- Group identifier for published artifacts.
- Artifact name and description indicating that jDLMS implements the DLMS/COSEM standard.
- License information included in the POM.

When consuming the published artifact, depend on the generated coordinates defined by the build system. Ensure your consuming project resolves transitive dependencies for ASN.1 encoding, serial transport, and Bouncy Castle if you use security features.

**Section sources**
- [configuration.gradle:140-169](file://configuration.gradle#L140-L169)

### Creating Your First DLMS Client
A minimal client example connects via TCP, configures a basic security suite, and reads the association logical device’s object list using an OBIS address.

Conceptual flow:
```mermaid
sequenceDiagram
    participant App as "Your Application"
    participant Builder as "TcpConnectionBuilder"
    participant Connection as "DlmsConnection"
    participant Meter as "Meter Logical Device"

    App->>Builder: Configure TCP host, port, and SecuritySuite
    Builder-->>App: DlmsConnection
    App->>Connection: Connect
    App->>Connection: Get AttributeAddress(AssociationLnAttribute.OBJECT_LIST,<br/>OBIS "0.0.40.0.0.255")
    Connection->>Meter: DLMS GET request
    Meter-->>Connection: AccessResultCode + DataObject
    Connection-->>App: GetResult
    App->>Connection: Disconnect
```

Key concepts:
- Use a TCP connection builder to configure the target host and port.
- Configure a SecuritySuite appropriate for your meter; start with password-based low-level authentication if your device requires it.
- Address the association logical name attribute using its OBIS instance ID.
- Inspect the access result code and extract the returned DataObject when successful.

For a concrete sample, see the sample client source.

**Diagram sources**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

**Section sources**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

### Setting Up a Simple DLMS Server
To run a simple server:
1. Define a COSEM class annotated with `@CosemClass`, exposing attributes and methods through annotations.
2. Create a LogicalDevice, optionally setting master keys and security restrictions.
3. Register your COSEM class with the logical device.
4. Start the server using the TCP server builder and bind it to a port.

Example concepts:
- Annotated COSEM class with an octet string attribute and methods.
- Logical device identity and security configuration.
- Interceptor usage for logging or intercepting invocation context.

For a complete demo that starts a server and then runs a client against it, refer to the sample client/server demo.

**Section sources**
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)
- [SampleClientServer.java:1-196](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClientServer.java#L1-L196)

### Using the Console Tools Without Writing Code
jDLMS ships with command-line tools for immediate testing:
- **ConsoleClient**: Connects to a DLMS device and provides an interactive console for operations such as scanning, reading, writing, and invoking methods.
- **ConsoleServer**: Starts a local DLMS server for testing clients without needing a physical meter.

How they work:
- The Windows batch scripts locate the assembled JARs in `build/libs-all` and launch the console application entry points.
- The console client parses command-line arguments, attempts to connect to the meter, and starts the interactive session.
- On errors, it prints usage information or connection error messages and exits with a non-zero status.

Quick usage:
1. Build the project so `build/libs-all` exists.
2. Run the console client script with no arguments to display help.
3. Run the console server script with no arguments to display help.
4. Follow the on-screen prompts or parameter documentation to connect to a device or simulate one.

**Section sources**
- [ConsoleClient.java:1-59](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java#L1-L59)
- [ConsoleClient.bat:1-6](file://run-scripts/jdlms-console-client.bat#L1-L6)
- [ConsoleServer.bat:1-6](file://run-scripts/jdlms-console-server.bat#L1-L6)
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)

### Understanding OBIS Addressing and COSEM Objects
DLMS/COSEM addresses objects using OBIS codes. For example:
- The clock logical name is often represented by a well-known OBIS address.
- The association logical name attribute can be accessed at OBIS `0.0.40.0.0.255`.

Attributes and methods belong to COSEM interface classes. You typically:
- Identify the COSEM class ID and OBIS instance ID.
- Specify the attribute ID for GET/SET or the method ID for ACTION.
- Choose between logical name referencing and short name referencing depending on the connection negotiation.

The user guide explains these concepts and links to the official DLMS object list maintained by the DLMS User Association.

**Section sources**
- [jdlms-doc.adoc:1-200](file://src/docs/asciidoc/jdlms-doc.adoc#L1-L200)

## Dependency Analysis
jDLMS depends on several external libraries:
- jASN1 for ASN.1 BER encoding/decoding.
- jRxTx for serial communication when using HDLC over serial.
- Bouncy Castle for cryptographic algorithms when enabling encryption or high-level authentication.

The build configuration centralizes these dependencies and ensures they are copied into the distribution alongside the jDLMS library.

```mermaid
graph TB
    Jdlms["jDLMS Library"] --> Jasn1["jASN1"]
    Jdlms --> Jrxtx["jRxTx"]
    Jdlms --> Bcprov["Bouncy Castle bcprov-jdk18on"]
```

**Diagram sources**
- [configuration.gradle:140-169](file://configuration.gradle#L140-L169)

**Section sources**
- [jdlms-doc.adoc:1-200](file://src/docs/asciidoc/jdlms-doc.adoc#L1-L200)
- [configuration.gradle:140-169](file://configuration.gradle#L140-L169)

## Performance Considerations
- Prefer logical name referencing for clarity and maintainability when working with OBIS addresses.
- Avoid unnecessary large block transfers; use selective access descriptors to limit data volume where possible.
- Reuse connections when performing multiple operations against the same logical device to reduce association overhead.
- Be mindful of network timeouts and response handling when communicating over unreliable transports.
- Profile cryptographic operations if enabling high-level authentication and encryption, as they add CPU overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- **Missing console application class**: This usually means the project has not been built yet. Run `./gradlew jarAll` to generate the JARs and copy dependencies into `build/libs-all`.
- **Incorrect JAR location**: The console scripts expect JARs under `build/libs-all`. Ensure the build completed successfully before running the scripts.
- **Parameter parsing errors**: The console client prints usage information when command-line parameters are invalid. Review the help output from the script.
- **Connection failures**: Check the target host, port, logical device address, and security suite configuration. Verify that the server side is running and matches the client’s expected authentication and encryption settings.
- **Access result code failures**: Inspect the access result code returned by GET/SET/ACTION calls. Failure codes indicate permission issues, unsupported operations, or malformed requests.

**Section sources**
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)
- [ConsoleClient.java:1-59](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java#L1-L59)

## Conclusion
You now have enough context to install jDLMS, build the project, create a basic DLMS client, set up a simple server, and test immediately with the console tools. As you progress, explore the full API documentation, the user guide, and the sample projects to learn advanced topics such as secure associations, key changes, event notifications, and complex COSEM object hierarchies.

[No sources needed since this section summarizes without analyzing specific files]