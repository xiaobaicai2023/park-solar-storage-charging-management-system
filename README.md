# 园区光储充运行与资产分析系统

**面向园区运营、储能调度、现场运维与资产管理的光伏、储能、充电一体化业务平台。**

从园区能流图查看光伏发电、储能充放电、充电负荷与电网购电，再沿设备、工单、订单和账单追溯运行与收益。能源运营台负责接入、监测、调度及核算，运维小程序承接现场任务、巡检维保与处置记录。

**Java / Spring Boot / MyBatis-Plus / MySQL / uni-app / Vue 3 / Element**

[产品介绍](https://yunjiexuntong.com/xiaomage/products/park-energy.html) · [功能说明](docs/feature-guide.md) · [业务流程](docs/workflows.md) · [全部 47 张图片](docs/gallery.md) · [联系咨询](#联系咨询)

![园区光储充运行总览与能流图](assets/screenshots/02.png)

## 项目概览

| 维度 | 内容 |
| --- | --- |
| 项目名称 | 园区光储充运行与资产分析系统 |
| 产品编号 | N03 |
| 业务分类 | 能源与物联网 |
| 业务对象 | 园区站点、光伏设备、储能设备、充电设备、能源订单及资产 |
| 使用终端 | PC 能源运营台、管理后台、运维小程序 |
| 主要角色 | 园区运营人员、调度人员、现场运维人员、资产管理人员 |
| 本仓库内容 | 产品介绍、技术栈、功能与流程说明，以及完整原始界面图片 |

当前发布内容为产品展示和文档资料，包含 47 张原始 PNG，未包含业务源代码、数据库脚本或运行安装包。截图中的数据与收益测算用于演示。

## 技术栈

| 层级 | 技术组成 | 业务职责 |
| --- | --- | --- |
| 后端服务 | Java、Spring Boot、MyBatis-Plus | 组织设备、调度、工单、核算及资产相关业务 |
| 数据库 | MySQL | 存储站点设备档案、业务记录与核算数据 |
| 移动端 | uni-app | 提供现场任务、设备查询、巡检维保及处置历史入口 |
| 管理端 | Vue 3、Element | 提供能源运营、计划管理、收益分析及数据管理界面 |

技术信息依据[对应产品介绍页](https://yunjiexuntong.com/xiaomage/products/park-energy.html)整理；具体版本、运行环境与部署参数以对应源码交付文档为准。

## 核心功能

### 园区运行监测与设备接入

- **能流总览**：在同一界面查看光伏、储能、充电与电网之间的功率流向，并对照发电量、收益和待处理告警。
- **站点与设备台账**：维护园区档案、设备型号和设备状态，按站点组织业务对象。
- **接入与诊断**：配置产品测点、网关与采集通道，结合试采结果、通信日志和本地报文解析核对接入数据。
- **运行曲线与电池健康**：查看设备历史趋势、电池健康度、循环次数和可用容量。

### 告警、工单与现场运维

- **异常处置**：按级别与状态查看告警，人工指派负责人、优先级和处置期限。
- **工单追踪**：查询工单进度、现场处理记录及回执，关联设备与历史事项。
- **巡检维保**：安排检查计划，现场人员通过小程序登记结果、上传照片并回看处置历史。
- **移动作业**：在工作台查看待办任务、站点设备及个人业务记录。

### 储能调度与历史策略评估

- **资源约束**：维护储能容量、可用功率、荷电状态（SOC）上下限等条件。
- **预测与计划**：选择天气情景，编制次日分时充放电计划，查看曲线与明细并提交审批。
- **历史评估**：回看预测曲线，按充放电条件比较收益测算，并查看历史控制校验记录。

### 电价核算、充电订单与资产收益

- **电价与账单**：维护分时电价，核对购售电数据，按版本查看账单明细及复核状态。
- **充电订单**：按日期和状态查询订单，核对充电量、金额与关联设备。
- **收益与现金流**：登记资产成本，对比收入构成与收益趋势，估算投资回收期和累计现金流。
- **经营测算**：查看峰谷套利、需量及设备停机损失的分析结果。

### 数据质量与能源助手

- **采集质量**：查看采集完整率、异常和缺失时段，跟踪数据补传任务。
- **接口约定**：查看接入接口契约，辅助对接与数据问题排查。
- **AI 能源助手**：按本地规则辅助研判异常、检查工单回执完整性，建议由工作人员复核。

详细功能与对应页面见[功能说明](docs/feature-guide.md)。

## 业务流程与角色协作

1. **建立站点**：维护园区资料和设备台账，明确站点与设备归属。
2. **接入设备**：配置测点、网关和通道，通过试采诊断核对采集结果。
3. **监测运行**：查看能流和设备曲线，发现异常后派发工单，现场人员提交处理回执。
4. **编制计划**：配置储能资源与约束，结合预测情景编制分时调度计划并审批。
5. **复核账单**：核对分时电价、购售电数据及充电订单，追踪异常和缺失数据。
6. **分析收益**：结合资产成本与实际收入，查看收益报表及现金流测算。

[查看完整业务流程与角色分工](docs/workflows.md)。设备控制、现场保护策略和执行权限依实际交付及部署配置确定。

## 应用场景

| 场景 | 主要用途 |
| --- | --- |
| 工商业园区光储充运营 | 汇总光伏、储能、充电与电网数据，查看能源流向和运行异常 |
| 分布式光伏配套储能 | 跟踪发电与储能状态，结合约束编制次日运行计划 |
| 园区充电设施运营 | 查询充电设备与订单，核对电量、金额及能源核算记录 |
| 现场巡检与维保 | 使用小程序接收任务、查询设备、上传照片并追溯处置过程 |
| 新能源资产管理 | 结合资产成本、分时电价和订单账单，查看收益与现金流测算 |
| 设备接入与数据治理 | 通过测点映射、试采诊断、质量检查和补传任务追踪数据问题 |

## 界面展示

47 张原始截图全部保留，按六类业务分组展示。展开下方分组即可查看；也可进入[完整图集](docs/gallery.md)按页浏览原图。

<details>
<summary>储能调度（10 张）</summary>

**调度总览**

![调度总览](assets/screenshots/18.png)

**资源与约束**

![资源与约束](assets/screenshots/19.png)

**调度资源能力**

![调度资源能力](assets/screenshots/20.png)

**预测与策略**

![预测与策略](assets/screenshots/21.png)

**生成预测情景**

![生成预测情景](assets/screenshots/22.png)

**调度计划**

![调度计划](assets/screenshots/23.png)

**次日储能分时运行计划**

![次日储能分时运行计划](assets/screenshots/24.png)

**历史预测测算**

![历史预测测算](assets/screenshots/25.png)

**历史收益测算**

![历史收益测算](assets/screenshots/26.png)

**历史控制校验**

![历史控制校验](assets/screenshots/27.png)

</details>


<details>
<summary>告警与运维（5 张）</summary>

**告警中心**

![告警中心](assets/screenshots/13.png)

**人工派发运维工单**

![人工派发运维工单](assets/screenshots/14.png)

**处置工单**

![处置工单](assets/screenshots/15.png)

**工单详情与处置记录**

![工单详情与处置记录](assets/screenshots/16.png)

**巡检维保计划**

![巡检维保计划](assets/screenshots/17.png)

</details>


<details>
<summary>核算与收益（9 张）</summary>

**核算账单**

![核算账单](assets/screenshots/28.png)

**账单明细**

![账单明细](assets/screenshots/29.png)

**充电订单**

![充电订单](assets/screenshots/30.png)

**电价规则**

![电价规则](assets/screenshots/31.png)

**资产成本**

![资产成本](assets/screenshots/32.png)

**收益报表**

![收益报表](assets/screenshots/33.png)

**现金流测算**

![现金流测算](assets/screenshots/34.png)

**套利与需量**

![套利与需量](assets/screenshots/35.png)

**停机损失**

![停机损失](assets/screenshots/36.png)

</details>


<details>
<summary>接入与运行（12 张）</summary>

**系统登录**

![系统登录](assets/screenshots/01.png)

**运行总览**

![运行总览](assets/screenshots/02.png)

**站点档案**

![站点档案](assets/screenshots/03.png)

**设备台账**

![设备台账](assets/screenshots/04.png)

**接入工作台**

![接入工作台](assets/screenshots/05.png)

**产品与测点**

![产品与测点](assets/screenshots/06.png)

**网关与通道**

![网关与通道](assets/screenshots/07.png)

**采集通道配置**

![采集通道配置](assets/screenshots/08.png)

**试采与通信**

![试采与通信](assets/screenshots/09.png)

**本地试采解析**

![本地试采解析](assets/screenshots/10.png)

**设备运行曲线**

![设备运行曲线](assets/screenshots/11.png)

**电池健康**

![电池健康](assets/screenshots/12.png)

</details>


<details>
<summary>数据与助手（4 张）</summary>

**数据质量**

![数据质量](assets/screenshots/37.png)

**补传管理**

![补传管理](assets/screenshots/38.png)

**接口契约**

![接口契约](assets/screenshots/39.png)

**AI能源助手**

![AI能源助手](assets/screenshots/40.png)

</details>


<details>
<summary>运维小程序（7 张）</summary>

**现场工作台**

![现场工作台](assets/screenshots/41.png)

**现场任务**

![现场任务](assets/screenshots/42.png)

**站点设备**

![站点设备](assets/screenshots/43.png)

**个人中心**

![个人中心](assets/screenshots/44.png)

**登记巡检维保**

![登记巡检维保](assets/screenshots/45.png)

**处置历史**

![处置历史](assets/screenshots/46.png)

**移动端AI能源助手**

![移动端AI能源助手](assets/screenshots/47.png)

</details>

## 资料导航

| 内容 | 入口 |
| --- | --- |
| 功能模块、业务说明与页面范围 | [功能说明](docs/feature-guide.md) |
| 站点接入、运维、调度、核算与收益流程 | [业务流程](docs/workflows.md) |
| 六组共 47 张原始截图 | [完整图集](docs/gallery.md) |
| 技术信息与官方产品介绍 | [产品介绍页](https://yunjiexuntong.com/xiaomage/products/park-energy.html) |

```text
.
├── README.md              # 项目介绍、技术栈、功能、场景及完整截图
├── docs/
│   ├── feature-guide.md   # 业务模块与功能说明
│   ├── workflows.md       # 业务流程、角色与使用边界
│   └── gallery.md         # 47 张原图分类索引
└── assets/
    ├── screenshots/       # 47 张原始 PNG，保留原始内容与分辨率
    └── contact/           # 微信咨询二维码
```

本仓库中的测算结果用于演示和业务说明，不构成收益承诺；实际收益依赖设备运行、电价、投资和运营成本等条件。

## 相关主题

园区光储充、光储充一体化、园区能源管理、光伏监控、储能管理、储能调度、充电运营、设备接入、能源运行监测、电池健康、告警工单、巡检维保、分时电价、能源账单、资产收益分析、现金流测算、峰谷套利、运维小程序。

## 联系咨询

**青岛小码哥信息技术有限公司 · 码哥科技**

- 电话：**18706301751**
- 微信：**yjxt123456**
- 邮箱：**xiaomage@163.com**
- 地址：山东省青岛市市北区利群宇恒大厦 21 层 CD 室
- 产品介绍与合作咨询：[园区光储充运行与资产分析系统](https://yunjiexuntong.com/xiaomage/products/park-energy.html)

<img src="assets/contact/wechat-qr.png" alt="码哥科技微信咨询二维码" width="240">
