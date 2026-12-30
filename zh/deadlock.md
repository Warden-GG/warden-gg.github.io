# Deadlock External 中文文档

**WGG Deadlock External（死锁外挂辅助）** 的系统要求、Steam 叠加层设置与首次校准指南。

## 快速开始

1. **首次在这台电脑使用 WardenGG？** 请先完成与魔兽世界、守望先锋 2 共用的电脑准备步骤：[新手入门（系统要求与准备工作）](zh/getting-started.md#准备工作)（Windows 10/11 专业版 22H2–26H2、开启 TPM 2.0、关闭 Defender 与杀毒软件、禁用驱动阻止列表与 HVCI、关闭安全启动）。**Deadlock 不需要手动创建脚本文件夹或脚本文件。**
2. **准备启动游戏？** 按照 [Deadlock 首次设置图文教程](zh/deadlock-setup.md) 完成 Steam 叠加层开启、DX11 无边框窗口、启动器注入、菜单简体中文切换与 Source 2 灵敏度校准。

## 功能菜单说明

| 菜单分组 | 标签页名称 | 主要功能说明 |
| --- | --- | --- |
| 英雄方案 | **自瞄**、**目标优先级**、**灵魂球与扳机**、**英雄与技能**、**战术警报** | 弹道/重力预测与 23 种骨骼锁敌、14 种智能目标规则、灵魂球反补/正补辅助（Soul Orb Assist）、44 套高分玩家自动技能预设、中立 Boss（Mid-Boss）与敌方大招预警。 |
| 显示 | **视觉透视**、**世界与小地图** | 物理可见性检测（VisCheck 蓝红变色）、骨骼、56 位英雄头像与技能冷却条、Midtown 战术小地图与野区/Mid-Boss 刷新计时。 |
| 全局 | **行为与输出**、**驱动与输出** | 5 种行为模式与 11 种拟人运动算法（含 Advanced Human / Hybrid PID / Shuwu 等）、6 种开火策略、Source 2 鼠标灵敏度换算（`2604.52 / sens`）及 `WGG_Driver` 状态。 |
| 高级 | **系统设置**、**外观与语言** | Steam 叠加层 Hook 检测与一键附加、防录屏（Streamproof / OBS 游戏窗口黑屏）、VSync 与帧率上限（30–360）、档案/JSON 配置导入导出，以及 **`English / Deutsch / 简体中文`** 界面切换。 |

![WGG Deadlock 菜单概览：自瞄、弹道预测与搜索框](assets/deadlock/01-aim.webp)

## 获取技术支持

如果在设置中遇到问题，请在官网控制台的 **CN Hub** 直接提交中文工单（支持中英自动翻译与粘贴截图），或在 Discord 的 **#support** 频道开票，附上：

1. 游戏名称（`Deadlock`）以及 `winver` 系统版本号。
2. 游戏内按 `Shift + Tab` 是否能打开 Steam 叠加层，以及 **高级 > 系统设置** 中 `Steam 叠加层 Hook` 显示的状态。
3. 裁剪掉个人账号名称与本地路径的截图。
