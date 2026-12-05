# Deadline — 技术设计与开发支持文档（TDD）

> 版本：v1.0 · 日期：2026-12-05 · 状态：开发基线 / 尚未编码验证  
> 配套：[产品需求文档 PRD](PRD.md)  
> 技术栈：C# / .NET 10 LTS / WPF / Windows App SDK / System.Text.Json / GitHub REST API

## 1. 设计目标与技术约束

- Windows 11 为主要支持环境，Windows 10 22H2 为尽力兼容；首个发布目标采用 win-x64（ARM64 可后续独立构建，非本次承诺）。
- 原生 Windows Fluent UI 与低常驻内存优先，禁止 WebView2、Chromium、Electron、内置 HTTP 服务、独立数据库。
- Local-first：本地保存成功即视为业务操作成功，远端失败仅影响同步，不影响提醒。网络请求不得阻塞 UI、调度或本地存储。
- 单个 Windows 用户会话内单实例；系统托盘常驻；退出后不运行守护服务。GitHub 是远程 JSON 存储，不是执行调度的服务端。
- 数据可迁移、可备份；不采用静默覆盖解决同对象冲突；所有循环生成与本地重试都具有幂等性。
- 本文中的算法、目录名、示例参数、测试环境等属于工程设计方案，不是已实现代码。依赖包版本需在阶段 0 根据实际兼容性锁定。

## 2. 技术栈与依赖

| 层级 | 方案 | 用途 |
|---|---|---|
| 语言 / 运行时 | C# / .NET 10 LTS | 统一桌面及业务代码 |
| UI | WPF + XAML，官方 Fluent 资源 | Windows 风格、系统主题、DPI |
| MVVM | CommunityToolkit.Mvvm（可选小型依赖）或原生 INotifyPropertyChanged | 绑定、命令；避免引入庞大 UI 框架 |
| 托盘 | System.Windows.Forms.NotifyIcon | 常驻图标、菜单、双击恢复 |
| 原生通知 | Microsoft.WindowsAppSDK，AppNotificationManager / AppNotificationBuilder | 本地 Windows Toast、点击激活 |
| JSON | System.Text.Json | UTF-8 序列化、版本迁移、校验 |
| 时间与调度 | DateOnly、TimeOnly、DateTimeOffset、TimeZoneInfo、TimeProvider、单次 Timer | 固定周期、时区、可测试时钟 |
| 网络 | 单例 HttpClient / CancellationToken | GitHub REST API，异步串行同步 |
| 凭据 | Windows Credential Manager（CredReadW / CredWriteW / CredDeleteW） | 保护 PAT，不写入 JSON |
| 生命周期 | Mutex、NamedPipeServerStream、系统时间/电源事件 | 单实例、通知激活、休眠恢复 |
| 测试 | xUnit、FakeTimeProvider 或自建测试时钟、模拟 HttpMessageHandler | 不依赖真实时间和网络的单元测试 |
| 构建 / 发布 | dotnet CLI、GitHub Actions、GitHub Releases | 可重复构建、ZIP 自包含发布 |

采用 .NET 10 的最新已验证安全补丁版本；Windows App SDK 选择测试通过的稳定版本并精确锁定。WPF 原生控件使用 Fluent 字典及资源键，主题切换以 .NET 10 实际支持的 API 为准（动态主题接口的实验性/兼容性需原型验证，不随意抑制编译警告）。官方依据见第 16 节。

## 3. 总体架构

```mermaid
flowchart TB
    UI[WPF Views / ViewModels] --> APP[Application Use Cases]
    TRAY[System Tray / Activation] --> APP
    APP --> DOMAIN[Domain Models / Recurrence / Reminder Rules]
    APP --> STORE[Local JSON Store / Transactions]
    APP --> SYNC[Sync Coordinator / Three-way Merge]
    SCHED[Reminder Scheduler / Clock] --> APP
    SCHED --> NOTIFY[Windows App Notifications]
    SYNC --> STORE
    SYNC --> GH[GitHub REST Client]
    GH --> REPO[(Private GitHub Data Repository)]
    SYNC --> CRED[Windows Credential Manager]
    STORE --> DISK[(Local JSON / Backup / Delivery Journal)]
```

职责与依赖方向：

- Domain：纯业务对象和日期运算，不引用 WPF、HTTP 或文件系统。
- Application：事件增删改、循环展开、冲突解决、调度计划生成、状态变更等用例，定义 I/O 接口。
- Infrastructure：JSON 持久化、GitHub API、凭据、系统通知、时钟等适配器。
- Desktop：WPF 界面、ViewModel、托盘、单实例及组合根；不直接操作 GitHub 或 JSON。
- 内部用例显式调用领域服务，避免全局事件总线导致重复注册、内存泄漏和隐式副作用。

核心接口示意（仅定义边界，类型可按实现细化）：

```csharp
public interface IRecurrenceEngine
{
    IReadOnlyList<Occurrence> Expand(Series series, DateOnly throughDate);
}

public interface IReminderPlanner
{
    IReadOnlyList<ReminderSlot> GetDueSlots(EventSnapshot state,
        DateTimeOffset fromExclusive, DateTimeOffset throughInclusive,
        TimeZoneInfo deviceZone);
    DateTimeOffset? GetNextDue(EventSnapshot state, DateTimeOffset now,
        TimeZoneInfo deviceZone);
}

public interface ILocalStore
{
    Task<LocalSnapshot> ReadAsync(CancellationToken ct);
    Task CommitAsync(LocalTransaction transaction, CancellationToken ct);
}

public interface IGitHubFileClient
{
    Task<RemoteFile> ReadAsync(RemotePath path, CancellationToken ct);
    Task<WriteResult> WriteAsync(RemotePath path, ReadOnlyMemory<byte> utf8Json,
        string? expectedBlobSha, CancellationToken ct);
}

public interface INotificationSink
{
    NotificationAvailability GetAvailability();
    Task SubmitAsync(NotificationMessage message, CancellationToken ct);
}
```

调度器应只获取不可变快照或必要的轻量记录，不持有 View/Window/DispatcherObject 引用。UI 通过 Dispatcher 接收结果；禁止在 UI 线程同步等待网络或后台任务。

## 4. 项目与文件组织

### 4.1 代码仓库（Deadline-App）

```text
Deadline-App/
├── Deadline.sln
├── global.json                   # 锁定测试通过的 .NET SDK feature band
├── Directory.Build.props
├── Directory.Packages.props      # 集中管理 NuGet 版本
├── README.md
├── LICENSE                       # 若公开发布，再确定许可
├── docs/
│   ├── PRD.md
│   └── TECHNICAL_DESIGN.md
├── src/
│   ├── Deadline.Domain/
│   │   ├── Models/
│   │   ├── Recurrence/
│   │   ├── Reminders/
│   │   └── Validation/
│   ├── Deadline.Application/
│   │   ├── Abstractions/
│   │   ├── Events/
│   │   ├── Series/
│   │   ├── Scheduling/
│   │   └── Sync/
│   ├── Deadline.Infrastructure/
│   │   ├── Storage/
│   │   ├── GitHub/
│   │   ├── Credentials/
│   │   └── Windows/
│   └── Deadline.Desktop/
│       ├── App.xaml
│       ├── Views/
│       ├── ViewModels/
│       ├── Resources/
│       ├── Activation/
│       └── Assets/
├── tests/
│   ├── Deadline.Domain.Tests/
│   ├── Deadline.Application.Tests/
│   └── Deadline.Infrastructure.Tests/
├── scripts/
│   ├── publish.ps1
│   └── measure-performance.ps1
└── .github/workflows/
    ├── ci.yml
    └── release.yml
```

Domain 和 Application 可使用 `net10.0`；涉及 Windows API 的 Infrastructure / Desktop 使用 `net10.0-windows10.0.19041.0` 或经原型验证的目标平台版本。WPF 程序的实际 Windows 版本支持还受 .NET、Windows App SDK 和 OS 生命周期限制，目标框架中的版本号不等于支持承诺。

### 4.2 数据仓库（Deadline-Data，必须为 Private）

```text
Deadline-Data/
├── events.json        # 事件实例、系列规则、删除标记
└── settings.json      # 跨 PC 的提醒配置
```

数据仓库可以先手工创建私有仓库和分支，V1 不在应用中创建仓库或要求仓库管理权限。`events.json` 与 `settings.json` 是两个独立同步事务：它们不存在必须跨文件同时成立的引用约束。所有系列及其历史、实例、删除标记必须放在同一个 `events.json`，保证删除系列和结构性修改可一次提交。代码仓库不得提交任何实际个人数据、Token、备份或日志。

### 4.3 本地数据目录

默认位置：`%LOCALAPPDATA%\Deadline\`。绿色版意味着程序文件可解压运行，不意味着全部数据都写到 EXE 旁边。数据与程序分离可避免升级丢失、安装目录无写权限、误上传等风险。

```text
%LOCALAPPDATA%\Deadline\
├── events.state.json         # working、base、SHA、冲突/待确认上传状态
├── settings.state.json       # 同上
├── device.json               # 本机偏好、仓库身份、设备ID、启动设置
├── delivery.json             # 本机提醒日志与调度检查点
├── backups/                  # 有界轮换、可校验的本地备份
└── logs/                     # 有界且脱敏的诊断日志
```

本地 `*.state.json` 内的 `working` 与 GitHub 对应业务文件使用相同结构，可直接导出为标准 `events.json` / `settings.json`。`base`、SHA、冲突和投递历史仅为本机工程元数据，不上传。

## 5. 数据模型与 JSON 契约

### 5.1 基本类型与不变量

| 概念 | 类型与约束 |
|---|---|
| EventId / SeriesId / SegmentId / RuleId | 稳定字符串 UUID；一次性事件和用户创建的系列/规则使用随机 UUID；循环实例使用确定性 ID |
| UTC 时刻 | ISO 8601 字符串，标准化为 UTC，例如 `2026-12-07T14:59:00Z` |
| 当地日期 / 时间 | `YYYY-MM-DD` / `HH:mm`；时间精确到分钟 |
| TimeZoneId | 创建系列时的 Windows TimeZoneInfo ID，例如 `Tokyo Standard Time` |
| 状态 | `pending` / `completed`；逾期是推导值，删除采用墓碑 |
| 循环周期 | 正整数 interval + `day` / `week` / `month` / `year`；检查日期溢出 |
| 星期 | ISO 1=周一，…，7=周日；与 .NET DayOfWeek 显式转换 |
| 数据版本 | `schema_version` 整数，V1 为 1 |
| revision / 更新时间 | 用户操作生成新 revision UUID，updated_at 只用于展示/审计，不用于决定冲突赢家 |

JSON UTF-8，无 BOM，snake_case，稳定序列化顺序（对象列表按 ID 排序、重复集合去重、枚举固定字符串）。使用 `JsonSerializerOptions` 明确命名、枚举、时间转换规则；解析后校验 ID 唯一、引用、状态、日期、时间与规则合法性。相同业务内容应语义相等，不受 JSON 格式、缩进或字段顺序影响。未知高版本文档必须禁止写入，不可静默丢字段；同版本未知重要字段也需提示不兼容而非忽略后覆盖。

### 5.2 `events.json` 示例

以下为有效 JSON 示例：一个双周系列、首个已完成实例及第二个待完成实例。ID 为说明用值，不是下面确定性算法的实际计算结果。`reminder_override` 为 `null` 时继承所属段默认提醒；完成实例保存自身生效内容的快照。正式实现必须生成校验一致的 ID。

```json
{
  "schema_version": 1,
  "series": [
    {
      "id": "53f8e941-7e79-46b4-a578-241431a71171",
      "revision": "9558a126-7e3d-49ae-9d5f-82b4c154c37e",
      "title": "提交双周报告",
      "description": "完成本周期工作总结",
      "status": "active",
      "created_at_utc": "2026-12-05T10:00:00Z",
      "updated_at_utc": "2026-12-05T10:00:00Z",
      "segments": [
        {
          "id": "9e08c93e-2531-4334-bab6-5b4aa14a7c6f",
          "anchor_date": "2026-12-07",
          "anchor_time": "23:59",
          "timezone_id": "Tokyo Standard Time",
          "interval": 2,
          "unit": "week",
          "end_before_index": null,
          "retired": false,
          "effective_at_utc": "2026-12-05T10:00:00Z",
          "reminder": {
            "periodic": {
              "type": "daily",
              "interval": 1,
              "anchor_date": "2026-12-05",
              "weekdays": []
            },
            "times": ["21:00"],
            "deadline_offsets_days": [],
            "adaptive": []
          }
        }
      ],
      "pause_windows": []
    }
  ],
  "events": [
    {
      "id": "39af02c2-e983-5fa7-935f-61f7cbb33e0f",
      "series_id": "53f8e941-7e79-46b4-a578-241431a71171",
      "segment_id": "9e08c93e-2531-4334-bab6-5b4aa14a7c6f",
      "occurrence_index": 0,
      "original_deadline_utc": "2026-12-07T14:59:00Z",
      "deadline_utc": "2026-12-07T14:59:00Z",
      "deadline_timezone_id": "Tokyo Standard Time",
      "title": "提交双周报告",
      "description": "完成本周期工作总结",
      "status": "completed",
      "completed_at_utc": "2026-12-07T10:20:00Z",
      "reminder_override": null,
      "completed_snapshot": {
        "title": "提交双周报告",
        "description": "完成本周期工作总结",
        "deadline_utc": "2026-12-07T14:59:00Z",
        "reminder": {
          "periodic": {"type": "daily", "interval": 1, "anchor_date": "2026-12-05", "weekdays": []},
          "times": ["21:00"],
          "deadline_offsets_days": [],
          "adaptive": []
        }
      },
      "is_user_modified": true,
      "revision": "0e514091-a1fb-4be4-87bf-778bb876759e",
      "updated_at_utc": "2026-12-07T10:20:00Z"
    },
    {
      "id": "dd101660-62bc-5798-b06a-8ca84dac7dad",
      "series_id": "53f8e941-7e79-46b4-a578-241431a71171",
      "segment_id": "9e08c93e-2531-4334-bab6-5b4aa14a7c6f",
      "occurrence_index": 1,
      "original_deadline_utc": "2026-12-21T14:59:00Z",
      "deadline_utc": "2026-12-21T14:59:00Z",
      "deadline_timezone_id": "Tokyo Standard Time",
      "title": "提交双周报告",
      "description": "完成本周期工作总结",
      "status": "pending",
      "completed_at_utc": null,
      "reminder_override": null,
      "completed_snapshot": null,
      "is_user_modified": false,
      "revision": null,
      "updated_at_utc": null
    }
  ],
  "tombstones": []
}
```

一次性事件 `series_id`、`segment_id`、`occurrence_index`、`original_deadline_utc` 均为 null；`reminder_override` 必须包含完整提醒规则。循环实例存储标题/描述/实际 DDL 的快照；仅本次修改时写入对应字段并将 `is_user_modified` 设为 true，同时记录显式覆盖字段集合（例如 `override_fields: ["title", "deadline_utc"]`，无覆盖时省略或为空）。系列标题/描述修改时，不应无提示抹掉仅本次覆盖；保存界面说明哪些覆盖继续保留。完成时固化内容及生效提醒，不随未来规则变更。恢复完成实例时沿用其有效规则，必要时写入显式提醒覆盖，确保不依赖已退役规则。

所有自动生成字段必须具有确定性。未被用户修改的实例不以生成设备、当前时间、随机 revision 造成同步差异；`revision`/`updated_at_utc` 可为 null。用户创建、编辑、完成、恢复等事务才产生相应变更标识。实例的首次提醒资格根据本机首次观察时点/规则生效时点计算，不需要跨设备同步本机生成时间。

墓碑只包含最少的同步元数据，不保留标题、描述等业务内容：

```json
{
  "kind": "series",
  "id": "53f8e941-7e79-46b4-a578-241431a71171",
  "revision": "467f53d1-8d55-4428-91ce-f346e4401c1b",
  "deleted_at_utc": "2026-12-30T01:00:00Z"
}
```

`kind` 为 `event` 或 `series`。系列删除移除系列及全部实例业务内容，只保留系列墓碑（可据其拒绝后续旧实例）；单个一次性事件删除使用事件墓碑。周期调整导致的旧计划取消可用事件墓碑和已退役段共同防止重建。V1 不自动清理墓碑，因为无法确认所有离线 PC 已观察到删除；大规模清理需显式全设备基线重置方案。

### 5.3 提醒规则结构

`periodic.type`：`daily`、`weekly`、`interval_days`，或 `periodic: null` 表示只使用 DDL 前提醒。`weekly.interval` 支持 N 周；`anchor_date` 为固定起始周基准（向前取当周周一），`weekdays` 为非空 ISO 星期列表。`interval_days` 以生效日期为第 0 天；`daily` 的 interval 固定 1。`times` 至少一个；`deadline_offsets_days` 为非负整数列表，可与周期提醒并存。

临近规则示例：

```json
{
  "periodic": {
    "type": "weekly",
    "interval": 1,
    "anchor_date": "2026-12-05",
    "weekdays": [1]
  },
  "times": ["21:00"],
  "deadline_offsets_days": [7, 3, 1, 0],
  "adaptive": [
    {
      "threshold_days": 7,
      "periodic": {"type": "daily", "interval": 1, "anchor_date": "2026-12-05", "weekdays": []},
      "times": ["21:00"]
    },
    {
      "threshold_days": 1,
      "periodic": {"type": "daily", "interval": 1, "anchor_date": "2026-12-05", "weekdays": []},
      "times": ["08:00", "21:00"]
    }
  ]
}
```

固定 DDL offset 提醒沿用基础 `times`；临近规则替代周期提醒但不取消固定 offset；逾期每天使用基础 `times`。不得全部关闭事件提醒（用户选择频率、时间均必填）。每条周期、offset、adaptive 规则都使用校验器检查合法值及重复项。

### 5.4 `settings.json` 示例

```json
{
  "schema_version": 1,
  "default_reminder": {
    "revision": "58b42ae1-b525-4f9a-9d0e-cd2ff2b6e64e",
    "periodic": {"type": "weekly", "interval": 1, "weekdays": [1]},
    "times": ["21:00"],
    "deadline_offsets_days": [],
    "adaptive": []
  },
  "daily_reminders": [
    {
      "id": "9829c388-4c54-461b-9c39-bb3e08e2ff6d",
      "revision": "a2076b91-254a-49c3-bf50-41167806014c",
      "enabled": true,
      "time": "08:30"
    }
  ],
  "daily_sync": {
    "revision": "6f9b66e7-2ca0-4a7d-9a4b-538ad06f8fa7",
    "time": "09:00"
  },
  "tombstones": []
}
```

示例中的 08:30 规则是用户添加后的状态，首次初始化 `daily_reminders` 为空。默认提醒是模板，创建事件时复制并补足 anchor_date，后续改模板不追溯修改已有事件。日常同步始终开启且时间可改。每条每日提醒独立 ID，删除使用 `daily_reminder` 墓碑。冲突单位为每条规则或默认提醒/每日同步设置块，而非整个 settings 文件。

### 5.5 `device.json` 示例（不上云）

```json
{
  "schema_version": 1,
  "device_id": "a1464d38-9aa0-435a-b37b-c925c8501a6f",
  "github": {
    "owner": "YOUR_GITHUB_OWNER",
    "repository": "Deadline-Data",
    "branch": "main"
  },
  "theme": "system",
  "card_layout": "grid",
  "start_with_windows": false,
  "window_bounds": {"width": 1000, "height": 720}
}
```

凭据按 repo/branch 与 Windows 用户隔离；切换仓库应先完成旧仓库未同步修改，或明确选择备份后解除绑定。不能将旧仓库 base SHA 复用于新仓库。

## 6. 本地持久化、事务与恢复

### 6.1 文件级事务

每个 `*.state.json` 是一个本地原子提交单元：

```text
schema_version + repository_identity + local_revision
working_document (业务状态)
base_document + base_blob_sha + base_etag (上次已知远端基线)
pending_upload (已发送/将发送的准确JSON与预期SHA，可为空)
conflicts (B/L/R 及已确认选择，可为空)
last_success_utc + last_error_code
```

- 所有针对同一文档的业务变更和同步结果应用通过一个异步写入锁串行提交；事件系列修改、实例生成、系列删除一次写入整个 events 状态。
- 读取使用不可变快照/复制必要数据，避免同步过程中 UI 持有可变对象。
- 写入流程：验证新状态 → 同目录创建临时文件 → UTF-8 写入并 Flush(true) → 原子替换（已有文件用 File.Replace 及备份，首次用同卷移动）→ 成功后公布新快照。
- 写入失败时保留原文件，提示错误，不把未持久化状态展示为“保存成功”；不以空白初始化覆盖损坏文件。
- 按最近有效版本轮换备份（建议最多 3 份/文件，另有容量限制）；日志滚动（建议 5 MB × 3）；日志不输出任务正文、Token、Authorization 或完整 HTTP 请求正文。
- 原子替换可防止多数中途写入损坏，但不能绝对保证断电后磁盘控制器数据落盘；备份和恢复测试仍必需。

### 6.2 恢复与迁移

启动顺序：读取主文件 → 校验 → 失败则检查备份 → 用户确认恢复或以只读故障状态运行；不要悄悄生成新空库。首次真正不存在文件才允许初始化。迁移链 `v1 -> v2 -> …` 单向、纯函数、测试覆盖；迁移前备份，迁移失败不覆盖原数据。高于本机支持版本的远端文件不参与合并/上传，提示升级。保留业务内容导出功能，以便人工恢复；导入时重新校验、展示影响，作为显式本地修改进入同步。

## 7. 循环引擎（Recurrence Engine）

### 7.1 日期运算

对于一个段 anchor local date/time 和整数索引 k ≥ 0：

```text
unit == day   : date = anchorDate + (interval * k) calendar days
unit == week  : date = anchorDate + (7 * interval * k) calendar days
unit == month : targetYearMonth = anchorYearMonth + interval * k months
                day = min(anchorDay, DaysInMonth(targetYearMonth))
unit == year  : targetYear = anchorYear + interval * k years
                day = min(anchorDay, DaysInMonth(targetYear, anchorMonth))
```

使用 checked 算术和日期范围校验。每次直接从 anchor 计算，禁止从上一次被截短的日期递推。例如 1 月 31 日 → 2 月 28 日 → 3 月 31 日；2 月 29 日年度循环后续闰年恢复 29 日。双周从明确起始周一加 14 个日历日，无 ISO 周号单双周参与。将计算出的当地日期和固定 anchorTime 通过系列 timezone 转为 UTC；DST 规则见第 8 节。

### 7.2 展开窗口、ID、幂等

- 首个显式保存的事件立即物化，即使位于 30 天窗口外；后续物化截止到系列时区的今天 + 30 个日历日，包含该边界日。
- 对有效段，按索引查找应生成的区间；不以最后实际完成时间作为基准。段 `end_before_index` 为排他上界；`retired` 段禁止未来生成，但允许历史实例引用。
- 长期停机后补建应生成而缺失的历史实例；可按段使用已校验生成索引优化扫描，但不能只相信本机游标而遗漏其他设备同步内容。分批提交、允许取消，超大历史积累给出进度而非阻塞 UI；不任意删除历史。
- 生成 `UUIDv5(FIXED_APP_NAMESPACE, seriesId + ":" + segmentId + ":" + occurrenceIndex)`。固定 namespace UUID 建项时确定并写入测试向量；采用 RFC 9562 UUIDv5 的网络字节序规则，不能直接误用 .NET Guid 的混合字节序。若选择其他确定性算法，必须固定规范、测试跨 PC 一致性。
- 原始计划 `original_deadline_utc` 不随本次编辑而变化；编辑实际 DDL 只改 `deadline_utc`。ID 稳定，重复运行及多 PC 自动生成同 ID 不重复插入。
- 对每个 ID：系列墓碑存在 → 不生成；事件墓碑存在 → 不生成；已存在 → 不覆盖用户内容；否则生成确定性默认实例。

```text
EnsureOccurrences(now):
  for each non-deleted, active series:
    for each applicable non-retired segment:
      for each eligible occurrence through horizon:
        if excluded by pause policy or superseded plan: continue
        if matching completed historical slot should be retained: continue
        if deterministic ID not in working events or tombstones:
          add canonical pending instance
  commit only if changed
  rebuild local schedules
  enqueue sync only if business data changed
```

系列规则变更可能与用户编辑并发。完成记录不能被自动去重规则覆盖；若同一 ID 的实例内容不一致，按同步冲突规则判断，而不是以任一 PC 的生成结果覆盖另一台设备的完成状态。

### 7.3 修改范围与段（segment）设计

| 用户操作 | 技术处理 |
|---|---|
| 仅本次 | 保持系列、段、索引、ID；修改实例实际字段，记录覆盖字段及 revision |
| 本次及未来，非周期变化 | 按选中实例的原始段/索引分界，必要时分割段；保留已完成历史，重算受影响未完成实例 |
| 本次及未来，周期或 anchor 改变 | 旧段在选中原始索引处截断，退役被替换的后续段；建立新段 UUID 和新 anchor；旧未完成计划经确认后墓碑化，按新计划重生成 |
| 整个系列，非周期变化 | 更新适用段的默认内容及未完成实例；保持已有显式本次覆盖，完成实例快照不变 |
| 整个系列，周期变化 | 退役旧计划段，用户确认新 anchor（默认预填最早受影响的未完成 DDL）；保留已完成历史；删除/替换受影响未完成实例，建立新段 |

周期重排时，不自动把已完成历史变成待办；同一系列新计划与已完成历史的原始截止时刻完全相同，则保留完成记录，不再生成该逻辑时点。对于不一致的历史/未来日期，编辑器必须提供变更预览及确认。仅内容修改不应无谓重建实例 ID；实现分割段时可保留旧实例及其身份，使用段内生效范围或继承映射确保不重复生成。

第一版建议将结构性系列变更（周期、anchor、暂停、删除及影响范围）视作一个逻辑事务；若远端同时改动受影响实例（完成、修改、恢复），同步应让用户按系列变更组选择，不允许合并成引用不一致的状态。段历史应保留到无历史实例引用时，且不能使旧 PC 自动复活被取消计划。

### 7.4 暂停与恢复

系列 `status` 为 `active` 或 `paused`，`pause_windows` 记录 `start_utc`、`end_utc`（暂停中为 null）、`retained_instance_ids`（暂停事务时已存在的实例 ID）。暂停不改变既有实例完成状态及提醒。

恢复时结束暂停窗口，按原 anchor 展开恢复时起未来 30 天；窗口内尚未过去的计划允许重新生成，已过去且未物化的暂停期间计划跳过。已经物化的实例继续保留，无论 DDL 是否落在暂停期间。离线设备产生的新实例在合并后需按最终暂停规则复核：可自动丢弃纯派生且违反暂停规则的实例；若离线设备已编辑或完成该实例，则列为系列冲突，不静默丢弃用户操作。对暂停结束前的遗漏生成，要根据暂停记录判断，而不是依赖“当前是否暂停”这一单一布尔值。若多次暂停重叠或并发改变状态，按系列冲突处理。

删除系列是独立事务，移除所有规则、段和实例（包含完成记录），写入系列墓碑，撤销本机计划；用户明确选择恢复冲突中的存活版本时才允许重新出现。

## 8. 时间语义与提醒调度

### 8.1 时间与跨时区

- DDL：用户输入当地日期时间 → TimeZoneInfo 转换 → 保存 UTC 绝对时刻，并记录原输入时区；显示时默认转换到本机时区，必要时展示原时区。
- 循环：以固定 anchor 日期/时间/时区运算，不使用 UTC 加固定小时数代替日历周期。
- 日常提醒：以本机当前时区的当地日期/时间运行；每 N 周基准为规则中固定的 anchor_date 所在周的周一。
- 夏令时：不存在的当地时间（DST 跳过）顺延至下一有效当地分钟；重复时间取较早的 UTC 时刻（较大的 UTC offset），同一当地时点只发一次。输入/预览出现顺延时应明确提示。
- 绝对时间采用 `DateTimeOffset`，纯日历日期采用 `DateOnly`，时间点采用 `TimeOnly`，避免使用不明确的 DateTime.Kind。不要将 UTC 字符串按本地时间重新解释。

### 8.2 提醒计划优先级

对每个未完成且未删除的实例，在候选提醒时点 `t`：

1. 若 `t >= deadlineUtc`：仅匹配基础 times 的每日逾期规则。
2. 否则：匹配临近规则（剩余时长 ≤ threshold_days × 24h）中最小阈值；命中则替代基础周期规则。
3. 在截止前额外匹配 `deadline_offsets_days`（当前设备时区下的 DDL 日期减 N 天，基础 times）。同一时刻周期与 offset 同时命中时合并。
4. `t` 早于规则/事件有效生效时刻不投递；新建过去 DDL 不补建之前的历史提醒。
5. 完成/删除优先于所有提醒；提醒提交前重新检查最新快照。重新打开已完成事件从恢复时刻开始调度。

每周 N 周的匹配算法：把候选当地日期和 anchor_date 都转换为周一日期，计算完整周差 `w`，满足 `w >= 0 && w % interval == 0` 且 ISO weekday 属于配置。每 N 天类似按 DateOnly 日差取模。DDL offset 的 0 日只在截止时刻之前生效，恰好截止时刻按逾期逻辑处理。

生成下一次时点时，不对每秒或每分钟进行扫描；按规则直接求候选日期和时间，计算下一边界（DDL、临近阈值、下一本地日历日）并取最早。若规则变化或时区变化则重新计算。所有生成实例独立参与提醒，合并同一时刻的消息。

### 8.3 调度器架构

单一后台调度服务 + 单次 `System.Threading.Timer`（或可测试的 `TimeProvider.CreateTimer`），共享优先队列/最近触发点。

```mermaid
flowchart LR
    E[业务变更/启动/恢复/日期与时区变化] --> R[重新计算最近触发点]
    R --> T[One-shot Timer]
    T --> C[读取当前时间及最新快照]
    C --> D[检查到期与遗漏计划]
    D --> J[去重与投递日志]
    J --> N[Windows Toast / 同时点合并]
    N --> R
```

- 计时器到期回调串行化，使用 cancellation / generation token 取消旧计划，避免多个回调并发重复投递。
- 监听 `SystemEvents.PowerModeChanged`（Resume）、`SystemEvents.TimeChanged`、会话恢复等适用事件；时区/本地日期检测至少通过每日边界及下一调度点重新确认，系统事件订阅必须在退出时注销。不能假定所有时区变更都会触发 TimeChanged；实测系统行为，并在唤醒/激活时复核。
- 每日日期边界触发循环展开；每日同步、全局概览和事件提醒可共用统一最近截止计时器，但网络请求只入队，不在提醒回调中等待。
- UI 倒计时在前台按分钟/临界边界更新，不为每张卡片创建 Timer；隐藏后停止 UI 刷新。调度器仍负责业务规则和必要检查。
- 关机、休眠、重启后按本地持久化检查点计算遗漏，而不是追求 Windows 关机期间实时投递。

### 8.4 去重、遗漏与投递语义

建议逻辑 key：`event:<EventId>:<local-date>:<HH:mm>` 或 `daily:<RuleId>:<local-date>:<HH:mm>`，作用域为本机设备。不同规则命中同一事件时间仅产生一个逻辑 key；夏令时重复时刻/时钟回拨不重复。时区切换时重新计算未来提醒，同一当地日期和时间已经提交则不再次发送。全局概览与同一时刻事件通知可以组合为一条 Toast，保留每个 key。

`delivery.json` 持久化本机最近评估时刻、各规则/事件本机生效边界、已尝试的逻辑 key、汇总窗口及状态（`attempting` / `submitted` / `failed`）。首次运行或新同步到的事件从本机首次观察时起调度，不回溯发送未知历史；启动补建的历史逾期实例可纳入一次遗漏汇总。编辑、完成、恢复要更新本机生效边界，不能补发规则修改前或已完成期间的通知。

启动/恢复流程：

1. 加载本地业务数据、展开循环、读取投递检查点；以当前有效事件与规则核算 `(lastEvaluated, now]` 中尚未处理的计划。
2. 剔除已完成、删除、旧规则失效和已提交计划，合并遗漏为一条通知（展示最紧迫若干项、总数）。若恰有当前时点正常到期，可同一条合并。
3. 对长时间离线窗口使用规则算术求命中日期和计数，不逐分钟枚举；数量太多时只展示有限详情。首次启动没有历史检查点则不回溯。
4. 投递前原子持久化 `attempting`，随后调用 OS API；成功提交后标记 `submitted` 并更新检查点。明确失败可进入有界重试；不把系统 API 提交等同于用户已看见。
5. 若进程在记录和 OS 提交之间崩溃，重启时无法证明是否已投递。对不确定记录默认不盲目逐条重发，可在应用内标记异常并在遗漏汇总中提示；无法保证严格 exactly-once。
6. 记录与检查点有界保留；建议精确 key 至少保留最近 90 个当地日期，较老记录由已评估窗口覆盖。时间回拨超出保留窗口时保守重建未来调度，不全量重放历史。

系统时间变更、同步收到完成/删除、通知注册失败等情况不得造成热循环或无界重试。每台 PC 的投递日志互相独立，不上传到 GitHub。

## 9. Windows 原生通知、托盘与启动

### 9.1 Windows App SDK 本地通知

首选 `Microsoft.Windows.AppNotifications.AppNotificationManager`；通过 `AppNotificationBuilder` 构建标题、内容及激活参数。仅用本地通知，不用 WNS 推送服务，不依赖 Azure 或独立服务器。

实现顺序：

- 在主实例初始化通知服务时先检查 API 支持、系统设置，注册 `NotificationInvoked` 事件处理器，再调用 `Register()`；实际初始化与冷启动激活顺序以当前 SDK WPF 示例和阶段 0 测试为准。
- 使用 SDK builder 安全处理用户文本，避免手拼 XML 导致注入/非法字符。激活参数仅传内部事件 ID 或 `view=overview`，校验长度、格式，不执行任意命令/URL。
- 通知点击时将激活请求交给主实例，切换至 UI Dispatcher，打开相应卡片；事件已不存在则打开列表并提示。不在通知上直接完成或延期。
- 退出时解绑事件、调用 SDK 推荐的 `Unregister()` 及释放资源；提供显式清理入口调用 `UnregisterAll()`，用于用户完全移除/迁移程序路径时清理通知注册。移动 EXE 目录后需验证旧激活路径并重新注册。
- 遵从 Windows 的勿扰/专注模式；通知未显示不代表未调用成功。记录错误分类并提供“测试通知”按钮。不可用时提示并保留应用内状态，不以自绘窗冒充系统 Toast。

Windows App SDK 自包含部署可在 unpackaged 场景使用本地通知，但仍受具体 API、OS 及原生依赖约束。不能仅凭文档断言干净 Win10/Win11 机器一定成功；阶段 0 必须先验证部署、点击激活、目录迁移和资源占用。

### 9.2 WPF 生命周期和托盘

- `Application.ShutdownMode = OnExplicitShutdown`。
- MainWindow 关闭事件在非显式退出时取消默认终止行为并隐藏或关闭该窗口实例；保留应用服务和托盘。若为内存目标释放 Window，需要清除持有引用和订阅，下一次按需创建新窗口；不要保留大型 ViewModel/VisualTree。
- NotifyIcon 仅创建一个，图标和菜单资源随显式退出释放。托盘双击显示窗口，菜单包括打开、同步、设置、退出。
- 单实例使用当前 Windows 用户/会话隔离的 Mutex；第二实例通过具有同用户访问权限的命名管道传递 `show` / 验证后的 `event_id`，然后退出。通知冷启动激活需纳入该流程，避免二次实例吞掉激活参数；管道失败时给出可诊断错误。
- 显式退出：停止接受新任务 → 保存业务事务 → 取消/等待有界同步请求 → 持久化待上传状态及提醒检查点 → 释放通知/托盘/事件订阅 → `Shutdown()`。不得因网络失败无限阻塞退出。

### 9.3 开机自启

默认关闭。建议使用当前用户 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` 注册带完整引号的 EXE 路径及 `--minimized`，也可采用等效的当前用户启动方式。不请求管理员权限、不创建系统服务；设置时检查实际注册状态，关闭时只删除本 APP 的键值。EXE 移动、重命名后提示更新启动路径。自启仅在用户登录后生效，不能在关机或无人登录时执行提醒。

## 10. GitHub 同步协议

### 10.1 认证与 API

用户手动建立私有数据仓库及可写分支，在 APP 中输入 Owner、Repo、Branch 和 fine-grained PAT（仅指定数据仓库，Contents: Read and write，其他权限保持最小）。PAT 保存到 Windows Credential Manager；不要要求用户把 Token 写入配置、命令行参数或 README。连接测试读取仓库信息、检查 private 与分支可访问性；写权限最终需通过实际初始化/业务更新确认，不伪造测试提交。分支保护规则可能拒绝直接写入，显示具体错误并指导用户使用允许写入的专用数据分支。

基本端点：

```http
GET /repos/{owner}/{repo}
GET /repos/{owner}/{repo}/contents/events.json?ref={branch}
GET /repos/{owner}/{repo}/contents/settings.json?ref={branch}
PUT /repos/{owner}/{repo}/contents/events.json
PUT /repos/{owner}/{repo}/contents/settings.json
```

使用 HTTPS `https://api.github.com`、`Authorization: Bearer <PAT>`、`User-Agent: Deadline/<version>`、`Accept: application/vnd.github+json`，显式锁定 GitHub 支持的 REST API 版本（实施时验证；不要硬编码过期示例）。对 owner/repo/path/ref 正确转义；不把授权头发送给任意重定向主机；不要在 URL 或日志暴露凭据。

PUT JSON 示例（`content` 为实际 UTF-8 字节的 Base64）：

```json
{
  "message": "Deadline sync: events",
  "content": "<BASE64_UTF8_JSON>",
  "sha": "<REMOTE_BLOB_SHA>",
  "branch": "main"
}
```

更新文件需携带此前读到的文件 blob SHA，而非仓库 commit SHA。首次明确初始化缺失文件时不传 sha。文件删除操作发生在 JSON 内容内，正常业务删除不调用仓库文件 DELETE。ETag 可用于条件 GET，收到 304 时必须有与 ETag 对应的有效已缓存远端快照，否则重新读取。所有 API 写请求串行执行，尽量合并短时间编辑，遵守 GitHub 限流建议。

Contents API 对小文件可直接返回 Base64；超过约 1 MB 的读取模式不同，不能假定 `content` 字段永远存在。V1 设置约 800 KiB 的软警告阈值；大文件读取实现使用 `object` 获取 blob SHA，并按该不可变 blob SHA 读取原始内容（通过 Git Blob API，或固定 commit ref 读取 raw）；确保内容与 SHA 同源。大文件支持须做集成验证，不能直接覆盖未读完整的数据。单文件结构规模持续增长时评估分片迁移，但本版本不自动改远端结构；超过已验证的安全读写范围时保留本地数据、停止上传并提示导出/升级，不静默截断历史。

### 10.2 触发、状态与请求节流

触发条件：启动、每日指定当地时点、本地业务变更、手动同步、失败后的网络恢复/重试；休眠唤醒补做错过的每日同步。没有固定高频轮询。建议编辑后 1–2 秒防抖，立即同步可冲刷队列；自动生成未改变文档则不触发上传。

状态机：`未配置 → 待同步 → 同步中 → 已同步`，失败支路为 `离线/重试等待`、`认证失败`、`冲突待处理`、`数据不兼容`。只有两个文件均处理成功且当前无未上传业务变更时展示“已同步”；分文件显示错误，最后成功时间明确。全局同步队列最多一个执行中任务，新的触发合并为一次后续执行。

### 10.3 三方合并（Three-way Merge）

对每个同步文件维护 B（上次已知远端基线）、L（当前本地工作版本）、R（新拉取远端版本）。按稳定 ID 与记录类型比较语义内容。`revision`、更新时间、序列化顺序不构成业务差异；需要保留审计时选定对应版本元数据，但不自动以时间戳决定胜负。

| 条件 | 结果 |
|---|---|
| L == R | 保留等价业务内容 |
| L == B，R != B | 接受远端变更 |
| R == B，L != B | 保留本地变更 |
| L != B，R != B，且 L != R | 同对象冲突，由用户选择 |
| 不同记录分别变更 | 自动合并 |
| 双端自动生成同一 ID、同等内容 | 去重，不提示冲突 |
| 纯自动生成与另一端同一实例用户完成/编辑 | 自动采用用户版本（无相互用户冲突时） |
| 一端删除、另一端未变更 | 删除生效 |
| 一端删除、另一端用户修改 | 显示删除/修改冲突 |

墓碑是显式记录状态，不等于普通“文件中没找到”；对已知基线中的记录无墓碑直接消失应视为远端外部编辑/异常，需要提示确认删除意图，而非自动上传本机覆盖。系列删除与其后代记录的用户变更、周期重排与受影响实例变更必须作为逻辑冲突组评估。纯派生、未用户编辑的无效实例可以按最终规则重新协调。合并结束后执行引用完整性检查及墓碑/退休段检查，禁止孤立实例或已删系列复活。

### 10.4 同步事务与并发安全

```mermaid
flowchart TD
    A[读取远端快照和 SHA] --> B[按最新本地工作版本做三方合并]
    B --> C{存在冲突?}
    C -- 是 --> D[持久化 B/L/R 与冲突状态]
    D --> E[用户选择后重新验证远端版本]
    E --> A
    C -- 否 --> F[本地原子保存合并结果及远端基线]
    F --> G{业务内容不同于远端?}
    G -- 否 --> H[记录成功]
    G -- 是 --> I[持久化 pending_upload，携带 SHA 提交]
    I --> J{成功?}
    J -- 是 --> K[更新基线为实际发送内容，保留期间新编辑]
    J -- 冲突/不确定 --> A
    J -- 其他失败 --> L[保留本地待上传，按策略重试]
```

具体过程：

1. 读取已绑定 repo/branch 的远端内容并校验。新设备没有 B 时，以空基线处理首次合并；若本机已存在未绑定数据，先展示合并影响并经用户确认。绝不以空本地覆盖远端。
2. 网络读取期间允许正常本地编辑。进入短时写锁后，以当前 L 和 B 重新计算 merge；不使用过期 UI 快照。
3. 若有未解决冲突，原子保存 B/L/R 快照及冲突项；**该文件暂停上传**，其他文件仍可同步，本地仍可使用。为简化 V1，不强行将该文件的部分远端变更提前应用到工作版本；界面注明其余远端变化等待冲突解决。
4. 用户选择保留本地/远端后，重新 GET 远端并验证冲突的两端内容仍一致；任一端再次变化需重新确认相应选择。完成所有冲突选择后再次合并、验证系列约束。
5. 无冲突时，原子写入 merged 作为当前 working、R 作为新 base 及 SHA；若 merged 与 R 等价，无需 PUT，避免无意义 commit。
6. 否则在本地持久化准确发送的 payload、预期 SHA 和请求 ID，再在写锁外执行 PUT（网络期间允许继续编辑）。
7. 成功后更新 base 为实际上传的 payload 与响应的 blob SHA；不把上传前快照覆盖到当前 working。期间的本地编辑已在 merged 基础上持久化，继续标记未同步并排队下一轮。
8. 若 PUT 返回超时/网络中断（结果未知）或进程崩溃，保留 pending_upload。下一次先读取远端验证 payload 是否已生效：相同则确认提交；若 remote 已进一步变化且无法证明写成功，则保守重新合并/展示冲突，不盲目重复 PUT。可通过已知提交标识辅助确认，但不以网络异常等同失败。
9. 遇到 SHA 冲突（如 409，或经响应确认是版本过期的 422）重新 GET、merge、有限次数重试；超过次数保留待同步状态，等待下一次触发或人工同步。

事件文件和设置文件分别执行上述流程；没有跨文件事务承诺。系列删除选择“保留本地/远端”应以受影响逻辑组整体应用并重新验证。删除冲突中的显式保留存活版本才可撤除对应墓碑，后续仍按三方合并处理旧设备；不能通过普通自动生成撤除墓碑。

### 10.5 失败策略

| 情况 | 处理 |
|---|---|
| 401 | PAT 失效，暂停自动请求，提示重新授权 |
| 403 | 区分无权限、分支保护、限流；权限错误需用户处理 |
| 404 | 可能是私有仓库无权限、错误分支或文件缺失；核实仓库及路径。已知存在的文件突然缺失不可自动重建覆盖 |
| 409 | 文件版本或分支冲突，重读合并 |
| 422 | 验证失败/策略限制等；只有确认 stale SHA 才自动重读重试 |
| 429 / 限流型 403 | 遵守 Retry-After、X-RateLimit-Reset；无明确时间按官方建议等待，避免快速重试 |
| 网络/5xx | 指数退避 + 随机抖动（建议 5s、15s、60s、5min，上限 15min；限流以服务器要求为先） |
| JSON 无效 / schema 太新 | 停止该文件上传，保留最后有效本地版本，提示修复或更新 |
| 同步用户冲突 | 持久化冲突，等待选择，不循环弹窗 |

请求设置合理超时（建议 15–30 秒）及 CancellationToken，重试次数和并发有界。数据写入与重试队列不可依赖内存，重启后仍可从持久化 working/base 状态恢复。按仓库/分支校验远端来源，避免跨仓库污染。

## 11. UI 实现与性能策略

### 11.1 WPF 实现原则

- 官方 Fluent 资源、系统主题色、原生窗口边框及标准控件优先；仅对事件卡片、右下加号、紧迫色条和设置布局做必要样式扩展。
- 保持键盘焦点、UI Automation 可访问名称、高 DPI、文本对比度；不只用颜色传达紧急程度。
- 列表 `ItemsControl` / `ListBox` 使用可回收虚拟化面板；单列采用 VirtualizingStackPanel，响应式多列需经验证的虚拟化方案或分页/分批加载，禁止简单 WrapPanel 对大量记录一次性构建所有视觉元素。
- ViewModel 只加载当前筛选范围，已完成历史按需分页；搜索短防抖，避免每次输入全量重新分配对象。
- 每分钟/临界时点更新卡片状态，共用时钟，不为每卡创建计时器。关闭窗口后停止 UI 更新，释放高开销对象、解绑静态系统事件。
- 少量系统图标/矢量图形；不加载大型图片、复杂模糊/持续动画；不为了模拟 Win11 使用 Web 技术。

### 11.2 性能优化约束

使用单例 HttpClient、一个调度 Timer、一个同步队列；按需加载远端 JSON 与历史、限制备份/日志、避免无限缓存。可以用源生成 System.Text.Json 提升序列化效率，但须用测试保证迁移与未知字段策略。不要通过频繁 `GC.Collect()`、Working Set trimming 或人为压缩任务管理器显示值伪造性能达标；应测量稳定内存和私有提交量。

后台 30 MB / 前台 80 MB 是挑战性的工程目标，尤其 Windows App SDK 原生通知可能引入额外组件。阶段 0 对比“空 WPF + 托盘”与“加入通知 SDK”两种原型，测量真实成本；若目标未达，优先释放 UI、缩减资源、检查事件订阅/缓存、评估最小 SDK 依赖，不未经同意更换已确认的 C# + WPF 架构或放弃原生通知。必要时报告优化后的实际数据及取舍。

### 11.3 性能测试基线

| 指标 | 测试方法 | 目标 |
|---|---|---|
| 后台 Private Working Set | 100 个待办、300 个已完成、10 个系列；托盘模式稳定 5 分钟，随后每 5 秒采样 5 分钟，报告中位数与峰值 | 稳态 ≤30 MB |
| 主界面 Private Working Set | 同一数据，打开列表，稳定后测量；切换布局/主题后再次记录 | 稳态 ≤80 MB |
| Private Bytes | 同时记录私有提交量，分析 GC/原生组件 | 记录真实值，不设未验证阈值 |
| 空闲 CPU | Release，无调试器，5 分钟采样；记录逻辑 CPU 数并归一化至整机百分比 | 建议平均 ≤0.5%，接近 0% |
| 冷启动 | 10 次新进程启动至本地界面可交互（另测重启后的真正冷缓存场景），网络请求不计入阻塞路径 | 中位数 ≤2 秒，记录 P95 |
| 提醒延迟 | 正常唤醒、稳定时钟下 30 次计划提交，记录目标时刻到 OS API 调用时间 | P95 ≤1 秒；非 OS 显示保证 |
| 稳定性 | 连续运行 24 小时；多次打开/关闭窗口、模拟同步和休眠 | 无持续内存增长、无重复进程、无热循环 |

记录机器 CPU、RAM、Windows 版本/补丁、架构、.NET / SDK 版本、前台/托盘状态、样本规模。使用 Windows Performance Monitor/Process Explorer/ETW 等可验证指标；单独报告 OS 通知服务等系统进程成本，不把 APP 进程指标与整机占用混淆。另用 1,000+ 记录做规模压力测试。Win10 22H2 单独记录兼容结果，不声称已通过。

## 12. 安全、隐私与异常处理

- 私有数据仓库；Token 仅当前 Windows 用户凭据存储，权限最小，单独更新/撤销。数据本身明文 JSON（按用户需求），不是加密应用。Windows 凭据保护无法抵御已获得本机用户权限的恶意软件。
- 所有远端数据视为不可信输入：JSON 深度、大小、日期区间、集合长度、字符串长度和 ID 必须校验；避免巨大文件导致 OOM。路径由固定文件名构成，不根据远端文本访问本地任意路径。
- 描述渲染为纯文本，不执行 HTML/脚本；点击通知只解析内部受控激活参数。
- 删除是业务层永久移除；Git 历史、备份和其他离线设备可能仍保存旧内容。无回收站，不承诺安全擦除，不自动改写 Git 历史或 force-push。
- 错误采用结构化分类：本地持久化、认证、网络、限流、冲突、版本不兼容、通知不可用。日志脱敏；普通异常在 UI 中简明提示，并保留本地功能。
- 只允许 HTTPS GitHub API；不绕过证书检查。不要上传全量诊断日志、系统信息或个人任务正文。V1 不含遥测和分析服务。

## 13. 构建、发布与更新

### 13.1 WPF 项目配置建议

原型需验证以下配置组合及依赖，不是未经测试的完整可编译项目：

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net10.0-windows10.0.19041.0</TargetFramework>
    <UseWPF>true</UseWPF>
    <UseWindowsForms>true</UseWindowsForms>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <WindowsPackageType>None</WindowsPackageType>
    <WindowsAppSDKSelfContained>true</WindowsAppSDKSelfContained>
    <PublishTrimmed>false</PublishTrimmed>
    <PublishSingleFile>false</PublishSingleFile>
  </PropertyGroup>
  <!-- 通过 Directory.Packages.props 锁定经验证的 Microsoft.WindowsAppSDK 版本 -->
</Project>
```

WPF + WinForms 并用可能产生类型命名冲突，应明确 using alias。WindowsAppSDKSelfContained 与 .NET 自包含发布是两个独立选项，都需配置。WPF/XAML 不启用未验证的 trimming / NativeAOT；绿色版允许 DLL，无需强行单文件。SDK 可能还依赖 VC++ Redistributable 等原生组件，必须核对干净机器；若需 app-local 分发应按许可与微软部署指引处理，无法免安装则属于阶段 0 阻塞，不得悄悄改为要求用户安装完整 SDK。

### 13.2 构建命令（Windows 开发机）

安装 .NET 10 SDK、适用 Windows SDK 和支持该版本的 IDE（Visual Studio 或 VS Code + C# 工具）。构建、测试、发布命令示例：

```powershell
dotnet --info
dotnet restore Deadline.sln
dotnet build Deadline.sln -c Release --no-restore
dotnet test Deadline.sln -c Release --no-build
dotnet publish src/Deadline.Desktop/Deadline.Desktop.csproj `
  -c Release -r win-x64 --self-contained true `
  -p:WindowsAppSDKSelfContained=true `
  -p:PublishSingleFile=false -p:PublishTrimmed=false `
  -o artifacts/win-x64
Compress-Archive -Path artifacts/win-x64/* `
  -DestinationPath artifacts/Deadline-win-x64.zip -Force
Get-FileHash artifacts/Deadline-win-x64.zip -Algorithm SHA256
```

实际 CI 在 Windows runner 上执行，锁定 SDK/NuGet 依赖，PR 跑单元测试，版本 tag 触发构建 ZIP + SHA256 校验文件与发布说明。集成测试使用专用测试私有仓库，不连接真实个人仓库；测试 PAT 仅 GitHub Actions secrets 保存，测试提交和日志脱敏。可使用代码签名降低 SmartScreen 警告，但签名证书未确定，V1 不声称已签名。

### 13.3 发行与更新

发行物示意：`Deadline-v1.0.0-win-x64.zip`、`SHA256SUMS.txt`、发布说明。用户解压到稳定目录，首次运行配置 GitHub 仓库，启用测试通知；升级先退出再替换程序目录，`%LOCALAPPDATA%` 保持独立。移动目录需要重新检查通知和自启注册。

通过代码仓库 `GET /repos/{owner}/{repo}/releases/latest` 或 Releases 列表检查稳定版本，使用规范 SemVer 比较，忽略非稳定版本。启动后异步/手动检查均可，不阻塞打开应用。显示版本、变更摘要及 GitHub 官方发行页，用户确认后打开链接并手动下载/解压，不自动执行远程代码。若代码仓库为私有且当前凭据不可读，只提示手动查看发行页或另行配置只读凭据，不能扩大数据仓库 PAT 权限。下载链接限制为配置的合法 GitHub 发布来源。

## 14. 测试策略与验收矩阵

所有时间测试使用注入的 TimeProvider/测试时钟；所有网络单元测试用模拟响应，不依赖公网。系统通知、托盘、自启、休眠及干净环境部署需真实 Windows 集成测试。

| ID | 层级 | 用例及期望 | PRD |
|---|---|---|---|
| T01 | Domain | 默认 DDL 23:59、每周一 21:00；空名称/无提醒时间拒绝 | P01 |
| T02 | Domain | now == DDL 进入逾期；完成/恢复/删除状态正确 | P02/P12 |
| T03 | Domain | 2026-12-07 每双周 → 12-21 → 2027-01-04；跨 ISO 第 53 周仍按 14 日 | P05 |
| T04 | Domain | 每月 31 日、闰日每年、N 月/年、日期范围溢出 | P06 |
| T05 | Domain | 锚点未来 60 日首实例存在；滚动 30 日边界包含；重复生成 ID 一致 | P07 |
| T06 | Domain | 上次未完成/提前/延迟完成不改变后续；不同实例独立 | P05/P08 |
| T07 | Domain | 修改仅本次保留原始 ID；段分割/退役；不重写完成快照 | P09 |
| T08 | Domain | 暂停保留已生成实例，恢复不补暂停期间未生成历史 | P10 |
| T09 | Domain/Sync | 删除系列含历史，墓碑阻止旧 PC 重新生成 | P11 |
| T10 | Domain | 每日多个 times、每 N 周/天、offset 0/1/7、临近优先级、逾期基础时间 | P04/P12 |
| T11 | Domain | DST 不存在/重复时刻、东京→其他时区、DDL 绝对时刻不变 | P19 |
| T12 | Application | 休眠恢复、同一时间点多个事件合并、重复唤醒/时钟回拨不重复 | P15 |
| T13 | Application | 编辑/恢复只调度未来；新建过去 DDL 不补发过去；每日概览统计正确 | P01/P13 |
| T14 | Storage | 临时文件/原子替换故障注入、坏 JSON、备份恢复、断网重启保留待同步 | P16/P21 |
| T15 | Sync | 三方合并所有 B/L/R 分支；不同事件并发保留；等价生成去重 | P17 |
| T16 | Sync | 同记录修改、删改冲突、系列结构变更与完成冲突；用户选择正确 | P18 |
| T17 | Sync | 409 后重新读取、422 分类、PUT 结果未知、上传期间再次编辑 | P17/P18 |
| T18 | Sync | PAT 过期、403/429/Retry-After、5xx、超时、未知 schema、不完整 JSON | P21 |
| T19 | Sync | 新设备空库不覆盖远端，已知文件意外缺失阻断，换仓库不复用 base | P20/P21 |
| T20 | Sync | settings 部分成功不影响 events；大文件 object/raw + SHA 一致性 | P16/P21 |
| T21 | UI | 单列/多列、排序、主题、DPI、键盘操作；大量卡片虚拟化 | P03/P23 |
| T22 | Windows | ZIP 干净 Win11 环境，原生 Toast 点击（窗口开/隐藏/应用退出后冷激活）、移动目录 | P14/P22 |
| T23 | Windows | 自启默认关/开/关，单实例和命名管道，显式退出，通知被禁用 | P14/P23 |
| T24 | Windows | 真实休眠/唤醒/重新登录、离线状态、跨时区、通知中心行为 | P15/P19 |
| T25 | Release | 稳定版本检查、校验文件、手动更新后数据保留 | P24 |
| T26 | Performance | 按第 11 节基准测量；持续运行、窗口重复开关、无 Chromium | P25 |

手工双 PC 验收脚本：

1. PC A 创建系列、一次性任务，上传。PC B 首次连接并验证加载正确。
2. 两台 PC 断网，各新增不同事件；恢复网络顺序同步，最终两端都保留两份修改。
3. 两端对同一事件分别编辑，先同步 A 再同步 B，B 显示差异；分别测试保留本地与远端。
4. A 暂停/删除系列，B 离线继续生成并完成一次实例；联网后自动清理无效纯派生实例，涉及用户完成的冲突明确处理，确认后无复活。
5. 两台电脑都运行，在相同本地提醒时间各自发送通知；A 完成任务同步，B 下次同步后停止未来提醒。两台电脑不能保证实时一致，这是所选同步频率的预期限制。
6. 断网、休眠、退出重启及 Token 撤销分别测试；确保本地数据可用、没有静默丢失或重复上传。

## 15. 实施计划、风险与发布门槛

| 阶段 | 产出 | 门槛 |
|---|---|---|
| 0 — 技术 Spike | 最小 Fluent WPF、托盘、原生通知、自包含 ZIP、性能采样 | 干净 Win11 验证；Win10 22H2 记录结果；明确原生依赖与激活方案 |
| 1 — 本地核心 | Solution、领域模型、MVVM、卡片 CRUD、JSON 事务 | 无网完整使用；存储恢复测试 |
| 2 — 循环 | 确定性 ID、段、30 日窗口、暂停/删除/编辑范围 | 周/月/年边界、双 PC 同 ID 测试 |
| 3 — 提醒 | 时间规则、调度器、遗漏汇总、托盘和自启 | 时间模拟 + 实机通知、休眠与点击验证 |
| 4 — GitHub | 配置、凭据、同步、三方合并与冲突 UI | 离线、并发、冲突、删除、重启测试 |
| 5 — 发布 | 版本检查、CI、ZIP、文档、性能优化 | PRD 全量验收；已知限制与性能实测写入发行说明 |

| 风险 | 影响及控制措施 |
|---|---|
| WPF + Windows App SDK 常驻内存超目标 | 阶段 0 量化，不伪造 30 MB；释放 UI、减少 SDK/服务开销后记录真实结果 |
| 绿色版通知注册/原生依赖 | 最先验证 unpackaged/self-contained 的冷启动、路径变动、干净系统；如存在无法避免的安装依赖，需重新确认发布取舍 |
| Windows 10 22H2 已非普通支持环境 | 尽力兼容，不将 .NET SDK 目标版本等同官方支持；Win11 优先 |
| 远端覆盖与离线复活 | 三方基线、SHA、永久最小墓碑、冲突中心、系列一致性校验 |
| 循环规则复杂性 | 固定 anchor、确定性实例 ID、段与历史快照、变更预览和边界单测 |
| 休眠/时区/时钟回拨 | 日历运算与 UTC 分离、唤醒检查、投递日志、有限汇总 |
| GitHub 限流、容量、API 改变 | 条件请求、串行队列、有界重试、软容量警告、版本锁定与集成测试 |
| 系统勿扰/通知禁用 | 不承诺用户必定看见通知；应用内异常状态和测试入口 |
| 明文数据、Git 历史 | 私有仓库、凭据保护、删除不等于安全擦除，明确限制 |

发布阻断项：数据静默丢失、错误复活删除事件、重复生成同一循环实例、关键 DDL 运算错误、主流程崩溃、Win11 无法完成原生通知点击/绿色版部署、泄露 PAT。性能目标未达需先进行实测优化并记录差距，不能标记为已满足；若无法在既定架构中达成，则作为发布前需用户确认的取舍。

## 16. 官方技术参考（2026-12-05 核对）

这些链接用于开发时核对 SDK/API 与部署约束；具体版本和支持状态以实施时的官方文档为准。

1. Microsoft：WPF 官方 Fluent 主题、主题模式与系统主题色 — <https://learn.microsoft.com/en-us/dotnet/desktop/wpf/whats-new/net90>
2. Microsoft：WPF 各版本变化（含 .NET 10） — <https://learn.microsoft.com/en-us/dotnet/desktop/wpf/whats-new/>
3. Microsoft：.NET Windows 支持范围及前置依赖 — <https://learn.microsoft.com/en-us/dotnet/core/install/windows>
4. Microsoft：Windows Notifications API 选型（WPF / unpackaged 使用 AppNotificationManager） — <https://learn.microsoft.com/en-us/windows/apps/develop/notifications/>
5. Microsoft：AppNotificationManager.Register 与通知激活注册 — <https://learn.microsoft.com/en-us/windows/windows-app-sdk/api/winrt/microsoft.windows.appnotifications.appnotificationmanager.register?view=windows-app-sdk-1.8>
6. Microsoft：Windows App SDK 自包含部署 — <https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/self-contained-deploy/deploy-self-contained-apps>
7. Microsoft：Windows App SDK 部署概述 — <https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/deploy-overview>
8. GitHub：Repository Contents REST API（SHA、权限、内容大小与更新） — <https://docs.github.com/en/rest/repos/contents>
9. GitHub：REST API 限流 — <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
10. GitHub：REST API 最佳实践（条件请求、串行写入、退避） — <https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api>

## 附录：工程假设与当前未验证项

- 第 6 题采用 PRD 中对原答“7”的解释；原第 32 项按用户后续说明修正为固定起始日期的周期，而不是自然周单双周。
- 首次发行以 win-x64 为默认，产品名称、SDK 精确补丁版本、NuGet 版本、代码签名、发布仓库地址尚未指定；在创建项目时填写，不需要现在创建真实仓库或提交凭据。
- 性能数据均为目标，不是已运行测量结果；Windows 11/Windows 10 22H2 的兼容性、通知激活及无独立运行时安装的 ZIP 交付尚未实测。需先做阶段 0。
- 本文给出的 C# 接口、XML 和 PowerShell 是开发参考，尚未编译执行；JSON 示例为结构说明，示例循环实例 ID 非实际算法计算结果。
- 暂停保留已有事件、首个实例超窗口可显示、非暂停历史漏建补建、仅事件本机投递等细节按 PRD 工程默认值执行；语义变更应先更新 PRD 再更新本设计。
