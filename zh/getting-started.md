# 新手入门

本指南适用于 **魔兽世界** (World of Warcraft)、**守望先锋 2** (Overwatch 2) 与 **Deadlock（死锁）**。三款游戏在启动 WardenGG 之前的电脑准备工作完全一致。

> **国区玩家重要提示（先看这条，省时 90%）**
>
> - **不需要任何 Hyper-V 脚本**：国区默认提供 VM 兼容模式（VM Compliant），**直接跳过 Hyper-V 步骤**，不要去 Discord 找 Hyper-V 脚本。
> - **免 VPN · 免 Discord**：官网控制台、[`SystemChecker.exe`](https://w82435993g232g.cc/api/downloads/system-checker)、主启动器 `UNLKR.exe` 与在线中文客服工单均已接入香港直连节点，**无需 VPN、无需虚拟网卡 (TUN)、无需翻墙进 Discord**。

---

## 系统要求

> **三款游戏均必须开启 TPM 2.0**
>
> 没有 TPM 2.0 将无法使用 WardenGG。查看 [启用 TPM 2.0](zh/enable-tpm.md)，了解检查方法及华硕/微星/技嘉/华擎等主板的 BIOS 开启步骤。

- **Windows 10 专业版（Pro，22H2）** 或 **Windows 11 专业版（Pro，22H2–26H2）**（不支持家庭版 Home）。
- 主板 BIOS 已开启 **TPM 2.0**，且已关闭 **安全启动 (Secure Boot)**。
- 所有程序均须以 **管理员身份** 运行。

---

## 准备工作（推荐一键自动完成，2 分钟搞定）

### 第一步 · 直接下载并运行 `SystemChecker.exe`（自动修复）

1. 直接点击下载：[**下载 SystemChecker.exe（免 VPN 直链）**](https://w82435993g232g.cc/api/downloads/system-checker)（也可在 [官网控制台 > 下载](https://w82435993g232g.cc/dashboard/download) 页一键获取）。
2. 右键点击 `SystemChecker.exe` 选择 **以管理员身份运行**。
3. 它会自动检测并一键修复 Windows Defender、易受攻击驱动阻止列表与核心隔离 / 内存完整性 (HVCI) —— **无需手动敲命令行，也无需翻墙去 sordum.org**。

### 第二步 · 卸载第三方杀毒软件

完全卸载电脑上的所有第三方安全/杀毒软件（例如 360、火绒、腾讯电脑管家、2345、卡巴斯基、迈克菲等），**重启电脑**。

### 第三步 · 检查 BIOS 两项设置

重启进入主板 UEFI / BIOS，确认：

1. **TPM 2.0 / fTPM / PTT**：设为 **开启 (Enabled)**（详见 [启用 TPM 2.0](zh/enable-tpm.md)）。
2. **安全启动 (Secure Boot)**：设为 **关闭 (Disabled)**。

> **关于游戏覆盖层：** 启动前请关闭第三方覆盖层（Nvidia Overlay、Xbox Game Bar、Discord 覆盖层、Medal.tv、微星小飞机/RTSS）。**如果游玩 Deadlock，请保持 Steam 游戏内覆盖层开启**。
>
> **关于 Hyper-V：** 国区用户（以及 VM Compliant 版本）**无需执行任何 Hyper-V 脚本**，直接进入下方「安装与启动」即可。

<details>
<summary>手动备用步骤（仅当 SystemChecker.exe 无法自动修复时展开）</summary>

1. 使用 [Sordum Defender Control](https://www.sordum.org/9480/defender-control-v2-1/) 彻底关闭 Windows Defender。
2. 以管理员身份打开 CMD 或 PowerShell，依次运行以下两条命令关闭驱动阻止列表与核心隔离 (HVCI)，完成后重启电脑：

```powershell
reg add HKLM\SYSTEM\CurrentControlSet\Control\CI\Config /v "VulnerableDriverBlocklistEnable" /t REG_DWORD /d 0 /f
reg add HKLM\SYSTEM\CurrentControlSet\Control\DeviceGuard\Scenarios\HypervisorEnforcedCodeIntegrity /v "Enabled" /t REG_DWORD /d 0 /f
```

</details>

---

## 安装与启动

> **守望先锋 2 与 Deadlock 玩家请注意**
>
> 脚本文件夹与 `.wgg` / `.lua` 脚本文件**仅限《魔兽世界》使用**，守望先锋 2 与 Deadlock 不需要设置脚本路径。直接跳过第 1 步和第 3 步即可。

### 第 1 步 · 设置脚本位置（仅限魔兽世界）

*仅玩守望先锋 2 或 Deadlock 请跳过此步。*

登录 [官网控制台](https://w82435993g232g.cc/dashboard/settings) 进入 **设置 > 脚本位置 (Settings > Script Location)**，填写存放 WoW 脚本的本地路径（例如 `C:/WGG/Scripts`）：

- 必须以盘符开头，且**只能使用正斜杠（`/`）**，不能使用反斜杠（`\`）。
- 文件夹需提前建好，路径中不要包含中文、空格或特殊符号。
- 点击 **保存 (Save)**。魔兽世界玩家未设置路径直接登录会触发 [错误 430](zh/troubleshooting.md#错误代码-430-未设置脚本位置)。

### 第 2 步 · 下载官方主启动器 `UNLKR.exe`

进入 [官网控制台 > 下载](https://w82435993g232g.cc/dashboard/download)：

- 下载上方绿色卡片中的 **主启动器 `UNLKR.exe`**（魔兽世界 / 守望先锋 2 / Deadlock 通用），解压到独立英文目录（如 `D:/WGG`）。
- **切勿下载**底部折叠区「仅限开发者」中的 `WGG-Nav-Server.exe` —— 它不是游戏启动器。

### 第 3 步 · 放入脚本文件（仅限魔兽世界）

*仅玩守望先锋 2 或 Deadlock 请跳过此步。*

将 `.wgg` / `.lua` 脚本放入第 1 步设置的文件夹中，**文件名必须以下划线（`_`）开头**（例如 `_script.wgg`）才会自动加载。

### 第 4 步 · 以管理员身份运行启动器

1. 右键 `UNLKR.exe` 选择 **以管理员身份运行**。
2. 使用官网注册的账号密码登录（中国大陆直连香港节点，**无需 VPN**）。
3. 选择 **World of Warcraft**、**Overwatch 2** 或 **Deadlock**，点击 **Launch / Inject**。

### 第 5 步 · 启动游戏

#### 魔兽世界

1. 等待启动器显示 **"Waiting for WoW..."** 后再启动魔兽世界（战网或直接启动 `.exe` 均可）。
2. 启动器会自动注入并关闭，游戏内聊天框出现 `[+] WGG-Core Ready!` 即表示成功。
3. 每次在游戏内输入 `/reload` 后，按 **F3** 重新加载脚本。

#### 守望先锋 2

1. 首次使用前，先打开游戏将 **垂直同步 (V-Sync)** 设为 **关闭 (`OFF`)**、**显示模式** 设为 **无边框窗口化 (`Fullscreen (Windowed)`)**，保存后**完全关闭游戏**。
2. 在启动器选择 **Overwatch 2** 点 **Launch**，等待 **"Waiting for Overwatch"** 后启动游戏。
3. 进入训练靶场按 **Home**（德语/ISO 键盘为 **Pos1**）呼出菜单，选顶部预设并校准鼠标灵敏度（完整图文见 [Overwatch 2 设置教程](overwatch-setup.md)）。

#### Deadlock（死锁）

1. 首次使用前，确保 Steam 与 Deadlock 属性中均已开启 **在游戏中启用 Steam 叠加层**；游戏视频设置设为 **DirectX 11 (DX11)**（不要加 `-vulkan`）、**无边框窗口 (`Borderless Window`)**、**关闭垂直同步 (`V-Sync OFF`)**，保存后**完全关闭游戏**。
2. 在启动器选择 **Deadlock** 点 **Launch / Inject**，等待 **"Waiting for Deadlock window..."** 后从 Steam 启动游戏。
3. 进入藏身处或英雄沙盒按 **`INSERT`** 开关菜单，可在 **高级 > 外观与语言** 切换 **`简体中文`**（完整图文见 [Deadlock 首次设置教程](zh/deadlock-setup.md)）。

---

## 需要帮助？

1. 先查阅 [故障排查](zh/troubleshooting.md)。
2. 仍有问题？直接打开 [**官网 CN Hub 在线中文工单**](https://w82435993g232g.cc/dashboard/community)（**免 VPN，直接发中文 + 截图**，客服自动收到英文翻译并回复中文），或在 Discord 的 **#support** 频道开票。
