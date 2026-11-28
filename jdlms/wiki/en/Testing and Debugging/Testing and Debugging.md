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

# Testing and Debugging

<cite>
**Referenced Files in This Document**
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
- [ClientServerSnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java)
- [ClientServerLnParalellTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java)
- [TestCosemClass.java](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java)
- [CipheringTest.java](file://src/test/java/org/openmuc/jdlms/CipheringTest.java)
- [SecurityUtilsTest.java](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java)
- [GracefulDisonnectTest.java](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java)
- [RawMessageListener.java](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java)
- [RawMessageData.java](file://src/main/java/org/openmuc/jdlms/RawMessageData.java)
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains how to test and debug jDLMS applications. It covers unit testing for COSEM object implementations and protocol helpers, integration testing for client-server scenarios, debugging techniques using raw message capture and event listeners, common testing patterns for attributes, methods, and events, and guidance for mocking server behavior, simulating meter responses, and validating security workflows such as authentication, encryption, key change, and push notifications.

## Project Structure
The repository separates unit tests, integration tests, and main library code:
- Unit tests under `src/test/java` exercise data types, ASN.1 conversion, HDLC framing, transport layers, ciphering, and connection lifecycle logic.
- Integration tests under `src/itest/java` run a real jDLMS TCP server alongside a client to validate end-to-end DLMS behaviors including large data streaming, authentication, encryption, selective access, and event notifications.
- Main library code under `src/main/java` exposes the public API for connections, security, COSEM objects, servers, and diagnostic interfaces.

```mermaid
graph TB
    subgraph "Tests"
        UT["Unit Tests<br/>src/test/java"]
        IT["Integration Tests<br/>src/itest/java"]
    end

    subgraph "Main Library"
        API["Public API<br/>org.openmuc.jdlms"]
        Internal["Internal Layers<br/>sessionlayer, transportlayer, internal"]
        Server["Server Implementation<br/>java-server"]
    end

    UT --> API
    IT --> API
    IT --> Server
    API --> Internal
```

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

## Core Components
This section documents the primary testing and debugging primitives used across the project.

- Raw message capture:
  - `RawMessageListener`: callback interface invoked when network traffic is captured between the jDLMS client and remote device.
  - `RawMessageData`: payload delivered to the listener, containing source (client/server), raw bytes, and parsed APDU information with COSEM PDU details.
- Protocol-level diagnostics:
  - `DlmsEventListener`: interface for receiving application-layer events from a remote meter, including data notification callbacks and connection closure events.
- Connection configuration:
  - `ConnectionBuilder`: base builder for creating `DlmsConnection` instances; it holds system title, challenge length, timeouts, logical device ID, client ID, security suite, HDLC parameters, and the raw message listener.
  - `Settings`: runtime settings exposed to internal components, including `rawMessageListener()` and security suite accessors.
- Test infrastructure:
  - Integration tests build an in-process `DlmsServer`, register COSEM objects, and connect clients over TCP to validate full protocol flows.

**Section sources**
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

## Architecture Overview
The following diagram shows how testing and debugging hooks integrate into the client-server architecture.

```mermaid
sequenceDiagram
    participant Test as "JUnit Test"
    participant Client as "TcpConnectionBuilder / DlmsConnection"
    participant Session as "Session Layer"
    participant Transport as "Transport Layer"
    participant Server as "DlmsServer / LogicalDevice"
    participant Listener as "RawMessageListener"

    Test->>Client: Build connection with SecuritySuite and options
    Client->>Session: Initialize session
    Session->>Transport: Open socket and exchange association messages
    Transport-->>Listener: messageCaptured(RawMessageData)
    Note over Client,Listener: Capture all raw frames for analysis
    Test->>Client: GET/SET/ACTION calls
    Client->>Session: Encode request APDU
    Session->>Transport: Send encoded frame
    Transport-->>Listener: messageCaptured(RawMessageData)
    Server-->>Client: Response or EventNotification
    Client-->>Test: GetResult/MethodResult or event callback
```

**Diagram sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)

## Detailed Component Analysis

### Unit Testing Strategies for COSEM Objects and Protocol Handlers
Use JUnit 5 (`@Test`, `@BeforeEach`, `@AfterEach`, `@Timeout`) to isolate behavior:
- COSEM attribute validation:
  - Define COSEM classes annotated with `@CosemClass`, expose getters/setters for attributes, and assert access modes, return values, and exception paths.
  - Example pattern: `TestCosemClass` provides fixed float/double/octet-string attributes and methods that simulate meter behavior and error conditions.
- Data conversion and ASN.1:
  - Validate encoding/decoding of COSEM PDUs and ASN.1 structures using known byte sequences.
  - Ciphering tests verify encrypted/decrypted payloads against expected hex strings and interoperability examples.
- HDLC and transport layers:
  - Use small isolated tests for FCS calculation, address parsing, parameter negotiation, UDP layer behavior, and wrapper headers.
- Security utilities:
  - Assert RFC 3394 key wrap/unwrap symmetry and correctness against reference vectors.

Recommended practices:
- Keep assertions explicit and use small fixtures.
- Use timeouts on integration-like unit tests to avoid hangs.
- Prefer deterministic inputs (fixed keys, fixed PDUs) for cryptographic tests.

**Section sources**
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)

### Integration Testing Approaches for Client-Server Scenarios
The integration test suite starts an in-memory jDLMS TCP server, registers COSEM objects, and exercises client operations:
- Basic attribute access:
  - Verify GET returns expected float/double values from registered COSEM attributes.
- Large data streaming:
  - Write and read back large octet strings via SET and GET, confirming block transfer behavior.
  - Exercise ACTION with large parameters using p-block streaming.
- Authentication mechanisms:
  - Test HLS SHA256 authentication and failure cases when keys do not match.
- Event notifications:
  - Configure push setup, trigger actions, and assert that the client receives event notifications with correct OBIS addresses and data.
- Selective access and key change:
  - Query current association’s object list, perform a secure key change method, update client encryption key, and re-access protected attributes.
- Concurrency and parallelism:
  - Parallel client-server tests help uncover race conditions and resource contention.

```mermaid
flowchart TD
    Start([Integration Test Entry]) --> SetupServer["Create LogicalDevice and register COSEM objects"]
    SetupServer --> BuildClient["Build TcpConnectionBuilder with SecuritySuite"]
    BuildClient --> Connect["Open DlmsConnection"]
    Connect --> Operations{"Operation Type?"}
    Operations -->|GET| GetAttr["Get attribute by Address"]
    Operations -->|SET| SetAttr["Set attribute with optional block transfer"]
    Operations -->|ACTION| CallAction["Invoke method with optional large parameter"]
    Operations -->|PUSH_SETUP| ConfigurePush["Configure PushSetup"]
    ConfigurePush --> TriggerEvent["Trigger action to emit event"]
    TriggerEvent --> WaitEvent["Wait for event notification"]
    GetAttr --> AssertGet["Assert result code and value"]
    SetAttr --> ReadBack["Read back and compare payload"]
    CallAction --> AssertAction["Assert success and side effects"]
    WaitEvent --> AssertEvent["Assert event address and payload"]
    AssertGet --> End([End])
    ReadBack --> End
    AssertAction --> End
    AssertEvent --> End
```

**Diagram sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [ClientServerSnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java)
- [ClientServerLnParalellTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnParalellTest.java)

### Debugging Techniques: Raw Message Listener and Protocol-Level Diagnostics
- RawMessageListener:
  - Register a listener through the connection builder to capture every transmitted and received frame.
  - Inspect `RawMessageData` for raw bytes, message source, and parsed APDU structure, including ACSE and COSEM PDUs.
- DlmsEventListener:
  - Subscribe to event notifications from the server; handle both successful data notifications and connection closure exceptions.
- Practical usage patterns:
  - Log or persist captured messages during failing tests to diagnose interoperability issues.
  - Filter messages by source to distinguish client-initiated vs server-initiated frames.
  - Combine event listener callbacks with timeouts and counters to assert asynchronous event delivery.

```mermaid
classDiagram
    class RawMessageListener {
        +messageCaptured(rawMessageData)
    }
    class RawMessageData {
        +getMessageSource()
        +getMessage()
        +getApdu()
    }
    class Apdu {
        +getCosemPdu()
        +getAcsePdu()
    }
    class CosemPdu {
        +getCipheredCosemPdu()
        +getPlainCosemPdu()
    }
    class DlmsEventListener {
        +onEventReceived(event)
        +connectionClosed(exception)
    }

    RawMessageData --> Apdu : "contains"
    Apdu --> CosemPdu : "contains"
```

**Diagram sources**
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

**Section sources**
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

### Common Testing Patterns for COSEM Attributes, Methods, and Events
- Attribute testing:
  - Validate getter methods return expected types and values.
  - Validate setter methods store values and can be read back.
  - Assert access mode enforcement by attempting unauthorized reads/writes.
- Method testing:
  - Invoke methods with valid and invalid parameters.
  - Check for specific exception types like illegal method access errors.
- Event handling:
  - Use CountDownLatch or AtomicReference to synchronize async event assertions.
  - Validate OBIS addresses and payload content in event notifications.
  - Ensure event registration occurs before triggering the server-side event emission.

Example references:
- Fixed attribute values and method signatures in `TestCosemClass`.
- Event notification assertion in integration tests using latch-based synchronization.

**Section sources**
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)
- [ClientServerLnTest.java:201-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L201-L475)

### Mocking COSEM Servers and Simulating Meter Responses
- Mockito usage:
  - Mock `DlmsConnection` and inject internal state via reflection where necessary, as seen in graceful disconnect tests.
  - Mock `SessionLayer.send` to intercept outgoing APDUs, decode them, and enqueue synthetic responses for controlled testing.
- Simulated responses:
  - Decode incoming bytes into `APdu`, extract ACSE APDUs, construct release response frames, and place them into the blocking queue to simulate server behavior.
- Limitations:
  - Private methods cannot be directly mocked without advanced frameworks; consider refactoring or relying on behavioral assertions.

```mermaid
sequenceDiagram
    participant Test as "GracefulDisconnectTest"
    participant Conn as "Mocked DlmsConnection"
    participant Session as "Mocked SessionLayer"
    participant Queue as "APduBlockingQueue"

    Test->>Conn: Inject mock Settings, SecuritySuite, SessionLayer
    Test->>Session: stub send(byte[], off, len)
    Session-->>Queue: Put decoded ReleaseResponse APDU
    Test->>Conn: invoke disconnect()
    Conn-->>Test: Assert release flow completes
```

**Diagram sources**
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)

**Section sources**
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)

### Testing Security Implementations: Encryption, Decryption, and Authentication Flows
- Ciphering tests:
  - Encrypt and decrypt sample APDUs and COSEM PDUs using AES-GCM and GMAC.
  - Validate against standard-compliant example vectors.
- Key wrapping:
  - Assert RFC 3394 wrap/unwrap symmetry and correctness with known master and data keys.
- Authentication flows:
  - Test successful HLS authentication and failure when keys mismatch.
  - Validate that wrong master keys prevent key changes and leave server restrictions unchanged.
- Key change workflow:
  - Query association object list, call key change method with correct master key, update client encryption key, and re-access protected attributes.

```mermaid
flowchart TD
    Start([Security Test Entry]) --> InitSuite["Build SecuritySuite with auth and encryption mechanisms"]
    InitSuite --> Encrypt["Encrypt APDU/COSEM PDU"]
    Encrypt --> CompareEnc["Compare encrypted output with expected vector"]
    CompareEnc --> Decrypt["Decrypt captured ciphertext"]
    Decrypt --> CompareDec["Compare decrypted output with original"]
    Decrypt --> AuthFlow["Run authentication flow"]
    AuthFlow --> KeyChange["Perform secure key change"]
    KeyChange --> Reconnect["Reconnect with new encryption key"]
    Reconnect --> AccessProtected["Access protected attributes"]
    AccessProtected --> End([End])
```

**Diagram sources**
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)
- [ClientServerLnTest.java:201-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L201-L475)

**Section sources**
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)
- [ClientServerLnTest.java:201-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L201-L475)

### Tools and Techniques for Analyzing Protocol Captures and Interoperability
- Capture raw frames:
  - Attach `RawMessageListener` to inspect both client and server traffic.
  - Parse APDU and COSEM PDU fields to understand association, GET/SET/ACTION, and release flows.
- Identify interoperability problems:
  - Compare captured PDUs with third-party device expectations.
  - Verify conformance settings, maximum PDU sizes, and security policies.
- Reproduce issues:
  - Save raw byte sequences and replay them in unit tests to validate decoder robustness.
  - Use timeout assertions to detect hangs or missing responses.

**Section sources**
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

## Dependency Analysis
The following diagram maps dependencies among testing and debugging components:

```mermaid
graph LR
    CB["ConnectionBuilder"] --> SM["SecuritySuite"]
    CB --> RL["RawMessageListener"]
    CB --> ST["Settings"]
    DC["DlmsConnection"] --> SL["SessionLayer"]
    DC --> RL
    DC --> DE["DlmsEventListener"]
    IT["Integration Tests"] --> DC
    IT --> DS["DlmsServer"]
    UT["Unit Tests"] --> DC
    UT --> SL
```

**Diagram sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)

**Section sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)

## Performance Considerations
- Large data transfers:
  - Integration tests exercise block transfer for large SET and ACTION parameters; ensure your tests include similar scenarios to validate throughput and fragmentation behavior.
- Timeouts:
  - Use `@Timeout` to avoid indefinite waits in event-driven tests.
- Network overhead:
  - Avoid capturing extremely verbose raw logs in performance-sensitive tests; filter or limit logging to relevant frames.
- Security cost:
  - Benchmark encryption/decryption and authentication flows with realistic payloads to identify bottlenecks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:

- Connection issues:
  - Verify logical device ID, client ID, and security suite match between client and server.
  - Confirm port availability and firewall rules for TCP connections.
  - Inspect raw messages to ensure association requests/responses are exchanged correctly.
- Protocol errors:
  - Check response codes for GET/SET/ACTION and handle non-success results explicitly.
  - Validate conformance settings and maximum PDU size compatibility.
  - For release flows, confirm proper handshake and reason codes in ACSE frames.
- Security failures:
  - Ensure authentication keys and mechanisms match exactly; mismatches cause association or key change failures.
  - After key change, update client encryption keys and reconnect.
- Event handling problems:
  - Ensure event listeners are set before triggering server events.
  - Use timeouts and counters to assert asynchronous events reliably.
- Performance problems:
  - Profile large data transfers and adjust block sizes.
  - Reduce unnecessary logging and focus on critical frames.

**Section sources**
- [ClientServerLnTest.java:1-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L475)
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

## Conclusion
Effective testing and debugging of jDLMS applications combine targeted unit tests for protocol internals with comprehensive integration tests that exercise real client-server interactions. Use `RawMessageListener` and `DlmsEventListener` to gain visibility into network and application-layer behavior. Validate security flows rigorously, simulate meter responses through mocks where appropriate, and analyze protocol captures to resolve interoperability issues. By following the patterns and guidance in this document, you can build robust, secure, and maintainable DLMS software.