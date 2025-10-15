# OpenMetadata 架构解读与 AI 拓展路线图

本文档梳理 OpenMetadata 仓库的核心模块、关键运行机制与可复用的扩展点，并在此基础上给出分阶段的 AI 能力落地建议。

## 1. 仓库总体结构
- **多语言单仓架构**：根目录下通过 Maven 聚合 `openmetadata-service`、`openmetadata-sdk`、`openmetadata-ui`、`openmetadata-spec` 等子模块，覆盖后端服务、SDK、前端与规范定义。【F:pom.xml†L29-L44】
- **项目定位**：平台围绕统一的元数据存储、80+ 可插拔连接器以及治理协作能力，支持从发现、观测到治理的全链路场景。【F:README.md†L17-L57】

## 2. 核心运行层组件
### 2.1 元数据服务（Java / Dropwizard）
- **应用启动流程**：`OpenMetadataApplication` 负责注册鉴权、事件分发、任务调度及应用市场（MCP）等组件，是所有后端 API 与内部任务的宿主。【F:openmetadata-service/src/main/java/org/openmetadata/service/OpenMetadataApplication.java†L280-L347】
- **基础设施配置**：默认使用 MySQL 作为主存储，通过 `conf/openmetadata.yaml` 配置 JDBC 连接池、日志、鉴权等参数，可在生产环境扩展为 HTTPS 与外部对象存储。【F:conf/openmetadata.yaml†L68-L142】【F:conf/openmetadata.yaml†L148-L217】
- **事件体系**：服务启动时会拉起 `EventPubSub`，向事件发布器广播元数据变更，可将 AI 结果写入事件流供实时消费。【F:openmetadata-service/src/main/java/org/openmetadata/service/OpenMetadataApplication.java†L298-L333】

### 2.2 元数据摄取框架（Python）
- **执行模型**：所有连接器最终由 `TopologyRunner` 驱动，按照拓扑描述分阶段抓取实体、并支持多线程切分处理批量资源，为在摄取过程中插入 AI 处理提供统一切面。【F:ingestion/README.md†L7-L22】【F:ingestion/src/metadata/ingestion/api/topology_runner.py†L12-L120】
- **调度方式**：可在独立进程、Airflow 等编排平台运行，便于把 AI 推理步骤嵌入现有的 Python 作业。

### 2.3 SDK 与自动化接口
- **Java Fluent API**：`openmetadata-sdk` 暴露 40+ 实体的创建、查询、批量操作与搜索封装，可在 AI 工具链里直接读写元数据并触发重建索引。【F:openmetadata-sdk/README.md†L1-L108】
- **面向服务集成**：SDK 支持搜索、血缘、批处理与导入导出，可作为服务端或离线批处理的标准访问层。【F:openmetadata-sdk/README.md†L109-L191】

### 2.4 Web UI（TypeScript / React）
- **技术栈**：前端以 Vite 启动，整合 React、MUI、Ant Design、Playwright 等工具链，同时提供自动化脚本生成类型与应用市场文档。【F:openmetadata-ui/src/main/resources/ui/package.json†L1-L46】【F:openmetadata-ui/src/main/resources/ui/README.md†L1-L68】
- **开发体验**：`make yarn_start_dev_ui` 可对接本地或远程服务联调，Playwright 测试与国际化脚本可复用在 AI 辅助功能的验证与翻译流程中。【F:openmetadata-ui/src/main/resources/ui/README.md†L19-L108】

### 2.5 应用市场 & 扩展
- **配置链路**：新增应用需同时在规范层定义 JSON Schema、在服务端配置默认值、在 UI 中注册渲染配置，并可选择 Java Bundle 或 Python Runner 实现逻辑，形成统一的扩展管线。【F:APPLICATION.md†L1-L44】
- **部署策略**：支持将应用标记为预览或通过私有配置控制启用，从而安全地灰度 AI 功能。【F:APPLICATION.md†L46-L78】

## 3. AI 能力落地路径
### 阶段 A：增强元数据与文档
1. **摄取期内容生成**：在连接器的 `TopologyRunner` 阶段调用 LLM，生成表/字段摘要、敏感度标签，并通过 SDK 或摄取作业回写元数据实体。
2. **自动分类与治理建议**：结合事件流对新建实体触发分类或治理策略建议，利用应用市场部署独立的审查任务。

### 阶段 B：搜索与问答增强
1. **语义搜索**：在服务端引入向量索引，将 SDK 的搜索能力与自定义应用结合，实现语义检索与问答摘要。
2. **实时洞察推送**：通过 `EventPubSub` 发布 AI 推断结果，在 UI 端订阅并提醒相关团队。

### 阶段 C：运营智能与自动化
1. **数据质量自愈**：在调度作业中嵌入异常检测模型，将结果同步至质量仪表盘或自动生成任务。
2. **交互式助手**：基于 UI 的富文本与国际化基础，引入文档/治理助手，为不同语言的团队提供编写建议与合规提示。

## 4. 实施建议
- **从外部应用起步**：利用应用市场定义外部（Python）Runner，快速验证 AI 作业并与现有摄取任务解耦。
- **落地服务内化**：当 AI 能力稳定后，可迁移至内部 Java Bundle，通过 Quartz 调度与权限体系统一治理。
- **持续监控与安全**：在配置文件层面启用对象存储或 HTTPS，确保生成内容与模型调用结果的审计与合规性。

以上内容旨在提供端到端的架构认知与可执行的 AI 扩展路线，为后续的需求评审与技术实现提供参考依据。
