# Carlos · Zootopia Developer Universe

![Build reliable data systems.](assets/zootopia/profile-typing.svg)

**7 年数据开发 · SQL、ETL/ELT 与数据建模**

**我的目标是成为专家级系统架构设计师。** 我从数据系统出发，练习划定系统边界、比较方案，并用测试验证架构取舍。

[工程作品](#engineering) · [动物城地图](#districts) · [技术装备库](#technology-arsenal) · [成长记录](#growth)

<img src="assets/zootopia/cinematic/hero-architect.webp" alt="兔与狐狸工程师在蓝调屋顶共同查看城市架构模型" width="100%">

<a name="engineering"></a>

## 工程作品 / Engineering

### GitHub 活动数据发布 · 3D 贡献城市

贡献记录 → 3D SVG → 校验 → 按变更发布。

这条定时工作流只在 SVG 通过校验且产物发生变化时提交。可选的 Metrics 生成失败时，贡献图仍可刷新。这是一次小型系统设计练习，重点是产物校验、失败隔离和减少重复发布。

[查看工作流](.github/workflows/profile-3d.yml) · [查看生成的 3D 贡献图](#contributions)

### [hello-open-source](https://github.com/Setup-carlos/hello-open-source)

最小开源仓库示例，演示 Conventional Commits、GPG 签名提交、持续集成与自动发布。

[项目文档](https://github.com/Setup-carlos/hello-open-source#readme) · [版本发布](https://github.com/Setup-carlos/hello-open-source/releases) · [MIT 许可证](https://github.com/Setup-carlos/hello-open-source/blob/HEAD/LICENSE)

<details>
<summary>查看项目插图</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/open-source-dark.png">
  <img src="assets/open-source-light.png" alt="Carlos 的开源项目插图" width="720">
</picture>

</details>

<a name="districts"></a>

## 动物城地图 / Architecture Map

<img src="assets/zootopia/cinematic/panorama.webp" alt="从高处俯瞰由轨道、河道和桥梁相连的动物科技都市" width="100%">

**从沙漠科技都市出发。** 数据工程是我探索这座城的起点。业务口径和粒度决定怎么建模，调度、质量校验和补数决定数据能否稳定交付。[跳到数据架构区](#data-architecture)

[参考拓扑](architecture/README.md) · [设计方法](#design-methods) · [技术雷达](architecture/technology-radar.md)

<a name="technology-arsenal"></a>

### 动物城技术装备库 / Technology Arsenal

展开八个区域，查看各自的独立插画、技术选型参考和设计问题。

<details>
<summary><strong>01 中央商务区</strong> · 企业与软件架构</summary>

![中央商务区的办公塔楼与空中连廊](assets/zootopia/cinematic/01-central-business.webp)

**Central Business District · Enterprise & Software Architecture**

`Java` · `Python` · `Spring Boot` · `FastAPI` · `DDD` · `UML` · `TOGAF` · `C4 Model`

从业务流程和质量目标出发，划定限界上下文，明确模块接口，并用 C4 与 ADR 记录设计。

</details>

<a name="data-architecture"></a>

<details open>
<summary><strong>02 沙漠科技都市</strong> · 数据架构</summary>

![穿过沙丘的发光管线连接太阳能设施与数据中心](assets/zootopia/cinematic/02-desert-tech.webp)

**Desert Tech City · Data Architecture**

`SQL` · `Airflow` · `Spark` · `Flink` · `Kafka` · `Hadoop` · `ETL/ELT` · `dbt` · `Data Governance`

从业务口径、数据粒度和更新频率出发，设计数仓与批流链路，定义质量规则、血缘和补数策略。

</details>

<details>
<summary><strong>03 热带雨林区</strong> · 数据库与存储架构</summary>

![热带树冠和瀑布环绕分层存储设施](assets/zootopia/cinematic/03-rainforest.webp)

**Rainforest District · Database & Storage Architecture**

`Oracle` · `MySQL` · `PostgreSQL` · `Redis` · `ClickHouse` · `Elasticsearch` · `MinIO` · `Milvus`

根据读写负载和一致性要求选择存储引擎，验证索引、事务隔离、复制延迟和恢复能力。

</details>

<details>
<summary><strong>04 中央交通枢纽</strong> · 分布式系统</summary>

![多层轨道、列车和步行通道汇入中央交通枢纽](assets/zootopia/cinematic/04-transit-hub.webp)

**Central Transit Hub · Distributed Systems**

`Spring Cloud` · `gRPC` · `Nginx` · `APISIX` · `RocketMQ` · `RabbitMQ` · `etcd` · `ZooKeeper`

设计服务契约与事件流，明确超时、重试、幂等和补偿机制，验证局部故障的影响范围。

</details>

<details>
<summary><strong>05 冰雪科技都市</strong> · 云原生与基础设施</summary>

![冰原上由高架通道连接的模块化计算设施](assets/zootopia/cinematic/05-snow-tech.webp)

**Snow Tech City · Cloud Native & Infrastructure**

`Linux` · `Docker` · `Kubernetes` · `Helm` · `Terraform` · `Ansible` · `Istio` · `Argo CD`

用声明式配置管理环境，围绕负载变化设计调度和弹性伸缩，并验证发布与回滚。

</details>

<details>
<summary><strong>06 安全指挥中心</strong> · DevSecOps 与安全架构</summary>

![带环形灯光和多级入口的安全指挥总部](assets/zootopia/cinematic/06-security-command.webp)

**Security Command Center · DevSecOps & Security Architecture**

`Git` · `GitLab` · `GitHub Actions` · `Jenkins` · `Vault` · `Trivy` · `SonarQube` · `Keycloak`

在交付链路中落实身份验证、最小权限、密钥管理和依赖扫描，并保留可审计记录。

</details>

<details>
<summary><strong>07 狐狸 AI 实验室</strong> · 人工智能架构</summary>

![狐狸研究员在环形计算设备前工作](assets/zootopia/cinematic/07-fox-ai-lab.webp)

**Fox AI Lab · Artificial Intelligence Architecture**

`OpenAI` · `Claude` · `Gemini` · `LLM` · `RAG` · `MCP` · `Agent` · `New API` · `vLLM` · `SGLang`

按场景设计模型网关、检索与工具调用，以评估集验证质量，并跟踪推理延迟、成本和权限边界。

</details>

<details>
<summary><strong>08 城市监控中心</strong> · 可观测性与可靠性</summary>

![面向都市天际线的高架运行监控中心](assets/zootopia/cinematic/08-city-operations.webp)

**City Operations Center · Observability & Reliability**

`Prometheus` · `Grafana` · `OpenTelemetry` · `Loki` · `Jaeger` · `k6` · `Chaos Mesh` · `SRE`

用指标、日志和链路追踪定位问题，以 SLO、容量测试和恢复演练验证可靠性目标。

</details>

<a name="blueprint"></a>

<details>
<summary>参考架构蓝图与质量检查</summary>

参考蓝图覆盖应用接入、领域服务、数据链路与治理。具体系统设计可从业务约束、依赖、数据流和信任边界展开。[Mermaid 拓扑](architecture/README.md) · [ADR 模板](architecture/adr/0000-template.md)

![参考分层蓝图，涵盖接入、领域服务、中间件、存储、基础设施和治理](assets/zootopia/architecture-blueprint.svg)

![架构能力动画，涵盖接入、业务、AI、事件、存储、云平台、安全交付与可靠性](assets/zootopia/architecture-city-v7.svg)

- **可靠性** — SLO、错误预算、恢复演练。
- **性能** — 工作负载、P95/P99、吞吐量、容量。
- **安全** — 威胁模型、最小权限、扫描记录。
- **成本** — 成本基线、资源利用率、方案权衡。
- **可维护性** — ADR、测试、可重复交付、回滚记录。

</details>

<a name="design-methods"></a>

<details>
<summary>工程工坊与架构设计武器库</summary>

[18 项设计方法与实践目标](architecture/design-methods.md)，包括 C4 建模、DDD、ADR、STRIDE、ATAM 和 SLO。

![城市工程工坊内的计算设备、网络机柜与监控终端](assets/zootopia/cinematic/workshop.webp)

![架构设计工作室里的城市模型与设计图](assets/zootopia/cinematic/design-studio.webp)

![18 项中英文架构设计方法卡片](assets/zootopia/design-arsenal.svg)

</details>

<details>
<summary>技术雷达 / Technology Radar</summary>

![技术雷达四个决策环。ADOPT 为采用，TRIAL 为试点，ASSESS 为评估，HOLD 为暂缓。](assets/zootopia/technology-radar.svg)

[评估标准与记录方式](architecture/technology-radar.md)

</details>

<a name="growth"></a>

## 成长记录 / Growth & Contributions

每个完整的设计练习都留下三份证据。系统图说明边界与数据流，ADR 记录备选方案与取舍，验证记录说明系统在哪些条件下达标。

[成长路线与证据标准](architecture/growth.md) · [参考系统图](architecture/README.md) · [ADR 模板](architecture/adr/0000-template.md)

<details>
<summary>六级架构师成长路线</summary>

1. **开发工程师 / Developer** — 功能实现与代码质量。
2. **高级工程师 / Senior Engineer** — 复杂模块与工程交付。
3. **系统设计师 / System Designer** — 系统设计与技术选型。
4. **解决方案架构师 / Solution Architect** — 跨系统方案与架构权衡。
5. **系统架构师 / System Architect** — 复杂系统架构与演进。
6. **专家级架构师 / Principal Architect** — 技术战略、架构治理与组织影响力。

![沿城市楼宇逐级上升、通往晨光的六层平台](assets/zootopia/cinematic/growth.webp)

</details>

<a name="contributions"></a>

### 3D 贡献城市 / GitHub Contributions

<p align="center">
  <img src="assets/zootopia/contribution-city.svg" alt="根据 GitHub 贡献数据生成的 3D 年度贡献图" width="640">
</p>

建筑高度和颜色反映 GitHub 贡献记录。[原始贡献日历](https://github.com/Setup-carlos) · [公开仓库](https://github.com/Setup-carlos?tab=repositories) · [生成工作流](https://github.com/Setup-carlos/Setup-carlos/actions/workflows/profile-3d.yml)

<details>
<summary>查看 GitHub Metrics</summary>

![GitHub Metrics 仓库概览](assets/zootopia/github-metrics.svg)

</details>

![晨光下，两位动物工程师沿高架步道走向城市](assets/zootopia/cinematic/footer.webp)

[素材来源与说明](assets/zootopia/README.md)
