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
<div class="wiki-nav"><a href="../../../index.html">jDLMS Wiki</a> · <a href="../../../zh/">中文</a> · <a href="../../../en/">English</a> · <a href="../../../../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# Integration Testing

<cite>
**Referenced Files in This Document **
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
- [ClientServerSnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java)
- [ClientServerLnParalellTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java)
- [TestCosemClass.java](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java)
- [kamsprupDataBlockGObjectListGet.txt](file://src/test/resources/kamsprupDataBlockGObjectListGet.txt)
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
This document explains how the integration test suite exercises the full DLMS stack, from transport and session layers through application-layer COSEM objects. It focuses on three core test classes:

- `ClientServerLnTest`: end-to-end Local Network (LN) tests with TCP transport, authentication, security suites, event notifications, attribute/method access, and large data streaming.
- `ClientServerSnTest`: end-to-end Short Name (SN) object interaction tests, including per-item request handling, read-only attributes, large data reassembly, and information reports.
- `ClientServerLnParalellTest`: concurrency and parallel client connection validation for the server’s maximum client limit.

It also documents how to create custom COSEM classes for testing, how to use wire-format resources such as `kamsprupDataBlockGObjectListGet.txt`, and how to manage setup, teardown, and resource cleanup across test runs.

## Project Structure
The relevant integration test code lives under `src/itest/java/org/openmuc/jdlms/itest/`. The shared test COSEM class is `TestCosemClass.java`, while the LN and SN test suites are implemented by their respective test classes. A hex-encoded ASN.1/APDU trace file is stored under `src/test/resources/` and can be used when validating data block transfer behavior or replaying captured scenarios.

```mermaid
graph TB
    subgraph "Integration Tests"
        CLN["ClientServerLnTest"]
        CSN["ClientServerSnTest"]
        CPL["ClientServerLnParalellTest"]
        TCC["TestCosemClass"]
    end

    subgraph "Resources"
        HEX["kamsprupDataBlockGObjectListGet.txt"]
    end

    CLN --> TCC
    CSN --> TCC
    CPL -. "uses same server API" .-> CLN
    CPL -. "uses same server API" .-> CSN
    HEX -. "reference trace" .-> CLN
```

**Diagram sources **
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)
- [kamsprupDataBlockGObjectListGet.txt:1-69](file://src/test/resources/kamsprupDataBlockGObjectListGet.txt#L1-L69)

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)
- [kamsprupDataBlockGObjectListGet.txt:1-69](file://src/test/resources/kamsprupDataBlockGObjectListGet.txt#L1-L69)

## Core Components
This section summarizes the responsibilities of each integration test component.

| Component | Responsibility | Key Behaviors Validated |
|---|---|---|
| `ClientServerLnTest` | Builds an LN-capable DLMS server and client over TCP; exercises authentication, encryption, attribute reads/writes, method calls, push setup, event notifications, and large data streaming. | - TLS-like handshake via HLS authentication mechanisms<br/>- GMAC/AES-GMC security suite usage<br/>- Large set/action streaming into blocks<br/>- Per-method and per-attribute error codes<br/>- Event notification delivery and push setup triggers |
| `ClientServerSnTest` | Builds a DLMS server configured for short name referencing and validates SN-specific behaviors. | - Per-item get/set results for multiple addresses in one request<br/>- Read-only attribute enforcement<br/>- Large read reassembly<br/>- Information report delivery |
| `ClientServerLnParalellTest` | Validates concurrent client connections against a bounded server. | - Maximum client limit enforced<br/>- New connections rejected after capacity is reached<br/>- Thread-safe lifecycle management of the server |
| `TestCosemClass` | Lightweight LN COSEM object exposing attributes and methods for clients to exercise. | - Octet string, float32, float64 attributes<br/>- Method with success and failure paths<br/>- Reusable constants and instance ID |
| `kamsprupDataBlockGObjectListGet.txt` | Hex-encoded DLMS APDU/data-block sequence captured from real equipment. | - Reference trace for data block list retrieval<br/>- Validation aid for block numbering and list semantics |

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)
- [kamsprupDataBlockGObjectListGet.txt:1-69](file://src/test/resources/kamsprupDataBlockGObjectListGet.txt#L1-L69)

## Architecture Overview
The integration tests construct an in-process client-server pair using the DLMS library. Each test builds a `DlmsServer`, registers one or more `LogicalDevice` instances, and registers COSEM objects. Clients are built with `TcpConnectionBuilder` and connect back to localhost.

```mermaid
sequenceDiagram
    participant Test as "JUnit Test"
    participant Server as "DlmsServer"
    participant LD as "LogicalDevice"
    participant COSEM as "COSEM Object"
    participant Client as "DlmsConnection"

    Test->>Server: Build TCP server
    Test->>LD: Register COSEM objects
    Server-->>Test: Server ready
    Test->>Client: Build TCP client
    Client->>Server: Associate / Authenticate
    Server->>LD: Route request
    LD->>COSEM: Attribute access or method call
    COSEM-->>LD: Result or value
    LD-->>Server: DLMS response
    Server-->>Client: GET/SET/Action result
    Client-->>Test: Assertion
```

**Diagram sources **
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)

## Detailed Component Analysis

### ClientServerLnTest: Local Network End-to-End Scenarios
`ClientServerLnTest` demonstrates realistic LN scenarios:

- **Server bootstrap**: Creates a `LogicalDevice`, assigns master keys, configures client restrictions with a security suite, and registers COSEM objects before building the server.
- **Client bootstrap**: Uses `TcpConnectionBuilder` with logical device ID, client ID, security suite, and system title.
- **Attribute access**: Reads float32 and float64 attributes and asserts values.
- **Large data streaming**: Writes and reads large octet strings and passes action parameters that exceed single PDU size, verifying block-based streaming.
- **Authentication variants**: Exercises HLS authentication mechanisms, including successful cases and failures due to mismatched keys.
- **Event notifications**: Subscribes to event notifications and verifies payloads and target addresses.
- **Push setup**: Configures push settings and verifies that triggering the push produces an expected notification.
- **Security key rotation**: Demonstrates changing global unicast encryption keys through a DLMS method and reconnecting with updated keys.
- **Error paths**: Verifies that incorrect master keys lead to failed key-change operations.

```mermaid
flowchart TD
    Start([Test Entry]) --> BuildServer["Build DlmsServer with LogicalDevice"]
    BuildServer --> RegisterObjects["Register COSEM Objects"]
    RegisterObjects --> BuildClient["Build TcpConnectionBuilder client"]
    BuildClient --> Authenticate["Associate and Authenticate"]
    Authenticate --> Operation{"Operation Type?"}
    Operation -->|GET| ReadAttr["Read Attribute(s)"]
    Operation -->|SET| WriteAttr["Write Attribute(s)"]
    Operation -->|ACTION| CallMethod["Call Method"]
    ReadAttr --> AssertRead["Assert Result Code and Value"]
    WriteAttr --> AssertWrite["Assert AccessResultCode"]
    CallMethod --> AssertMethod["Assert MethodResultCode"]
    AssertRead --> Events["Optional: Set Event Listener"]
    AssertWrite --> Events
    AssertMethod --> Events
    Events --> Notify["Server Sends Notification or Push Triggers"]
    Notify --> VerifyNotify["Verify Payload and Address"]
    VerifyNotify --> SecurityKeyChange["Optional: Change Global Encryption Key"]
    SecurityKeyChange --> Reconnect["Reconnect With Updated Keys"]
    Reconnect --> End([Test Exit])
```

**Diagram sources **
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)

### ClientServerSnTest: Short Name Object Interactions
`ClientServerSnTest` configures the server with short name referencing and validates SN-specific behaviors:

- **Short name configuration**: Server is built with short name referencing; clients are configured accordingly.
- **Per-item responses**: Multiple attribute requests in one call return per-item results, allowing mixed success and error outcomes.
- **Read-only enforcement**: Attempts to write read-only attributes return appropriate access-denied codes.
- **Type mismatches**: Writing wrong types returns type-unmatched errors.
- **Large read streaming**: Large attribute reads are streamed and reassembled transparently.
- **HLS SHA-256 authentication**: Demonstrates successful authentication with SHA-256 mechanism and matching security suites.
- **Information reports**: Sets an event listener and verifies information report delivery from the server.

```mermaid
sequenceDiagram
    participant Test as "ClientServerSnTest"
    participant Server as "DlmsServer (SN)"
    participant LD as "LogicalDevice"
    participant Client as "DlmsConnection"
    participant Listener as "EventNotificationListener"

    Test->>Server: Build server with ReferencingMethod.SHORT
    Test->>LD: Register SnTestCosemClass and BigDataClass
    Test->>Client: Build client with SHORT referencing
    Client->>Server: Get multiple attributes
    Server-->>Client: List of per-item GetResults
    Client->>Client: Assert per-item codes and values
    Client->>Server: Set read-only attribute
    Server-->>Client: READ_WRITE_DENIED
    Client->>Server: Set wrong type
    Server-->>Client: TYPE_UNMATCHED
    Client->>Server: Get large attribute
    Server-->>Client: Reassembled large data
    Client->>Listener: Register information report listener
    Server->>Client: InformationReport(variableName, data)
    Listener-->>Test: Verify variable name and payload
```

**Diagram sources **
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)

**Section sources**
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)

### ClientServerLnParalellTest: Concurrent Connections and Parallel Requests
`ClientServerLnParalellTest` sets up a server with a maximum client limit and submits multiple client tasks concurrently:

- **Bounded server**: The server is configured with a maximum number of clients.
- **Parallel tasks**: A fixed thread pool creates multiple client connections with small delays between them.
- **Capacity enforcement**: Earlier connections succeed; the final connection exceeds capacity and fails with an I/O exception.
- **Lifecycle management**: Server is created once before all tests and closed after all tests.

```mermaid
flowchart TD
    Setup(["BeforeAll: Create Server"]) --> MaxClients["Set MaxClients"]
    MaxClients --> ThreadPool["Create FixedThreadPool"]
    ThreadPool --> Submit["Submit N client tasks"]
    Submit --> Delay["Sleep between submissions"]
    Delay --> Connect["Connect client"]
    Connect --> Capacity{"Within max clients?"}
    Capacity -->|Yes| Success["Connection succeeds"]
    Capacity -->|No| Reject["Connection rejected"]
    Success --> Collect["Collect Future results"]
    Reject --> Collect
    Collect --> Assert["Assert earlier successes and final rejection"]
    Assert --> Shutdown["Shutdown executor"]
    Shutdown --> Teardown(["AfterAll: Close server"])
```

**Diagram sources **
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)

**Section sources**
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)

### Creating Custom COSEM Classes for Testing: TestCosemClass Example
`TestCosemClass` illustrates how to define a lightweight COSEM object for integration tests:

- **Class annotation**: Declares the COSEM class identifier.
- **Attributes**: Defines octet string, float32, and float64 attributes with getters and setters.
- **Methods**: Exposes DLMS methods, including one that always throws an illegal method access result for error-path testing.
- **Constants**: Provides reusable class ID and instance ID for addressing.
- **Interceptor support**: Accepts a DLMS interceptor in its constructor to integrate with the DLMS invocation pipeline.

```mermaid
classDiagram
    class CosemInterfaceObject {
        +constructor(id, interceptor)
        +getters()
        +setters()
    }

    class TestCosemClass {
        +byte[] D1_DATA
        +String ID
        +int CLASS_ID
        -DataObject d1
        -DataObject d2
        -DataObject d3
        +constructor(interceptor)
        +getD1() DataObject
        +getD2() DataObject
        +getD3() DataObject
        +hello() void
        +hello2(datO) DataObject
        +setD1(d1) void
    }

    TestCosemClass --|> CosemInterfaceObject : "extends"
```

**Diagram sources **
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)

**Section sources**
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)

### Using kamsprupDataBlockGObjectListGet.txt for Data Block Transfer Validation
The file `kamsprupDataBlockGObjectListGet.txt` contains hex-encoded DLMS messages representing a data block object list retrieval scenario. While it is not directly loaded by the current test classes, it serves as a reference artifact for:

- **Validating block numbering**: Ensuring that block numbers increment correctly during multi-block transfers.
- **Verifying list semantics**: Confirming that object list entries correspond to expected OBIS addresses and attribute descriptors.
- **Comparing protocol behavior**: Checking whether the implementation’s APDU framing matches captured real-device behavior.
- **Regression checks**: Replaying sequences to detect regressions in ASN.1 encoding or block handling logic.

To use this resource:

1. Load the file content as a byte array or stream.
2. Parse each line as a hex-encoded message.
3. Feed the decoded bytes into a lower-layer decoder or compare against expected frames.
4. Validate block numbers, list lengths, and attribute descriptors against known expectations.
5. Use assertions to confirm that the implementation handles partial blocks, continuation blocks, and completion blocks consistently.

**Section sources**
- [kamsprupDataBlockGObjectListGet.txt:1-69](file://src/test/resources/kamsprupDataBlockGObjectListGet.txt#L1-L69)

## Dependency Analysis
The integration tests depend on the following runtime components:

- **DLMS server**: `DlmsServer.tcpServerBuilder()` constructs an in-process server.
- **Logical devices**: `LogicalDevice` holds COSEM objects and client restrictions.
- **COSEM objects**: Registered via `registerCosemObject`; these implement attribute and method handlers.
- **Transport layer**: `TcpConnectionBuilder` connects clients to the server over TCP.
- **Security suite**: `SecuritySuite` configures authentication and encryption mechanisms.
- **Addressing models**: LN uses base names and instance IDs; SN uses short names and base names configured via `ReferencingMethod.SHORT`.

```mermaid
graph LR
    Test["Integration Test Class"] --> Server["DlmsServer"]
    Server --> LD["LogicalDevice"]
    LD --> COSEM["COSEM Object"]
    Test --> Client["TcpConnectionBuilder -> DlmsConnection"]
    Client --> Server
    Client --> Sec["SecuritySuite"]
    LD --> Sec
```

**Diagram sources **
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)

## Performance Considerations
- **Large data streaming**: Tests validate both attribute writes and method parameters exceeding typical PDU sizes. Ensure that your COSEM classes handle large payloads efficiently and avoid unnecessary copies.
- **Server PDU limits**: When simulating constrained servers, configure smaller maximum receive PDU sizes to force block streaming and verify robustness.
- **Concurrency limits**: Use bounded thread pools and explicit timeouts to prevent flaky parallel tests. The parallel test demonstrates rejecting connections beyond the configured maximum.
- **Resource cleanup**: Always close servers and connections in `@AfterEach` or `@AfterAll` to avoid port leaks and dangling threads.
- **Event listeners**: Use `CountDownLatch` or similar synchronization primitives to avoid race conditions when verifying asynchronous notifications.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions observed in the integration tests:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Authentication fails during association | Mismatched authentication mechanism or keys between client and server | Align `SecuritySuite` configuration and ensure client and server share compatible keys and mechanisms. |
| Wrong encryption key change fails | Incorrect master key used for key-change method | Verify the master key passed to the key-change method matches the server-side restriction. |
| Large SET or ACTION times out or truncates | Server PDU size too small or client/server streaming misconfiguration | Increase server `maxReceivePduSize` if needed; verify block-based streaming is enabled. |
| Event notification not received | No event listener registered or wrong address/object targeted | Register `EventNotificationListener` before triggering notifications and verify the target `AttributeAddress`. |
| SN per-item response order incorrect | Mixed valid and invalid attribute addresses in one request | Check that the client sends addresses in the expected order and assert per-item results individually. |
| Parallel connection tests fail intermittently | Insufficient sleep between connections or insufficient client limit | Increase delay between submissions and ensure `MaxClients` matches expected concurrency. |
| Information report not delivered | Missing listener or wrong variable name mapping | Register the listener and verify the server sends the expected variable name and payload. |

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java:1-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L259)
- [ClientServerLnParalellTest.java:1-115](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java#L1-L115)

## Conclusion
The integration test suite provides comprehensive coverage of DLMS communication scenarios across LN and SN modes. `ClientServerLnTest` exercises authentication, security suites, attribute and method access, event notifications, push setup, and large data streaming. `ClientServerSnTest` validates per-item responses, read-only enforcement, large data reassembly, and information reports. `ClientServerLnParalellTest` ensures the server enforces maximum client limits under concurrency. `TestCosemClass` offers a reusable template for defining COSEM objects in tests, and `kamsprupDataBlockGObjectListGet.txt` serves as a reference trace for data block transfers. By following the patterns documented here, you can build realistic client-server environments, extend test COSEM classes, and confidently validate the full DLMS stack.

[No sources needed since this section summarizes without analyzing specific files]