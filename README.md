# PSCRCPY

QtScrcpy 增强版，面向「投屏打游戏」：Raw 高精度鼠标、键位脚本自动加载、输入故障自愈、防视角突跳、视角失控现场记录。

当前版本：**v4.2.8**

## 下载

| 平台 | 文件 |
|---|---|
| Windows 10/11 | [PSCRCPY-v4.2.8.zip](https://github.com/olkiqo/PSCRCPY/releases/download/v4.2.8/PSCRCPY-v4.2.8.zip) |
| macOS Apple Silicon (M1~M4) | [PSCRCPY-macos-arm64.zip](https://github.com/olkiqo/PSCRCPY/releases/download/v4.2.8/PSCRCPY-macos-arm64.zip) |
| macOS Intel | [PSCRCPY-macos-x64.zip](https://github.com/olkiqo/PSCRCPY/releases/download/v4.2.8/PSCRCPY-macos-x64.zip) |

全部在 [Releases](https://github.com/olkiqo/PSCRCPY/releases) 页面。

## 使用

### Windows
1. 解压，运行 `PSCRCPY.exe`
2. USB 连接手机并开启 USB 调试
3. 点「启动服务」
4. 按 `~` 进入/退出键位模式
5. 「启动配置」勾选「Raw鼠标」，用 `Raw×` 调灵敏度（实时生效）
6. 输入卡住时点「修复输入」，不用重启手机

### macOS
```bash
xattr -dr com.apple.quarantine /Applications/PSCRCPY.app
```
然后右键 → 打开（首次需要允许）。灵敏度用 keymap 里的 `speedRatio` 或启动面板的 `Raw×`。

### 确认芯片架构
```bash
uname -m          # arm64 用 arm64 包，x86_64 用 x64 包
file /Applications/PSCRCPY.app/Contents/MacOS/PSCRCPY
```

## 视角失控怎么查

程序常驻记录鼠标到触摸的注入过程，日志自动轮转（4 MB 上限，保留一份备份）。

- 出问题时按 `F12`：把最近约 400 笔事件转储到日志（`DUMP` 区块）
- 日志位置
  - Windows: `%APPDATA%\PSCRCPY\PSCRCPY\view.log`
  - macOS: `~/Library/Application Support/PSCRCPY/PSCRCPY/view.log`

每条事件记录：原始位移、归一化坐标、帧间隔、锚点位置、触摸 id、重锚点次数。

## 目录

- Windows: `%APPDATA%\PSCRCPY\PSCRCPY\`
- macOS: `~/Library/Application Support/PSCRCPY/PSCRCPY/`

## 键位编辑器

独立网页版键位编辑器，不需要联网：

- Windows：解压后 `键位编辑器\PSCRCPY-Keymap-Editor.exe`
- macOS：见 Release 里的 `PSCRCPY-Keymap-Editor-macOS.zip`，解压后双击 `启动键位编辑器.command`

## macOS 构建

GitHub Actions 在真实 macOS 机器上编译（Qt 6.5.3 arm64 / Qt 5.15.2 x64），产物由 CI 直接上传到 Release：

- `.github/workflows/macos-arm64.yml`
- `.github/workflows/macos-x64.yml`

## 说明

本项目基于 [QtScrcpy](https://github.com/barry-ran/QtScrcpy)（Apache-2.0）修改。
