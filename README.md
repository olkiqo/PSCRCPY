# PSCRCPY

> 基于 QtScrcpy 的投屏工具增强版，面向「手机游戏 + 键鼠操作」场景。
> 高精度鼠标瞄准、键位脚本自动加载、内置可视化键位编辑器。

简体中文 ｜ **[English](README_EN.md)**

当前版本 **v4.2.8**

## 特性

- **高精度鼠标** — Windows 下使用 Raw Input 直读鼠标原始位移，瞄准不丢像素；可在启动面板开关，倍率实时可调
- **键位即开即用** — 记住上次使用的键位脚本，连上手机自动加载，不用每次手动选
- **可视化键位编辑器** — 拿真实截图对位，位置所见即所得，按下键盘即完成绑定
- **输入自愈** — 万一出现按键卡住，点「修复输入」一键释放，不必重启手机
- **干净** — 启动日志无推广信息，标题栏显示版本号

## 下载

| 平台 | 文件 |
|---|---|
| Windows 10 / 11 | `PSCRCPY-v4.2.8.zip` |
| macOS Apple Silicon（M1 ~ M4） | `PSCRCPY-macos-arm64.zip` |
| macOS Intel | `PSCRCPY-macos-x64.zip` |
| macOS 键位编辑器 | `PSCRCPY-Keymap-Editor-macOS.zip` |
| macOS 使用说明 | `PSCRCPY-macOS-README.txt` |

全部在 [Releases](https://github.com/olkiqo/PSCRCPY/releases) 页面。

---

## 一、准备手机（第一次使用必看）

PSCRCPY 通过 adb 跟手机通信，所以手机必须先打开 **USB 调试**。各家系统菜单名称略有差异，按下面的步骤基本都能找到。

### 1. 打开「开发者选项」

手机的开发者选项默认是隐藏的：

| 系统 | 操作 |
|---|---|
| 大部分安卓 | 设置 → 关于手机 → 连点「版本号」7 次，直到提示「已进入开发者模式」 |
| 小米 / 红米（HyperOS、MIUI） | 设置 → 我的设备 → 全部参数与信息 → 连点「OS 版本」7 次 |
| OPPO / 一加 / realme | 设置 → 关于本机 → 版本信息 → 连点「版本号」7 次 |
| vivo / iQOO | 设置 → 关于手机 → 连点「软件版本号」7 次 |
| 华为 / 荣耀 | 设置 → 关于手机 → 连点「版本号」7 次 |

如果提示「您已处于开发者模式，无需进行此操作」，说明已经开过了，直接下一步。

### 2. 打开「USB 调试」

设置 → 系统 → 开发者选项（部分机型在 设置 → 更多设置 / 其他设置 里）→ 找到并打开：

- **USB 调试**（必开）
- **USB 安装**（部分机型需要，装了更好）
- **USB 调试（安全设置）**（小米/红米在模拟点击类操作时要求开启，建议一起开）

> OPPO / 一加 / realme 还需要额外打开「**禁止权限监控**」，否则每次连接都会弹权限确认框。

### 3. 用数据线连电脑

- 必须用**能传数据的线**，纯充电线无法识别
- 连接后手机通知栏会显示 USB 用途，**选择「传输文件 / MTP」**（部分机型留在「仅充电」模式不会弹授权框）

### 4. 在手机上授权这台电脑

连接后手机会弹出「**允许 USB 调试吗？**」，勾选「**一律允许使用这台计算机进行调试**」，点「允许」。

如果没有弹窗：
1. 拔掉数据线重新插一次
2. 开发者选项里点「**撤销 USB 调试授权**」，再重新连接
3. 确认 USB 用途选的是「传输文件」

### 5. 确认电脑能识别到手机

PSCRCPY 自带 adb，可以直接用它验证。打开命令提示符（Win + R → `cmd`），cd 到解压目录执行：

```bat
adb devices
```

正常输出：

```
List of devices attached
3B66AK0085B00000        device
```

`device` = 已就绪，可以启动 PSCRCPY 了。

| 输出 | 含义 | 处理 |
|---|---|---|
| 列表为空 | 没识别到设备 | 换线 / 换 USB 口 / 检查 USB 用途是否为「传输文件」 |
| `unauthorized` | 手机没授权 | 看手机屏幕是否有授权弹窗，勾选「一律允许」后点允许 |
| `offline` | 连接异常 | 拔插数据线，或重启手机上的 adb 服务 |
| `no permissions` | 权限不足 | Linux 需要配置 udev 规则；Windows 重装驱动 |

### 6. Windows 驱动

Windows 10 / 11 一般会自动装好驱动。若设备管理器里手机图标带黄色感叹号：

1. 安装手机厂商的官方 USB 驱动（小米助手、OPPO 助手等）
2. 或安装 [Google USB Driver](https://developer.android.com/studio/run/win-usb)
3. 装完重新插拔数据线

macOS 和 Linux 不需要额外装驱动。

---

## 二、Windows 使用

1. **解压** `PSCRCPY-v4.2.8.zip` 到任意目录（**不要**直接在压缩包里双击运行）
2. 按上一节把手机连好、USB 调试打开、授权完成
3. 双击 **`PSCRCPY.exe`**
4. 主界面点「**刷新设备列表**」，选中你的手机
5. 点「**启动服务**」，稍等几秒会出现投屏窗口
6. 投屏窗口左侧或菜单打开「**启动配置**」，在这里设置：
   - **键位脚本** — 默认 `cj2.json`（和平精英），玩别的游戏选对应脚本
   - **Raw 鼠标** — 勾选后启用高精度鼠标（推荐开启）
   - **Raw ×** — 灵敏度倍率，`0.1` ~ `10`，**改完立刻生效**，不用重启
   - **分辨率** — 手机性能够就选「原画」，卡就往下调
7. 回到投屏窗口，按 **`~`**（Tab 键上方那个键）进入键位模式，再按一次退出

进入键位模式后：鼠标移动 = 转视角，鼠标左键 = 开火，键盘 = 走位/开镜/换弹，具体看当前键位脚本。

> 输入卡住（角色自己跑、视角一直转）时，点启动面板里的「**修复输入**」，会立即释放卡住的按压状态，不用重启手机或重连。

---

## 三、macOS 使用

1. 先确认芯片：

   ```bash
   uname -m
   ```

   - 输出 `arm64` → 用 `PSCRCPY-macos-arm64.zip`
   - 输出 `x86_64` → 用 `PSCRCPY-macos-x64.zip`

2. 解压得到 `PSCRCPY.app`，拖进「应用程序」文件夹
3. 首次打开若提示「无法验证开发者」，在终端执行：

   ```bash
   xattr -dr com.apple.quarantine /Applications/PSCRCPY.app
   ```

   然后**右键 → 打开**
4. 手机按第一节连好（macOS 不需要装驱动）
5. 后续操作与 Windows 相同：刷新设备 → 启动服务 → 选键位脚本 → 按 `~`

> macOS 版没有 Raw × 旋钮（Raw Input 是 Windows 专属），灵敏度请调键位文件里的 `speedRatioX` / `speedRatioY`。

---

## 四、键位编辑器

PSCRCPY 内置一个可视化键位编辑器：**用真实截图对位，点一下放一个键，按下键盘就绑定**，改完直接写回，自动备份。

### 4.1 打开方式

| 平台 | 打开方式 |
|---|---|
| Windows | 解压目录里的 `键位编辑器\PSCRCPY-Keymap-Editor.exe`，双击即可（免装 Python） |
| macOS | 下载 `PSCRCPY-Keymap-Editor-macOS.zip`，解压后双击 `启动键位编辑器.command` |
| 开发者 | 解压出的 `键位编辑器\` 目录里执行 `python server.py`，浏览器访问 `http://127.0.0.1:8765` |

Windows 独立版会自己起本地服务并弹出一个无地址栏的应用窗口，**关掉窗口就退出**，不会残留后台进程。

### 4.2 界面总览

顶部工具栏：

| 按钮 | 作用 |
|---|---|
| **从设备截图** | 用 adb 抓取手机当前画面，作为对位底图（推荐，坐标最准） |
| **打开本地图片** | 用本地截图当底图 |
| **粘贴图片** | 直接 Ctrl+V 粘贴剪贴板里的截图 |
| **自动去黑边** | 本地截图带黑边时一键裁掉，避免坐标偏移 |
| **恢复整张** | 撤销裁剪，回到完整画面 |
| **文件** | 要编辑的键位文件名，默认 `cj2.json` |
| **重新载入** | 重新从磁盘读取该文件 |
| **写入到** | `两份都写（推荐）` / `仅运行时目录` / `仅模板目录` |
| **直接替换** | 保存并写回键位文件（写前自动备份） |
| **下载 JSON** | 把当前结果下载到本地，不写入 QtScrcpy |
| 右上角状态灯 | 绿色 = 服务在线；红色断开说明后台服务被关了，重启编辑器即可 |

右侧面板分两个标签页：

- **可视化编辑** — 图形化操作，日常用这个
- **JSON 原文** — 直接改 JSON，点「应用 JSON 到编辑器」同步回图形界面

### 4.3 制作一套键位（6 步）

1. **连手机** → 点「**从设备截图**」，截到游戏内画面（建议先进到游戏大厅或训练场再截）
2. 点「**＋ 添加键位**」，鼠标变成十字，在画面上点一下要按键的位置
3. 在弹出的编辑框里，直接**按键盘上你想绑定的那个键**（或点「按下绑定」），键名会自动填成 `Key_XX`
4. 拖动标记微调位置，或在右侧输入框里直接改 `x` / `y` 精确坐标
5. 重复 2 ~ 4，把开火、开镜、跳跃、换弹、背包等全部放好
6. 点「**直接替换**」保存

> 位置精度：坐标是**相对坐标**（0 ~ 1，以画面左上角为原点），例如 `x = 0.5, y = 0.5` 就是正中心。用「从设备截图」拿到的底图和游戏实际画面完全一致，所以点哪就是哪。

### 4.4 视角参数（鼠标灵敏度）

右侧「**视角参数 (mouseMoveMap)**」区域：

| 参数 | 说明 |
|---|---|
| `startPos` x / y | 视角触摸锚点，决定从画面哪个点开始拖动。默认在屏幕偏中间位置；可点「**在图上放置**」然后到画面上点一下定位 |
| `speedRatioX` / `speedRatioY` | 横向 / 纵向灵敏度。**数值越小越灵敏，越大越迟钝**；两者可以不一样，方便分别调横竖手感 |

调参建议：先把 `speedRatioX` 和 `speedRatioY` 设成一样，觉得横向转太快就把 X 调大，纵向不够就调小 Y。每次改完点「直接替换」，回到 PSCRCPY 里**重新选一次键位脚本**再按 `~` 生效。

> Windows 用户还可以用启动面板里的「Raw ×」做等效微调，比改 JSON 更即时。

### 4.5 小眼睛（视野放大）

「**小眼睛 smallEyes（视野）**」区域用于配置开镜/开视野的按钮：

| 项 | 说明 |
|---|---|
| 触发键 | 按哪个键触发小眼睛，默认 `Key_Alt` |
| 位置 x / y | 小眼睛按钮在画面上的位置，可用「在图上放置」定位 |
| 删除小眼睛 | 从配置里移除 `mouseMoveMap.smallEyes`，不需要就删掉 |
| 类型 | 固定 `KMT_CLICK`（小眼睛就是一次普通点击） |

### 4.6 键位节点类型

「**键位节点**」列表里选中任意节点，可以改它的 `type`：

| 类型 | 说明 |
|---|---|
| `KMT_CLICK` | 单击。按下时在该位置点一下，适合开火、开镜、换弹、跳跃 |
| `KMT_CLICK_TWICE` | 双击。适合需要连点两次的操作 |
| `KMT_STEER_WHEEL` | 方向盘 / 摇杆。适合走位、驾驶；选中后额外配置 `centerPos` 中心点和上下左右四个键 + 偏移量 `offset` |

每个节点还能改：

- `comment` — 备注名，只影响可读性
- `key` — 绑定的按键
- `switchMap` — 勾选后按这个键会切换到另一套键位脚本（多套键位切换用）

### 4.7 鼠标按键支持

绑定键位时支持完整的鼠标按键：

| 按键 | 键名 |
|---|---|
| 鼠标左键 | `LeftButton` |
| 鼠标右键 | `RightButton` |
| 鼠标中键 | `MiddleButton` |
| 鼠标侧键 4 | `XButton1` |
| 鼠标侧键 5 | `XButton2` |

所以可以把开火绑左键、开镜绑右键、侧键绑换弹或趴下。

### 4.8 写入、备份与生效

- 「写入到」三个选项：
  - **两份都写（推荐）** — 同时写运行时目录和模板目录，最稳
  - **仅运行时目录** — 只改 `%APPDATA%\PSCRCPY\PSCRCPY\keymap`
  - **仅模板目录** — 只改安装目录下的 `keymap`
- 每次写入都会在**同目录生成 `.bak-时间戳` 备份**，改坏了直接改回来即可
- **让修改生效**：回到 PSCRCPY 主界面 → 重新选择一次键位脚本（或直接重启 PSCRCPY）→ 按 `~` 进入键位模式

### 4.9 编辑器小技巧

- 界面右上角可切换**中文 / 英文**，会自动记住选择
- 底图用错了不用重来，重新截图即可，已放好的键位会保留
- 想从零做一套新键位：把「文件」改成新名字（如 `my.json`）→ 编辑 → 「直接替换」，会新建文件
- 想复用别人的配置：拿到 JSON → 「JSON 原文」标签页粘贴 → 点「应用 JSON 到编辑器」→ 「直接替换」

### 4.10 编辑器常见问题

| 现象 | 原因与处理 |
|---|---|
| 状态灯变红「服务已断开」 | 后台服务窗口被关了。重启编辑器即可 |
| 点截图提示 `Failed to fetch` | 同上，服务没在跑 |
| macOS 双击 `.command` 没反应 | 终端执行 `chmod +x 启动键位编辑器.command`；若被 Gatekeeper 拦，执行 `xattr -dr com.apple.quarantine PSCRCPY-Keymap-Editor` |
| macOS 提示找不到 adb | `brew install android-platform-tools`，或设 `ADB_PATH` 环境变量指向 adb |
| 设备列表是空的 | 手机没连好或没授权，见第一节 |
| 键位坐标对不上 | 别用本地截图，改用「从设备截图」；本地截图请先点「自动去黑边」 |
| 改完没反应 | PSCRCPY 里重新选一次键位脚本，再按 `~` |

---

## 五、键位 JSON 结构

键位文件放在 `keymap/` 目录，是一个标准 JSON：

```json
{
  "switchKey": "Key_QuoteLeft",
  "mouseMoveMap": {
    "startPos": { "x": 0.5299, "y": 0.4112 },
    "speedRatioX": 4.5,
    "speedRatioY": 4.5,
    "smallEyes": {
      "comment": "小眼睛",
      "type": "KMT_CLICK",
      "key": "Key_Alt",
      "pos": { "x": 0.7669, "y": 0.3134 },
      "switchMap": false
    }
  },
  "keyMapNodes": [
    {
      "comment": "开火",
      "type": "KMT_CLICK",
      "key": "LeftButton",
      "pos": { "x": 0.79, "y": 0.717 },
      "switchMap": false
    }
  ]
}
```

| 字段 | 说明 |
|---|---|
| `switchKey` | 进入 / 退出键位模式的开关，默认 `Key_QuoteLeft`（即 `~`） |
| `mouseMoveMap.startPos` | 视角拖动锚点，相对坐标 |
| `mouseMoveMap.speedRatioX/Y` | 视角灵敏度，**越大越迟钝** |
| `mouseMoveMap.smallEyes` | 小眼睛配置，不需要可删掉 |
| `keyMapNodes[].type` | `KMT_CLICK` / `KMT_CLICK_TWICE` / `KMT_STEER_WHEEL` |
| `keyMapNodes[].key` | 键盘键名 `Key_XX` 或鼠标键 `LeftButton` 等 |
| `keyMapNodes[].pos` | 点击位置，相对坐标 |
| `keyMapNodes[].centerPos` | 仅方向盘类型：摇杆中心点 |
| `keyMapNodes[].switchMap` | 按下后是否切换键位脚本 |

坐标全部是 **0 ~ 1 的相对值**，以画面左上角为原点，所以同一套键位在不同分辨率下都能用。

---

## 六、常见问题

| 问题 | 处理 |
|---|---|
| 连不上手机 / 设备列表空 | 见第一节，重点检查 USB 调试、授权弹窗、USB 用途是否为「传输文件」 |
| 按 `~` 没反应 | 键位脚本没加载（在启动配置里选一次）；或手机没在前台运行游戏 |
| 鼠标能动但游戏没反应 | 没进入键位模式（按 `~`），或绑定的键不对 |
| 灵敏度不合适 | Windows 调「Raw ×」；任何平台都可以调 `speedRatioX/Y`，越小越灵敏 |
| 视角太飘 / 经常突然甩一下 | 把 `speedRatio` 调大一点降低灵敏度；确认 `startPos` 没落在技能按钮上 |
| 按键卡住（角色自己跑、视角自转） | 点启动面板「修复输入」；仍不行就重连手机 |
| 换了游戏要重做键位吗 | 不同游戏要各自的键位脚本，用编辑器同一套流程做即可 |
| 启动面板看不到「Raw 鼠标」 | 只有 Windows 版有；macOS 版走系统鼠标事件 |

---

## 七、目录说明

| 内容 | Windows | macOS |
|---|---|---|
| 配置 | `%APPDATA%\PSCRCPY\PSCRCPY\config\` | `~/Library/Application Support/PSCRCPY/PSCRCPY/config/` |
| 键位 | `%APPDATA%\PSCRCPY\PSCRCPY\keymap\` | `~/Library/Application Support/PSCRCPY/PSCRCPY/keymap/` |
| 程序目录 | 解压目录（含 `adb.exe`、`scrcpy-server`、`keymap\` 模板、`键位编辑器\`） | `PSCRCPY.app` 内 |

---

## 八、从源码构建

Windows（Qt 5.15.2 + MinGW 8.1 + CMake）：

```bat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=<Qt路径>
cmake --build build
```

macOS 由 GitHub Actions 在真实 macOS 机器上编译，产物直接上传到 Release：

- `.github/workflows/macos-arm64.yml` — Qt 6.5.3，`macos-15`，产物 arm64
- `.github/workflows/macos-x64.yml` — Qt 5.15.2，`macos-15-intel`，产物 x86_64

源码包：仓库根目录的 `pscrcpy-src.zip`。

---

## 九、致谢与许可

本项目基于 [QtScrcpy](https://github.com/barry-ran/QtScrcpy)（Apache-2.0）修改，键位编辑器部分为独立实现（MIT）。

原始版权归 barry-ran 及 QtScrcpy 贡献者所有。本项目遵循 Apache-2.0 许可。
