# AI Skill 工程中枢 4.0.0

[下载 ZIP](ai-skill-engineering-hub-v4.0.0.zip) · [SHA-256](SHA256SUMS.txt) · [文件清单](package-manifest.json) · [安装与回退](../../../docs/deployment/local_installation.md) · [验证报告](../../../reports/seh/v4.0.0/README.md)

压缩包内的 `ai-skill-engineering-hub/` 含 14 个运行文件。包根目录另有 `install.py`、`deployment-manifest.json` 及 `部署说明.md`。只安装技能子目录，不要把 ZIP 的全部内容放到技能搜索路径。

解压后使用 Python 3.10+ 运行 `python install.py`。核对 14 个文件无差异后，首次安装到已有项目用 `python install.py --project "项目路径"`，用户级安装用 `python install.py --user`。安装器会保留已有目录并退出。

[上一版 3.0.1](../v3.0.1/) 的归档格式只含技能源文件。需要恢复旧版时使用对应说明。Python 软件原型继续使用 1.0.0。
