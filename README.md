**简体中文** | [English](README.en.md)

> **新版本在 [XBOX OG NINJA×DOA PC Launcher](https://github.com/akirahayabusa/xbox-og-ninja-x-doa-pc-launcher-release/releases/latest)。**
> 忍者龙剑传移植已和死或生移植合成一个启动器，以后的更新都发在那里（版本号从 1.0.0 重新开始）。
> 新启动器的「安装」页可以从这里 3.0.0 的文件夹迁移设定、存档和已装的游戏。这里的旧版本仍可下载。

# 忍者龙剑传 黑之章 / 忍者龙剑传（2004）· PC 原生移植

《忍者龙剑传 黑之章》与《忍者龙剑传》（2004）（初代 Xbox）的非官方 Windows 原生移植。支持这些光盘镜像：

- 黑之章：美版原版 NINJA GAIDEN BLACK（英文）、日韩版原版、欧版原版（英法德西意五种语言）
- 黑之章：基本版 va-zh-x2（中英）、飓风版 vb-zh-x2.1（中英）、飓风版 vb-jp-x2.1（日英）
- 2004：美版光盘、欧版光盘（联网时和原机一样自动更新到 1.14.05）、日版店头体验版（一关，没有联网和存档）

2004 在启动器左上角切换到「2004」。装上飓风包可以联网（Insignia）打忍者大师锦标赛，「NEW NOTICE!」能下载通知等内容；
飓风包的第一版、第二版安装包都能用，第二版的镜像（「Ninja Gaiden UPD&DLC」）不用解压直接选。不想要的内容可以在启动器里卸载。

这个仓库只用来发布程序；源码（GPL-2.0）在 [ngb-pc-native-port](https://github.com/akirahayabusa/ngb-pc-native-port)。

## 流畅度设置

游戏速度在任何设置下都正确：屏幕是 60 / 120 / 240 Hz 一类时，游戏时钟对准屏幕的刷新（和 59.94 Hz 最多差 0.4%），其他刷新率下固定
59.94 Hz，时钟从不等待屏幕。下面的设置只影响画面是否均匀、是否撕裂。

| 显示器 | 推荐显示模式 | 垂直同步 | 全屏时用 60 Hz | 稳定游戏速度 | 低延迟呈现 |
|---|---|---|---|---|---|
| 60 Hz | 任意 | 真全屏：开或关都行 | 无影响 | 关 | 想要更低延迟：真全屏下开 |
| 120 / 240 Hz | 任意 | 真全屏：开 | 无影响 | 关 | 无影响 |
| 144 / 165 Hz | 无边框或真全屏 | 真全屏：开 | 开（默认） | 关 | 关 |
| 开了 G-SYNC / FreeSync | 无边框或真全屏，保持默认 | 开或关都行 | 开（默认，最均匀）；想保留高刷就关 | 关 | 关 |

144 / 165 Hz 屏幕用窗口时仍是每帧 3 次 / 2 次刷新交替（窗口不能单独改屏幕刷新率），想均匀请把 Windows 刷新率改成 60 Hz。
详细说明见发布包里的 `Smoothness-Settings-CN.md`。

## 截图

截图来自游戏自带的待机演示（标题画面不按键时自动播放）和存档，渲染 1440 线后缩小。

**标题画面**（16:9）

黑之章 飓风版 vb-zh-x2.1 · 黑之章 美版原版 · 忍者龙剑传（2004）

<p>
<img src="screenshots/black_title.jpg" alt="飓风版标题" width="32.3%">
<img src="screenshots/black_us_title.jpg" alt="美版原版标题" width="32.3%">
<img src="screenshots/ng04_title.jpg" alt="2004 标题" width="32.3%">
</p>

**忍者龙剑传 黑之章**（16:9）

<p>
<img src="screenshots/black_ruins.jpg" alt="遗迹中的魔神" width="32.3%">
<img src="screenshots/black_ninpo.jpg" alt="忍法" width="32.3%">
<img src="screenshots/black_railyard.jpg" alt="军事基地铁路调车场" width="32.3%">
</p>

**不同显示比例**（黑之章，同一画面）：4:3、16:9、16:10、21:9。21:9 的画面加宽，血条等界面放在两侧；16:10 保持 16:9 的界面布局。

4:3 · 16:9

<p>
<img src="screenshots/black_4x3.jpg" alt="4:3" width="41.6%">
<img src="screenshots/black_16x9.jpg" alt="16:9" width="55.4%">
</p>

16:10 · 21:9

<p>
<img src="screenshots/black_16x10.jpg" alt="16:10" width="39.5%">
<img src="screenshots/black_21x9.jpg" alt="21:9" width="57.5%">
</p>

**忍者龙剑传（2004）**：16:9、4:3、21:9 与菜单。

16:9 · 4:3

<p>
<img src="screenshots/ng04_16x9.jpg" alt="2004 16:9" width="55.4%">
<img src="screenshots/ng04_4x3.jpg" alt="2004 4:3" width="41.6%">
</p>

21:9 · 菜单

<p>
<img src="screenshots/ng04_21x9.jpg" alt="2004 21:9" width="55.1%">
<img src="screenshots/ng04_menu.jpg" alt="2004 菜单" width="41.9%">
</p>

## 下载

- [GitHub Releases](https://github.com/akirahayabusa/ngb-pc-native-port-release/releases)：下载 `ngb-hurricane-pc-3.0.0-win32.zip`。压缩包内附中文 / 英文流畅度设置指南。
- 夸克网盘：<https://pan.quark.cn/s/c210df004321>。
- 项目主页：<https://akirahayabusa.github.io/ngb-hurricane-patch/>

`-symbols.zip` 是调试符号，只在回报崩溃时需要。

## 和重编译版有什么不同

原版 `default.xbe` 里的 x86 代码一条不改，直接在 PC 的 CPU 上运行。Xbox 的内核、Direct3D、声音、手柄这些系统部分，由加载器在 PC 上重新实现。

- 游戏逻辑就是原版那份代码，不会因为翻译代码产生新 bug。
- 只需要 Direct3D 9，集成显卡也能跑满 60 帧。
- 街机版（飓风版还有 SFC 三部曲）都能从主菜单进入。
- 存档是标准 Xbox 格式，可以和 xRevive 互导。
- 手柄：Xbox、PS3/4/5、Switch Pro、Joy-Con、DirectInput 手柄都能直接用，都带震动。
- 可选的 Insignia 联网排行榜；2004 的忍者大师锦标赛。2.2.0 起不用 xemu 也能联网：在启动器里新建主机、注册、建玩家代号，或从 xemu 导入账号。
- 存档在启动器里一键重签：别的 Xbox、xemu、别的玩家的存档都能读。

## 怎么玩

1. 下载压缩包，解压到任意位置。
2. 打开 `NGB-Hurricane\Ninja Gaiden Black&2004 PC Launcher.exe`，在「安装」页选择你自己的游戏镜像（`.iso`，上面列出的之一）安装。玩 2004 先在左上角切换到「2004」，再选 2004 的镜像；飓风包在同一页下面安装。
3. 回到「开始游戏」页开始。装好后也可以直接双击 `Ninja Gaiden Black.exe`（黑之章）或 `Ninja Gaiden.exe`（2004）。

从 2.2.36.3 或更早的版本升级：启动器改名为 `Ninja Gaiden Black&2004 PC Launcher.exe`，游戏程序分成 `Ninja Gaiden Black.exe`（黑之章）和 `Ninja Gaiden.exe`（2004）。覆盖解压后可以删掉旧的 `Ninja Gaiden Black Any.exe` 和 `Ninja Gaiden Black Any Launcher.exe`；桌面快捷方式和 Steam 里添加的非 Steam 游戏要改成指向新的启动器。存档、设置不受影响；显卡首选项由启动器从旧程序带到新程序上。联网时 Windows 防火墙可能会为新程序再询问一次。
从 1.1.12 或更早的版本升级：1.2.0 起程序改名为 `Ninja Gaiden Black Any.exe` / `Ninja Gaiden Black Any Launcher.exe`，覆盖解压后可以删掉旧的 `Ninja Gaiden Black Hurricane.exe` 和 `Ninja Gaiden Black Hurricane Launcher.exe`，桌面快捷方式要重新建。存档和设置不受影响。

**需要**：Windows 10 / 11（Steam Deck / Linux 见下文），支持 Direct3D 9 的显卡（集成显卡也可以），不用装任何运行库。

**不包含游戏本身**：请使用你自己合法取得的游戏镜像。

完整说明（设定、联网、已知问题）见压缩包里的 `README.md`。

## 在 Windows 和 Linux 上运行

### Windows

- **需要**：Windows 10 或 11（64 位；程序本身是 32 位），支持 Direct3D 9 的显卡（集成显卡也可以），以及你自己的游戏镜像。
  不需要另外安装任何运行库。
- **显卡**：第一次运行时，如果你没有为游戏程序设过 Windows 的“图形首选项”，程序会把它设为“高性能”，有独立显卡的笔记本就用独显。
  你自己设过的不会被改。
- **日志**：从启动器开始游戏时在 `logs\black.log`；直接双击游戏程序（`Ninja Gaiden Black.exe` / `Ninja Gaiden.exe`）时在它旁边的 `black.log`。
  反馈问题时请附上。
- **启动失败时**会弹出说明（2.2.36.3 起）：例如 Direct3D 无法启动时，写明失败在哪一步、错误码的含义、显卡和驱动版本，以及该怎么办，
  然后正常退出，不再直接崩溃。
- 少数杀毒软件会误报，见下文“杀毒软件报毒”。

### Linux（Wine / Proton）

没有单独的 Linux 版，用 Wine 或 Proton 运行 Windows 版。

**实测情况**：

| 环境 | 情况 |
|---|---|
| 标准 Wine 10.0（WineHQ 官方包，Ubuntu 24.04；作者 2026-11-18 实测 2.2.36.2 / 2.2.36.3） | 开机、开场动画、标题、主菜单、从主菜单退出都正常，没有任何报错。用的是 Wine 自带的 Direct3D 转换（wined3d），在 WSL 里以软件渲染测试，所以没测速度 |
| Batocera v44（wine-proton；赛扬 1037U + GT730、AMD A8-7500；一位玩家，2.2.36.x 及之后所有版本，2026-11-30） | 玩家报告游戏完全正常：没有贴图错误，没有死机。用 `autorun.cmd` 写 `CMD="Ninja Gaiden Black.exe"` 可以直接进游戏（见下）。1037U 的 HD4000 集成显卡把 `black.ini` 里的 `window` 设成 `400x300`，可以跑到 55 fps 以上，基本可玩。更早 2.2.36.2 修了每次开机提示“可用区块不足”和启动器方块字；当时报告过部分 CG 画面不动，玩家确认现在已不再出现 |
| Steam Deck，Proton 11.0-2（玩家，1.1.x） | 跑通过，期间修了两处 Proton 与 Windows 的差异（1.1.3 开机报光盘脏污、1.1.4 警告画面后崩溃）；之后的版本还没有 Deck 上的报告 |

**Steam Deck**：

1. 切到桌面模式，解压压缩包。
2. Steam →「添加游戏」→「添加非 Steam 游戏」，选 `Ninja Gaiden Black&2004 PC Launcher.exe`。
3. 右键这个游戏 →「属性」→「兼容性」，勾选「强制使用特定 Steam Play 兼容工具」，选 Proton（试过的是 11.0-2，也可以选 Experimental）。
4. 启动，在启动器里安装游戏或选好游戏路径，再开始游戏。之后在游戏模式里从库里直接启动。
5. Deck 的按键在 Proton 里就是一个 Xbox 手柄。屏幕是 16:10，可在启动器「画面比例」里选「宽屏（16:10 显示器）」。

**其他 Linux（Wine、Lutris、Bottles、Batocera 等）**：

1. 用 Wine 10 或更新的版本。**本程序是 32 位的，需要显卡的 32 位驱动**，例如：
   - Debian / Ubuntu：`sudo apt install libgl1-mesa-dri:i386 mesa-vulkan-drivers:i386`（NVIDIA 专有驱动另装它的 32 位库）
   - Arch：`lib32-mesa` 以及 `lib32-vulkan-radeon` / `lib32-vulkan-intel` / `lib32-nvidia-utils`

   缺少时游戏会弹出说明并退出（2.2.36.3 起），说明里写着失败原因和要装什么。
2. 运行启动器：`wine "Ninja Gaiden Black&2004 PC Launcher.exe"`，安装游戏、调整设置后开始游戏；也可以直接运行 `wine "Ninja Gaiden Black.exe"`（黑之章）或 `wine "Ninja Gaiden.exe"`（2004）。
   有 Steam 的话，也可以按上面 Steam Deck 的第 2–4 步用 Proton。
3. Batocera：把整个文件夹放进 `roms/windows`，文件夹名以 `.pc` 结尾，在里面放一个 `autorun.cmd`，写一行
   `CMD="Ninja Gaiden Black.exe"`，就会直接进游戏（先在启动器里装好游戏、调好设置）。玩家实测 wine-proton 可用。
   老电脑（如赛扬 1037U 的 HD4000 集成显卡）可以在 `black.ini` 里把 `window` 设成 `400x300` 这样的小尺寸，玩家实测 55 fps 以上。
   Batocera 等整合系统也可以换用不同的 Wine 运行器，或切换 DXVK 开关试试。DXVK 把 Direct3D 9 转成 Vulkan，通常比 Wine 自带的
   转换快（作者没有对比测过）；不用 Batocera 时可以 `winetricks dxvk`。

**Linux 下要知道的几件事**：

- **启动器和报错框的中文**：Wine 里通常没有中文字体。2.2.36.2 起启动器找不到中文字体时改用英文显示、不画图标；2.2.36.3 起报错框也只显示英文。
  想看中文，把任意一个中文字体（如 Windows 的 `msyh.ttc`、`NotoSansCJK-Regular.ttc` 或文泉驿）复制到 Wine 前缀的
  `drive_c/windows/Fonts` 里即可。游戏里的中文来自游戏自己的字库，不受影响。
- **剩余空间**：有的文件系统不向 Wine 报告剩余空间（回答 0）。2.2.36.2 起遇到这种情况，程序实际写入 1 MB 来判断盘满没满，
  不再误报“可用区块不足”。
- **加载角色时崩溃**：多半是缓存被写坏了（例如旧版卡死时被强制关闭或断电）。删除 `savedata` 下 `Partition4`、`Partition5` 里的内容即可
  （只是缓存，游戏会重建；**不要动 `Partition1`，那是存档**）。删除后第一次启动会重建缓存，开场动画可能花屏一次，之后正常。
- **着色器**：游戏运行时用 Wine / Proton 自带的 `d3dcompiler_47` 编译着色器，如果画面缺东西，可以试 `winetricks d3dcompiler_47`。
- 联网（Insignia）在 Wine 下没有验证过。
- 遇到问题请把日志（见上面 Windows 一节）发到 issue。

## 杀毒软件报毒

少数杀毒软件会把游戏程序（2.2.36.3 及以前叫 `Ninja Gaiden Black Any.exe`，现在是 `Ninja Gaiden Black.exe` / `Ninja Gaiden.exe`）报成木马。在 VirusTotal 上是七十家里的三五家，都是机器学习或通用启发式规则（例如 Elastic、Malwarebytes、VBA32），没有报出具体的病毒家族；Windows Defender、卡巴斯基、ESET、BitDefender 等都显示干净。

这是误报。游戏程序只是一个占住 Xbox 内存地址的小程序，运行时由 `blackrt.dll` 把原版游戏代码放进这段内存并打补丁，程序也没有数字签名，在这些模型看来像加壳程序。2.2.23 起游戏程序开启了数据执行保护（DEP）并带 manifest，看起来更像普通程序，但误报不保证完全消失。源码全部公开：<https://github.com/akirahayabusa/ngb-pc-native-port>。

- 下载后可以用发布说明里的 SHA-256 核对压缩包，确认文件没被换过。
- 如果被拦截，把游戏文件夹加入杀毒软件的排除列表。
- 详见 [issue #6](https://github.com/akirahayabusa/ngb-pc-native-port-release/issues/6)。

## 流畅度（2.2.31 起）

2.2.31 起，第一次进入区域、第一次播过场不再卡一下：着色器、游戏的顶点程序、显卡驱动的内部程序、贴图和过场里的水波纹贴图
都在启动时准备好（启动多等约 0.3 秒）。准备的内容来自标题画面、待机演示和作者实际游玩第 1–2 章时的记录；第 3 章以后遇到
没准备到的东西，只会第一次卡一下。从主菜单进入游戏时约 0.6 秒的停顿是游戏自己在清理硬盘缓存，主机上也一样。

2.2.32 补全了种子（作者实际游玩第 1–4 章、开 MSAA 的玩家、2004 更新补丁版），新玩家第一次启动时的最后一处固定卡顿
（过场前的水波纹贴图）也随包解决；所有图形设置逐一实测过，开哪一种都不会现编游戏着色器。

2.2.33 加入低延迟呈现（2.2.34 起改回默认关闭，见下）：画面画完立刻送出，不再等下一个节拍，从游戏读到手柄到画面送出，窗口模式约 16 → 2.5 ms，
独占全屏约 18 → 8.5 ms，帧率和游戏速度不变（启动器「图形」页可以关）。种子去掉了按镜头角度重复的记录（小了一半），并加入
作者游玩 2004 的数据。

2.2.34：高刷新率屏幕用独占全屏、开垂直同步时，自动换成 60 Hz，画面不再一顿一顿（启动器「图形」页可以关）；
独占全屏 60 Hz 时游戏节拍改为跟随屏幕的硬件 vblank，修好了过场影片变慢、卡顿的问题。低延迟呈现改回默认关闭（实验性）：
有玩家反馈在 60 Hz 显示器、集成显卡上窗口模式不如关闭时顺，查清之前请按自己的感受决定开不开。

2.2.35：120 Hz 屏幕的窗口模式画面均匀了（以前约 45% 的帧显示时长不对）；修好偶发连续几秒“重复一帧、跳一帧”的老问题；
可变刷新（G-SYNC / FreeSync）屏幕上独占全屏不再变慢。低延迟呈现重做并用屏幕抓取逐帧核对过：集成显卡上不再明显不顺，
独显直接连着屏幕时推荐开启（仍默认关闭）。关闭时按键延迟与 2.2.34 相同。

每个卡顿的来源、对应的开关和实测数据，见 [2.2.31](https://github.com/akirahayabusa/ngb-pc-native-port-release/releases/tag/v2.2.31)、[2.2.32](https://github.com/akirahayabusa/ngb-pc-native-port-release/releases/tag/v2.2.32)、[2.2.33](https://github.com/akirahayabusa/ngb-pc-native-port-release/releases/tag/v2.2.33)、[2.2.34](https://github.com/akirahayabusa/ngb-pc-native-port-release/releases/tag/v2.2.34)、[2.2.35](https://github.com/akirahayabusa/ngb-pc-native-port-release/releases/tag/v2.2.35) 发布说明
与源码仓库 README 的「流畅度」一节。

## 法律声明

本项目与 Koei Tecmo、Team NINJA 及 Microsoft 无关，也未获其认可。Ninja Gaiden 是 Koei Tecmo 的商标，Xbox 是 Microsoft 的商标。

程序以 GNU 通用公共许可证第 2 版或（由你选择）任何更新的版本发布，见 `LICENSE`。

## 致谢

- [black-pc](https://github.com/Spark198rus/black-pc)（Spark198rus）：本项目所基于的加载器，原本是《黑煞》（BLACK，
  2006 年的射击游戏，并非《忍者龙剑传 黑之章》）的原生移植。
- [ngbrecomp](https://github.com/gamboozino/ngbrecomp)（GPL-2.0）：忍龙主程序的 D3D 符号表；着色器种子、游戏顶点程序只发位置、
  冷启动套用存档音量（#182）、编译预算（#94、#21，本项目默认关闭）、HUD 判断游戏中、第 2 章水面 LOD 偏移（#16）、负载计（#50、#96）
  这些做法参照了它（按本项目的结构重新实现，没有复制代码）。逐条说明见源码仓库 README 的「致谢」。
- [xemu](https://xemu.app)、[Cxbx-Reloaded](https://github.com/Cxbx-Reloaded/Cxbx-Reloaded)、[XbSymbolDatabase](https://github.com/Cxbx-Reloaded/XbSymbolDatabase)、
  [genma-pc](https://github.com/w1284603830/genma-pc)、[SDL3](https://libsdl.org)。

开发：哈雅布撒（b 站）