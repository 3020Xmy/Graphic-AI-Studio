# Grafi

<p align="center">
  <img src="code/icons/logo2.jpg" alt="Grafi Logo" width="128" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/UI-PyQt6-green" alt="PyQt6" />
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey" alt="Platform" />
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status" />
</p>

Grafi 是一个本地 PyQt6 桌面图像创作工具，围绕 AI 图像生成、图像编辑、画廊管理、批量生成和模型配置提供完整工作流。项目支持 OpenAI-compatible 风格接口，可配置 API Key、模型、代理和用量查询，并内置 prompt 案例库，便于快速复用和批量创作。

## 界面预览

项目 Logo 使用 `code/icons/logo2.jpg`。如果需要在 GitHub 首页展示界面效果，可将脱敏后的应用截图放入根目录 `image/`，然后在本节补充截图引用，例如：

```md
![创作页面](image/create.png)
![编辑页面](image/editor.png)
```

> 注意：请不要提交包含 API Key、个人路径、私人图片、聊天记录或未脱敏账号信息的截图。

## 功能特性

- 创作：输入提示词并生成图像，支持会话历史、参考图和结果复用。
- 编辑：提供画布、尺寸、颜色、元素、图层和 AI 辅助编辑能力。
- 画廊：管理生成结果，支持预览、收藏、删除、清空和复用提示词。
- 批量：基于提示词和内置案例库批量生成多张变体图。
- 设置：配置供应商、API Key、默认模型、代理、模型测试和用量查询。
- 本地存储：运行数据默认写入 `database/` 和 `bufferData/`，便于与源码分离。

## 技术栈

- Python 3.9+
- PyQt6
- httpx
- socksio
- SQLite
- PyInstaller（可选，用于打包）

## 目录结构

```text
Grafi/
  code/
    Grafi_app/
      main.py              # 应用启动入口
      app_shell.py         # 主窗口与页面装配
      ui.py                # 兼容导出入口
      pages/               # 创作、编辑、画廊、批量、设置页面
      widgets/             # 跨页面复用控件
      common/              # 公共资源、样式和工具
      services.py          # 应用服务
      storage.py           # SQLite 存储
    icons/                 # 图标资源
    prompt/                # 内置 prompt 案例库
    pyproject.toml
  doc/                     # 项目文档
  Grafi.spec               # PyInstaller 打包配置
```

## 环境准备

建议使用虚拟环境运行：

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

安装项目依赖：

```bash
pip install -e code
```

## 启动应用

从项目根目录直接启动：

```bash
python code/Grafi_app/main.py
```

或安装后使用模块方式启动：

```bash
python -m Grafi_app
```

如果已安装命令行入口，也可以运行：

```bash
Grafi
```

## 配置说明

首次启动时，应用会自动创建本地运行数据目录：

- `database/app.db`：本地设置、会话、画廊记录等数据。
- `bufferData/images/`：生成图片缓存。
- `bufferData/thumbnails/`：缩略图缓存。
- `database/exports/`：导出文件。

可以通过环境变量自定义数据目录：

```bash
APP_DATA_DIR=your/data/path
```

项目提供 `code/.env.example` 作为配置示例。真实 API Key、代理账号和本地私有配置不应提交到 GitHub。

## 打包

项目根目录提供 `Grafi.spec`，可使用 PyInstaller 打包：

```bash
pip install pyinstaller
pyinstaller Grafi.spec
```

打包配置会包含 `code/icons` 和 `code/prompt` 资源目录。

## 开发检查

提交代码前建议执行静态编译检查：

```bash
python -m compileall code/Grafi_app
```

如果只修改了少量文件，也可以单独检查：

```bash
python -m py_compile code/Grafi_app/main.py
```

## 发布注意事项

发布到 GitHub 前请确认以下内容没有被提交：

- `database/`
- `bufferData/`
- `.env`
- `.idea/`
- `.vscode/`
- `.claude/`
- `.agents/`
- `__pycache__/`
- 真实 API Key、Token、代理密码和私人截图

`.gitignore` 已默认排除运行数据、缓存、IDE 配置和本地 agent 状态。根目录 `image/` 可用于存放公开的 README 截图，但提交前需要确认截图已脱敏。
