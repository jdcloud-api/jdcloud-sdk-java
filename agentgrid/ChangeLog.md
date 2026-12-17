# ChangeLog

| 日期 | Revision | 类型 | 说明 |
| --- | --- | --- | --- |
| 2026-12-04 | 1.0.21 | 新增 | [模板列表](service/Template.yaml) 支持按 `visibility` 筛选私有和公共模板，模板详情返回可见性和可选的公共别名。[创建 Sandbox](service/Sandbox.yaml) 可指定公共模板 ID 或别名，省略模板和镜像时使用公共基础模板 base。 |
| 2026-12-03 | 1.0.20 | 新增 | [预热镜像](service/PreheatedImage.yaml) 新增五个接口，支持提交预热、查询详情、分页查询、修改名称和说明，以及删除预热镜像。 |
| 2026-12-03 | 1.0.19 | 新增 | [Runtime](service/Runtime.yaml) 创建和更新支持通过 `cfsAccessPoints[].path` 挂载已有的 CFS 子目录。详情、列表和版本查询返回所挂子目录，挂载卷根时省略该字段。 |
| 2026-11-27 | 1.0.18 | 修正草案 | [Sandbox](service/Sandbox.yaml) 移除 ready/readinessReason，以 state 表达首次就绪并说明五种状态，保留 failureReason；取消 SandboxE2BConnection，创建结果和详情扁平返回连接字段，templateId 与 trafficAccessToken 为通用属性，envdVersion/envdAccessToken/domain 明确仅 E2B 类型返回。指标时间范围改为 fromTime/toTime；网络更新成功仅返回 requestId。 |
| 2026-11-27 | 1.0.17 | 修正草案 | [Sandbox](service/Sandbox.yaml) 日志补齐 timestamp、message、level、fields 和等级筛选；明确第一期采集 envd 及容器标准流，不增加平台编排诊断日志上报。日志与事件统一 pageNumber/pageSize 及 total；指标名称调整为 sampleTimeUnixSeconds、cpuCores、cpuUsagePercent、memoryUsed、memoryMax；移除可选 eventData。全部操作保留显式路径参数，去掉顶层重复路径参数定义。 |
| 2026-11-27 | 1.0.16 | 修复草案 | [Sandbox](service/Sandbox.yaml) 修正集合查询的 S-003 路径：批量指标使用 `/sandboxMetrics`，跨实例事件使用 `/sandboxEvents`，避免固定资源名占据路径 ID 段；操作名、参数和返回结构不变。 |
| 2026-11-27 | 1.0.15 | 新增草案 | [Sandbox](service/Sandbox.yaml) 增加日志查询、单实例历史指标、批量最新指标、单实例与跨实例生命周期事件查询。仅定义本期可提供的字段；内存工作集单独命名，不冒充 E2B 已用内存，暂不包含缓存及磁盘指标、真实日志等级筛选和暂停/恢复/快照事件。 |
| 2026-11-26 | 1.0.14 | 修改草案 | 面向 E2B 适配层优化 [Team](service/Team.yaml) 与 [Template](service/Template.yaml)：`TemplateView` 增加 `buildCount`、`latestBuildState`、`updateTime`（`name` 改为选填，支持最长 128 字符及英文字母不区分大小写匹配）；`TemplateBuildView` 增加 `waiting` 状态、`isDefault`、`failureReason`、`finishTime`（`waiting` 状态可查询且省略 `imageUrl`）；单模板及 Build 接口支持按模板 ID 或精确名称定位；`DescribeTemplates` 补齐 `teamId` 入参与 `templateId`/`exactName` 过滤；`DescribeTemplate` 支持 Build 分页；`DescribeTemplateBuilds` 增加 `states` 和 `onlyDefault` 过滤；`CreateTemplateBuild` 支持 `@sha256:` 摘要格式镜像地址；`pageSize` 下限调整为 1。`ApiKeyView` 增加 `teamId`，`DescribeApiKeys` 增加 `state` 过滤，新增 `UpdateApiKey` 修改密钥名称，`DeleteTeam` 补充未终止 Sandbox 校验并修正 `DeleteApiKey` 404 说明。 |
| 2026-11-26 | 1.0.13 | 修改草案 | [API Key](service/Team.yaml) 和 [Template](service/Template.yaml) 的查询参数 `teamId` 改为选填。签发密钥和登记模板支持默认选择最早可用的 Team。密钥列表支持按 Team ID、Team 名称过滤，模板列表支持按 Team ID、模板名称过滤。提交 Build 和查询 Build 列表移除 `teamId` 入参。Build 详情增加 `teamId`，模板的 `defaultBuildId` 替换为 `defaultBuild` 对象。 |
| 2026-11-24 | 1.0.12 | 修改草案 | [API Key](service/Team.yaml) 单查和列表均返回密钥管理 ID 和完整密钥。创建 API Key 时可省略名称。 |
| 2026-11-24 | 1.0.11 | 修改草案 | [Team](service/Team.yaml) 创建时签发首把地域 API Key，查询 Team 可获取密钥 ID 列表。API Key 接口改名并新增单把密钥查询。[Template](service/Template.yaml) 和 API Key 接口改用必填查询参数 `teamId`。同 Team 同地域按名称复用模板，每次发布分配新 `buildId` 并确定本次 CPU、内存规格。向该 Build 提交成品镜像仅返回 `requestId`。模板详情增加 Build 列表及总数，Build 详情增加规格和更新时间，移除失败原因。移除模板磁盘规格。 |
| 2026-11-23 | 1.0.10 | 重写草案 | [Team 与 Template](sandbox-template-team.md) 支持显式管理 Team、多把地域 API Key 的签发与失效，以及模板的增删改查。模板支持设置和查询默认 CPU、内存及本地磁盘容量。Build 独立提交已有镜像并查询预热结果。 |
| 2026-11-20 | 1.0.9 | 修改草案 | [沙箱 Template 与 Build](sandbox-template-team.md) 主镜像字段改为 `imageUrl`。创建和发布支持资源、启动、公开网络、日志、存储和会话配置，可只修改配置发布新版本，详情可读取生效配置。本地磁盘容量为规划项。 |
| 2026-11-20 | 1.0.8 | 修改草案 | [沙箱 Template 与 Build](sandbox-template-team.md) 增加创建、修改与删除操作，支持从已有镜像发布 Team 私有版本。请求头统一为 `X-API-Key`。 |
| 2026-11-19 | 1.0.7 | 新增草案 | [沙箱 Template 与 Team](sandbox-template-team.md)：按地域查询预置模板及 Build，按账户管理默认 Team 的多把 API Key。 |
| 2026-10-23 | 1.0.6 | 新增 | Runtime 创建、更新及版本查询增加 imageVolumes，支持最多 1 个只读镜像卷，明确挂载路径限制及更新时的继承、清空和替换语义。 |
| 2026-10-21 | 1.0.5 | 修改 | Runtime 自定义端口只能在已有自定义端口的版本之间修改，更新时不得新增或删除自定义端口。 |
| 2026-10-21 | 1.0.4 | 新增、修改 | Runtime 镜像配置增加 command、args、port，并支持仅更新部分镜像字段；新增指定版本的 Session 分页查询和删除接口。 |
