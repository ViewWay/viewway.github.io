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

# ASN.1 Code Generation

<cite>
**Referenced Files in This Document**
- [ASN1.G](file://asn1/axdr-compiler/antlr/ASN1.G)
- [Compiler.java](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java)
- [XmlToJavaTranslator.java](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java)
- [ASN1Model.java](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASN1Model.java)
- [ASNModule.java](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASNModule.java)
- [AsnTypes.java](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/AsnTypes.java)
- [axdr-compiler.sh](file://asn1/axdr-compiler/run-scripts/axdr-compiler.sh)
- [build.gradle](file://asn1/axdr-compiler/build.gradle)
- [cosem.asn](file://asn1/cosem/cosem.asn)
- [iso-acse-layer.asn](file://asn1/iso-acse-layer/iso-acse-layer.asn)
- [compile.sh](file://asn1/cosem/compile.sh)
- [compile.sh](file://asn1/iso-acse-layer/compile.sh)
- [AxdrType.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrType.java)
- [AxdrSequenceOf.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java)
- [AxdrOptional.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOptional.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [ACSEApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/ACSEApdu.java)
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
This document explains the jDLMS ASN.1 code generation system that converts COSEM and ISO ACSE protocol specifications into Java types and AXDR encoders/decoders. The system is centered on an ANTLR 2.7.7-based grammar, a compiler pipeline that produces XML from parsed ASN.1 models, and a Java generator that writes type-safe classes under `src/main/java-gen/`. Generated types implement an internal AXDR interface and are consumed by the DLMS runtime for encoding and decoding messages.

AXDR here refers to the compact XER-like binary encoding used by jDLMS for selected COSEM PDUs. It differs from traditional BER by using length-prefixed lists and tagless primitive fields inside explicitly tagged containers where applicable. This makes generated structures more predictable and efficient for constrained DLMS links while remaining compatible with the existing jASN1 infrastructure.

## Project Structure
The repository separates protocol specifications, the compiler tool, generated sources, and runtime implementation:

- Protocol specifications
  - COSEM PDU definitions: `asn1/cosem/cosem.asn`
  - ISO ACSE layer definitions: `asn1/iso-acse-layer/iso-acse-layer.asn`
- Compiler tool
  - ANTLR grammar: `asn1/axdr-compiler/antlr/ASN1.G`
  - Compiler entry point and translator: `asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/`
  - Parser model: `asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/`
  - Build and script helpers: `asn1/axdr-compiler/build.gradle`, `asn1/axdr-compiler/run-scripts/axdr-compiler.sh`
- Generated Java types
  - COSEM types: `src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/`
  - ACSE types: `src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/`
- Runtime AXDR framework
  - Interface and helper types: `src/main/java/org/openmuc/jdlms/internal/asn1/axdr/`
  - Data conversion between AXDR types and DLMS domain objects: `src/main/java/org/openmuc/jdlms/internal/DataConverter.java`

```mermaid
graph TB
  subgraph "Specifications"
    cosem_asn["cosem.asn"]
    acse_asn["iso-acse-layer.asn"]
  end

  subgraph "Compiler Tool"
    antlr_grammar["ANTLR Grammar<br/>ASN1.G"]
    compiler_main["Compiler.java"]
    xml_translator["XmlToJavaTranslator.java"]
    parser_model["Parser Model<br/>ASN1Model / ASNModule / AsnTypes"]
  end

  subgraph "Generated Types"
    gen_cosem["java-gen COSEM types"]
    gen_acse["java-gen ACSE types"]
  end

  subgraph "Runtime"
    axdr_interface["AxdrType interface"]
    axdr_types["AxdrSequenceOf / AxdrOptional"]
    data_converter["DataConverter"]
  end

  cosem_asn --> compiler_main
  acse_asn --> compiler_main
  antlr_grammar --> compiler_main
  compiler_main --> xml_translator
  compiler_main --> parser_model
  xml_translator --> gen_cosem
  xml_translator --> gen_acse
  gen_cosem --> axdr_interface
  gen_acse --> axdr_interface
  axdr_types --> data_converter
  data_converter --> gen_cosem
```

**Diagram sources**
- [ASN1.G:1-60](file://asn1/axdr-compiler/antlr/ASN1.G#L1-L60)
- [Compiler.java:83-172](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L83-L172)
- [XmlToJavaTranslator.java:47-110](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java#L47-L110)
- [ASN1Model.java:1-18](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASN1Model.java#L1-L18)
- [ASNModule.java:1-87](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASNModule.java#L1-L87)
- [AsnTypes.java:1-73](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/AsnTypes.java#L1-L73)
- [cosem.asn:1-40](file://asn1/cosem/cosem.asn#L1-L40)
- [iso-acse-layer.asn:1-35](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L35)
- [COSEMpdu.java:1-60](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L60)
- [ACSEApdu.java:1-60](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/ACSEApdu.java#L1-L60)
- [AxdrType.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrType.java#L1-L31)
- [AxdrSequenceOf.java:1-50](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L50)
- [AxdrOptional.java:1-40](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOptional.java#L1-L40)
- [DataConverter.java:40-80](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L40-L80)

**Section sources**
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [ASN1.G:1-120](file://asn1/axdr-compiler/antlr/ASN1.G#L1-L120)
- [Compiler.java:1-172](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L1-L172)
- [XmlToJavaTranslator.java:1-120](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java#L1-L120)

## Core Components
The code generation pipeline has four main layers:

1. **ANTLR grammar and lexer/parser**
   - The grammar file defines tokens and parsing rules for ASN.1 constructs such as `SEQUENCE`, `CHOICE`, `IMPLICIT`, `EXPLICIT`, `OPTIONAL`, and basic types.
   - ANTLR 2.7.7 generates `ASNLexer` and `ASNParser`, which parse `.asn` files into a runtime model.

2. **Parser model**
   - `ASN1Model` is the root JAXB-serializable object representing one module definition.
   - `ASNModule` holds module identifiers, imports, exports, type collections, and tag defaults.
   - `AsnTypes` aggregates parsed type nodes (sequences, choices, integers, strings, etc.).

3. **Compiler entry point and XML bridge**
   - `Compiler.main` parses command-line arguments, creates an `ASN1Model`, marshals it to XML via JAXB, and passes the XML to the translator.
   - Options include output directory, base package name, and optional XML printing.

4. **XML-to-Java translator**
   - `XmlToJavaTranslator` walks the XML AST and writes Java source files under the configured output directory.
   - It derives class names, inheritance, fields, enums, and encode/decode methods based on ASN.1 structure and tagging rules.

**Section sources**
- [ASN1.G:1-120](file://asn1/axdr-compiler/antlr/ASN1.G#L1-L120)
- [ASN1Model.java:1-18](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASN1Model.java#L1-L18)
- [ASNModule.java:1-87](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASNModule.java#L1-L87)
- [AsnTypes.java:1-73](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/AsnTypes.java#L1-L73)
- [Compiler.java:61-172](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L61-L172)
- [XmlToJavaTranslator.java:47-110](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java#L47-L110)

## Architecture Overview
The compilation process transforms ASN.1 specifications into Java types implementing `AxdrType`. These types are then used by DLMS application logic through `DataConverter` and related components.

```mermaid
sequenceDiagram
  participant User as "User or Build Script"
  participant CompileScript as "compile.sh"
  participant Compiler as "Compiler.main"
  participant Lexer as "ASNLexer"
  participant Parser as "ASNParser"
  participant Model as "ASN1Model / ASNModule"
  participant JAXB as "JAXB Marshaller"
  participant Translator as "XmlToJavaTranslator"
  participant FileSystem as "Generated .java Files"

  User->>CompileScript: Run specification compile script
  CompileScript->>Compiler: java org.openmuc.axdr.compiler.Compiler ...
  Compiler->>Lexer: create stream and tokenize ASN file
  Lexer-->>Parser: token stream
  Parser->>Model: populate ASNModule and types
  Compiler->>JAXB: marshal ASN1Model to XML
  JAXB-->>Compiler: XML bytes
  Compiler->>Translator: translate(XML, outputDir)
  Translator->>FileSystem: write generated Java classes
```

**Diagram sources**
- [compile.sh:1-7](file://asn1/cosem/compile.sh#L1-L7)
- [Compiler.java:83-172](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L83-L172)
- [ASN1Model.java:1-18](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASN1Model.java#L1-L18)
- [XmlToJavaTranslator.java:47-110](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java#L47-L110)

## Detailed Component Analysis

### ANTLR Grammar for ASN.1 Parsing
The grammar defines:
- Lexical tokens for ASN.1 keywords (`INTEGER`, `OCTET STRING`, `SEQUENCE`, `CHOICE`, `IMPLICIT`, `EXPLICIT`, `OPTIONAL`, etc.).
- Operators and literals used in constraints and values.
- Token classification for identifiers, numbers, bit/hex strings, whitespace, and comments.

This grammar is compiled by ANTLR 2.7.7 and used at runtime by `Compiler` to build the parser model.

**Section sources**
- [ASN1.G:1-120](file://asn1/axdr-compiler/antlr/ASN1.G#L1-L120)

### Compiler Entry Point and Command-Line API
`Compiler` supports:
- `-o <output_dir>`: Base directory for generated Java classes.
- `-p <package_name>`: Base package prefix appended with module-derived paths.
- `-x`: Print intermediate XML representation to standard output.
- `<asn1_file>`: Input ASN.1 file path.

It also sets a default namespace derived from the module identifier when none is provided.

```mermaid
flowchart TD
  Start(["Start Compiler"]) --> ParseArgs["Parse Arguments"]
  ParseArgs --> ValidArgs{"Arguments Valid?"}
  ValidArgs -->|No| PrintUsage["Print Usage and Exit"]
  ValidArgs -->|Yes| CreateModel["Create ASN1Model from ASN File"]
  CreateModel --> MarshalXML["Marshal ASN1Model to XML"]
  MarshalXML --> PrintCheck{"Print XML?"}
  PrintCheck -->|Yes| DumpXML["Write XML to stdout"]
  PrintCheck -->|No| SkipDump["Skip XML dump"]
  DumpXML --> Translate["Run XmlToJavaTranslator"]
  SkipDump --> Translate
  Translate --> Generate["Write Java Source Files"]
  Generate --> End(["Exit"])
```

**Diagram sources**
- [Compiler.java:61-172](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L61-L172)

**Section sources**
- [Compiler.java:61-172](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L61-L172)

### Parser Model Classes
- `ASN1Model`: Root serializable model containing module metadata, runtime arguments, and the parsed `ASNModule`.
- `ASNModule`: Holds module identifier, import/export symbols, type lists, value lists, and tag defaults.
- `AsnTypes`: Aggregates typed lists for ASN.1 elements such as sequences, choices, integers, octet strings, and tagged types.

These classes form the intermediate representation serialized to XML before translation.

```mermaid
classDiagram
  class ASN1Model {
    +String moduleDirectory
    +String outputDirectory
    +String[] runtimeArguments
    +String moduleNS
    +ASNModule module
  }

  class ASNModule {
    +AsnTypes asnTypes
    +ArrayList asnValues
    +List~String~ exportSymbolList
    +boolean exported
    +ArrayList importSymbolFromModuleList
    +ArrayList importSymbolList
    +boolean imported
    +AsnModuleIdentifier moduleIdentifier
    +boolean tag
    +String tagDefault
  }

  class AsnTypes {
    +ArrayList anys
    +ArrayList bitStrings
    +ArrayList booleans
    +ArrayList characterStrings
    +ArrayList choices
    +ArrayList defineds
    +ArrayList embeddeds
    +ArrayList enums
    +ArrayList externals
    +ArrayList integers
    +ArrayList nulls
    +ArrayList objectIdentifiers
    +ArrayList octetStrings
    +ArrayList reals
    +ArrayList relativeOids
    +ArrayList selections
    +ArrayList sequenceSets
    +ArrayList taggeds
  }

  ASN1Model --> ASNModule : "contains"
  ASNModule --> AsnTypes : "contains"
```

**Diagram sources**
- [ASN1Model.java:1-18](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASN1Model.java#L1-L18)
- [ASNModule.java:1-87](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASNModule.java#L1-L87)
- [AsnTypes.java:1-73](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/AsnTypes.java#L1-L73)

**Section sources**
- [ASN1Model.java:1-18](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASN1Model.java#L1-L18)
- [ASNModule.java:1-87](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/ASNModule.java#L1-L87)
- [AsnTypes.java:1-73](file://asn1/axdr-compiler/src/main/java/org/bn/compiler/parser/model/AsnTypes.java#L1-L73)

### XML-to-Java Translation Logic
`XmlToJavaTranslator` reads the JAXB-produced XML and generates Java source files:
- It determines the target package from the module namespace.
- It inspects tag defaults and explicit/implicit tagging behavior.
- For explicitly tagged elements, it may extend underlying BER classes rather than AXDR classes, following protocol-specific rules.
- It emits constructors, field accessors, enum choice tables, and encode/decode methods appropriate for each ASN.1 construct.

```mermaid
flowchart TD
  ReadXml["Read JAXB XML"] --> GetNamespace["Extract Module Namespace"]
  GetNamespace --> IterateTypes["Iterate ASN Types"]
  IterateTypes --> CheckTagged{"Explicitly Tagged?"}
  CheckTagged -->|Yes| SelectParent["Select Parent Class<br/>possibly switch Axdr* to Ber*"]
  CheckTagged -->|No| GenerateAxdrClass["Generate AXDR-Compatible Class"]
  SelectParent --> WriteFields["Write Fields and Constructors"]
  GenerateAxdrClass --> WriteFields
  WriteFields --> WriteMethods["Write Encode/Decode Methods"]
  WriteMethods --> EmitFile["Emit Java File"]
```

**Diagram sources**
- [XmlToJavaTranslator.java:47-110](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java#L47-L110)

**Section sources**
- [XmlToJavaTranslator.java:47-110](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java#L47-L110)

### COSEM ASN.1 Specification
The COSEM specification defines:
- Module identifiers and object identifiers for association control and ACSE.
- Top-level CHOICE `COSEMpdu` enumerating all supported DLMS and ACSE APDUs.
- Useful types like `Integer8`, `Unsigned16`, `CosemObjectInstanceId`, descriptors, and result structures.
- Service error variants and general block transfer, ciphering, and signing PDUs.

```mermaid
flowchart TD
  Module["XDLMS_1 Module"] --> Definitions["DEFINITIONS ::="]
  Definitions --> ObjectIds["Object Identifiers"]
  Definitions --> COSEMpdu["COSEMpdu CHOICE"]
  COSEMpdu --> StandardPDUs["Standard DLMS PDUs"]
  COSEMpdu --> ACPDUs["AC SE APDUs"]
  COSEMpdu --> LNPDUs["LN Referencing PDUs"]
  COSEMpdu --> CipheredPDUs["Global/Dedicated Ciphered PDUs"]
  Definitions --> DataTypes["Basic Types and Descriptors"]
```

**Diagram sources**
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)

**Section sources**
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)

### ISO ACSE Layer ASN.1 Specification
The ACSE specification defines:
- Module `ACSE` and its APDU CHOICE.
- AARQ, AARE, RLRQ, RLRE structures with optional fields for titles, qualifiers, invocation identifiers, mechanism names, authentication values, and association information.
- Requirements and diagnostic enumerations.

```mermaid
flowchart TD
  ACSE_Module["ACSE Module"] --> ApduChoice["ACSE_apdu CHOICE"]
  ApduChoice --> AARQ["AARQ_apdu"]
  ApduChoice --> AARE["AARE_apdu"]
  ApduChoice --> RLRQ["RLRQ_apdu"]
  ApduChoice --> RLRE["RLRE_apdu"]
  AARQ --> Titles["AP/AE Titles and Qualifiers"]
  AARQ --> Auth["Mechanism and Authentication"]
  AARQ --> ContextNegotiation["Application Context Negotiation"]
  AARE --> Result["Associate Result and Diagnostics"]
```

**Diagram sources**
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)

**Section sources**
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)

### Generated Java Types
Generated COSEM types implement `AxdrType` and provide:
- Choice enums mapping ASN.1 tags to Java fields.
- Raw byte buffers for pre-encoded payloads.
- Encode and decode methods delegating to AXDR primitives and sequences.

Generated ACSE types follow a similar pattern, but many ACSE types still use jASN1 BER streams because they originate from a different generator; the runtime integrates both styles.

```mermaid
classDiagram
  class AxdrType {
    +encode(axdrOStream) int
    +decode(iStream) int
  }

  class COSEMpdu {
    +byte[] code
    +enum Choices
    +InitiateRequest initiateRequest
    +ReadRequest readRequest
    +WriteRequest writeRequest
    +GET_Request get_request
    +SET_Request set_request
    +ACTION_Request action_request
    +encode()
    +decode()
  }

  class ACSEApdu {
    +byte[] code
    +AARQApdu aarq
    +AAREApdu aare
    +RLRQApdu rlrq
    +RLREApdu rlre
    +encode()
    +decode()
  }

  COSEMpdu ..|> AxdrType
```

**Diagram sources**
- [AxdrType.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrType.java#L1-L31)
- [COSEMpdu.java:1-120](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L120)
- [ACSEApdu.java:1-120](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/ACSEApdu.java#L1-L120)

**Section sources**
- [COSEMpdu.java:1-120](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L120)
- [ACSEApdu.java:1-120](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/ACSEApdu.java#L1-L120)

### AXDR Encoding Framework
The AXDR runtime provides:
- `AxdrType`: Common interface for encode/decode.
- `AxdrSequenceOf`: Length-prefixed list handling with strict size checks when a decoded length is known.
- `AxdrOptional`: Presence indicator plus wrapped value, encoded with a boolean usage flag.

```mermaid
classDiagram
  class AxdrType {
    <<interface>>
    +encode(axdrOStream) int
    +decode(iStream) int
  }

  class AxdrSequenceOf {
    <<abstract>>
    +byte[] code
    +Integer length
    +List~E~ seqOf
    +add(element)
    +get(index) E
    +size() int
    +encode()
    +decode()
    #createListElement() E
  }

  class AxdrOptional {
    +T value
    +boolean usage
    +encode()
    +decode()
    +isUsed() boolean
    +getValue() T
    +setValue(T)
  }

  AxdrSequenceOf ..|> AxdrType
  AxdrOptional --> AxdrType : "wraps"
```

**Diagram sources**
- [AxdrType.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrType.java#L1-L31)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOptional.java:1-97](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOptional.java#L1-L97)

**Section sources**
- [AxdrType.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrType.java#L1-L31)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOptional.java:1-97](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOptional.java#L1-L97)

### Data Conversion Between AXDR and Domain Types
`DataConverter` maps AXDR-generated COSEM `Data` structures to jDLMS domain types such as `DataObject`, `BitString`, `CompactArray`, `CosemDateTime`, and others. It uses the choice index of AXDR structures to dispatch conversions.

```mermaid
flowchart TD
  Start(["Input AXDR Data"]) --> Choice["Inspect Data.Choices"]
  Choice --> ArrayCase{"ARRAY?"}
  Choice --> StructCase{"STRUCTURE?"}
  Choice --> PrimitiveCases{"Primitive or Special Cases"}
  ArrayCase -->|Yes| RecurseArray["Recurse Into Elements"]
  StructCase -->|Yes| RecurseStruct["Recurse Into Fields"]
  PrimitiveCases --> MapTypes["Map To DataObject Type"]
  RecurseArray --> BuildArray["Build DataObject Array"]
  RecurseStruct --> BuildStruct["Build DataObject Structure"]
  MapTypes --> ReturnResult["Return DataObject"]
  BuildArray --> ReturnResult
  BuildStruct --> ReturnResult
```

**Diagram sources**
- [DataConverter.java:40-120](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L40-L120)

**Section sources**
- [DataConverter.java:40-120](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L40-L120)

### Compilation Scripts and Build Integration
- COSEM generation script removes old files, invokes the compiler with output directory and package, and compiles `cosem.asn`.
- ACSE generation script removes old files and calls `jasn1-compiler` for ACSE types.
- The compiler’s Gradle dependency declares ANTLR 2.7.7 and JAXB APIs/runtime.

```mermaid
flowchart TD
  Dev["Developer"] --> CosemScript["cosem/compile.sh"]
  Dev --> AcseScript["iso-acse-layer/compile.sh"]
  CosemScript --> CompilerJar["axdr-compiler run script"]
  CompilerJar --> Jvm["Java Process"]
  Jvm --> CompilerMain["org.openmuc.axdr.compiler.Compiler"]
  CompilerMain --> GeneratedCosem["src/main/java-gen/.../cosem/*"]
  AcseScript --> Jasn1Compiler["jasn1-compiler"]
  Jasn1Compiler --> GeneratedAcse["src/main/java-gen/.../iso/acse/*"]
```

**Diagram sources**
- [compile.sh:1-7](file://asn1/cosem/compile.sh#L1-L7)
- [compile.sh:1-5](file://asn1/iso-acse-layer/compile.sh#L1-L5)
- [axdr-compiler.sh:1-26](file://asn1/axdr-compiler/run-scripts/axdr-compiler.sh#L1-L26)
- [build.gradle:1-6](file://asn1/axdr-compiler/build.gradle#L1-L6)

**Section sources**
- [compile.sh:1-7](file://asn1/cosem/compile.sh#L1-L7)
- [compile.sh:1-5](file://asn1/iso-acse-layer/compile.sh#L1-L5)
- [axdr-compiler.sh:1-26](file://asn1/axdr-compiler/run-scripts/axdr-compiler.sh#L1-L26)
- [build.gradle:1-6](file://asn1/axdr-compiler/build.gradle#L1-L6)

## Dependency Analysis
The codebase exhibits clear separation between specification, compiler, generated types, and runtime:

- Specifications depend only on ASN.1 syntax and external standard references.
- The compiler depends on ANTLR 2.7.7 and JAXB for serialization.
- Generated types depend on the AXDR interface and jASN1 streams.
- Runtime converters depend on both generated types and domain datatypes.

```mermaid
graph LR
  Specs["ASN.1 Specs"] --> CompilerTool["Compiler Tool"]
  CompilerTool --> Generated["Generated Java Types"]
  Generated --> Runtime["Runtime AXDR Types"]
  Runtime --> Converter["DataConverter"]
  Converter --> Domain["Domain Types"]
```

**Diagram sources**
- [cosem.asn:1-40](file://asn1/cosem/cosem.asn#L1-L40)
- [iso-acse-layer.asn:1-35](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L35)
- [Compiler.java:83-172](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L83-L172)
- [COSEMpdu.java:1-60](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L60)
- [AxdrType.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrType.java#L1-L31)
- [DataConverter.java:40-80](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L40-L80)

**Section sources**
- [build.gradle:1-6](file://asn1/axdr-compiler/build.gradle#L1-L6)
- [DataConverter.java:40-80](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L40-L80)

## Performance Considerations
- AXDR sequences encode element counts and avoid redundant tags inside explicitly tagged containers, reducing overhead compared to full BER where every element carries a tag.
- Pre-encoded raw byte buffers allow zero-copy forwarding when payload bytes are already available.
- Strict length checks in `AxdrSequenceOf` prevent misalignment during decoding, improving robustness at small performance cost.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Compiler Fails With Missing ANTLR or JAXB Dependencies
- Ensure ANTLR 2.7.7 is available through the compiler project’s dependencies.
- Verify JAXB API and runtime versions declared in the compiler Gradle file are resolvable.

**Section sources**
- [build.gradle:1-6](file://asn1/axdr-compiler/build.gradle#L1-L6)

### Incorrect Output Directory or Package Name
- Use `-o` to specify the generated source directory and `-p` for the base package.
- Confirm scripts pass the correct paths for COSEM and ACSE outputs.

**Section sources**
- [Compiler.java:61-120](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/Compiler.java#L61-L120)
- [compile.sh:1-7](file://asn1/cosem/compile.sh#L1-L7)
- [compile.sh:1-5](file://asn1/iso-acse-layer/compile.sh#L1-L5)

### Explicitly Tagged Types Extend BER Instead of AXDR
- The translator switches parent classes from `Axdr*` to `Ber*` for explicitly tagged elements per protocol rules.
- If a generated type appears BER-based unexpectedly, inspect the ASN.1 tagging and translator behavior.

**Section sources**
- [XmlToJavaTranslator.java:47-110](file://asn1/axdr-compiler/src/main/java/org/openmuc/axdr/compiler/XmlToJavaTranslator.java#L47-L110)

### Sequence Size Mismatch During Decoding
- When a fixed length is known, `AxdrSequenceOf` validates element count against the expected length.
- Fix mismatches by correcting input data or ensuring the decoder received the correct length prefix.

**Section sources**
- [AxdrSequenceOf.java:50-120](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L50-L120)

### Optional Field Not Present
- `AxdrOptional` encodes presence as a boolean flag; missing usage means the wrapped value must not be decoded.
- Validate usage flags when debugging missing fields.

**Section sources**
- [AxdrOptional.java:1-97](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOptional.java#L1-L97)

### Generated Types Do Not Match Protocol Changes
- Re-run the relevant compile script after updating `.asn` files.
- Compare generated choice enums and field names with updated ASN.1 definitions.

**Section sources**
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [compile.sh:1-7](file://asn1/cosem/compile.sh#L1-L7)
- [compile.sh:1-5](file://asn1/iso-acse-layer/compile.sh#L1-L5)

## Conclusion
jDLMS ASN.1 code generation combines an ANTLR-based parser, a JAXB-bridged model, and a Java translator to produce protocol-typed classes. COSEM types are generated to work with the AXDR runtime, while ACSE types integrate with existing BER-based structures. The approach allows maintainable evolution of protocol specifications, predictable encoding behavior, and safe integration into the DLMS application stack. Extending the system involves updating `.asn` files, adjusting grammar support if needed, regenerating types, and validating generated classes against protocol expectations.

[No sources needed since this section summarizes without analyzing specific files]