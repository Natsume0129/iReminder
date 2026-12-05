# iReminder

Windows 桌面 DDL 提醒工具，采用 C#、.NET 10、WPF，支持本地 JSON 存储和 GitHub 私有仓库同步。

当前阶段：仓库初始化，尚未实现应用程序。

## 文档

- [产品需求文档](docs/PRD.md)
- [技术设计文档](docs/TECHNICAL_DESIGN.md)
- [开发状态](docs/developstatus.md)

文档中的 Deadline 是早期产品代号；正式项目名称为 iReminder。文档内的项目结构与示例仍属于设计方案。

## 仓库分工

- `D:\iReminder`：代码与文档，对应 https://github.com/Natsume0129/iReminder。
- `D:\iReminderData`：个人同步数据，对应私有仓库 https://github.com/Natsume0129/iReminderData。
- 两个目录是独立 Git 仓库，均使用 `main` 分支。

代码仓库不保存个人事件、凭据、设备配置、同步状态、日志或备份。Token 使用 Windows Credential Manager 保存，即使数据仓库私有也不能提交。

数据仓库仅保存跨设备同步的业务 JSON；应用运行时的本机状态文件与数据仓库工作副本是不同用途，具体见技术设计第 4 节。

## 后续开发

按技术设计第 15 节，从阶段 0 的 WPF、托盘、原生通知及绿色版部署验证开始，再创建解决方案并锁定经过验证的依赖版本。
