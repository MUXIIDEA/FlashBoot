<p align="center">
  <img src="docs/assets/banner.svg" alt="FlashBoot — Qt 6 USB 启动盘制作工具" width="100%">
</p>

<h1 align="center">FlashBoot</h1>

<p align="center">
  <strong>一款基于 Qt 6 的轻量级 USB 启动盘制作工具，帮助你快速创建可引导的 Windows / Linux 安装介质，支持 UEFI / BIOS 双模式启动。</strong>
</p>

<p align="center">
  <img alt="Qt 6" src="https://img.shields.io/badge/Qt-6-41CD52?logo=qt&logoColor=white">
  <img alt="C++17" src="https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white">
  <img alt="CMake" src="https://img.shields.io/badge/CMake-3.20%2B-064F8C?logo=cmake&logoColor=white">
  <img alt="Platform Windows" src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?logo=windows&logoColor=white">
  <a href="https://github.com/MUXIIDEA/FlashBoot/releases"><img alt="Release" src="https://img.shields.io/github/v/release/MUXIIDEA/FlashBoot?include_prereleases&label=Release"></a>
  <a href="https://github.com/MUXIIDEA/FlashBoot/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/MUXIIDEA/FlashBoot?style=flat"></a>
</p>

> [!WARNING]
> **制作启动盘会格式化 / 写入目标 U 盘，盘上原有数据将被清除。** 操作前请备份重要文件，并反复确认选中的是目标设备而非系统盘或其他数据盘。
>
> 当前为早期版本（Releases 中为 Pre-release），部分功能尚在完善中（见下方状态标注），请谨慎用于重要场景。

---

## ✨ 功能特性

| 功能 | 状态 |
| --- | --- |
| ISO 镜像解析（支持 Windows、Linux 等多种镜像） | ✅ |
| GPT / MBR 分区方案 | ✅ |
| UEFI + BIOS 双模式支持 | ✅ |
| 实时进度显示 | ✅ |
| 详细日志记录 | ✅ |
| 深色 / 浅色主题切换 | ✅ |
| USB 设备自动检测与管理 | 🚧 完善中 |
| 危险操作二次确认 | 🚧 完善中 |

## 🖥️ 系统要求

- Windows 10 / 11（64 位）
- Qt 6.5+（推荐 6.11.1）
- CMake 3.20+
- MinGW-w64 11+ 或 MSVC 2019+

## 🚀 快速开始

可前往 [Releases](https://github.com/MUXIIDEA/FlashBoot/releases) 查看已发布的版本（当前为 Pre-release），或按下方步骤从源码构建。

### 方法一：使用 Qt Creator（推荐）

1. 启动 Qt Creator，点击「文件」→「打开文件或项目」，选择 `FlashBoot/CMakeLists.txt`
2. 在构建套件选择界面选择已安装的 Qt 版本（如 Qt 6.11.1 MinGW 64-bit），点击「配置项目」
3. 点击左下角「构建」按钮，或按 `Ctrl+B`
4. 构建成功后点击「运行」按钮

### 方法二：使用命令行

以下以 PowerShell 为例，Qt 路径请按本机安装位置调整：

```powershell
# 1. 设置环境变量
$env:Qt6_DIR = "F:\QTt\6.11.1\mingw_64"
$env:Path += ";F:\QTt\6.11.1\mingw_64\bin"
$env:Path += ";C:\Program Files\CMake\bin"   # CMake 未加入 PATH 时

# 2. 创建构建目录（源码在仓库的 FlashBoot/ 子目录下）
cd FlashBoot
mkdir -p build
cd build

# 3. 配置项目（二选一）
# MinGW（推荐）
cmake .. -G "MinGW Makefiles" -DCMAKE_PREFIX_PATH="F:/QTt/6.11.1/mingw_64/lib/cmake"
# MSVC
cmake .. -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH="F:/QTt/6.11.1/msvc2019_64/lib/cmake"

# 4. 编译
cmake --build . --config Release -j4        # MinGW
cmake --build . --config Release            # MSVC

# 5. 部署依赖
F:\QTt\6.11.1\mingw_64\bin\windeployqt.exe FlashBoot.exe          # MinGW
F:\QTt\6.11.1\msvc2019_64\bin\windeployqt.exe Release\FlashBoot.exe  # MSVC

# 6. 运行
.\FlashBoot.exe           # MinGW
.\Release\FlashBoot.exe   # MSVC
```

## 📁 项目结构

```
FlashBoot/                  # 仓库根目录
├── README.md
├── 前端设计.md              # 前端设计文档
├── 功能实现.md              # 功能实现文档
└── FlashBoot/              # 源码工程
    ├── CMakeLists.txt      # CMake 配置
    ├── cmake/              # CMake 模块（如 QtDeploy.cmake）
    ├── resources/          # 资源：icons / styles / translations
    └── src/
        ├── core/           # 业务逻辑层（含 models/ 数据模型）
        ├── hal/            # 硬件抽象层（Windows API 磁盘操作封装）
        ├── ui/             # UI 层（含 widgets/ 自定义控件）
        ├── utils/          # 工具类（日志、主题、哈希等）
        └── main.cpp        # 程序入口
```

| 目录 | 说明 |
| --- | --- |
| `src/core/` | USB 设备管理、ISO 解析、格式化逻辑 |
| `src/hal/` | Windows API 封装（磁盘操作） |
| `src/ui/` | 主窗口、面板、对话框等 UI 组件 |
| `src/utils/` | 日志、主题、哈希计算等工具类 |
| `resources/icons/` | 应用程序图标资源 |
| `resources/styles/` | 浅色 / 深色主题样式表 |

## ❓ 常见问题

### Q1：CMake 找不到 Qt

报错 `Could not find a package configuration file provided by "Qt6"` 时，确保 `CMAKE_PREFIX_PATH` 指向正确的 Qt 安装目录，例如：

```powershell
cmake .. -G "MinGW Makefiles" -DCMAKE_PREFIX_PATH="F:/QTt/6.11.1/mingw_64/lib/cmake"
```

### Q2：程序启动后立即退出

多为缺少 Qt 运行时库，使用 `windeployqt` 部署依赖：

```powershell
windeployqt.exe FlashBoot.exe
```

### Q3：编译时提示缺少某些头文件

可能缺少 Qt 模块，在 Qt 安装器中确认已安装：

- Qt 6.11.1 → MinGW 64-bit
- Qt 6.11.1 → Qt Network
- Qt 6.11.1 → Qt SVG

## 📄 许可证

MIT License（仓库暂未附带 `LICENSE` 文件，待补充）

## 👤 作者

TheBUGMUXI
