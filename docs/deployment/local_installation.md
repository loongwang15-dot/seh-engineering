# AI Skill 工程中枢 4.0.0 安装与回退

## 首次安装

1. 下载[便携包](https://github.com/loongwang15-dot/seh-engineering/releases/download/seh-skill-v4.0.0/ai-skill-engineering-hub-v4.0.0.zip)，用 PowerShell 的 `Get-FileHash ./ai-skill-engineering-hub-v4.0.0.zip -Algorithm SHA256` 或系统 SHA-256 工具核对[校验值](../../releases/seh-skill/v4.0.0/SHA256SUMS.txt)。解压到技能搜索路径之外。
2. 进入含 `install.py` 的目录。使用 Python 3.10+，只需标准库。在 Windows 可用 `py -3` 或 `python3.12`，在 macOS 和 Linux 可用 `python3`。先执行 `python install.py`，预期看到 `OK ai-skill-engineering-hub 4.0.0 files 14 mismatches []`。
3. 二选一。`python install.py --project "已有项目路径"` 安装到该项目的 `.agents/skills/ai-skill-engineering-hub/`。`python install.py --user` 安装到用户主目录的 `.agents/skills/ai-skill-engineering-hub/`。安装器拒绝覆盖已有目录，用户级安装还会检查 `.codex/skills/` 中的同名副本。
4. 新开目标项目的 Codex 会话，确认只发现一个对应入口，核对来源路径和 VERSION。可输入 `$ai-skill-engineering-hub 只读审计当前技能并列出引用缺失项` 检查响应是否符合请求。

若已克隆仓库，可直接复制 `packages/ai-skill-engineering-hub/` 整个目录至项目的 `.agents/skills/` 下。便携安装器仅在发布 ZIP 内。其他宿主要先确认技能发现机制和工具可用性。

## 从 3.0.1 升级或回退

先核对当前生效的目录和是否有本地修改。将整个旧目录备份到搜索路径之外，核对文件与哈希后移出旧目录。安装新版到原层级。如果一直使用用户主目录中的 `.codex/skills/`，可直接将新版的 14 文件子目录复制回原位置，避免再装一份用户级副本。

回退时保留安装后改动，移出新版，原位恢复备份，重开会话核对路径与版本。没有本地自定义时也可使用[原始 3.0.1 包](../../releases/seh-skill/v3.0.1/)。需要保留中断恢复记录时请改用下面的仓库工具。

## 使用仓库工具可恢复更新

入口是仓库 `tools/install-seh.ps1`、`tools/rollback-seh.ps1` 和共享模块，需 PowerShell 7。它们不属于 14 文件 Skill 包；网页版无需运行它们。旧 `delivery/seh-v3.0.0/` 机器专用附件仅保留为历史证据。

先核对源包、授权与目标旧版。目标和备份路径由调用者明确指定；目录权限不足时使用宿主正常审批。备份与恢复记录必须是新的位置，且位于源与安装目录之外。

```powershell
# 用真实、已授权路径替换参数，不直接执行占位路径。
pwsh -File tools/install-seh.ps1 -Source <canonical-dir> -Target <installed-dir> -Backup <new-backup-dir> -Record <new-plan.json>
pwsh -File tools/rollback-seh.ps1 -Record <plan.json> -Target <the-same-installed-dir> -Backup <the-same-backup-dir>
```

安装先核对路径及现有文件、验证备份，在第一份目标文件替换前原子写入并刷新恢复计划。每次写入先更新计划，再复制到同目录临时文件，核对哈希后替换；部分复制不能截断现有安装文件。错误会标为 INTERRUPTED；使用同一记录启动恢复，不依赖安装走完。

回滚在任何恢复或移除前核对所有相关路径、备份与目标哈希。出现安装后的新内容、删除或备份修改时停止并保留现场；无关文件不移除。恢复同样先暂存再替换，回滚自身中断后可再次运行；已恢复文件不会误删。无法确认归属的临时内容保留并提示。

CopyIntegrity=PASS 只证明文件复制；宿主发现、触发、路由和执行另行验证。机器安装计划及绝对路径保留本地，不提交公开仓库。本次结果见[4.0.0 验证](../../reports/seh/v4.0.0/README.md)，工具设计见[修复报告](../../reports/seh/v3.0.1/README.md)。
