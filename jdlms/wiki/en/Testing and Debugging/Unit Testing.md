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

# Unit Testing

<cite>
**Referenced Files in This Document **
- [CosemDateTest.java](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java)
- [CosemDateTimeTest.java](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java)
- [CosemDate.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java)
- [CosemDateTime.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java)
- [DataConverterTest.java](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [AttributeDirectoryTest.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectoryTest.java)
- [GmacTest.java](file://src/test/java/org/openmuc/jdlms/GmacTest.java)
- [InvokeIdAndPrioTest.java](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java)
- [ResponseQueueTest.java](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java)
- [SecurityUtilsTest.java](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java)
- [HdlcFrameTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java)
- [CipheringTest.java](file://src/test/java/org/openmuc/jdlms/CipheringTest.java)
- [ResponseQueue.java](file://src/main/java/org/openmuc/jdlms/ResponseQueue.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [GracefulDisonnectTest.java](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java)
- [LnConformanceSettingTest.java](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java)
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
10. [Appendices](#appendices)

## Introduction
This document explains how to write and maintain unit tests for the jDLMS client library, server implementation, and internal utilities. It focuses on:

- COSEM data types such as `CosemDate` and `CosemDateTime`, including edge cases and boundary conditions.
- Protocol-related components such as HDLC frame handling, ASN.1 data conversion, and security processing.
- Attribute directory validation and method parameter validation patterns.
- DLMS-specific logic such as GMAC calculations, invoke ID management, and response queue operations.
- Mocking techniques for external dependencies like transport layers and cryptographic providers.
- Assertion strategies for DLMS error codes, exception handling, and state transitions.
- Coverage guidelines across client code, server code, and internal helpers.

The examples reference existing JUnit 5 test classes and production classes so that you can extend them with additional cases without reinventing patterns.

## Project Structure
The relevant testing surface is organized under `src/test/java/org/openmuc/jdlms`, mirroring the main source layout:

- Data type tests live under `datatypes`.
- Internal protocol and codec tests live under `internal`.
- Session-layer and transport-layer tests live under `sessionlayer` and `transportlayer`.
- Server-side tests live under `java-server`.
- Integration-style end-to-end tests live under `itest`.

```mermaid
graph TB
    TestRoot["src/test/java/org/openmuc/jdlms"] --> DataTypes["datatypes"]
    TestRoot --> Internal["internal"]
    TestRoot --> SessionLayer["sessionlayer"]
    TestRoot --> TransportLayer["transportlayer"]
    TestRoot --> InterfaceClass["interfaceclass"]
    TestRoot --> ServerTests["java-server (server tests)"]
    TestRoot --> Itest["itest (integration tests)"]
```

**Diagram sources **
- [CosemDateTest.java:1-94](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L94)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [UdpLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L1-L200)

**Section sources**
- [CosemDateTest.java:1-94](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L94)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [UdpLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L1-L200)

## Core Components
The following components are central to unit testing in jDLMS:

| Component | Responsibility | Typical Test Focus |
|---|---|---|
| `CosemDate` | COSEM date representation and validation | Year, month, day-of-month, day-of-week, last-day flags, invalid ranges |
| `CosemDateTime` | COSEM date-time, deviation, clock status | Symmetric encode/decode, time-zone deviation, unspecified fields |
| `DataConverter` | Conversion between ASN.1 `Data` and `DataObject` | Round-trip fidelity, correct choice tags, float/double precision |
| `HdlcFrame` / `HdlcMessageDecoder` | HDLC framing and decoding | Frame types, addresses, multi-frame streams |
| `ResponseQueue` | Response waiting and error propagation | Success retrieval, error rethrow, timeout behavior |
| `SecuritySuite` / `HlsSecretProcessor` | Security negotiation and GMAC processing | Standard GMAC vectors, mocked keys |
| `SecurityUtils` | Key wrapping and unwrapping | RFC 3394 symmetry and expected outputs |
| Invoke ID management | DLMS invoke ID and priority encoding | Confirmed mode bits, priority bit, id increment |
| Attribute directory | Attribute metadata lookup | Valid attribute resolution, missing attribute exceptions |
| Ciphering modules | APDU encryption and authentication | AES-GMAC vectors, authenticated-and-encrypted vs encrypted-only |

**Section sources**
- [CosemDate.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L200)
- [CosemDateTime.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L200)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [ResponseQueue.java:1-92](file://src/main/java/org/openmuc/jdlms/ResponseQueue.java#L1-L92)

## Architecture Overview
The test suite covers a layered stack from data types through protocol handlers to security utilities. The diagram maps tests to their primary production targets.

```mermaid
graph TB
    subgraph "Data Types"
        CosemDate["CosemDate"]
        CosemDateTime["CosemDateTime"]
        CosemTime["CosemTime"]
        DataObject["DataObject"]
    end

    subgraph "Protocol Layers"
        DataConverter["DataConverter"]
        HdlcFrame["HdlcFrame"]
        UdpLayer["UdpLayer"]
        ResponseQueue["ResponseQueue"]
    end

    subgraph "Security"
        SecuritySuite["SecuritySuite"]
        GmacProcessor["HlsSecretProcessor / GMAC"]
        SecurityUtils["SecurityUtils"]
        GcmModule["GcmModule"]
    end

    subgraph "DLMS Logic"
        InvokeId["Invoke ID and Priority"]
        Conformance["Conformance Settings"]
        AttributeDir["Attribute Directory"]
    end

    CosemDate --> DataConverter
    CosemDateTime --> DataConverter
    CosemTime --> DataConverter
    DataConverter --> DataObject

    HdlcFrame --> UdpLayer
    UdpLayer --> ResponseQueue

    SecuritySuite --> GmacProcessor
    SecuritySuite --> GcmModule
    SecurityUtils --> SecuritySuite

    InvokeId --> ResponseQueue
    Conformance --> DataConverter
    AttributeDir --> CosemDateTime
```

**Diagram sources **
- [CosemDate.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L200)
- [CosemDateTime.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L200)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [UdpLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L1-L200)
- [ResponseQueue.java:1-92](file://src/main/java/org/openmuc/jdlms/ResponseQueue.java#L1-L92)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)
- [LnConformanceSettingTest.java:1-65](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java#L1-L65)
- [AttributeDirectoryTest.java:1-60](file://src/test/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectoryTest.java#L1-L60)

## Detailed Component Analysis

### COSEM Date and DateTime Testing Strategy
`CosemDate` validates year, month, day-of-month, and day-of-week, including special values such as “last day of month” and “second last day of month.” `CosemDateTime` adds time fields, GMT deviation, and clock status flags. Existing tests demonstrate:

- Boundary value construction for last-day and recurring weekday expressions.
- Parameterized invalid inputs that should throw `IllegalArgumentException`.
- Symmetric encode/decode round trips.
- Deviation field verification, including unspecified deviation.

Recommended additional cases:

- Minimum and maximum year values.
- Month boundaries and unspecified month.
- Day-of-month zero, thirty-one, last-day flags, and second-last-day flags.
- Day-of-week one through seven and unspecified day-of-week.
- Negative and positive deviation limits.
- Clock status combinations and invalid flag sets.
- Interaction between unspecified time fields and decode behavior.

```mermaid
flowchart TD
    Start(["Construct CosemDate or CosemDateTime"]) --> ValidateYear["Validate year range"]
    ValidateYear --> ValidateMonth["Validate month or month flag"]
    ValidateMonth --> ValidateDayOfMonth["Validate day-of-month or special flags"]
    ValidateDayOfMonth --> ValidateDayOfWeek["Validate day-of-week if present"]
    ValidateDayOfWeek --> ValidateTimeFields["Validate hour, minute, second, hundredths"]
    ValidateTimeFields --> ValidateDeviation["Validate GMT deviation bounds"]
    ValidateDeviation --> Encode["Encode octet string"]
    Encode --> Decode["Decode and verify fields"]
    Decode --> End(["Round-trip success or assertion failure"])
```

**Diagram sources **
- [CosemDate.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L200)
- [CosemDateTime.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L200)

**Section sources**
- [CosemDateTest.java:1-94](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L94)
- [CosemDateTimeTest.java:1-159](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java#L1-L159)
- [CosemDate.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L200)
- [CosemDateTime.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L200)

### DataConverter and COSEM Data Type Encoding
`DataConverter` converts between ASN.1 `Data` structures and domain `DataObject` instances. Tests assert:

- Float and double conversions preserve approximate values.
- Date, time, and date-time objects use the correct ASN.1 choice tags rather than generic octet strings.
- Round-trip encoding preserves byte sequences.

Testing guidance:

- Use parameterized tests for multiple numeric types.
- Assert both the encoded choice index and the underlying bytes.
- Cover null or `DONT_CARE` cases by verifying null data behavior.
- Add compact array and structure coverage when needed.

```mermaid
sequenceDiagram
    participant Test as "DataConverterTest"
    participant Converter as "DataConverter"
    participant DataObj as "DataObject"
    participant Asn1Data as "ASN.1 Data"

    Test->>Converter: convertDataObjectToData(DataObject)
    Converter->>Asn1Data: build Data with correct choice tag
    Test->>Converter: convertDataToDataObject(Asn1Data)
    Converter->>DataObj: reconstruct typed DataObject
    Test-->>Test: assert choice index and bytes
```

**Diagram sources **
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)

**Section sources**
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)

### HDLC Frame Decoding and Transport Layer Testing
HDLC tests validate frame decoding, frame type identification, address parsing, and multi-frame streams. Transport layer tests should focus on UDP packetization, stream abstraction, timeouts, and closed-state behavior.

Recommended test scenarios:

- Known captured frames decoded into expected frame types and addresses.
- Multi-frame message streams parsed correctly.
- UDP output flushing at the maximum payload size.
- Input stream behavior when packets arrive out of order or not at all.
- Socket close and resource cleanup.

```mermaid
sequenceDiagram
    participant Test as "HdlcFrameTest"
    participant Decoder as "HdlcMessageDecoder"
    participant Transport as "TransportLayer mock"
    participant Stream as "InputStream"

    Test->>Transport: getInputStream()
    Transport-->>Stream: returns ByteArrayInputStream
    Test->>Decoder: decode(RawMessageDataBuilder, TransportLayer, offset)
    Decoder->>Transport: read frames
    Transport-->>Decoder: bytes from input stream
    Decoder-->>Test: list of HdlcFrame
    Test-->>Test: assert frame count and properties
```

**Diagram sources **
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [UdpLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L1-L200)

**Section sources**
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [UdpLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L1-L200)

### Security Utilities and GMAC Calculations
Security tests cover:

- GMAC challenge-response using a mocked `SecuritySuite`.
- AES key wrap and unwrap symmetry according to RFC 3394.
- APDU encryption and authentication vectors using `GcmModule`.

Guidelines:

- Use standard example vectors to avoid relying on implementation randomness.
- Mock `SecuritySuite` to provide deterministic encryption and authentication keys.
- Verify exact byte arrays for cryptographic outputs where the specification defines them.
- Include negative tests for invalid ciphertexts and mismatched keys.

```mermaid
sequenceDiagram
    participant Test as "GmacTest"
    participant SecSuite as "SecuritySuite mock"
    participant Processor as "HlsSecretProcessor"
    participant Crypto as "GMAC provider"

    Test->>SecSuite: getGlobalUnicastEncryptionKey()
    Test->>SecSuite: getAuthenticationKey()
    Test->>Processor: process(challenge, secSuite, systemTitle, frameCounter)
    Processor->>Crypto: compute GMAC
    Crypto-->>Processor: MAC bytes
    Processor-->>Test: resultStoC
    Test-->>Test: assertArrayEquals(expectedBytes)
```

**Diagram sources **
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

**Section sources**
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

### Invoke ID Management and Priority Handling
Invoke ID and priority tests show how to exercise connection-level methods by mocking `DlmsConnection`, setting internal state via reflection, and asserting the resulting first byte of the invoke ID and priority value.

Testing strategy:

- Parameterize confirmed-mode enabled/disabled and priority settings.
- Stub only the behavioral dependency `confirmedModeEnabled()`.
- Call the real method through Mockito’s real-method invocation wrapper.
- Assert the computed invoke ID byte against expected hexadecimal constants.

```mermaid
flowchart TD
    Setup["Mock DlmsConnection<br/>set confirmedModeEnabled"] --> State["Set internal invokeId via reflection"]
    State --> Call["Call invokeIdAndPriorityFor(prio)"]
    Call --> AssertByte["Assert first byte matches expected"]
    AssertByte --> Done["Pass or fail parameterized case"]
```

**Diagram sources **
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)

**Section sources**
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)

### Response Queue Operations
`ResponseQueue` wraps an `ArrayBlockingQueue` with error propagation and optional timeout behavior. Tests verify:

- Error insertion causes `poll()` to throw the stored exception.
- Successful PDU insertion returns the same object.
- Polled state is reset after polling.

Additional recommended cases:

- Timeout-based polling returning null or throwing interruption exceptions.
- Multiple producers/consumers to exercise thread-safety.
- Clear operation resetting queued data and errors.

```mermaid
flowchart TD
    PutError["putError(IOException)"] --> MarkError["Store lastError"]
    MarkError --> EnqueueDummy["Enqueue empty COSEMpdu"]
    EnqueueDummy --> Poll["poll()"]
    Poll --> CheckError{"lastError != null?"}
    CheckError -->|Yes| ThrowError["Throw lastError and clear it"]
    CheckError -->|No| ReturnPdu["Return COSEMpdu"]
    ThrowError --> ResetPolled["Reset polled state"]
    ReturnPdu --> ResetPolled
    ResetPolled --> End(["Operation complete"])
```

**Diagram sources **
- [ResponseQueueTest.java:1-55](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L1-L55)
- [ResponseQueue.java:1-92](file://src/main/java/org/openmuc/jdlms/ResponseQueue.java#L1-L92)

**Section sources**
- [ResponseQueueTest.java:1-55](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L1-L55)
- [ResponseQueue.java:1-92](file://src/main/java/org/openmuc/jdlms/ResponseQueue.java#L1-L92)

### Attribute Directory and Method Parameter Validation
Attribute directory tests demonstrate:

- Resolving a known interface class and attribute identifier to an `AttributeClass`.
- Throwing `AttributeNotFoundException` for unknown combinations.

When testing method parameter validation:

- Provide valid parameter sets and assert successful execution.
- Provide invalid parameter sets and assert specific exceptions or result codes.
- Use parameterized tests for repeated validation rules.
- For public APIs, prefer explicit assertions over reflection; reserve reflection for internal state manipulation when necessary.

**Section sources**
- [AttributeDirectoryTest.java:1-60](file://src/test/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectoryTest.java#L1-L60)

### DLMS-Specific Logic: Conformance, Ciphering, and Graceful Disconnect
Conformance settings tests assert bit packing and symmetry between converter functions. Ciphering tests validate AES-GMAC encryption and decryption vectors. Graceful disconnect tests simulate session-layer responses and APDU decoding paths.

Guidelines:

- Keep cryptographic vectors stable and referenced from comments or resources.
- Separate pure algorithm tests from integration tests that require network or device behavior.
- Mock higher layers when testing lower-level protocol details.
- Use reflective helpers sparingly and document why they are required.

**Section sources**
- [LnConformanceSettingTest.java:1-65](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java#L1-L65)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)

## Dependency Analysis
The following diagram highlights test-to-production dependencies and common mocking points.

```mermaid
graph LR
    DataTypeTests["DataType Tests"] --> CosemDate["CosemDate"]
    DataTypeTests --> CosemDateTime["CosemDateTime"]
    CodecTests["Codec Tests"] --> DataConverter["DataConverter"]
    CodecTests --> DataObject["DataObject"]
    HdlcTests["HDLC Tests"] --> HdlcFrame["HdlcFrame"]
    HdlcTests --> TransportMock["TransportLayer mock"]
    SecurityTests["Security Tests"] --> SecuritySuite["SecuritySuite"]
    SecurityTests --> GmacProcessor["HlsSecretProcessor"]
    SecurityTests --> GcmModule["GcmModule"]
    InvokeTests["Invoke ID Tests"] --> DlmsConnection["DlmsConnection mock"]
    QueueTests["ResponseQueue Tests"] --> ResponseQueue["ResponseQueue"]
```

**Diagram sources **
- [CosemDateTest.java:1-94](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L94)
- [CosemDateTimeTest.java:1-159](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java#L1-L159)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)
- [ResponseQueueTest.java:1-55](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L1-L55)

**Section sources**
- [CosemDateTest.java:1-94](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L94)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)
- [ResponseQueueTest.java:1-55](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L1-L55)

## Performance Considerations
- Prefer lightweight unit tests for data types and converters; these should run quickly without network access.
- Avoid expensive cryptographic operations inside tight loops; precompute vectors or reuse fixtures.
- Keep blocking queue tests deterministic; do not rely on arbitrary thread scheduling.
- Use parameterized tests to increase coverage without duplicating setup code.
- Reserve integration tests for end-to-end scenarios involving sockets, devices, or full association flows.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:

- **Invalid date/time construction**: When adding new boundary cases, ensure constructors reject invalid years, months, days, hours, minutes, seconds, hundredths, and deviations. Assert `IllegalArgumentException` for clearly invalid inputs.
- **Incorrect ASN.1 choice tags**: If `DataConverter` encodes dates or times as generic octet strings, check the `Data` choice index and compare encoded bytes.
- **Cryptographic mismatches**: Verify that mocked keys, system titles, frame counters, and security policies match the expected vector. Do not change fixed hex vectors unless the specification changes.
- **Invoke ID byte differences**: Confirm whether confirmed mode is enabled and which priority bit is set before asserting the expected first byte.
- **Response queue surprises**: Ensure tests do not leave pending items or errors in shared queues; create fresh instances per test and call `clear()` if needed.
- **Reflection usage**: Reflection is used in some tests to set private fields. Limit its use to cases where the API does not expose the necessary configuration. Document the reason and keep helper methods isolated.

**Section sources**
- [CosemDateTimeTest.java:1-159](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java#L1-L159)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)
- [ResponseQueueTest.java:1-55](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L1-L55)
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)

## Conclusion
jDLMS unit tests cover data-type validation, protocol conversion, HDLC framing, security processing, invoke ID handling, response queuing, attribute directory validation, conformance settings, and ciphering vectors. The most effective approach combines:

- Strict boundary and edge-case testing for COSEM types.
- Byte-level assertions for ASN.1 and cryptographic outputs.
- Mocking of external dependencies to isolate protocol logic.
- Parameterized tests for repeated validation rules.
- Clear separation between unit tests and integration tests.

Maintain consistency by following the existing test patterns, documenting fixture vectors, and avoiding unnecessary reflection.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Assertion Patterns Summary
- Equality: Use direct equality checks for constructed objects and decoded values.
- Array equality: Use byte-array assertions for encoded payloads and cryptographic outputs.
- Exception expectations: Assert specific exceptions for invalid parameters and malformed data.
- Choice indices: Assert ASN.1 choice indices to prevent accidental fallback to generic encodings.
- State transitions: For connection and session behavior, assert expected states or responses after invoking real methods under controlled mocks.

**Section sources**
- [CosemDateTimeTest.java:1-159](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java#L1-L159)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)
- [ResponseQueueTest.java:1-55](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L1-L55)

### Recommended Test Matrix
| Area | Positive Cases | Negative Cases | Edge Cases |
|---|---|---|---|
| `CosemDate` | Valid year/month/day | Out-of-range values | Last-day and second-last-day flags |
| `CosemDateTime` | Valid date/time/deviation | Invalid deviation, invalid clock status | Unspecified fields, symmetric encode/decode |
| `DataConverter` | Correct typed conversions | Null or unsupported types | Exact tag and byte preservation |
| HDLC | Known frames, multi-frame streams | Malformed frames | Address pairs and frame types |
| Security | Standard vectors | Wrong keys, wrong IV | Wrap/unwrap symmetry |
| Invoke ID | Confirmed and unconfirmed modes | N/A | Priority bit combinations |
| ResponseQueue | Successful poll | Error rethrow | Timeout and interrupt behavior |
| Attribute directory | Known attributes | Unknown class/attribute | Exception type and message |
| Conformance | Bit packing | Incomplete sets | Symmetric converter behavior |

**Section sources**
- [CosemDateTest.java:1-94](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L94)
- [CosemDateTimeTest.java:1-159](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java#L1-L159)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)
- [InvokeIdAndPrioTest.java:1-76](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java#L1-L76)
- [ResponseQueueTest.java:1-55](file://src/test/java/org/openmuc/jdlms/ResponseQueueTest.java#L1-L55)
- [AttributeDirectoryTest.java:1-60](file://src/test/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectoryTest.java#L1-L60)
- [LnConformanceSettingTest.java:1-65](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java#L1-L65)