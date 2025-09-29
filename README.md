### CursorPython 小工具合集

一个用于快速编写与管理个人 Python 小工具的项目脚手架（包含 CLI、格式化、lint、测试配置）。

## 快速开始（Windows PowerShell）

1) 创建并使用虚拟环境

```powershell
py -3 -m venv .venv
 .\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -e .
pip install black ruff pytest
```

2) 运行示例 CLI

```powershell
cpt hello --name 世界
```

3) 常用命令

- 格式化：`black .`
- Lint：`ruff check .`
- 测试：`pytest -q`

## 目录结构

```
src/
  cursor_python/
    __init__.py
    cli.py         # Typer 构建的 CLI 入口
tests/
  test_smoke.py
```

## 开发说明

- 本模板使用 Typer 构建命令行工具（基于 Click），打包与入口在 `pyproject.toml` 的 `[project.scripts]` 配置。
- 安装为可编辑模式（`pip install -e .`）后，命令 `cpt` 会自动可用。

## 打包为 EXE（Windows）

要求：已在当前 Conda/虚拟环境中安装 PySide2。

PowerShell 执行：

```powershell
# 在项目根目录执行
scripts\build_color_picker.ps1
# 生成的文件：dist\ColorPathPicker.exe
```



