# Octans Portable

Windows 无线外设电量显示工具的便携分支，可在任务栏或托盘查看鼠标、键盘、耳机等设备的电量。

**当前版本：v3.0.6 · 基于原版 v2.1.27**

[下载发布版](https://github.com/MiSe-DL/Octans-Portable/releases) · [反馈问题](https://github.com/MiSe-DL/Octans-Portable/issues) · [原版项目](https://github.com/s0ng1v/Octans) · [English](README_EN.md)

## 与原版的主要区别

| 项目 | 本分支的调整 |
|---|---|
| 便携运行 | 解压即用；配置文件保存在程序目录。 |
| 软件更新 | 移除软件内的更新检查与下载安装，升级时手动替换文件。 |
| 任务栏外观 | 可单独设置任务栏电量图标的主题，支持多设备图标合并及间距调整。 |
| 电量数字 | 增加脉冲星、类星体托盘图标内电量数字的独立开关。 |
| 休眠显示 | 任务栏和托盘均可隐藏休眠设备；全部已固定设备休眠后，在当前显示位置保留 Octans 软件图标。唤醒后恢复设备图标。 |
| 休眠等待 | 每台设备可设置 20～1800 秒，默认 120 秒；在后续轮询中判定，实际显示可能晚于设定值。 |
| 雷柏鼠标启动 | 被动上报鼠标可先显示面板占位卡，收到第一份有效电量后再显示任务栏／托盘设备图标。 |
| 菜单与文字 | 四种样式名称汉化；设备菜单增加“全局设置”；退出项对齐并增加退出图标。 |
| 关于页面 | 项目主页指向本仓库，分别标注原作者和修改者。 |

设备协议支持以原版 v2.1.27 为基础。支持范围见[设备清单](docs/当前已支持外设清单.md)，不同接收器批次的兼容情况可能不同。

## 使用

1. 在 Releases 下载 `Octans-Portable-v3.0.6.zip`，解压后运行 `Octans.exe`。
2. 在设备卡片中固定需要显示的设备；右键打开设备设置或全局设置，选择任务栏、托盘或同时显示。
3. 需要休眠时隐藏图标，在全局设置开启“休眠时隐藏设备图标”。

配置文件：程序目录下的 `config.ini`；自定义设备规则为同目录的 `devices.ini`（如有）。

升级：退出软件后替换程序文件，保留上述配置文件。设备诊断可运行 `Octans-Diagnostics.cmd`。

## 从源码构建

需要 Windows 10/11 和 LLVM-MinGW UCRT：

```powershell
winget install MartinStorsjo.LLVM-MinGW.UCRT
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

程序输出到 `build/`。生成便携目录：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\package_portable.ps1 -SkipBuild -SkipDesktopSync
```

源码位于 `src/`，测试位于 `tests/`，构建与打包脚本位于 `scripts/`。

生成 GitHub 用的源码包、便携包和发布说明：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\package_github.ps1
```

## 作者与许可

本项目是独立修改分支，非原作者发布版本。

- 原作者：[s0ng1v](https://github.com/s0ng1v)。
- 修改者：[MiSe-DL](https://github.com/MiSe-DL)。
- 源码许可：[GPL-3.0-only](LICENSE)。名称和图标另见原项目的[品牌声明](TRADEMARK.md)。
