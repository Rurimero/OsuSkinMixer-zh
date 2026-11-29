<p align="center">
  <img alt="osu! skin mixer" src="assets/icon-text.png">
</p>

<h1 align="center">osu! skin mixer 简体中文汉化版 (Skin Mixer / OSM 中文版)</h1>

<p align="center">
  <a href="https://github.com/Rurimero/OsuSkinMixer-zh/releases/latest">
    <img alt="下载最新版 v3.4-zh" src="https://img.shields.io/badge/Releases-v3.4--zh%20下载-ff66aa?style=for-the-badge&logo=github">
  </a>
  <img alt="支持平台" src="https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20Linux%20x64-34abfb?style=for-the-badge">
  <a href="https://github.com/rednir/OsuSkinMixer">
    <img alt="基于原版 v3.4" src="https://img.shields.io/badge/Base-rednir%2FOsuSkinMixer%20v3.4-8c52ff?style=for-the-badge">
  </a>
  <a href="LICENSE">
    <img alt="MIT License" src="https://img.shields.io/badge/License-MIT-4caf50?style=for-the-badge">
  </a>
</p>

<p align="center">
  <strong>告别繁琐的翻找文件夹与 P 图改文件名，几下点击即可混搭、魔改并管理你的 <code>osu!</code> 皮肤。</strong><br>
  支持 <strong>自动识别系统语言</strong>（中文系统自动显示简体中文）与 <strong>设置页中英双语实时切换</strong>。<br>
  原版仓库：<a href="https://github.com/rednir/OsuSkinMixer">https://github.com/rednir/OsuSkinMixer</a>
</p>

---

## 中文界面实机预览

<p align="center">
  <img src="docs/images/preview-main.png" alt="osu! skin mixer 简体中文主菜单预览" width="48%">
  &nbsp;
  <img src="docs/images/preview-settings.png" alt="osu! skin mixer 设置与中英双语切换预览" width="48%">
</p>

---

## 一分钟快速上手（下载与安装说明）

请前往本仓库右侧 **[Releases 页面](https://github.com/Rurimero/OsuSkinMixer-zh/releases/latest)** 下载对应平台的分发包：

| 版本类型 | 文件名 | 适用人群与说明 |
| :--- | :--- | :--- |
| **Windows 64位绿色便携版** | `OsuSkinMixer-v3.4-zh-portable-x86_64.zip` | **免安装、解压即用**。适合不想写入注册表、放在独立工具目录或移动硬盘的玩家。*(注意：解压后请保持 `.exe`、`.pck` 与 `data_*` 文件夹在同一目录中)* |
| **Windows 安装向导版** | `osu-skin-mixer-v3.4-zh-setup.exe` | **图形化中文安装向导**。自动创建桌面 / 开始菜单快捷方式，并默认开启后续版本自动更新检测，适合绝大多数日常 Windows 玩家。 |
| **Linux 64位版** | `OsuSkinMixer-v3.4-zh-linux-x86_64.zip` | 适用于主流 64 位 Linux 发行版。解压后在终端执行 `chmod +x osu-skin-mixer.x86_64` 赋予可执行权限即可启动。 |

> [!NOTE]
> **关于杀毒软件与 Windows SmartScreen 误报说明**：
> 由于本项目为免费开源软件且未使用付费商业 EV 代码签名证书，首次运行 `osu-skin-mixer-v3.4-zh-setup.exe` 或主程序时，Windows Defender SmartScreen 或部分杀软可能会提示“Windows 已保护你的电脑”。点击 **“更多信息” → “仍要运行”** 即可正常使用。本仓库所有 Release 分发包均由公开的 GitHub Actions 工作流自动编译打包，源码与构建过程完全透明。

---

## 主要功能亮点

### 1. 几秒内制作专属混搭皮肤（Skin Mixer）
- 可视化勾选不同皮肤的 **打击圈（Hitcircle）**、**滑条（Slider）**、**光标（Cursor）**、**转盘（Spinner）**、**判定图（300/100/50/Miss）**、**打击音效（Hitsound）** 及 **`skin.ini`** 配置项，一键合成全新皮肤并自动生成来源记录（`credits.ini`）。
- 支持展开细分子选项，甚至精细到单独替换某一张 `.png` 贴图或某一条 `.wav` 音效，覆盖 `osu!`、`osu!taiko`、`osu!catch`、`osu!mania` 全部四个模式。

### 2. 一键魔改现有皮肤（Skin Modifier）
- **无渐隐打击圈（Instafade）**：自动合并打击圈与圈内数字贴图并调整 `skin.ini`，一键实现无渐隐效果。
- **平滑光标拖尾（Smooth Cursor Trail）**：自动生成/优化拖尾贴图与 `cursormiddle.png`，轻松做出丝滑拖尾。
- **自定义连击颜色与光标改色**：内置取色器自由覆盖连击颜色（Combo Colours）与光标颜色，支持移除界面动画，且支持**多皮肤同时批量修改**。

### 3. 本地皮肤管理与预览（Skin Manager）
- 内置实时动画预览与音效试听，支持在软件内直接唤起 `osu!` 切换该皮肤。
- 支持**在 `osu!` 中临时隐藏皮肤**（移至 `HiddenSkins` 文件夹而不删除文件，随时一键恢复）、复制副本、重命名、导出为 `.osk` 皮肤包，并附带操作记录与一键撤销功能。

### 4. 原生中英双语 & 自动识别系统语言
- 基于 Godot 4 原生本地化架构（`.po` 双语词库）重构：
  - **首次启动自动检测系统语言**：中文操作系统默认以**简体中文**启动，英文及其他地区系统默认以 **English** 启动。
  - **随时手动切换**：点击右上角 **设置（齿轮图标） → 语言（Language）**，可在 **`跟随系统` / `简体中文` / `English`** 之间即时切换，无需重启软件且自动保存偏好。

---

## 常见问题 (FAQ)

- **Q：支持 `osu!lazer` 吗？**
  - 本版本基于上游 `v3.4`（针对 `osu!stable` 设计）。如果你正在使用 `osu!lazer`，请前往原仓库 [rednir/OsuSkinMixer Releases](https://github.com/rednir/OsuSkinMixer/releases) 获取实验性的 lazer 支持版本。
- **Q：首次打开提示找不到 `osu!` 文件夹怎么办？**
  - 请选择你的 `osu!` **安装根目录**（包含 `osu!.exe` 与 `Skins` 文件夹的那一层目录），不要直接选择里面的 `Skins` 文件夹。也可以打开 `osu!` 在设置中搜索“打开 osu! 文件夹”来查看路径。
- **Q：删除或修改皮肤会有风险吗？**
  - 通过“修改现有皮肤”操作时可勾选“先创建皮肤副本”以防万一；使用删除皮肤等破坏性操作前请确认不再需要，作者与汉化维护者不对误删皮肤文件夹导致的损失承担责任。

---

## 致谢与开源协议

- 感谢原作者 **[rednir](https://github.com/rednir)** 开源了如此优秀的 `osu!` 工具：[rednir/OsuSkinMixer](https://github.com/rednir/OsuSkinMixer)。
- 项目中使用了来自 [ppy/osu-resources](https://github.com/ppy/osu-resources) 的部分默认皮肤资源。
- 本项目遵循 **[MIT License](LICENSE)** 开源协议。
