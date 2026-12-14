# AI Skill 工程中枢（SEH）

[下载 Skill 4.0.0](https://github.com/loongwang15-dot/seh-engineering/releases/download/seh-skill-v4.0.0/ai-skill-engineering-hub-v4.0.0.zip) · [新装、升级与回滚](docs/deployment/local_installation.md) · [版本记录](CHANGELOG.md)

用它创建、精简、审计或迁移 Skill。4.0.0 把常用入口缩短到约 1.8 KB。小修改只检查受影响的部分。跨包改动与部署仍保留旧版、验证结果和恢复路径。日常创作不启动工程流程。

| 内容 | 当前版本 | 入口与状态 |
| --- | --- | --- |
| SEH Skill | 4.0.0 | [入口](packages/ai-skill-engineering-hub/SKILL.md) · [部署包与清单](releases/seh-skill/v4.0.0/) · [验证范围](reports/seh/v4.0.0/README.md) |
| Python 软件 | 1.0.0 | [pyproject.toml](pyproject.toml) · 基础库与固定目录检查器原型 |

两条版本线分别维护。使用 Skill 无需安装 Python 软件原型。

## 首次使用

解压上方 ZIP，在含 `install.py` 的目录打开终端。用 Python 3.10+ 运行以下命令，第二条中的路径应指向已有项目。

```sh
python install.py
python install.py --project "目标项目路径"
```

检查输出应为 `4.0.0 files 14 mismatches []`。用户级安装改用 `python install.py --user`。已有同名目录时请先阅读[升级指南](docs/deployment/local_installation.md)。新开目标项目会话，输入 `$ai-skill-engineering-hub 只读审计指定的 Skill，指出重复触发和应保留的检查脚本。`

## 维护与历史

- [开发与检查](docs/development.md) · [已知问题](docs/known-issues.md) · [文档索引](docs/README.md) · [目录规则](docs/repository-layout.md)
- [3.0.1 原版](releases/seh-skill/v3.0.1/) · [3.0.1 修复验证](reports/seh/v3.0.1/README.md) · [3.0.0 审核](reports/seh/v3.0.0/README.md) · [更早归档](archives/README.md)

## 仓库结构

```text
packages/       SEH Skill 源包和 seh-* Python 模块
docs/           使用、开发、目录规则及旧软件规范
tools/          可恢复本地安装/回滚工具，PowerShell 7
tests/          软件与安装恢复测试
templates/      旧固定目录模板，保留兼容用途
registry/       软件原型的注册表数据
reports/        验收、审核和文件保留记录
releases/       各版 Skill 下载包与校验清单
archives/       可恢复的历史源与既有归档
.github/        基础自动检查
```

本地 `delivery/`、安装器、独立仓库和其他设计项目已忽略，原文件保留在原处。公开仓库只纳入 SEH 相关内容，目录迁移与保留记录见[整理说明](docs/repository-layout.md)。

## 当前验证边界

本地已通过 39 项 Skill 辅助测试和 18 项软件与安装恢复测试。已验证便携包安装与 Codex 发现。完整跨平台模型行为与生产质量仍标记为 `unverified`。
