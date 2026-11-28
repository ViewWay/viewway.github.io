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

# ACCESS Service Implementation

<cite>
**Referenced Files in This Document**   
- [AccessRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java)
- [AccessRequestProcessorTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessorTest.java)
- [Access_Request.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request.java)
- [Access_Response.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response.java)
- [Access_Request_Body.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Body.java)
- [Access_Response_Body.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Body.java)
- [Access_Request_Specification.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Specification.java)
- [Access_Response_Specification.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Specification.java)
- [Access_Request_Get.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Get.java)
- [Access_Request_Get_With_Selection.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Get_With_Selection.java)
- [Access_Request_Set.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Set.java)
- [Access_Request_Set_With_Selection.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Set_With_Selection.java)
- [Access_Request_Action.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Action.java)
- [Access_Response_Get.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Get.java)
- [Access_Response_Set.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Set.java)
- [Access_Response_Action.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Action.java)
- [AccessResultCode.java](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java)
- [MethodResultCode.java](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java)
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
This document describes the end-to-end implementation of the DLMS Green Book Ed. 10 §9.3.9 ACCESS service in this project. The ACCESS service allows a single request to carry a list of attribute reads, attribute writes, and method invocations together with their corresponding data values, and returns one result per specification plus the read or method return data.

Key implementation characteristics:
- ASN.1-generated AXDR types model the request and response structures.
- There are 14 generated classes for ACCESS request/response variants.
- Request opcode 0xD9 maps to `Access_Request`; response opcode 0xDA maps to `Access_Response`.
- Five specification forms are supported: plain get, set, action, and each with selection.
- `AccessRequestProcessor` processes all specifications sequentially, supports self-descriptive echoing and break-on-failure semantics, and enforces exactly-once side effects when the response is too large by downgrading results instead of re-executing requests.

## Project Structure
The ACCESS implementation spans three layers:

1. **ASN.1-generated COSEM types**: define wire formats for `Access_Request`, `Access_Response`, their bodies, and the five specification/result choices.
2. **Server-side processor**: `AccessRequestProcessor` implements the business logic for parsing, dispatching, result collection, and fallback handling.
3. **Public result enums**: `AccessResultCode` and `MethodResultCode` represent outcome codes for attribute access and method execution.

```mermaid
graph TB
    subgraph "Generated ASN.1 Types"
        AR["Access_Request"]
        ARB["Access_Request_Body"]
        ARS["Access_Request_Specification"]
        ARG["Access_Request_Get"]
        ARGS["Access_Request_Get_With_Selection"]
        ARS_SET["Access_Request_Set"]
        ARSS["Access_Request_Set_With_Selection"]
        ARA["Access_Request_Action"]

        ARR["Access_Response"]
        ARBB["Access_Response_Body"]
        ARRS["Access_Response_Specification"]
        ARG_R["Access_Response_Get"]
        ARS_R["Access_Response_Set"]
        ARA_R["Access_Response_Action"]
    end

    subgraph "Processing Layer"
        PROC["AccessRequestProcessor"]
        CODES["AccessResultCode / MethodResultCode"]
    end

    AR --> ARB
    ARB --> ARS
    ARS --> ARG
    ARS --> ARGS
    ARS --> ARS_SET
    ARS --> ARSS
    ARS --> ARA

    ARR --> ARBB
    ARBB --> ARRS
    ARRS --> ARG_R
    ARRS --> ARS_R
    ARRS --> ARA_R

    PROC --> AR
    PROC --> ARR
    PROC --> CODES
```

**Diagram sources**
- [Access_Request.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request.java#L1-L106)
- [Access_Request_Body.java:1-134](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Body.java#L1-L134)
- [Access_Request_Specification.java:1-256](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Specification.java#L1-L256)
- [Access_Request_Get.java:1-90](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Get.java#L1-L90)
- [Access_Request_Get_With_Selection.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Get_With_Selection.java#L1-L99)
- [Access_Request_Set.java:1-90](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Set.java#L1-L90)
- [Access_Request_Set_With_Selection.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Set_With_Selection.java#L1-L99)
- [Access_Request_Action.java:1-90](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Action.java#L1-L90)
- [Access_Response.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response.java#L1-L106)
- [Access_Response_Body.java:1-165](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Body.java#L1-L165)
- [Access_Response_Specification.java:1-202](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Specification.java#L1-L202)
- [Access_Response_Get.java:1-91](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Get.java#L1-L91)
- [Access_Response_Set.java:1-91](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Set.java#L1-L91)
- [Access_Response_Action.java:1-91](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Action.java#L1-L91)
- [AccessRequestProcessor.java:1-393](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L1-L393)

**Section sources**
- [AccessRequestProcessor.java:1-60](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L1-L60)
- [Access_Request.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request.java#L1-L106)
- [Access_Response.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response.java#L1-L106)

## Core Components
The ACCESS service is centered on `AccessRequestProcessor`. It receives a decoded `COSEMpdu` containing an `Access_Request`, evaluates its flags, processes every specification in order, collects parallel result and data lists, optionally echoes the request specification, and sends an `Access_Response` when the service class is confirmed.

Important behavioral rules implemented:
- **Self-descriptive bit**: echoes the original request specification list into the response body.
- **Break-on-failure processing option**: after the first failure, later entries receive null-data and repeat the failure code without being executed.
- **Unconfirmed service class**: processes requests but does not send a response.
- **Too-large response fallback**: replaces real data with null-data and converts successful GET results to `OTHER_REASON`, while preserving existing failure codes.
- **Exactly-once side effects**: the fallback builds a new response from already processed results; it never re-invokes attribute setters or methods.

**Section sources**
- [AccessRequestProcessor.java:22-58](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L22-L58)
- [AccessRequestProcessor.java:60-120](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L120)
- [AccessRequestProcessor.java:260-393](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L260-L393)

## Architecture Overview
At runtime, the server association layer routes an incoming ACCESS request to `AccessRequestProcessor.processRequest`. The processor:

1. Extracts `long-invoke-id-and-priority` and decodes self-descriptive, break-on-failure, and confirmed-service-class bits.
2. Builds an initial `Access_Response` by calling `processAccessRequestBody`.
3. If unconfirmed, returns immediately.
4. If the assembled response would exceed the peer’s PDU size, rebuilds the response using the too-large fallback.
5. Encodes the final `Access_Response` into a COSEM PDU and sends it through `AssociationMessenger`.

```mermaid
sequenceDiagram
    participant Peer as "DLMS Peer"
    participant Messenger as "AssociationMessenger"
    participant Processor as "AccessRequestProcessor"
    participant Directory as "DataDirectory"
    participant Codec as "AXDR Encoder"

    Peer->>Messenger: "Receive COSEMpdu with Access_Request"
    Messenger->>Processor: "processRequest(request)"
    Processor->>Processor: "decode invoke-id and priority flags"
    Processor->>Processor: "processAccessRequestBody()"
    loop "For each specification"
        Processor->>Directory: "get / set / invokeMethod"
        Directory-->>Processor: "result + optional data"
    end
    alt "Confirmed service"
        Processor->>Messenger: "pduSizeTooLarge(response)?"
        alt "Too large"
            Processor->>Processor: "unreturnableBody(processed)"
        end
        Processor->>Codec: "encode Access_Response"
        Codec-->>Messenger: "APdu"
        Messenger-->>Peer: "Send Access_Response"
    else "Unconfirmed service"
        Processor-->>Messenger: "no response"
    end
```

**Diagram sources**
- [AccessRequestProcessor.java:60-120](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L120)
- [AccessRequestProcessor.java:201-393](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L201-L393)

## Detailed Component Analysis

### Generated ASN.1 Data Model
The ACCESS protocol uses two top-level sequences and two bodies:

| Class | Purpose | Key Fields |
|---|---|---|
| `Access_Request` | Server-facing request carrying invoke identifier, date-time, and request body | `long_invoke_id_and_priority`, `date_time`, `access_request_body` |
| `Access_Request_Body` | List of specifications and parallel list of data | `access_request_specification`, `access_request_list_of_data` |
| `Access_Response` | Server response carrying invoke identifier, date-time, and response body | `long_invoke_id_and_priority`, `date_time`, `access_response_body` |
| `Access_Response_Body` | Optional echoed request specification, parallel response data, and result specifications | optional `access_request_specification`, `access_response_list_of_data`, `access_response_specification` |

There are 14 generated ACCESS-related classes:

| Category | Classes |
|---|---|
| Top-level request/response | `Access_Request`, `Access_Response` |
| Bodies | `Access_Request_Body`, `Access_Response_Body` |
| Request specifications | `Access_Request_Specification`, `Access_Request_Get`, `Access_Request_Get_With_Selection`, `Access_Request_Set`, `Access_Request_Set_With_Selection`, `Access_Request_Action` |
| Response specifications | `Access_Response_Specification`, `Access_Response_Get`, `Access_Response_Set`, `Access_Response_Action` |

```mermaid
classDiagram
    class Access_Request {
        +long long_invoke_id_and_priority
        +byte[] date_time
        +Access_Request_Body access_request_body
    }
    class Access_Response {
        +long long_invoke_id_and_priority
        +byte[] date_time
        +Access_Response_Body access_response_body
    }
    class Access_Request_Body {
        +List~Access_Request_Specification~ access_request_specification
        +List~Data~ access_request_list_of_data
    }
    class Access_Response_Body {
        +Optional~List~Access_Request_Specification~~ access_request_specification
        +List~Data~ access_response_list_of_data
        +List~Access_Response_Specification~ access_response_specification
    }
    class Access_Request_Specification {
        +choice Get
        +choice Set
        +choice Action
        +choice Get_With_Selection
        +choice Set_With_Selection
    }
    class Access_Response_Specification {
        +choice Get
        +choice Set
        +choice Action
    }
    Access_Request --> Access_Request_Body
    Access_Response --> Access_Response_Body
    Access_Request_Body --> Access_Request_Specification
    Access_Response_Body --> Access_Response_Specification
```

**Diagram sources**
- [Access_Request.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request.java#L1-L106)
- [Access_Response.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response.java#L1-L106)
- [Access_Request_Body.java:1-134](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Body.java#L1-L134)
- [Access_Response_Body.java:1-165](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Body.java#L1-L165)
- [Access_Request_Specification.java:1-256](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Specification.java#L1-L256)
- [Access_Response_Specification.java:1-202](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Specification.java#L1-L202)

**Section sources**
- [Access_Request.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request.java#L1-L106)
- [Access_Response.java:1-106](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response.java#L1-L106)
- [Access_Request_Body.java:1-134](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Body.java#L1-L134)
- [Access_Response_Body.java:1-165](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Body.java#L1-L165)
- [Access_Request_Specification.java:1-256](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Specification.java#L1-L256)
- [Access_Response_Specification.java:1-202](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Response_Specification.java#L1-L202)

### Specification Forms
The ACCESS request supports five specification forms, encoded through the choice tag in `Access_Request_Specification`:

| Choice Index | Form | Input Data | Output Data |
|---|---|---:|---:|
| 1 | `ACCESS_REQUEST_GET` | None | Attribute value |
| 2 | `ACCESS_REQUEST_SET` | Required attribute value | Null-data |
| 3 | `ACCESS_REQUEST_ACTION` | Optional method parameter | Optional method return parameters |
| 4 | `ACCESS_REQUEST_GET_WITH_SELECTION` | Selective access descriptor | Attribute value |
| 5 | `ACCESS_REQUEST_SET_WITH_SELECTION` | Selective access descriptor plus required value | Null-data |

Unknown specification choices are treated as read-write-denied GET failures.

**Section sources**
- [Access_Request_Specification.java:1-256](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Access_Request_Specification.java#L1-L256)
- [AccessRequestProcessor.java:140-170](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L140-L170)

### Processing Logic
`AccessRequestProcessor.processAccessRequestBody` performs these steps:

1. Iterate over the request specification list.
2. Consume the parallel request data list element-by-element.
3. Maintain the first failure code seen.
4. If break-on-failure is enabled and a previous failure occurred, append null-data and a repeated failure result without executing the current entry.
5. Otherwise, dispatch to `getEntry`, `setEntry`, or `actionEntry`.
6. Append the entry’s response data and response specification.
7. After iteration, attach the parallel lists to the response body.

```mermaid
flowchart TD
    Start(["Start processAccessRequestBody"]) --> Init["Initialize response lists<br/>and firstFailureCode"]
    Init --> Loop{"More specifications?"}
    Loop -->|No| AttachLists["Attach lists to response body"]
    AttachLists --> End(["Return response body"])
    Loop -->|Yes| CheckBreak{"breakOnFailure<br/>and firstFailureCode known?"}
    CheckBreak -->|Yes| Skip["Append null-data and repeated failure result"]
    Skip --> Loop
    CheckBreak -->|No| Dispatch{"Specification kind"}
    Dispatch -->|GET| DoGet["Read attribute"]
    Dispatch -->|GET_WITH_SELECTION| DoGetSel["Read attribute with selection"]
    Dispatch -->|SET| DoSet["Validate and write attribute"]
    Dispatch -->|SET_WITH_SELECTION| DoSetSel["Validate and write attribute with selection"]
    Dispatch -->|ACTION| DoAction["Invoke method"]
    Dispatch -->|UNKNOWN| Unknown["Report READ_WRITE_DENIED GET failure"]
    DoGet --> Record["Record data and success/failure"]
    DoGetSel --> Record
    DoSet --> Record
    DoSetSel --> Record
    DoAction --> Record
    Unknown --> Record
    Record --> UpdateFirst["Update firstFailureCode if needed"]
    UpdateFirst --> Loop
```

**Diagram sources**
- [AccessRequestProcessor.java:100-170](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L100-L170)

**Section sources**
- [AccessRequestProcessor.java:100-170](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L100-L170)

### Too-Large Result Downgrade and Exactly-Once Semantics
When `AssociationMessenger.pduSizeTooLarge(response)` reports that the normal response would be too large, the processor constructs a fallback response through `unreturnableBody`. The important guarantees are:

- Every entry’s response data becomes null-data.
- Entries that succeeded become `OTHER_REASON`.
- Entries that failed retain their original failure code.
- The echoed request specification is preserved if present.
- Requests are **not** re-executed, so attribute writes and method calls have exactly-once side effects.

```mermaid
flowchart TD
    Start(["Too-large response detected"]) --> BuildFallback["Build unreturnableBody from processed response"]
    BuildFallback --> PreserveEcho{"Echoed request specification present?"}
    PreserveEcho -->|Yes| CopyEcho["Copy echoed specification"]
    PreserveEcho -->|No| KeepEmpty["Keep empty optional specification"]
    CopyEcho --> IterateResults["Iterate already computed results"]
    KeepEmpty --> IterateResults
    IterateResults --> Succeeded{"Original result is SUCCESS?"}
    Succeeded -->|Yes| OtherReason["Use OTHER_REASON"]
    Succeeded -->|No| KeepFailure["Keep original failure code"]
    OtherReason --> AddNullData["Add null-data and downgrade result"]
    KeepFailure --> AddNullData
    AddNullData --> Done(["Return fallback response"])
```

**Diagram sources**
- [AccessRequestProcessor.java:260-393](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L260-L393)

**Section sources**
- [AccessRequestProcessor.java:260-393](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L260-L393)

### Result Codes
Attribute access uses `AccessResultCode`; method invocation uses `MethodResultCode`. The processor maps:

- Successful attribute reads to `SUCCESS`.
- Attribute access exceptions to the exception’s `AccessResultCode`.
- Set operations to `TYPE_UNMATCHED` when no value is provided.
- Method invocations to `MethodResultCode.SUCCESS` unless an access exception occurs.
- Too-large successful GET results to `OTHER_REASON` during fallback.

**Section sources**
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [AccessRequestProcessor.java:170-259](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L170-L259)

## Dependency Analysis
`AccessRequestProcessor` depends on:

- **ASN.1-generated types**: `Access_Request`, `Access_Response`, bodies, and specification classes.
- **Public result enums**: `AccessResultCode` and `MethodResultCode`.
- **Internal infrastructure**: `DataConverter`, `AttributeAddress`, `SelectiveAccessDescription`, `SetParameter`, `MethodParameter`, `LogicalDevice`, `DataDirectory`, `ConnectionId`, and `AssociationMessenger`.
- **Tests**: `AccessRequestProcessorTest` validates behavior including self-descriptive echoing, break-on-failure, unconfirmed responses, attribute/method dispatch, selective access, and too-large fallback.

```mermaid
graph LR
    PROC["AccessRequestProcessor"] --> GEN_REQ["Generated ACCESS Request Types"]
    PROC --> GEN_RESP["Generated ACCESS Response Types"]
    PROC --> CODES["AccessResultCode / MethodResultCode"]
    PROC --> CONV["DataConverter"]
    PROC --> DIR["DataDirectory"]
    PROC --> MES["AssociationMessenger"]
    TEST["AccessRequestProcessorTest"] --> PROC
```

**Diagram sources**
- [AccessRequestProcessor.java:1-393](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L1-L393)
- [AccessRequestProcessorTest.java:1-544](file://src/test/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessorTest.java#L1-L544)

**Section sources**
- [AccessRequestProcessor.java:1-393](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L1-L393)
- [AccessRequestProcessorTest.java:1-544](file://src/test/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessorTest.java#L1-L544)

## Performance Considerations
- **Single-pass processing**: Specifications are processed in order with one pass over both the specification and data lists. Complexity is linear in the number of specifications.
- **No GBT for ACCESS**: The implementation explicitly avoids general block transfer for ACCESS. Large results are degraded rather than split across multiple PDUs.
- **Fallback cost**: The too-large fallback iterates the already produced result list once and builds new lists; it does not re-execute business logic.
- **Memory usage**: Each entry creates a `Data` object and an `Access_Response_Specification` object. For very large batch sizes, this increases memory pressure before encoding.
- **Serialization cost**: Encoding happens once per confirmed response, except that the fallback path may construct a second response body before encoding.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their likely causes:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| A SET entry has no returned data | By design, SET specifications return null-data | Verify the result code instead of expecting data |
| A SET fails with type-unmatched | No value was supplied or the value choice is null-data | Supply a non-null `Data` value |
| Later entries show the same failure code | Break-on-failure is enabled | Disable the processing-option flag or inspect the first failure |
| Confirmed ACCESS request produces no response | Unconfirmed service class is used | Set the service-class bit if a response is required |
| Successful GET shows `OTHER_REASON` | Response was too large and fell back | Reduce result size or split logical operations |
| Method is not invoked after failure | Break-on-failure stopped further processing | Remove break-on-failure or fix the earlier operation |
| Method call throws access error | Method invocation raised an illegal-method-access exception | Inspect the `MethodResultCode` from the exception |

**Section sources**
- [AccessRequestProcessor.java:100-259](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L100-L259)
- [AccessRequestProcessorTest.java:201-486](file://src/test/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessorTest.java#L201-L486)

## Conclusion
The ACCESS service implementation follows GB Ed. 10 §9.3.9 closely: a single request carries a heterogeneous list of attribute and method operations, and the response preserves the ordering of results alongside parallel data. The 14 generated ASN.1 classes provide a strict wire format, while `AccessRequestProcessor` centralizes control flow, flags, dispatch, and safety guarantees. Its too-large fallback ensures predictable network behavior without compromising the exactly-once semantics of writes and method calls. Tests cover the full range of specification forms, error paths, selective access, and the critical downgrade behavior.

[No sources needed since this section summarizes without analyzing specific files]