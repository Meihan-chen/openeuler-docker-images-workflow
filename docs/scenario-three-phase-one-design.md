# 场景三实现阶段一设计：openEuler 大版本升级最小功能

> 状态：已确认的设计基线，待实现
> 设计日期：2026-08-11
> 适用范围：`openeuler-docker-images-workflow` 场景三
> 语义说明：本文的「阶段一」指场景三的第一个实现阶段，不是「场景一/new-image」
> 架构决策来源：[`scenario-three-architecture-review.md`](scenario-three-architecture-review.md#13-最小功能最终结论已确认)
> 详细实现拆解：[`scenario-three-phase-one-implementation-plan.md`](scenario-three-phase-one-implementation-plan.md)

## 1. 结论

阶段一实现一条完整但机制最少的场景三链路：

1. 由 GitCode Issue 或 `workflow_dispatch` 发起一次 openEuler 目标版本升级。
2. 从目标镜像仓固定快照发现指定 scope 的 MDU，并为每个 MDU 选择「目标仓已发布的最高稳定应用版本」。
3. 一次只派发一个应用，每个应用使用一个独立 workflow run。
4. 单应用先用确定性代码派生并修改可唯一确定的内容，再复用场景一的内容门禁、原生架构构建和功能测试、最多三轮 Fixer、Candidate 和 PR 交付链路；场景三不在构建前调用 Image Creator。
5. 每个成功应用产生一个独立 PR；失败应用及时评论到同一跟踪 Issue；全部任务终态后写一条汇总。
6. 活动进度不写入 Campaign Ledger、状态分支或 Artifact；每次从固定请求、目标目录、开放 PR、Issue 评论和 Actions run 重新计算。

运行过程全自动且不等待人工决策：成功任务创建 PR；不可自动安全修复、修复预算耗尽或基础设施失败的任务写入失败评论后继续下一个应用；全部任务到达终态后自动汇总。

实现能力必须支持 `scope=all`。`scope=Database` 只用于首轮灰度验收，不得影响 Planner、TaskSpec、worker 或 PR 契约的通用性。

## 2. 目标与非目标

### 2.1 目标

- 对 scope 内每个有效 MDU 只处理一个最高稳定应用版本。
- 为该应用版本新增目标 openEuler 目录，不覆盖任何已有版本目录。
- 在源 meta 声明的原生架构上完成镜像构建和基础功能测试。
- 每个成功 TaskSpec 创建独立分支和独立 PR。
- 一个应用失败不阻断后续应用。
- workflow 取消、Runner 丢失或回调丢失后，watcher 能够把该应用登记为基础设施失败并继续后续应用。
- 场景一的所有已有 operation 和安全门禁行为保持不变。

### 2.2 非目标

- 不升级应用上游版本；这属于场景二。
- 不实现跨应用并行调度；只保留单 TaskSpec 输入边界。
- 不实现 Campaign Ledger、Collector、滚动 snapshot、状态分支、数据库、CAS 或 lease。
- 不实现 `repository_dispatch`、自动重试、attempt 计数器或毒任务检测；每个任务在一次活动中只自动派发一次。
- 不实现版本 override 文件、依赖 DAG 或镜像 manifest preflight。
- 不实现 source-compat 回归、共享测试自动修改或历史版本全量回归。
- closed-unmerged PR 自动归为当前活动的 `failed(reason=delivery)`，但不自动重开或重派；不将数百条成功明细写入 Issue。

## 3. 总体架构

```mermaid
flowchart TD
    A["GitCode oe-upgrade Issue"] --> W["monitor_oe_upgrade_issues.yml"]
    B["workflow_dispatch<br/>tracking_issue 必填"] --> W
    W --> M{"mode?"}
    M -- "plan" --> PP["固定当次 HEAD<br/>只输出 Planner 结果"]
    M -- "deliver" --> R["规范化请求<br/>固定 base_sha<br/>写请求 marker"]
    R --> P["Planner<br/>逐条过滤历史坏数据<br/>生成有序 TaskSpec[]"]
    P --> A1["flow.py oe-upgrade-advance"]
    A1 --> S{"有 pending?"}
    S -- "是" --> D["dispatch create_new_images.yml<br/>operation=oe_upgrade<br/>同一请求串行"]
    D --> G["确定性派生 + A 类确定性修改"]
    G --> V["add-version / 共享内容门禁<br/>声明架构原生构建和功能测试"]
    V --> O{"结果"}
    O -- "通过" --> PR["稳定分支 + 单应用 PR"]
    O -- "可修复失败" --> FX["按证据调用 Fixer<br/>最多 3 轮"]
    FX --> V
    O -- "不可修复或预算耗尽" --> FC["跟踪 Issue 失败评论"]
    PR --> A1
    FC --> A1
    S -- "否" --> F["终态汇总<br/>Issue 置已挂起"]
    T["watcher schedule 断链扫描"] --> RX{"已接纳且无 active worker?"}
    RX -- "是" --> A1
```

### 3.1 实现组成

| 组件 | 形式 | 职责 |
|---|---|---|
| oe-upgrade watcher | 新 workflow | 认领请求、写固定请求、触发第一个任务、定时恢复断链活动 |
| Planner | 新确定性 Python 模块 | 发现 MDU，选择最高稳定版本、派生源和架构，输出 TaskSpec |
| Advance | `flow.py` 新子命令 | 从固定快照、当前目录、PR、Issue 和 Actions run 重算状态，派发第一个 pending，或写终态汇总 |
| oe-upgrade worker | 现有 workflow 新 operation | 处理一个 TaskSpec，产生零或一个 PR，然后再次调用 Advance |
| watcher recovery | watcher 的 schedule 分支 | 发现已接纳但无 active worker 的请求，重新调用 Advance |

阶段一不新增独立 driver workflow，也不抽取 `_process_image_task.yml`。

## 4. 触发契约

### 4.1 Issue 触发

最小 Issue 格式：

```text
标题：【oe-upgrade】upgrade latest application images to openEuler 26.03-LTS

正文：
**openEuler 目标版本（Target openEuler Version）：** 26.03-lts
```

可选字段：

```text
**Scope：** all
```

规则：

1. `oe_version` 规范化为小写目录形式，例如 `26.03-lts`。
2. 标题和正文中的版本规范化后必须一致。
3. scope 缺省为 `all`；非 `all` 时必须是领域白名单的子集。
4. Issue 解析失败时评论原因并置「已拒绝」。
5. `deliver` 请求固定后置「已接纳」；`plan` 只输出规划，不写活动 request marker，也不改变 Issue 为「已接纳」。

### 4.2 `workflow_dispatch`

| 输入 | 必填 | 默认值 | 说明 |
|---|---:|---|---|
| `oe_version` | 是 | 无 | 目标 openEuler 版本 |
| `tracking_issue_number` | 是 | 无 | 现有跟踪 Issue；首版不自动创建 |
| `scope` | 否 | `all` | `all` 或领域白名单子集 |
| `mode` | 否 | `plan` | `plan` 只生成规划；`deliver` 启动交付 |

`repository_dispatch` 不在阶段一实现。

## 5. 数据契约

### 5.1 不可变请求记录

`deliver` 活动启动时向跟踪 Issue 写入一条只写一次的评论：

```text
升级请求已接纳：

UpgradeRequest JSON:
{"base_sha":"05953d1892420afc20c485e33e7f1c29b413f0ba","oe_version":"26.03-lts","request_key":"b535ad7d16abcdd5","scenario":"oe-upgrade","schema_version":1,"scope":["AI","Bigdata","Cloud","Database","Distroless","HPC","Others","Storage"],"tracking_issue_number":123}

<!-- oe-upgrade-request:v1:<request_key> -->
```

```text
request_key = sha256("oe-upgrade\0<tracking_issue_number>\0<oe_version>")[0:16]
```

请求记录不保存逐任务进度，也不在任务完成时修改。`mode=plan` 不创建该记录，防止 watcher 把只读规划误升级为交付活动。

这里的 marker 是请求评论末尾的隐藏 HTML 注释，例如 `<!-- oe-upgrade-request:v1:<request_key> -->`。它只是评论的机器可读唯一编号；目标 OE、scope 和 `base_sha` 来自同一条评论中的规范化 JSON。watcher 只恢复存在该请求评论的已接纳 Issue，所以活动一旦建立就已经等价于 `deliver`，没有必要把入口临时参数 `mode` 再写进请求记录。

### 5.2 TaskSpec v2

```yaml
schema_version: 2
scenario: oe-upgrade
app: redis
domain: Database
image_name: redis
mdu_path: Database/redis
version: 8.2.1
os_version: 26.03-lts
source_url: ""
derive_from: 8.2.1/24.03-lts-sp1
architectures:
  - x86_64
  - aarch64
task_key: b78e9e12e716d680
```

约束：

- `schema_version` 是 TaskSpec 的数据格式版本，不是场景编号；`scenario: oe-upgrade` 才表示场景三。
- `mdu_path` 是目标仓根相对 POSIX 路径，必须阻止绝对路径、`..`、空路径段和符号链接逃逸。
- `derive_from` 必须指向同一 MDU、同一应用版本的已有 OE 目录。
- 源 OE 从 `derive_from` 的第二段解析，不再另存 `source_os_version`，避免两份值不一致。
- `architectures` 只来自源 meta 条目；无 `arch` 时为 `x86_64 + aarch64`。
- `source_url` 对 `oe-upgrade` 允许为空；Agent 不得据此升级应用源码。
- V1 任务读取保持 `new-image` 默认语义，不改变场景一。

### 5.3 稳定标识

```text
task_key = sha256("oe-upgrade\0<mdu_path>\0<app_version>\0<target_oe>")[0:16]
branch   = auto/oe-upgrade/<safe-image-name>-<path-hash>/<app-version>-oe<target>
title    = [oe-upgrade] <mdu_path> <app-version> for openEuler <target>
marker   = <!-- oe-upgrade-task:<task_key> -->
```

`task_key` 不包含 run ID 或 request key，使不同请求对同一组合具有相同幂等身份。

### 5.4 各数据结构如何配合

阶段一不使用一个持续更新的 Campaign Ledger。数据按“固定输入 → 确定性计划 → 单任务证据 → 从外部事实重算状态”传递：

```mermaid
flowchart TD
    I["InvocationOptions<br/>入口的 oe/scope/mode/Issue"] --> R["UpgradeRequest<br/>固定 oe/scope/base_sha/request_key"]
    R --> P["UpgradePlan<br/>TaskSpec[] + planning failures + warnings"]
    P --> A["Advance"]
    A --> S["ResolvedTaskState[]<br/>从仓库/PR/Issue/Actions 重算"]
    S --> Q{"有 pending?"}
    Q -- "是" --> T["派发一个 TaskSpec v2"]
    T --> D["DerivationReport<br/>确定性派生记录"]
    D --> G["范围/内容门禁 + 构建/测试"]
    G -- "需要 Agent" --> C["CheckpointManifest<br/>Agent 前合法快照"]
    C --> N["SanitizationReport<br/>Agent 后保留/回退记录"]
    N --> G
    G -- "通过或最终失败" --> E["创建 PR 或写 Issue failure marker"]
    E --> W["WorkerResult<br/>本次 run 的成功/失败收据"]
    W --> A
    Q -- "否" --> F["planning_failures + ResolvedTaskState[]<br/>生成终态汇总"]
```

图中并非每个任务都一定调用 Agent：不需要 Testcase Creator 或 Code Fixer 时，不生成对应的 checkpoint/sanitization 报告，直接继续门禁和验证。

| 数据结构 | 在流程中的作用 | 是否必须长期保存 |
|---|---|---:|
| `InvocationOptions` | 表达本次入口是 `plan` 还是 `deliver` | 否 |
| `UpgradeRequest` | 固定活动的目标 OE、scope 和 `base_sha`；只有 deliver 写 Issue marker | **是** |
| `UpgradePlan` | 在固定快照上列出可执行任务、规划失败和 warning | 否，每次可重算 |
| `TaskSpec` v2 | 定义一个 worker 只能处理哪个 MDU、应用版本、派生源和架构 | 否；从固定 Plan 重算，派发时固定传入 worker |
| `DerivationReport` | 证明代码从哪里复制、改了哪些确定性内容 | 否，作为审计 Artifact |
| `CheckpointManifest` | Agent 调用前保存合法候选，供越界修改恢复 | 否，只在当前 worker/轮次使用 |
| `SanitizationReport` | 记录 Agent 修改中哪些保留、哪些已回退 | 否，作为审计 Artifact |
| `WorkerResult` | 记录当前 worker run 受控结束时的结果 | 否，硬取消时可能不存在 |
| `ResolvedTaskState` | Advance 根据目标仓、PR、Issue marker 和 Actions run 推导当前状态 | 否，每次从外部事实重算 |

`WorkerResult.outcome=failed` 只说明当前 worker 没有产生有效开放 PR；只有失败评论 marker 已写入，或 Advance 通过 completed-run fallback 补写 marker 后，`ResolvedTaskState.status=failed` 才成为该活动的终态。完整字段、来源、示例和 Redis 端到端数据传递见详细实现方案 §5。

最终汇总按以下方式组成：

```text
UpgradePlan.planning_failures
+ UpgradePlan.tasks 对应的 ResolvedTaskState[]
= final-summary.json
```

规划失败不会启动 worker，也不会伪造 `task_key`；只有成功生成 TaskSpec 的 MDU 才进入任务状态计算。

## 6. 入口和规划

### 6.1 入口处理

```mermaid
flowchart TD
    A["Issue 或 workflow_dispatch"] --> B["解析 oe_version / scope / tracking Issue"]
    B --> C{"校验通过?"}
    C -- "否" --> D["评论原因并停止"]
    C -- "是" --> E["clone 目标仓目标分支"]
    E --> F["固定 base_sha"]
    F --> G{"mode?"}
    G -- "plan" --> H["只输出 Planner 结果\n不接纳 Issue"]
    G -- "deliver" --> I["按 request marker 先查后写"]
    I --> J["Issue 置已接纳"]
    J --> K["执行 Planner + Advance"]
```

### 6.2 MDU 发现

领域白名单在代码中显式定义：

```text
AI
Bigdata
Cloud
Database
Distroless
HPC
Others
Storage
```

`Base` 不纳入「应用 MDU」升级；`Security` 当前也不作为应用领域自动扫描。

Planner 逐领域：

1. 读取 `image-list.yml`。
2. 解析逻辑镜像名和 MDU 路径。
3. 验证 MDU 目录和 `meta.yml`。
4. 逐条验证 meta `path` 的安全性、固定 `base_sha` Git tree 中的 Dockerfile 普通文件存在性，以及 tag 与 path 中应用/OE 版本的一致性。
5. 单条历史记录不合法时只排除该条目，并记录结构化 warning；不得因此排除整个 MDU。
6. 只有 MDU 目录或 `meta.yml` 缺失、或者过滤后有效条目为 0，才对该 MDU 产生 `planning-failed`。

条目级与 MDU 级处理必须明确分开：

```mermaid
flowchart TD
    A["读取一个 MDU 的历史条目"] --> B{"当前条目有效?"}
    B -- "否" --> C["排除该条目<br/>记录 warning"]
    B -- "是" --> D["加入版本候选"]
    C --> E{"还有条目?"}
    D --> E
    E -- "有" --> A
    E -- "没有" --> F{"至少一个有效候选?"}
    F -- "否" --> G["MDU planning-failed"]
    F -- "是" --> H["继续选择最高稳定版本"]
```

warning 至少记录 `mdu_path`、原始 path 和原因。历史绝对路径、仓库根相对路径、tag/path 版本不一致、Dockerfile 不存在都属于条目级问题；只有解析结果试图逃出当前 MDU 时才按安全违规拒绝该条目。未被 `image-list.yml` 索引的孤立 `meta.yml` 只进入全仓审计 warning，不得让另一个已索引 MDU 失败。

Planner 启动时一次读取固定 `base_sha` 的完整 Git tree，把普通 blob 路径建立为集合；每个 meta 条目随后只需做规范化和集合查询，不为每个条目单独启动 Git 命令。符号链接不作为有效 Dockerfile。

Planner 结构化输出分为三部分：

```text
tasks[]              # 可以交给 worker 的 TaskSpec
planning_failures[]  # 无法生成 TaskSpec 的 MDU 及原因
warnings[]           # 被排除的历史条目及原因，不阻断同 MDU 的有效条目
```

`planning_failures` 使用 `(request_key, mdu_path, target_oe)` 计算稳定 marker，由 Advance 幂等评论并直接纳入终态汇总，不进入 worker。

### 6.3 最高稳定版本选择

1. 从 §6.2 过滤后的有效 meta path 提取 `<app-version>/<oe-version>/Dockerfile`。
2. tag/path 版本不一致的条目已经在条目级过滤，不再升级为整个 MDU 的失败。
3. 排除 RC、beta、alpha 等预发布版本。
4. 对可比较的版本使用受控语义版本比较器选择最高版本。
5. 复合软件栈、日期版本、commit SHA 或多条不可比较发布线直接 `planning-failed`，首版不猜测。

以 `Database/redis` 为例：旧绝对路径、仓库根相对路径、tag/path 版本不一致和 Dockerfile 不存在的记录分别产生 warning 并被排除；只要 `8.2.1` 等有效记录仍存在，Redis 就继续生成 TaskSpec，当前有效最高稳定版本为 `8.2.1`。

`Bigdata/atlas` 还有一个容易误判的真实目录 `24.03-lts-sp3/24.03-lts-sp3/Dockerfile`。对应 meta tag 是 `2.4.0-oe2403sp3`，tag 应用版本 `2.4.0` 与 path 第一段 `24.03-lts-sp3` 不一致，因此该条目只产生 warning，不进入版本比较。Planner 不从裸目录发现应用版本；剩余规范条目仍选择应用版本 `2.4.0`，并选择其 `24.03-lts-sp4` 条目作为派生源。

### 6.4 派生源选择

对选定应用版本：

1. 如目标 OE 目录在固定 `base_sha` 上已存在，任务仍进入计划，但初始状态为 `skipped-existing`。
2. 在同一应用版本的有效条目中选择最新 openEuler 源目录。
3. 派生时复制完整目录树，不只复制 Dockerfile。
4. 记录源 Dockerfile SHA256、源 OE 版本和架构集合。

## 7. Advance：选择下一个应用

### 7.1 输入和真相源

Advance 只接受 `tracking_issue_number`，其余输入从请求记录读取。

Advance 是串行活动的进度核对员和调度员，不生成 Dockerfile、不构建镜像、不调用 Agent。它先重建 Plan、批量查询外部事实并重算任务状态，然后只产生三类外部写动作：补写缺失的失败记录、派发第一个 pending，或在全部终态后写汇总；存在 active worker 时直接退出。

每次执行时：

1. 重新读取 `oe_version / scope / base_sha`。
2. 在固定 `base_sha` 上运行 Planner，得到相同稳定顺序的 TaskSpec 列表。
3. 分别查询固定 `base_sha` 和目标分支 HEAD 的目标 OE 目录。
4. 分页查询全状态 PR，并按 head branch 和 PR 正文 task marker 建立索引；开放 PR 用于 `pr-created`，已合入 PR 用于关联 `merged`。列表接口用于“海选”：优先按稳定 head branch、其次按稳定 title 缩小候选；仅当候选缺少 `body/head/merged` 等必要字段时才查询该候选详情。
5. 分页查询跟踪 Issue 评论，并按 failure marker 建立索引。
6. 查询当前 queued/in-progress oe-upgrade worker，以及按固定 run name 匹配的最近 completed run。
7. 将 Planner 输出的 `planning_failures` 幂等评论并记为已终态；warning 进入 plan 输出和 Actions Summary，但不进入失败状态。

上述 PR、评论和 Actions run 都是“每类数据分页读取一次、建立内存索引、再处理全部 TaskSpec”，不得在 428 个 TaskSpec 循环内重复调用全量列表 API。目标仓的 base/head 也各建立一次 Git tree/组合索引。

### 7.2 最小状态

下表是 `ResolvedTaskState.status` 的取值，不是 `WorkerResult.outcome`：

| 状态 | 依据 | 动作 |
|---|---|---|
| `skipped-existing` | 目标 OE 目录在固定 `base_sha` 上已经存在 | 活动开始前已满足，不派发 |
| `merged` | `base_sha` 上不存在，HEAD 中已存在，并能通过本活动 PR 或匹配的成功 completed run 关联到本活动 | 计为本活动成功，不派发 |
| `satisfied-after-base` | `base_sha` 上不存在、HEAD 中已存在，但不能确认由本活动产生 | 计为活动开始后已满足，不派发 |
| `pr-created` | 存在带 task marker 的开放 PR | 不派发 |
| `failed` | Issue 存在该 task 的 failure marker；或已有 completed run 但没有业务终态，Advance 补写 failure marker | 本次活动不再自动派发 |
| `running` | 该请求存在 active worker | 本次 Advance 退出 |
| `pending` | 上述均不匹配 | 可作为下一个任务 |

判定分两层。第一层是请求级门禁：只要本请求有 active worker，Advance 立即退出。没有 active worker 后，第二层才按每个任务的以下优先级归并：

```text
base_sha target > HEAD target > open PR > failure comment > completed-run fallback > pending
```

Advance 在归并逐任务状态前先检查本请求是否存在 active worker；存在时整体退出，避免 worker 尚未写入业务终态时提前汇总。阶段一不在同一活动内重新派发已有 completed run 的任务。

### 7.3 派发

```mermaid
flowchart TD
    A["重算 TaskSpec 状态"] --> B{"本请求有 active worker?"}
    B -- "是" --> C["退出"]
    B -- "否" --> D["对无业务终态的 completed run<br/>补写 infrastructure/delivery 失败"]
    D --> E{"有 pending?"}
    E -- "是" --> F["取第一个 pending"]
    F --> G["dispatch create_new_images.yml<br/>operation=oe_upgrade"]
    E -- "否" --> H["写终态汇总"]
```

派发时传入一个完整 TaskSpec、`tracking_issue_number`、`request_key` 和 `base_sha`。Runner 标签、目标仓和 delivery mode 来自受保护配置，不从 Issue 读取。

worker 的 run name 固定包含 `request_key + task_key`，例如：

```text
oe-upgrade / <request_key> / <task_key> / <mdu_path>
```

该名称用于 watcher/Advance 只查询本请求的 active worker，不用作长期结果账本。

一个 task 一旦出现匹配的 completed run，就不会再次被自动派发：正常失败由 worker 写 failure marker；硬取消、超时、Runner 丢失或 workflow 显示成功但没有目录/PR/失败评论时，由 Advance 分别补写 `infrastructure` 或 `delivery` failure marker，然后继续下一个任务。

## 8. 单应用 worker

### 8.1 现有 workflow 扩展

`.github/workflows/create_new_images.yml` 增加：

- `operation` 选项 `oe_upgrade`；
- 一个经 schema 校验的 `task_spec_json` 输入，承载 `mdu_path`、`derive_from` 和 `architectures`；另传 `tracking_issue_number`、`request_key` 和 `base_sha`，不复用 `source_url` 等旧字段偷塞数据；
- 一个由 TaskSpec 可重算的 `task_display` 输入，仅用于 oe-upgrade run name 和 Actions 查询，不作为业务数据源；
- oe-upgrade prepare 分支；
- oe-upgrade delivery/final comment 分支；
- 末尾 `oe-upgrade-advance` job，仅该 job 具有 `actions: write`。
- oe-upgrade 专用 run name，固定包含 `request_key + task_key`，作为 active/completed run 查询的正确性键。
- oe-upgrade 专用 workflow-level concurrency group：`oe-upgrade-worker-<request_key>`，`cancel-in-progress: false`；其他 operation 使用原有隔离键，不被该组串行化。

新 operation 会影响 prepare、round 启动条件、Candidate、delivery 和 Issue finalization，不应将改动描述为「只修 prepare」。必须为所有旧 operation 保留回归测试。

### 8.2 生成和 add-version 门禁

worker 获得运行机会后先重新查询目标目录、开放 PR 和 failure marker：任一业务终态已经存在时直接退出。该启动自检与 workflow concurrency 共同处理 watcher/worker 同时派发造成的重复 run。场景三不提供绕过 failure marker 的运行参数。

#### 8.2.1 Dockerfile 的生成原则

场景三不让 Agent 从空目录重新编写一个应用镜像，也不把旧 openEuler 版本字符串全局替换后直接交付。Dockerfile 分两步产生：

1. **确定性派生**：复制同一应用版本的 `derive_from` 完整目录，得到目标 openEuler 的初始候选。
2. **确定性 A 类修改**：结构化修改能由 TaskSpec 唯一确定的基础镜像版本；其他兼容性问题不预先猜测，只有门禁、构建或功能测试给出失败证据后才允许 Fixer 修改。

```mermaid
flowchart TD
    A["TaskSpec<br/>version + target OE + derive_from"] --> B["校验派生源属于同一 MDU<br/>且应用版本一致"]
    B --> C["复制 derive_from 完整目录树"]
    C --> D["得到字节一致的派生 seed"]
    D --> E["A：确定性代码修改<br/>明确的 OE 基础镜像引用、meta、README"]
    E --> S["确定性净化<br/>回退历史目录和其他 MDU"]
    S --> F["add-version 范围和追加门禁"]
    F --> G["场景一共享 image 内容门禁"]
    G --> T["共享测试分支<br/>已有则复用；没有则 Creator + QA 新建"]
    T --> G2["完整共享内容门禁"]
    G2 --> H["声明架构原生构建<br/>目标 OS 身份 + 功能测试"]
    G -- "可修复内容错误" --> K["B：现有 Code Fixer<br/>按证据最小修复，最多三轮"]
    G2 -- "可修复内容错误" --> K
    H -- "构建/身份/运行失败" --> K
    K --> K1["确定性净化 Fixer 输出<br/>恢复非授权文件"]
    K1 --> F
    H -- "通过" --> J["封装 Candidate 并创建 PR"]
    F -- "净化后仍有不可恢复冲突" --> L["自动失败并评论 Issue"]
    G -- "不可修复或证据不足" --> L
    G2 -- "不可修复或证据不足" --> L
    K -- "三轮未收敛" --> L
    L --> M["继续下一个应用"]
```

“完整目录树”包括 Dockerfile 使用的所有本地 build context，例如 entrypoint、配置文件、patch、模板和本地安装文件；不能只复制 Dockerfile，否则原有 `COPY` 指令可能在构建时缺少文件。

例如 Planner 为 Redis 选择：

```yaml
mdu_path: Database/redis
version: 8.2.1
os_version: 26.03-lts
derive_from: 8.2.1/24.03-lts-sp1
```

确定性代码执行的文件关系为：

```text
源目录：
Database/redis/8.2.1/24.03-lts-sp1/
├── Dockerfile
├── entrypoint.sh       # 如源目录存在
├── redis.conf          # 如源目录存在
└── patches/            # 如源目录存在

复制后目标目录：
Database/redis/8.2.1/26.03-lts/
├── Dockerfile
├── entrypoint.sh
├── redis.conf
└── patches/
```

复制刚完成时，目标 Dockerfile 与派生源 Dockerfile 字节一致；这份副本是可审计的 seed。随后确定性代码只修改能唯一证明属于源 openEuler 的引用。如果没有可证明的引用，Dockerfile 可以暂时保持不变，由后续目标 OS 身份门禁和真实构建给出失败证据。

#### 8.2.2 确定性派生步骤

通过启动自检后，worker 用确定性代码：

1. 校验 `derive_from` 存在且与 TaskSpec 应用版本一致。
2. 将 `derive_from` 解析为当前 `mdu_path` 内的仓库相对路径，禁止绝对路径、`..` 和符号链接逃逸。
3. 校验目标 OE 目录在 base 和当前目标分支都不存在。
4. 复制源 OE 目录的完整 build context 到目标目录，保留文件模式和目录结构。
5. 记录复制前源目录摘要、源 Dockerfile SHA256 和复制后初始摘要，证明派生起点未被悄悄改写。
6. 解析 Dockerfile 的 `ARG`、`FROM` 和多阶段引用，只修改满足 §8.2.3 A 类规则的 openEuler 基础镜像版本。
7. 生成 meta/README 追加候选。

确定性代码不猜测包名、软件源、派生应用镜像 tag 或构建参数变化。任何无法由 TaskSpec 和当前 Dockerfile 唯一证明的替换都保留原值，等待确定性失败证据。

以目标镜像仓基线 `05953d1892420afc20c485e33e7f1c29b413f0ba` 的 Database
为例，当前 114 个历史 Dockerfile 中，111 个使用
`ARG BASE=openeuler/openeuler:<oe>` 配合 `FROM $BASE` 或 `${BASE}`，4 个还存在
直接 `FROM openeuler/openeuler:<oe>`，10 个为多阶段构建；这些计数可以重叠。
除当前尚未定义 `BP/HF` 版本比较映射而进入 planning-failed 的 OceanBase 外，
其余 16 个 TaskSpec 的派生源都能覆盖原始 `openeuler/openeuler` 基础阶段；但
`etcd/tidb` 最终阶段使用 `openeuler/distroless-*` 派生 tag，不属于 A 类自动替换。
详细覆盖表和处理边界见详细实现方案 §11.3。

#### 8.2.3 A/B/C 修改分类

| 类别 | 判断标准 | 执行者 | 处理方式 |
|---|---|---|---|
| A. 确定性修改 | 输入值和目标值都唯一，修改可由代码直接证明 | 确定性代码 | 直接修改后进入门禁 |
| B. 证据驱动修复 | 必须结合具体门禁、构建、目标 OS 身份或功能测试失败才能判断 | 现有 Code Fixer | 仅在失败后、白名单内最小修改，最多三轮 |
| C. 范围净化与不可变约束 | 历史目录和其他 MDU 不属于当前任务；应用版本等业务事实不可改变 | 确定性代码 + add-version 门禁 | 可精确恢复的非授权文件先自动回退并继续；净化后仍违反不可变约束才 hard-stop |

A 类允许确定性代码直接修改：

- 复制 `derive_from` 完整目录到唯一目标 OE 目录。
- 对 `ARG BASE=openeuler/openeuler:<source-oe>` 且该 ARG 确实被 `FROM` 使用的值，将精确匹配的 `<source-oe>` 改为 `<target-oe>`。
- 对 `FROM openeuler/openeuler:<source-oe>` 的直接引用做同样修改；多阶段 Dockerfile 中逐个处理精确匹配项。
- 从源 meta 条目构造一个新的目标 tag/path/arch 条目；已有条目逐字节保持不变。
- 按现有表格结构生成唯一 README tag 行。

以下内容即使看起来像字符串替换，也不属于 A：

- `openeuler/python:*oe2403*`、`openeuler/nginx:*` 等派生应用镜像没有通用的目标 tag 命名规则；
- URL、patch、正则、配置或脚本中的 `24.03` 可能是上游版本或业务值；
- 软件源、RPM 包名、工具链参数、安装顺序和 entrypoint 行为无法仅从版本字符串推出。

这些内容保持原样。若后续门禁或原生验证失败，作为 B 类交给 Fixer。Fixer 接收完整 TaskSpec、派生 seed 摘要、当前候选 diff、允许修改路径、各架构的结构化失败分类和原始证据路径。

历史版本差异说明了两类边界：同版本 PostgreSQL 从 `22.03-lts-sp4` 到 `24.03-lts` 只有 `ARG BASE` 变化，可以完全由 A 类代码完成；Redis 和 Memcached 的历史升级除基础镜像外还新增了 `shadow-utils`，Memcached 还调整了安装命令与 `groupadd` 的顺序。这类变化只有在目标 OE 中真正出现缺包或命令不存在的构建证据后才属于 B，不能根据历史样本预先套用到所有应用。

C 类不是 Fixer 的故障分类。它先区分“可以按可信基线精确恢复的文件范围副作用”和“净化后仍不能接受的业务事实冲突”：

- 修改 `derive_from`、其他历史 OE 目录或其他 MDU 的文件时，确定性代码直接恢复这些文件，然后继续后续门禁和验证。
- 其他 MDU 的 `meta.yml` 恢复到可信 checkpoint/base。
- 当前任务的 `<mdu>/meta.yml` 恢复到 Fixer 前的确定性 checkpoint，而不是 `base_sha`；这样保留本次代码生成的目标 tag，同时清除 Agent 对 Meta 的任何修改。恢复后仍由 append-only 门禁校验。
- 当前任务 README 同样恢复到 Fixer 前的确定性 checkpoint，保留代码生成的合法 tag 行。
- 已有共享测试、workflow、门禁、证据和结果等非授权文件也按可信 checkpoint 恢复。
- 净化后如果目标候选仍改变应用版本、固定源码 tag/commit、下载产物版本，或当前 meta 无法满足 append-only 契约，才 hard-stop。

场景三不调用 Image Creator，也不新增专用 Creator Agent 文件；场景一继续使用现有 `.github/agents/image-creator.md`，其行为不变。场景三复用现有 `.github/agents/code-fixer.md`。只有 add-version 门禁通过后才调用 Fixer，并由 Harness 根据当前 task 生成只包含新目标 OE 候选文件的 whitelist，而不是让 Fixer 自行判断可修改范围。

#### 8.2.4 add-version 文件白名单

oe-upgrade add-version policy 允许：

| 路径 | 允许操作 |
|---|---|
| `<mdu>/<app-ver>/<target-oe>/...` | 新增 |
| `<mdu>/meta.yml` | 只追加本次目标条目 |
| `<mdu>/README.md` | 只追加本次 tag 行 |
| `<mdu>/tests/...` | 不存在时新建；已存在时不修改 |
| `<mdu>/results/<app-ver>/<target-oe>/...` | 新增 |
| 历史目录、其他 MDU、其他非授权路径 | 不允许进入最终 diff；检测到修改时由代码恢复，成功后继续 |

当前任务 `<mdu>/meta.yml` 和 README 不恢复到 `base_sha`，而是恢复到包含本次合法追加的确定性 checkpoint；其他 MDU 的 `meta.yml` 按非授权路径恢复。门禁只对净化后的本次 diff 和选定源组合做强校验，不用本次无关的历史债务阻断任务。

#### 8.2.5 add-version 与场景一共享门禁

当前场景一门禁不能原样套用。它要求应用根在 `base_sha` 中不存在、`meta.yml` 只含一个 tag，并要求 `image-list.yml` 是唯一修改的已有文件；这些都是 create/new-image 语义。实现应拆成三层：

```text
共享内容门禁
├── Dockerfile 身份、安全和格式规则
├── 测试契约
├── 链接和候选资产规则
└── Candidate / 结果证据规则

场景一 create policy
└── 新 MDU + image-list 登记 + 单条 meta

场景三 add-version policy
└── 已有 MDU + 新 OE 目录 + meta/README append-only
```

场景三只对本次新增候选应用共享内容门禁；与本次 diff 无关的历史债务仅记录 warning。每次 add-version 前先运行确定性净化：历史目录、其他 MDU 和其他非授权文件被修改时恢复到可信 checkpoint，随后继续流程，不把已成功回退的副作用记为任务失败。当前任务 `meta.yml` 和 README 恢复到包含合法追加的确定性 checkpoint，再分别执行 append-only 校验。净化后 add-version 再验证应用版本不变、历史 diff 已清零及 meta/README 契约；仍有冲突才 hard-stop。只有该门禁通过后，共享内容门禁发现的候选内部格式或 image-contract 问题才可作为 B 类调用 Fixer；meta/README 确定性生成错误视为实现缺陷并 fail closed，不让 Agent 猜测修补生成算法。

#### 8.2.6 当前代码与待实现边界

上述是阶段一目标行为，当前代码尚未实现。现有 `create_new_images.yml` 只在 `pipeline_smoke / validate_only / scenario_one` 下进入 prepare；`run_generation_pipeline()` 仍按 `<domain>/<app>/<version>/<oe>/Dockerfile` 计算新应用路径并无条件启动 Image Creator；`validate_new_image_target_base()` 还会拒绝 base 中已经存在的应用根。因此不能通过给现有命令传入 `scenario=oe-upgrade` 获得上述派生行为。

实现时必须显式增加：

1. `operation=oe_upgrade` 及 TaskSpec v2 输入。
2. 确定性 `derive_from` 完整目录复制和 A 类结构化修改步骤。
3. oe-upgrade 分支跳过 Image Creator，只在门禁或原生验证失败后调用现有 Fixer。
4. baseline-aware add-version validator；不能放宽或替换场景一的 new-image validator。
5. 场景一内容门禁的可复用拆分，以及场景三目标 OS 身份门禁。
6. 能携带复制起点、确定性修改和后续 Fixer 修改的 patch/Candidate 证据链。

### 8.3 测试处理

```mermaid
flowchart TD
    A["检查 <mdu>/tests/test.sh"] --> B{"存在?"}
    B -- "否" --> C["Testcase Creator 新建"]
    C --> D["Testcase QA 审核功能性和公信力"]
    B -- "是" --> E["原样复用<br/>不自动修改"]
    D --> F["只在目标 OE 组合运行"]
    E --> F
```

`test.sh` 仍必须：

- 在 Harness 选择的容器内运行，不调用 Docker。
- 使用 `EXPECTED_VERSION` 精确校验应用版本。
- 执行至少一个真实协议、数据路径或核心命令，不得只检查进程、端口或文件存在。
- 不得硬编码某个 openEuler 目录名。

阶段一不运行派生源组合的 source-compat 回归。这是明确的时间/兼容性取舍，第二次 openEuler 升级活动前必须重新评估。

### 8.4 原生架构验证和 Fixer

- 对 TaskSpec 中每个架构运行原生 Runner job。
- `x86_64` job 只选择 x86_64 Runner；`aarch64` job 只选择 ARM64 Runner。
- 声明单架构的 MDU 不运行另一架构 job。
- 同一候选必须在所有声明架构上通过 build、目标 OS 身份检查和 runtime test。
- 构建成功后在候选镜像内读取 `/etc/os-release`，要求 `ID` 为 openEuler，并将 `VERSION_ID` 与 `VERSION`/`PRETTY_NAME` 中的 LTS/SP 信息规范化后与 TaskSpec `os_version` 精确比较。不得读取 Runner 自身的 `/etc/os-release` 代替候选镜像证据。
- 目标 OS 身份不匹配属于 `image-contract`，例如候选仍基于旧 OE 或某个多阶段最终镜像没有升级；它是带确定证据的 B 类问题，可调用 Fixer。
- 门禁或原生验证失败后复用场景一最多三轮 Fixer。每轮 Fixer 后必须重新执行 add-version、共享内容门禁和所有声明架构的完整原生验证，旧的成功证据不能继续沿用。
- 确定的内部镜像依赖拉取失败按 `dependency` hard-stop；Runner、网络、磁盘等基础设施错误不调用 Fixer。
- Fixer 返回 `insufficient_evidence`/`unfixable` 或三轮未收敛时，任务自动记为 `failed`、评论 Issue 并继续下一个应用；不得进入等待人工审核的运行状态。

每个架构 job 复用场景一现有 `phase1-replay`：在固定 `base_sha` 上应用同一轮 `changes.patch` 后验证，x86_64、aarch64 和 decide 不共享可变工作区。Fixer 产生下一轮 patch 后，“同一份”重新指该轮的新 patch。

镜像 OS 身份检查通过 `docker create + docker cp` 读取 `/etc/os-release`，自身不要求镜像有 shell；但当前功能测试仍通过镜像内 `/bin/bash` 执行 `test.sh`。无 Bash 的 distroless 最终镜像可以完成 OS 身份检查，却不能按现有测试协议通过，必须结构化失败，不能跳过测试。

失败分类复用现有 `failure_classification.py::classify_failure()`、`native_repair.py::_classify_report_failures()` 和 `decide_round()`；场景三新增 OS identity/依赖分类及只聚合 TaskSpec 声明架构的纯函数。分类依据来自 Harness 结构化报告，不由 Fixer 自报。

Fixer 的场景三 whitelist 只包含：

- 新目标 OE 目录中的 Dockerfile 和随该目录复制的 build context；
- 本活动新建的共享测试文件（仅在失败证据证明测试自身错误时可修，且不得弱化断言）。

历史目录、其他 MDU、已有共享测试、meta/README、`image-list.yml`、workflow 和证据文件均不进入 Fixer whitelist。meta/README 由确定性代码拥有，生成错误直接 fail closed。

#### 8.4.1 Fixer 输出的确定性净化

Harness 在确定性派生完成后保存 seed checkpoint，在调用 Fixer 前再保存当前合法候选 checkpoint。当前任务 Meta/README 的特殊点不是“不恢复”，而是恢复到 Fixer 前 checkpoint 而非 `base_sha`，从而保留本次合法追加。

Fixer 返回后，确定性代码按 checkpoint 和 whitelist 处理：

1. whitelist 内的目标 OE Dockerfile、build context 和本活动新建测试保留 Fixer 修改。
2. 历史目录、其他 MDU 以及 whitelist 外被修改或删除的已有文件，恢复为 checkpoint 中的精确字节和文件模式；若文件不属于当前候选且 checkpoint 无该文件，则使用固定 `base_sha` 恢复。
3. whitelist 外由 Fixer 新增的文件从候选工作区移除。
4. 当前任务 `<mdu>/meta.yml` 恢复为 Fixer 前确定性 checkpoint，保留代码生成的目标 tag，同时清除 Fixer 对它的修改；其他 MDU 的 `meta.yml` 按第 2 条恢复。
5. 当前任务 `README.md` 同样恢复为确定性 checkpoint，保留代码生成的合法 tag 行，同时清除 Fixer 对它的修改。
6. 输出结构化净化报告，列出保留、恢复和移除的路径，再重新运行 add-version 与共享内容门禁。恢复成功后正常进入后续构建和测试，不消耗额外 Fixer 轮次。

该净化是文件所有权隔离，不是 Fixer 的修复分支，也不再次调用 Fixer 去恢复文件。只要历史目录/其他 MDU 已精确恢复，就继续当前 attempt。仅在符号链接逃逸、可信 checkpoint 不可用、恢复失败，或净化后应用版本/源码 revision 仍变化时终止当前 task；不能用 Agent 掩盖这些无法证明安全的状态。

### 8.5 Candidate 和 PR

PR 至少包含：

- MDU、应用版本、派生源 OE、目标 OE。
- 声明架构集合。
- 新增/修改文件清单。
- 各架构 build、runtime test、JUnit 和 image digest。
- Fixer 轮次和最终结果。
- Candidate SHA256、target base SHA、task key、跟踪 Issue 和 workflow run。
- `<!-- oe-upgrade-task:<task_key> -->` marker。

生产 delivery 必须从受保护配置构造 `DeliveryConfig`，启用已有的 open-PR title duplicate guard 和 `--force-with-lease`。当交付前已有同标题开放 PR 时，视为 `pr-created`，不记为失败。

## 9. Issue 评论和终态

### 9.1 评论 marker

| 用途 | marker |
|---|---|
| 固定请求 | `<!-- oe-upgrade-request:v1:<request_key> -->` |
| Planner 失败 | `<!-- oe-upgrade-planning-failure:<request_key>:<path-hash> -->` |
| 任务失败 | `<!-- oe-upgrade-failure:<request_key>:<task_key> -->` |
| 终态汇总 | `<!-- oe-upgrade-summary:<request_key>:<state-digest> -->` |

需要为 `GitCodeClient` 新增带分页的 `list_issue_comments()`。请求记录、失败评论和终态汇总在 POST 前都按 marker 查重。`state-digest` 由按 `task_key` 排序后的终态状态计算，同一状态重复执行不刷评论。

### 9.2 失败评论

任务在场景一原有的修复预算内未收敛时，worker 评论：

- MDU、应用版本、派生源、目标 OE。
- 失败阶段和机器可读 `reason`。
- Fixer 轮次和第一个可行动根因。
- workflow run 和 Artifact 证据链接。

最小 reason 集合：

```text
planning
generation
contract
build
os-identity
runtime-test
repair-exhausted
dependency
infrastructure
delivery
result-missing
```

`failed` 是调度状态，`reason` 用于统计和自动汇总，不再为每类失败增加独立调度状态。

### 9.3 终态汇总

无 pending/running 任务时，Advance 写入：

- 计划任务总数。
- `pr-created`、`merged`、`satisfied-after-base`、`skipped-existing`、`failed` 数量。
- 失败 MDU 和 reason 清单。
- Actions 查询链接和目标仓 open PR 查询链接。

成功 PR 不逐项评论。Issue 置「已挂起」并保持打开，等待 PR 处理；不使用「已完成」自动关闭 Issue。

## 10. 断链恢复与自动终态

### 10.1 watcher 恢复

watcher 定时：

1. 扫描处于「已接纳」且带有 oe-upgrade request marker 的 Issue。
2. 查询该 request key 是否存在 queued/in-progress worker。
3. 存在 active worker 时不处理。
4. 不存在时调用 `flow.py oe-upgrade-advance --issue <N>`。

worker 末尾的 Advance job 只有在当前 task 的开放 PR、合入结果或 failure marker 已能从外部真相源读到后，才排除当前 `GITHUB_RUN_ID`；否则仍把自己视为 active 并退出。这样既避免自锁，也避免失败评论尚未写成时重复派发当前任务。

### 10.2 硬取消或 Runner 丢失

硬取消可能使 `if: always()` 和 worker 失败评论都无法执行。watcher 再次调用 Advance 时，Advance 按固定 run name 查询该 task 最近的 completed run：若结论为 `cancelled`、`timed_out`、`failure` 等且没有目录、开放 PR 或 failure marker，则补写 `reason=infrastructure` 的失败评论；workflow 显示成功但没有任何业务终态时补写 `reason=delivery`。随后继续后续应用，不自动重派同一 task。

阶段一不记录 attempt 次数，不实现毒任务检测，因为一次活动内每个 task 只自动派发一次。基础设施失败同样成为该任务在本活动内的终态；系统评论失败并继续，不等待人工重跑。

### 10.3 全自动完成语义

活动运行期间没有人工确认、人工选择修复方案或人工重跑步骤：

1. A 类内容由确定性代码完成。
2. B 类问题只在取得失败证据后由 Fixer 自动尝试，最多三轮。
3. 历史目录或其他 MDU 的非授权修改先由代码回退并继续；只有恢复失败、净化后仍违反不可变约束，以及 Fixer 阶段不可修复、证据不足、修复预算耗尽或基础设施失败，才自动终止当前 task。
4. 当前 task 成功或失败后均自动调用 Advance；一个 task 的失败不阻断后续 task。
5. 所有 task 无 `pending/running` 后自动写终态汇总并将 Issue 置「已挂起」。

如未来需要再次处理本活动中的失败组合，应通过新的升级请求启动新的活动；阶段一不在同一活动内改变既有失败终态。这不属于当前活动完成所需的人工介入。

## 11. 幂等和安全边界

### 11.1 幂等

- 稳定 task key 识别业务组合。
- 稳定分支和 `--force-with-lease` 防止非预期覆盖。
- 交付前 open-PR title duplicate guard 防止重复创建。
- PR 正文 task marker 支持 Advance 在标题被修改后仍能识别开放 PR。
- Issue 请求/失败/汇总 marker 防止定时恢复制造重复评论。
- request 级 worker concurrency 和 worker 启动自检防止 watcher/worker 竞争造成重复构建。

### 11.2 生产安全

- `mode=plan` 不调用 Agent、不 push 分支、不创建 PR。
- `mode=deliver` 必须由受保护仓库变量显式开启生产交付。
- target repo、push repo、target branch、Runner 标签和 delivery mode 不接受 Issue 输入。
- 所有动态路径和分支片段都做安全字符及路径逃逸校验。
- add-version policy 是独立 policy，不放宽场景一 create policy。

## 12. scope 与上线策略

### 12.1 功能边界

```mermaid
flowchart LR
    A["同一 Planner / Advance / worker"] --> B{"scope"}
    B -- "Database" --> C["17 个 MDU<br/>灰度验收"]
    B -- "all" --> D["全部应用领域 MDU<br/>正式执行"]
    C --> E["验证通过后放开 all"]
    E --> D
```

`scope=all` 是生产默认语义。Database 当前有 17 个索引 MDU，适合用于首轮验证，但不是实现限制。

### 12.2 上线步骤

1. 在 `mode=plan, scope=all` 下运行全仓 Planner：Actions Summary 展示任务、失败和 warning 计数；`plan.json` Artifact 保存完整 TaskSpec、最高版本、派生源、`planning_failures` 和 warnings；跟踪 Issue 只评论计数及 run/Artifact 链接。
2. 获得目标仓 maintainer 对 `<mdu>/tests` 与 `<mdu>/results` 布局的明确确认。
3. 在 `mode=deliver, scope=Database` 下执行 17 个平铺 MDU 的首轮灰度；另外从 plan 中精确选择至少一个嵌套 MDU canary（例如 `AI/kserve/agent`），验证 `mdu_path` 端到端链路，不改变 `scope=Database` 的含义。
4. 验收串行接力、一应用一 PR、失败评论、硬取消后继续、嵌套路径和终态汇总。
5. 根据灰度结果决定是否开放 `scope=all` 的生产 deliver。

## 13. 代码改动边界

| 模块 | 阶段一改动 |
|---|---|
| `.github/workflows/monitor_oe_upgrade_issues.yml` | 新增 Issue/dispatch 入口、请求固定和断链扫描 |
| `.github/workflows/create_new_images.yml` | 增加 `oe_upgrade` operation、TaskSpec v2 输入、动态架构、固定 run name、request 级 worker concurrency、启动自检和场景三 delivery/failure/advance 分支 |
| `scripts/harness/flow.py` | 增加 oe-upgrade Issue 入口、plan 和 `oe-upgrade-advance` 子命令；查询 Actions active/completed run；正确传递 `scenario` |
| `scripts/lib/task_spec.py` | 增加 schema v2、`mdu_path`、`derive_from`、`architectures`，保持 V1 兼容 |
| 新 Planner 模块 | image-list/meta 发现、版本/派生源选择、稳定排序和 planning failure |
| `scripts/lib/generation_pipeline.py` | 新增 oe-upgrade 确定性 seed/A 类修改；跳过 Image Creator；将可修复门禁失败路由到现有 Fixer；保留测试两分支 |
| `scripts/lib/target_contract.py` | 抽取共享内容门禁；保留 create policy；新增 baseline-aware add-version 范围/不可变约束，以及后续可修复内容分类 |
| `scripts/lib/native_validation.py` | 支持 TaskSpec 动态架构和 `mdu_path`；新增候选镜像 `/etc/os-release` 目标 OS 身份检查；不增加 source-compat 调度 |
| `scripts/lib/gitcode_client.py` | 新增分页 `list_issue_comments()` 和开放 PR marker 查询所需数据；先用真实响应验证 PR 列表的 body/head 字段 |
| `scripts/lib/candidate_bundle.py` / `pr_delivery.py` | PR/commit 文案按 scenario 分流，参数化生产 DeliveryConfig，写入 task marker |
| `.github/agents/*.md` | 不新增场景三 Agent 文件；Image Creator 仅供场景一使用，场景三通过动态 TaskSpec/whitelist 复用现有 Code Fixer |
| 旧场景三 workflow | 禁用或删除 `upgrade_openeuler_versions.yml` 与 `_upgrade_versions.yml`，避免两套入口并存 |

## 14. 测试与验收

### 14.1 单元和契约测试

- Issue parser：合法格式、版本规范化、标题/正文不一致、scope 白名单。
- Planner：嵌套 MDU、最高稳定版本、预发布排除、无效条目只产生 warning、有效条目为 0 才 planning-failed、不可比较版本、单架构、已有目标组合；加入 Atlas fixture，验证“Dockerfile 存在但 tag/path 应用版本不一致”的条目不会进入比较。
- Advance：`base_sha` 已存在、活动后已满足、开放 PR、失败、active、completed-run fallback 和 pending 的判定优先级；有 active worker 时不派发，只派发第一个 pending，无 pending 时汇总。
- Issue marker：请求、失败和汇总先查后写。
- A 类重写器：`ARG BASE`、直接 `FROM`、多阶段精确匹配；派生应用镜像 tag、URL、patch 和相似版本字符串不得误改；应用版本和源码 revision 不变。
- add-version policy：先自动恢复历史目录、其他 MDU 和非授权文件；当前任务 meta/README 恢复到包含合法追加的确定性 checkpoint；随后验证已有文件不变、应用版本不变、meta/README 只追加和 image-list 不改。
- 共享内容门禁：场景一 create 与场景三 add-version 使用同一内容规则，但分别使用独立范围 policy；历史债务只 warning。
- Fixer 路由：只有 add-version 通过后的可修复内容门禁或原生验证失败调用；确定性 meta/README 生成错误、依赖不可用和 infra 不调用。
- Fixer 净化：历史目录、其他 MDU 和白名单外修改/删除自动恢复，白名单外新增文件移除；当前任务 meta/README 恢复到 Fixer 前 checkpoint，其他 MDU meta 恢复到 checkpoint/base；恢复成功后继续后续流程。
- 目标 OS 身份：候选镜像的 `ID/VERSION_ID/VERSION/PRETTY_NAME` 规范化匹配，旧 OE、多阶段最终镜像错误和单架构差异均能阻断。
- 工作流契约：`actionlint`、operation 条件、job-level `actions: write`、动态架构 skip、oe-upgrade run-name 和条件化 concurrency group。
- GitCode API 契约：保存脱敏 PR 列表响应 fixture，覆盖 body/head 存在与降级查询路径。
- 场景一回归：所有已有 operation 和旧 TaskSpec 测试保持通过。

### 14.2 集成测试

1. 两个 TaskSpec 的串行调度：第一个完成后才派发第二个。
2. 一成功、一生成失败：仍然生成一个 PR，Issue 有一条失败评论和一条终态汇总。
3. `base_sha` 已有目标目录：`skipped-existing`；活动后出现且能关联本活动结果：`merged`；无法确认来源：`satisfied-after-base`。三者汇总计数不得混淆。
4. 已有开放 PR：按 task marker/title 识别并跳过。
5. 硬取消 worker：watcher 在无 active worker 后补写 infrastructure 失败，不重新派发该任务，并继续后续应用。
6. 已有失败评论：跳过失败任务，继续后续应用。
7. watcher 与 worker 同时尝试派发：concurrency 串行化，重复 run 启动自检后退出，只执行一次实际构建。
8. A/B 端到端：一个仅需基础镜像替换的任务不调用 Agent；一个缺包任务在构建失败后调用 Fixer；Fixer 同时改动历史目录/其他 MDU 时，代码恢复这些文件、保留合法候选修改并继续构建。当前任务 meta/README 恢复到含合法追加的 Fixer 前 checkpoint，其他 MDU meta 恢复。
9. 目标 OS 身份：构建成功但仍为源 OE 的候选不得交付；Fixer 修正后所有声明架构重新验证。
10. 嵌套 MDU canary：从 Planner、TaskSpec、生成路径、分支名到 PR marker 全链路保留完整 `mdu_path`。

### 14.3 阶段一验收条件

- `mode=plan, scope=all` 能生成完整、稳定、可审核的 TaskSpec 清单和 planning failure 清单。
- `mode=deliver, scope=Database` 下所有 17 个索引 MDU 都进入 `pr-created / merged / satisfied-after-base / skipped-existing / failed` 之一的终态。
- 每个由本活动 worker 成功交付的 MDU 只存在一个带 task marker 的 PR；`satisfied-after-base` 不要求由本活动创建 PR。
- 每个生成/验证失败 MDU 都在跟踪 Issue 中有幂等失败评论。
- Issue 终态汇总的计数与 Planner 任务数一致。
- worker 被取消、超时或 Runner 丢失后，watcher 将该任务登记为 infrastructure failure，并自动继续后续应用；同一 task 不自动重派。
- 整个活动没有等待人工审核、人工重跑或 `needs-human` 状态；不可自动修复的任务失败后不阻断批次。
- 至少一个嵌套 MDU canary 完成端到端验证，不与 Database 的 17 个灰度 MDU 混为同一 scope。
- 场景一已有测试与 workflow 契约全部通过。

## 15. 外部前置与阶段二候选

### 15.1 外部前置

目标仓 README 当前没有定义 `<mdu>/tests` 和 `<mdu>/results/<app-ver>/<oe-ver>` 作为标准 MDU 布局。在 `mode=deliver` 产生批量 PR 前，必须获得目标仓 maintainer 对该布局的明确确认。

### 15.2 阶段二候选

- 跨应用有界并发。
- `repository_dispatch` 发布监控入口。
- 批量失败重试、retry epoch 和基础设施尝试次数限制。
- closed-unmerged PR 的自动重开、重派或 retry epoch。
- 版本 override 审批文件。
- 依赖 manifest preflight 和依赖波次。
- 已有共享测试的兼容修改和 source-compat 回归。
- 终态明细分页、进度评论更新或独立看板。
