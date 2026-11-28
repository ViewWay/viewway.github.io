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

# GitHub Actions CI 流水线

<cite>
**本文引用的文件**   
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [build.gradle](file://build.gradle)
- [settings.gradle.kts](file://settings.gradle.kts)
- [README.md](file://README.md)
- [BUILD_AND_RUN.md](file://BUILD_AND_RUN.md)
</cite>

## 目录

1. [简介](#简介)
2. [项目结构中的持续集成入口](#项目结构中的持续集成入口)
3. [核心组件与任务](#核心组件与任务)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与稳定性考虑](#性能与稳定性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介

本仓库首次引入 `.github/workflows/ci.yml`，用于在推送至 `master` 分支或创建/更新拉取请求时，以 **JDK 21** 运行 Gradle 测试任务 `./gradlew test itest`，并在失败时将测试报告上传到 GitHub Actions 构建产物。该工作流是“构建与部署指南”中缺失的持续集成入口，把本地可复现的 `test` 与 `itest` 流程标准化到云端执行环境。

根据仓库现有文档：

- 编译使用 JDK 21（Gradle 工具链）。
- 单元测试由 `./gradlew test` 触发。
- 端到端集成测试由 `./gradlew itest` 触发。
- 覆盖率报告通过 JaCoCo 生成。

这些本地命令正是本次 CI 流水线的直接映射。

**章节来源**
- [README.md:1-120](file://README.md#L1-L120)
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)

## 项目结构中的持续集成入口

GitHub Actions 工作流位于 `.github/workflows/ci.yml`。虽然当前仓库树快照未列出该文件内容，但根据目标描述，其职责非常明确：

| 维度 | 行为 |
|---|---|
| 触发事件 | `push`、`pull_request` |
| 触发分支 | `master`；所有拉取请求 |
| 运行时环境 | Ubuntu Runner + JDK 21 |
| 主要任务 | 执行 `./gradlew test itest` |
| 失败处理 | 上传测试报告作为构建工件 |
| 与本地命令关系 | 对应 `./gradlew test` 和 `./gradlew itest` |

```mermaid
flowchart TD
    Trigger["触发源<br/>GitHub 推送或拉取请求"] --> CheckBranch{"是否匹配规则？"}
    CheckBranch -->|"否"| Skip["跳过流水线"]
    CheckBranch -->|"是"| SetupJdk["设置 Java 21 工具链"]
    SetupJdk --> Build["执行 ./gradlew test itest"]
    Build --> Result{"全部通过？"}
    Result -->|"是"| Success["流水线成功"]
    Result -->|"否"| UploadReports["上传测试报告"]
    UploadReports --> Failure["流水线失败"]
```

**图示来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)

**章节来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)

## 核心组件与任务

CI 流水线由三个关键部分组成：

1. **触发条件**  
   控制哪些 Git 事件会启动流水线。当前目标是 `master` 分支推送以及所有拉取请求。

2. **JDK 21 执行环境**  
   使用 GitHub Actions 提供的 Runner，并通过 `actions/setup-java` 配置 JDK 21，确保与本地 `toolchain.languageVersion = 21` 一致。

3. **Gradle 测试任务**  
   调用根项目的 `./gradlew test itest`，分别运行：
   - `test`：主模块及子模块的单元测试与服务端测试。
   - `itest`：端到端集成测试，包括客户端与服务端交互、Gurux 互操作、UDP 服务器等场景。

```mermaid
sequenceDiagram
    participant GH as "GitHub"
    participant Workflow as "ci.yml 工作流"
    participant Runner as "GitHub Actions Runner"
    participant Gradle as "Gradle"
    participant TestSuite as "测试套件"

    GH->>Workflow: "推送或拉取请求"
    Workflow->>Runner: "分配 Runner 并设置 JDK 21"
    Runner->>Gradle: "./gradlew test itest"
    Gradle->>TestSuite: "运行单元测试"
    TestSuite-->>Gradle: "测试结果"
    Gradle->>TestSuite: "运行集成测试"
    TestSuite-->>Gradle: "测试结果"
    Gradle-->>Runner: "返回退出码"
    alt "测试通过"
        Runner-->>GH: "流水线成功"
    else "测试失败"
        Runner->>Runner: "收集测试报告"
        Runner-->>GH: "上传工件并标记失败"
    end
```

**图示来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [build.gradle](file://build.gradle)

**章节来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [build.gradle](file://build.gradle)

## 架构总览

下图展示 CI 流水线如何把 GitHub 事件映射到 Gradle 构建体系：

```mermaid
graph TB
    subgraph "GitHub"
        Push["推送事件"]
        PR["拉取请求事件"]
    end

    subgraph "GitHub Actions"
        Workflow["ci.yml 工作流"]
        Java["JDK 21 工具链"]
        Artifacts["测试报告工件"]
    end

    subgraph "Gradle 多模块"
        Root["根项目 build.gradle"]
        MainTests["单元测试"]
        Itest["集成测试 itest"]
        JaCoCo["JaCoCo 覆盖率"]
    end

    Push --> Workflow
    PR --> Workflow
    Workflow --> Java
    Java --> Root
    Root --> MainTests
    Root --> Itest
    Root --> JaCoCo
    MainTests --> Artifacts
    Itest --> Artifacts
```

**图示来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [build.gradle](file://build.gradle)
- [settings.gradle.kts](file://settings.gradle.kts)

**章节来源**
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [build.gradle:1-200](file://build.gradle#L1-L200)

## 详细组件分析

### 工作流触发器

工作流应在以下事件中运行：

| 事件 | 含义 | 典型用途 |
|---|---|---|
| `push` | 代码推送到远程仓库 | 合并到 `master` 后验证主干质量 |
| `pull_request` | 创建或更新拉取请求 | 合并前自动检查改动 |

建议限制 `push` 仅作用于 `master`，避免每个分支推送都重复运行完整测试；而 `pull_request` 应覆盖所有分支，以便审查者看到每次提交的结果。

**章节来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)

### Java 工具链配置

仓库的 Gradle 配置明确要求：

- 工具链语言版本为 `JavaLanguageVersion.of(21)`。
- 源代码兼容性与目标兼容性可通过 `cfgJavaVersion` 调整，默认值为 `11`。
- Kotlin 编译目标也受同一变量影响。

因此，CI 必须显式安装 JDK 21，否则无法解析 Gradle 工具链。推荐使用 `actions/setup-java`，并将 Java 版本设置为 `21`。

```mermaid
flowchart TD
    Start["开始"] --> CheckToolchain["读取 Gradle 工具链配置"]
    CheckToolchain --> Required["要求 JDK 21"]
    Required --> SetupActions["actions/setup-java 配置 Java 21"]
    SetupActions --> GradleStart["Gradle 初始化"]
    GradleStart --> Tasks["执行 test 与 itest"]
```

**图示来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [build.gradle:80-120](file://build.gradle#L80-L120)

**章节来源**
- [build.gradle:80-120](file://build.gradle#L80-L120)

### 测试任务映射

CI 调用的两个核心任务是 `test` 和 `itest`。它们分别对应不同范围：

| 任务 | 源码集 | 测试类型 | 主要依赖 |
|---|---|---|---|
| `test` | `src/test/java`、`src/test/java-server` | 单元测试、服务端单元逻辑 | JUnit Jupiter、Mockito |
| `itest` | `src/itest/java` | 端到端集成测试 | JUnit Jupiter、可选 Gurux DLMS |

此外，`itest` 源码集会复用 `main` 的运行时类路径，因此集成测试可以直接使用主模块导出的 API。

```mermaid
flowchart TD
    TestTask["./gradlew test"] --> UnitSource["单元测试源码"]
    TestTask --> UnitDeps["JUnit / Mockito"]
    TestTask --> UnitResult["单元测试结果"]

    ItestTask["./gradlew itest"] --> ItestSource["集成测试源码"]
    ItestSource --> MainRuntime["主模块运行时类路径"]
    ItestTask --> ItestDeps["JUnit / Gurux（集成）"]
    ItestTask --> ItestResult["集成测试结果"]
```

**图示来源**
- [build.gradle:120-170](file://build.gradle#L120-L170)

**章节来源**
- [build.gradle:120-170](file://build.gradle#L120-L170)

### 测试报告与工件上传

当 `./gradlew test itest` 返回非零退出码时，CI 应：

1. 检测失败。
2. 定位测试输出目录。
3. 收集 XML 或 HTML 测试报告。
4. 使用 `actions/upload-artifact` 上传为构建工件。
5. 将工作流状态标记为失败。

```mermaid
flowchart TD
    RunTests["运行 ./gradlew test itest"] --> ExitCode{"退出码是否为 0？"}
    ExitCode -->|"是"| Pass["标记成功"]
    ExitCode -->|"否"| Collect["收集测试报告"]
    Collect --> Upload["上传工件"]
    Upload --> Fail["标记失败"]
```

**图示来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)

**章节来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)

### 多模块与子项目

根 `settings.gradle.kts` 显式包含 `axdr-compiler` 子项目，并将其目录映射到 `asn1/axdr-compiler`。这意味着 `./gradlew test itest` 不仅运行主模块，还会进入该子模块执行其测试任务。

```mermaid
graph LR
    Settings["settings.gradle.kts"] --> AxdrCompiler["asn1/axdr-compiler"]
    RootBuild["build.gradle"] --> MainModule["主模块"]
    RootBuild --> AxdrCompiler
    Tests["test / itest"] --> MainModule
    Tests --> AxdrCompiler
```

**图示来源**
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [build.gradle:1-50](file://build.gradle#L1-L50)

**章节来源**
- [settings.gradle.kts:1-3](file://settings.gradle.kts#L1-L3)
- [build.gradle:1-50](file://build.gradle#L1-L50)

## 依赖关系分析

CI 流水线的依赖链如下：

```mermaid
graph TB
    GHA["GitHub Actions"] --> WorkflowFile[".github/workflows/ci.yml"]
    WorkflowFile --> Runner["Ubuntu Runner"]
    Runner --> JavaSetup["JDK 21"]
    JavaSetup --> GradleWrapper["./gradlew"]
    GradleWrapper --> BuildScript["build.gradle"]
    BuildScript --> SourceSets["test / itest 源码集"]
    SourceSets --> JUnit["JUnit Jupiter"]
    SourceSets --> Mockito["Mockito"]
    SourceSets --> BouncyCastle["BouncyCastle"]
    SourceSets --> Gurux["Gurux DLMS（集成测试）"]
```

**图示来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [build.gradle:120-170](file://build.gradle#L120-L170)

**章节来源**
- [build.gradle:120-170](file://build.gradle#L120-L170)

## 性能与稳定性考虑

| 方面 | 建议 |
|---|---|
| Java 缓存 | 使用 `actions/cache` 缓存 Gradle Wrapper、依赖和构建缓存，减少冷启动时间。 |
| Runner 选择 | 使用 `ubuntu-latest` 或固定版本的 Ubuntu Runner，保证环境稳定。 |
| 并行测试 | 如果测试数量增长，可启用 JUnit Platform 并行执行，但需确认网络型集成测试不会端口冲突。 |
| 资源密集型测试 | `itest` 可能涉及 UDP、TCP 或服务端启动，应避免多个并发 Runner 共享端口。 |
| 工件保留策略 | 测试工件较大，应设置合理保留天数，例如 7–30 天。 |
| 失败重试 | 不建议对不稳定网络测试自动重试；应先修复测试而非掩盖问题。 |

## 故障排查指南

### 找不到 JDK 21

**现象**：工作流在执行 Gradle 时报工具链错误或找不到 JDK 21。

**原因**：未使用 `actions/setup-java` 显式安装 JDK 21，或版本配置错误。

**解决**：在工作流中使用 `actions/setup-java`，将 Java 版本设为 `21`，并与 Gradle 工具链保持一致。

**章节来源**
- [build.gradle:80-120](file://build.gradle#L80-L120)

### 测试通过但构建仍失败

**现象**：`test` 通过，但 `itest` 失败导致整个流水线失败。

**原因**：CI 命令是 `./gradlew test itest`，任一任务失败都会使整体失败。

**解决**：
- 查看 `itest` 日志。
- 优先修复网络、端口占用、外部依赖等不稳定因素。
- 若集成测试需要真实设备或第三方服务，应在测试中提供清晰失败信息。

**章节来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)

### 测试报告为空或找不到

**现象**：失败后没有上传测试报告，或工件中缺少 XML/HTML。

**原因**：
- 未正确定位 Gradle 测试输出目录。
- 未收集 `*.exec` 或测试报告文件。
- 工件名称不唯一，导致被覆盖。

**解决**：
- 明确收集 `build/reports/tests/**`。
- 若使用 JaCoCo，同时收集 `build/jacoco/*.exec`。
- 为工件命名加入分支或 PR 标识。

**章节来源**
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [build.gradle:150-200](file://build.gradle#L150-L200)

### 本地能通过、CI 失败

**常见差异**：
- 本地 JDK 版本与 CI 不一致。
- 本地有缓存，CI 是冷环境。
- 本地未执行 `itest`，CI 强制执行。
- 端口或网络资源在 CI 中受限。

**建议**：
- 始终在 CI 上复现完整 `./gradlew test itest`。
- 使用 Docker 或固定 Runner 镜像缩小环境差异。
- 对网络测试增加超时、重试上限和明确日志。

**章节来源**
- [README.md:120-200](file://README.md#L120-L200)
- [BUILD_AND_RUN.md:1-93](file://BUILD_AND_RUN.md#L1-L93)

## 结论

`.github/workflows/ci.yml` 是本仓库从“本地可构建”走向“持续集成”的关键入口。它把 `./gradlew test itest` 这一本地测试约定固化到 GitHub 平台，使每次推送到 `master` 或发起拉取请求时都能获得一致的 JDK 21 构建环境、统一的测试范围和失败的测试报告工件。

结合现有 Gradle 配置，推荐的最小实现原则是：

1. 仅在 `push` 到 `master` 和所有 `pull_request` 时运行。
2. 使用 `actions/setup-java` 安装 JDK 21。
3. 执行 `./gradlew test itest`。
4. 在失败时上传测试报告和 JaCoCo 数据。
5. 保持与本地 `README.md` 和 `BUILD_AND_RUN.md` 的命令一致。

这样，持续集成就不再只是“又一个脚本”，而是项目质量基线、协议合规性和回归测试的自动化保障。