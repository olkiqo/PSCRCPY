# PSCRCPY

QtScrcpy 增强版，面向「投屏打游戏」：Raw 高精度鼠标、键位脚本自动加载、输入故障自愈、防视角突跳。

## 下载

| 平台 | 文件 |
|---|---|
| Windows 10/11 | [PSCRCPY-v4.2.6.zip](https://github.com/olkiqo/PSCRCPY/releases/download/v4.2.6/PSCRCPY-v4.2.6.zip) |
| macOS Apple Silicon (M1~M4) | [PSCRCPY-macOS-arm64.zip](https://github.com/olkiqo/PSCRCPY/releases/download/v4.2.6/PSCRCPY-macOS-arm64.zip) |
| macOS Intel | [PSCRCPY-macOS-x64.zip](https://github.com/olkiqo/PSCRCPY/releases/download/v4.2.6/PSCRCPY-macOS-x64.zip) |

## 使用

### Windows
1. 解压，运行 `PSCRCPY.exe`
2. USB 连接手机并开启 USB 调试
3. 点「启动服务」
4. 按 `~` 进入/退出键位模式
5. 「启动配置」勾选「Raw鼠标」，用 `Raw×` 调灵敏度（实时生效）

### macOS
```bash
xattr -dr com.apple.quarantine /Applications/PSCRCPY.app
```
然后右键 → 打开。灵敏度用 keymap 里的 `speedRatio`。

## 目录

- Windows: `%APPDATA%\PSCRCPY\PSCRCPY\`
- macOS: `~/Library/Application Support/PSCRCPY/PSCRCPY/`

## macOS 构建

GitHub Actions 在真实 macOS 机器上编译（Qt 5.15.2 x64 / Qt 6.5.3 arm64）：
- `.github/workflows/macos-arm64.yml`
- `.github/workflows/macos-x64.yml`

## 说明

本项目基于 [QtScrcpy](https://github.com/barry-ran/QtScrcpy)（Apache-2.0）修改。