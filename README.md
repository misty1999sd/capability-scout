# Capability Scout

Capability Scout is an agent skill for finding the smallest, safest external capability that fits the current workspace problem.

它会先理解本地项目，再从以下类型中选择最合适的一类：

- Agent skill
- 插件或 MCP server
- 库或依赖
- 模板或完整开源项目

目标不是收集链接，而是根据当前技术栈、真实需求、兼容性、证据强度、适配成本、许可证和安全面，选出可以作为能力增强、行动标尺或参考实现的候选。

## Core behavior

1. 先检查当前 workspace，不假设项目具备不存在的基础。
2. 先判断最可能的能力类型，不默认搜索所有类型。
3. 优先核验明显匹配的官方上游，泛 GitHub 搜索作为后备。
4. 问题匹配和本地兼容性优先于 stars 或安装量。
5. 不为了凑满三个选项保留弱候选。
6. 把完整项目作为隔离参考，不默认复制其整套架构。
7. 在安装、执行、注册插件或合并项目之前设置明确审批闸门。

## Action modes

| Mode | Behavior |
| --- | --- |
| `recommend` | 只研究和推荐，不修改环境 |
| `archive` | 保存精确上游快照和本地评估 |
| `install-skill` | 经确认后安装到活动 skill 目录 |
| `install-plugin` | 经确认并审计 hooks、网络和权限后安装 |
| `reference-project` | 隔离 clone 或下载完整项目作为参考 |
| `adopt-project` | 在依赖、许可证、集成和回滚审查后正式采用 |

## Safety gate

任何会改变活动环境的动作都必须先展示：

- 精确来源和 revision；
- 写入文件和目标目录；
- hooks、MCP、网络、依赖和 post-install 行为；
- 许可证和归属要求；
- 备份与回滚方式；
- 最小验证命令。

未经明确授权，不安装依赖、不启动服务、不执行第三方代码，也不把完整项目合并进当前 workspace。

## Installation

### Codex

PowerShell:

```powershell
$target = Join-Path $env:USERPROFILE ".codex\skills\capability-scout"
git clone https://github.com/misty1999sd/capability-scout.git $target
```

Bash:

```bash
git clone https://github.com/misty1999sd/capability-scout.git \
  ~/.codex/skills/capability-scout
```

安装后，在下一轮对话或新任务中即可识别 `capability-scout`。

### Update

```bash
git -C ~/.codex/skills/capability-scout pull --ff-only
```

Windows PowerShell:

```powershell
git -C "$env:USERPROFILE\.codex\skills\capability-scout" pull --ff-only
```

## Usage examples

```text
使用 capability-scout，为当前项目寻找最合适的视觉回归测试能力。
先分析本地代码，只做推荐，不安装。
```

```text
使用 capability-scout，判断这个需求应该采用 skill、MCP、库还是完整开源项目。
比较许可证、适配成本和安全面。
```

```text
使用 capability-scout，为这个运行错误寻找已验证的开源解决路径。
安装前先展示写入路径、脚本风险和回滚方式。
```

## Search surfaces

Skill 本身不绑定单一搜索服务，可根据环境使用：

```text
gh skill search "<task>"
npx skills find "<task>"
gh search repos "<capability> <framework/runtime>" --archived=false --sort stars --order desc
```

搜索结果仍需检查源文件、许可证、版本、维护状态、示例、测试、安装脚本和权限面。

## Validation

Capability Scout 经过三轮真实项目、独立线程、只读测试：

1. 电商图片资产能力选型：正确识别项目没有应用基础，推荐聚焦图片库而不是 MCP 或完整桌面项目。
2. WorkBuddy 视觉回归选型：根据现有 Chromium CDP 接入推荐 `@playwright/test`。
3. PowerShell 静态检查选型：直接核验官方 `PSScriptAnalyzer`，没有扩展到无关能力类型。

测试过程中发现并修复了候选凑数、无依据精确评分、提前设计安装方案、泛搜索优先和反复追踪工作区状态等问题。

完整记录见 [TEST_REPORT_2026-07-22.md](TEST_REPORT_2026-07-22.md)。

## Files

- `SKILL.md`: 可安装的 Agent skill
- `TEST_REPORT_2026-07-22.md`: 真实项目测试与改进记录
- `LICENSE`: MIT License

## License

MIT
