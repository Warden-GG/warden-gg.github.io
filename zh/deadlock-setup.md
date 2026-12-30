# Deadlock 首次设置图文教程

在开始第一局 Deadlock 对局前，请按以下 5 个步骤完成设置。**WGG Deadlock External** 使用统一的 WardenGG 启动器，**无需配置脚本文件夹，也不需要下载 `.wgg` / `.lua` 文件**。

> **第一次在这台电脑运行 WardenGG？**
>
> Deadlock 与魔兽世界、守望先锋 2 共用相同的 Windows 环境要求（Windows 10 专业版 22H2 或 Windows 11 专业版 22H2–26H2、BIOS 开启 TPM 2.0、关闭 Windows Defender 与第三方杀毒软件、禁用易受攻击驱动阻止列表与 HVCI、关闭安全启动）。如尚未设置，请先运行群内的 `SystemChecker.exe` 或查看 [准备工作](zh/getting-started.md#准备工作)。

---

## 第 1 步：开启 Steam 叠加层，并将游戏设为 DX11 + 无边框窗口

> ⚠️ **注意（与魔兽世界和守望先锋 2 不同）**
>
> **WGG Deadlock 必须依赖 Steam 游戏内覆盖层（DX11 Present / `gameoverlayrenderer64.dll`）才能显示菜单与透视。** 请务必保留 Steam 游戏内覆盖层开启，同时关闭其他第三方覆盖层（Discord 覆盖层、Nvidia 覆盖层、Xbox Game Bar、Medal.tv、RTSS）。

首次使用 WGG 前，先直接从 Steam 启动一次 Deadlock 完成以下检查：

1. **开启 Steam 游戏内覆盖层：**
   - 打开 Steam 客户端 > **设置 > 游戏中** > 勾选 **在游戏中启用 Steam 叠加层（覆盖层）**。
   - 在 Steam 库中右键 **Deadlock > 属性 > 通用** > 确认勾选 **在游戏中启用 Steam 叠加层**。
2. **设置 Deadlock 视频选项：**
   - **渲染器 / API：** 必须为 **DirectX 11 (DX11)** *（如果 Steam 启动项里加了 `-vulkan`，请删除该参数；Vulkan 模式下无法渲染覆盖层）*。
   - **显示模式：** **`无边框窗口` (`Borderless Window`)**。
   - **垂直同步 (`V-Sync`)：** **`关闭` (`OFF`)**。
3. 记住你在 Deadlock 里的 **鼠标灵敏度** 数值，按 `Shift + Tab` 确认 Steam 叠加层可正常呼出，然后 **完全退出 Deadlock**。

---

## 第 2 步：启动 WardenGG、进入藏身处并用 `INSERT` 呼出菜单

1. 登录官网 <https://w82435993g232g.cc/> 下载最新版 **WardenGG 启动器**（中国大陆已启用香港节点直连，登录与资源下载 **无需 VPN**），右键 **以管理员身份运行**。
2. 登录你的 WGG 账号，选择 **Deadlock** 并点击 **Launch / Inject**。
3. 等待启动器提示 **"Waiting for Deadlock window..."** 后，再从 Steam 启动 **Deadlock**。
4. 进入游戏后，先进入 **Hideout（藏身处）** 或 **Hero Sandbox（英雄试炼沙盒）** 让 Source 2 模块与 Steam 叠加层完全加载。
5. 默认勾选了开机自启菜单，进入后会自动显示；游戏内随时按 **`INSERT`** 键即可隐藏或打开 WGG 10 标签菜单（左下角提示 `菜单键 = INSERT`）。

---

## 第 3 步：切换简体中文界面并选择起始预设

1. 在左侧边栏最下方点击 **高级 > 外观与语言 (`Advanced > Appearance`)**，将语言切换为 **`简体中文`**（同时支持 `English` 和 `Deutsch`）。此处还可以调整 4 款皮肤（`Cobalt Dark` / `Obsidian Slate` / `Arctic Steel` / `Nocturne Deep`）、自定义主色调与菜单尺寸（`760–2560` × `520–1440`）。
2. 在顶部栏的配置下拉菜单中（或在 **高级 > 系统设置** / **英雄方案 > 英雄与技能**），先选择一个基础预设：
   - **`Legit (Base)`（低调演戏）：** 小 FOV、温和追踪曲线与低暴露参数。
   - **`Semi-Legit (Base)`（半暴力）：** 更果断的锁敌、拉枪与灵魂球辅助。
   - **`Rage (Base)`（全功能暴力）：** 大范围 FOV、快速切换与极快扳机响应。

![外观与语言页面：切换简体中文、皮肤主题与菜单尺寸](assets/deadlock/10-appearance.webp)

---

## 第 4 步：校准 Source 2 鼠标灵敏度

打开左侧 **全局 > 行为与输出 (`Global > Behaviour`)**，找到 **鼠标灵敏度与校准 (`Mouse Sensitivity & Calibration`)**：

1. 将 **游戏内灵敏度 (`In-Game Sensitivity`)** 调为你当前 Deadlock 游戏里使用的准确数值（`0.05` – `20.00`）。
2. 保持 **根据灵敏度自动换算 Counts (`2604.52 / sens`)** 为 **开启** 状态，系统会自动计算并显示 `Resolved Calibration`（每弧度鼠标计数），确保自瞄与反后坐力移动比例准确。
3. 如需进一步微调跟枪曲线，可在此页修改 5 种行为模式与 11 种运动算法（如 `Hybrid PID`、`Shuwu`、`Advanced Human Algorithm` 等）。

![全局行为设置页：Source 2 鼠标灵敏度校准与 11 种运动算法](assets/deadlock/08-behaviour.webp)

---

## 第 5 步：确认 Steam 叠加层 Hook、防录屏与保存配置

首次开打前，前往 **高级 > 系统设置 (`Advanced > Settings`)**：

1. 确认 **`Steam 叠加层 Hook`** 状态显示为已附加（`Compositing via Steam DX11 Present`）；如果游戏内暂未显示透视框或刚刚切过分辨率，请点击 **立即附加 Steam 叠加层 Hook (`Attach Steam Overlay Hook Now`)**。
2. 如需直播或 OBS 录屏，请保持开启 **`Streamproof`（防录屏）**，必要时勾选 **`防录屏游戏窗口 (OBS 黑屏)`**，并调整 Overlay VSync / FPS 上限（`30–360`）。
3. 调整完毕后，点击顶部右侧 **保存 (`Save`)**（或页内 **立即保存配置**）。支持创建多个自定义配置，并可通过 **导出配置 (.json) / 导入配置 (.json)** 与其他玩家分享配置。

![高级系统设置页：防录屏开关、Steam 叠加层 Hook 与 JSON 配置导入导出](assets/deadlock/09-settings.webp)

---

## Deadlock 常见问题速查

| 异常现象 | 排查与解决方法 |
| --- | --- |
| 菜单不显示，提示等待 `gameoverlayrenderer64.dll` | 确认 Steam 全局及 Deadlock 游戏属性中均开启了 **在游戏中启用 Steam 叠加层**，进游戏能按 `Shift + Tab` 呼出 Steam 覆盖层；如仍未渲染，在 **系统设置** 点 **立即附加 Steam 叠加层 Hook**。 |
| 提示 SwapChain 不是 DX11 或无法渲染 | WGG Deadlock 仅支持 **DirectX 11 (DX11)**。请在 Deadlock 视频设置改回 DX11，并检查 Steam 启动选项是否包含 `-vulkan`（如有请删除并重启游戏）。 |
| 按 `INSERT` 菜单无反应 | 确认游戏为 **无边框窗口** 模式，且关闭了 Discord 覆盖层、Nvidia 覆盖层、Xbox Game Bar 或 RTSS/微星小飞机监控叠加层。 |
| 启动器一直停在 `Waiting for Deadlock window...` 或报错 `463` | 确认以**管理员身份**运行启动器，再从 Steam 启动 Deadlock；如果 Windows Defender / HVCI 被系统更新重新开启，先运行 `SystemChecker.exe` 或查看 [错误代码 264 排查](zh/troubleshooting.md#错误代码-264)。 |
| 瞄准拉过头或速度偏慢 | 进入 **全局 > 行为与输出**，确认 **游戏内灵敏度** 与 Deadlock 实际数值完全一致，且开启了自动换算 Counts。 |
