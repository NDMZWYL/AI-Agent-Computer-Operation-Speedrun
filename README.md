# AI-Agent-Computer-Operation-Speedrun #Computer Speedrun
一个面向桌面 / 浏览器 Agent 的「电脑操作提速层」技能包：在真正动手点界面前，先用最便宜的通道完成任务，并尽量把工具回合数和观察成本压到最低。
核心思路：

- **先选路**：能用 PowerShell / API / 专用 Skill / 只读网页解决的，不打开 GUI。
- **再批处理**：必须走 GUI 时，一个 cell 完成一批动作，只在末尾观察一次。
- **零 GUI 验证**：优先用文件、日志、进程、窗口标题证明操作生效，不反复截图。
- **量化与固化**：用 `perf.ps1` 记录 turns / wall，跑通两次的流程沉淀成 playbook。

> 设计目标是把日常电脑操作耗时降低 50% 以上；当前仓库提供可重复的微基准脚本，真实 GUI 任务的 AB 对照表仍保留为空，等待按 `references/benchmark.md` 实测填写。

## 环境要求

- Windows 10 / 11
- PowerShell 5.1+ 或 PowerShell 7+
- 支持 `computer-operator` / `browser-operator` 工具接口的桌面 Agent（本技能中的 `gcu` / `omni_device_use` 示例基于该接口；其他 Agent 可把规则、脚本与 playbook 作为通用方法论参考）
- 脚本自检只依赖 PowerShell，不依赖第三方模块

## 安装

把本目录放到你的 Agent 技能目录中即可，例如：

```text
~/.agents/skills/computer-speedrun/
```

确保根目录包含 `SKILL.md`。如果宿主环境支持多份技能目录，复制整个 `computer-speedrun/` 目录即可，不需要额外安装步骤。

## 快速开始

运行自检（建议 PowerShell 7 与 Windows PowerShell 5.1 各跑一次）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\selftest.ps1
```

运行可重复的本机往返微基准：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\bench-smoke.ps1 -Files 25 -Rounds 2
```

记录一次任务耗时：

```powershell
powershell -File scripts\perf.ps1 start "T1-批量重命名" -Mode baseline
powershell -File scripts\perf.ps1 end -Turns 12 -Note "备注"
powershell -File scripts\perf.ps1 report
```

`perf.ps1` 的日志默认写到 `%LOCALAPPDATA%\computer-speedrun\perf`，也可以用 `-LogDir` 或环境变量 `COMPUTER_SPEEDRUN_PERF_DIR` 覆盖，不会污染技能包目录。

## 目录结构

```text
computer-speedrun/
├── SKILL.md                              # 主入口：规则、选路、错误恢复、快速自检
├── CHANGELOG.md                          # 版本与审计记录
├── references/
│   ├── fast-paths.md                     # 非 GUI 快径清单
│   ├── gcu-speed-cookbook.md             # 桌面批处理样板
│   ├── browser-speed-cookbook.md         # 浏览器批读/批操样板
│   ├── benchmark.md                      # 基准方法、微基准结果与 AB 表
│   ├── open-source-landscape.md          # GitHub 高质量开源项目调研
│   └── playbooks/
│       ├── _template.md                  # 新 playbook 模板
│       ├── windows-admin-uninstall.md    # Windows 管理员卸载 / 残留清理
│       ├── online-exam-batch-fill.md     # 在线整卷批量填答（含安全门槛）
│       └── edge-print-to-pdf-no-printer.md # 无打印机 Edge 另存为 PDF
└── scripts/
    ├── perf.ps1                          # turns / wall 计时与配对报告
    ├── bench-smoke.ps1                   # 子进程往返微基准
    └── selftest.ps1                      # 包完整性、行为、引用与隐私自检
```

## 安全与边界

- **不可逆动作不合批冒险**：覆盖保存、删除、移动正式文件、批量提交、发送消息、付款等动作先预览 / 备份 / 留断点（R0）。
- **不静默提权**：Windows UAC 需要用户在安全桌面手动确认；本技能不提供、不推荐绕过 UAC 的方法。
- **考试 playbook 的使用边界**：`references/playbooks/online-exam-batch-fill.md` 仅用于用户已获授权的练习 / 学习场景，要求先做数量校验、置信匹配、只读 dry-run 与全量核对；**默认不自动交卷或提交**。请自行遵守所在平台与学校的规则。
- **隐私**：仓库内不包含任何个人姓名、学号、账号、Cookie、设备名或本机用户目录绝对路径；`selftest.ps1` 会在运行时读取当前 `$env:USERNAME` / `$env:COMPUTERNAME` 做泄露检查。

## 自检覆盖

`scripts/selftest.ps1` 当前包含 45 项断言：

- 必带文件、`SKILL.md` frontmatter、体积阈值（<= 14,000 B）、R0–R10 规则、死引用检查
- 每个 playbook 都能从 `SKILL.md` 索引到，文档提到的 `references/*.md` / `scripts/*.ps1` 真实存在
- 文档 / 脚本不含当前用户名、设备名或未脱敏的 `C:\Users\<name>` 路径
- 本机存在多份部署时比较 SHA256 一致性
- `perf.ps1` 端到端（start / status / 错误分支 / end / report / reset）与运行时文件隔离
- `bench-smoke.ps1` 快速冒烟、CIM 磁盘查询、UTF-8 无 BOM 读写、`Get-Content -Tail` + `Select-String`

## 已知限制

- 真实 GUI 任务的 5 项 baseline / fast AB 表仍为空；仓库中的 95.0% wall cut 是**本机子进程往返微基准**，不含模型推理与截图时间。
- 目前只在 Windows 上实测；Linux / macOS 未实机验证。
- 技能正文为中文，面向前述工具接口；示例中的 AX index、窗口 id、坐标均为示意值，必须用当前观察到的真实值替换。

## License

暂未附带开源许可证文件；发布前请按需要选择并添加 `LICENSE`（例如 MIT 或 Apache-2.0）。
