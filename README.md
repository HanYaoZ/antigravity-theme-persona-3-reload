<div align="center">
  <img src="assets/logo.svg" alt="Persona 3 Reload Theme Logo" width="108" height="108" />
  <h1>Persona 3 Reload · Antigravity UI Theme</h1>
  <p>
    <strong>为 Google Antigravity 桌面端打造的《女神异闻录 3 Reload》高还原动态主题插件包</strong><br />
    <em>Luminous Sea of Souls cobalt UI, 20fps animated underwater Makoto Yuki wallpapers, plus Dark Hour &amp; Velvet Room presets.</em>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Antigravity_App-v2.42.0%2B-1CE0FF?style=flat-square&labelColor=0D3075" alt="Antigravity App v2.42.0+" />
    <img src="https://img.shields.io/badge/Presets-4_Themes_(Dark_%26_Light)-FF6482?style=flat-square&labelColor=0D3075" alt="4 Theme Presets" />
    <img src="https://img.shields.io/badge/Contrast-WCAG_AA_Verified-3DFFBA?style=flat-square&labelColor=0D3075" alt="WCAG AA Verified" />
    <img src="https://img.shields.io/badge/License-MIT_(Config_%26_SVG)-FFE055?style=flat-square&labelColor=0D3075" alt="MIT License" />
  </p>
</div>

---

## 视觉预览 / Previews

### 聊天界面 · Sea of Souls（Dark 主推模式）
全屏蓝调水下结城理动态循环 + 悬浮绯红全息碎片 + 右侧官方 `P3 / PERSONA 3 / RELOAD` Logo + 半透明深海钴蓝玻璃编辑区，无窄框遮挡且正文清晰耐读。

![Sea of Souls Chat Preview](docs/previews/preview-sea-of-souls.png)

### 首页界面 · Home View（重构图防遮挡动图）
针对 Antigravity 首页底部系统渐隐遮罩与隐藏左侧栏后的宽屏裁切专门向上重构图，保证右上角 `P3R` Logo 留白自然不顶边、左下侧结城理青瞳与耳机清晰呈现。

![Home View Preview](docs/previews/preview-home-view.png)

### 全套衍生预设 · Light / Dark Hour / Velvet Room
同插件内置共 **4 个主题文件（3 套预设名称）**，随时一键切换：

![P3R Variant Presets Preview](docs/previews/preview-variants.png)

---

## 核心特性 / Features

* **1:1 还原 P3R 水下菜单动态体验**：内含 1280×720 · 20 fps · 133 帧无缝循环动态 WebP（聊天区 `p3r-chat-loop.webp` 与首页专用重构图 `p3r-home-loop.webp`），完整还原结城理倒沉水中、水波光影、气泡上升、悬浮绯红碎片与右侧官方 `P3R` Logo。
* **全屏无框 + 平衡耐读设计**：对原始白底画面做了 P3R 水下青蓝吸收滤镜润色，去掉中间硬框遮罩，仅保留无框丁达尔水下光束与边缘微动碎片；全画面任意位置文字对比度均超过 **WCAG AA**（正文对背景 `11.84:1`，底部半透明输入框对文字 `> 10:1`）。
* **半透明玻璃输入框与用户气泡**：底部编辑区与用户消息卡片采用带透明度的 P3R 钴蓝玻璃色（`#0B296BB3`）配电光青描边（`#45E8FF8C`），让水下波光与人物动态自然透出。
* **全套 18 项 Prism 代码语法高亮**：关键字采用 P3R 选中态绯红（`#FF5E7E`）、函数电光青（`#1CE0FF`）、字符串海沫绿（`#68FFD0`）、常量满月金（`#FFE055`）、类型冰青（`#80FCFF`）。
* **一包多套 P3R 主题预设**：除主推的 **Sea of Souls（深/浅双模式自动配对）** 外，还附带原创 60fps CSS 动画 SVG 的 **Dark Hour（影时间）** 与 **Velvet Room（天鹅绒房间）**，并全部适配系统减弱动态偏好（`prefers-reduced-motion: reduce`）。
* **轻量体积**：整个插件完整打包（含 2 份 HD 动态 WebP + 9 份动画 SVG + 4 套主题配置）仅约 **5.35 MiB**，零外部网络依赖，完全离线本地加载。

---

## 内置主题预设 / Included Presets

| 预设名称（Preset Label） | 模式 | 视觉风格 | 主背景 / 主色 / 强调红 | 壁纸配置 |
| :--- | :---: | :--- | :--- | :--- |
| **`Persona 3 Reload`** | Dark | 明亮深海钴蓝 · 水下菜单 | `#0D3075` / `#1CE0FF` / `#FF6482` | 首页 & 聊天结城理动态 WebP + 无框水光 SVG |
| **`Persona 3 Reload`** | Light | 月光馆白昼 · 海滨清透 | `#F2F8FF` / `#006FE0` / `#D91A46` | 浅蓝水下结城理动态 WebP + 无框日光 SVG |
| **`Persona 3 Reload · Dark Hour`** | Dark | 影时间 · 暗绿黑 + 满月金 | `#061D17` / `#2DFF9C` / `#FF5E7E` | 原创动态满月 XII 钟盘 + 塔尔塔罗斯迷雾 SVG |
| **`Persona 3 Reload · Velvet Room`** | Dark | 天鹅绒房间 · 宝蓝 + 烫金 | `#0B1648` / `#F2C96B` / `#FF6B86` | 原创金色塔罗法阵 + 蓝色荧光蝴蝶 SVG |

> **提示**：`Persona 3 Reload` 同时提供 Dark 与 Light 两个模式文件并共用同一个预设名；如果你在 Antigravity 中开启了「跟随系统深浅色」，白昼与夜晚之间会自动平滑切换，不会退回默认主题。

---

## 安装方法 / Installation

> **环境要求**：**Google Antigravity Desktop App v2.42.0 及以上版本**（自定义 UI 主题插件需放置在全局插件目录 `~/.gemini/config/plugins/` 下）。

### 方法一：Git 一键安装（推荐）

打开终端，直接将本仓库克隆到 Antigravity 的全局插件目录：

**Windows (PowerShell)：**

```powershell
git clone https://github.com/HanYaoZ/antigravity-theme-persona-3-reload.git "$env:USERPROFILE\.gemini\config\plugins\persona-3-reload"
```

**macOS / Linux：**

```bash
git clone https://github.com/HanYaoZ/antigravity-theme-persona-3-reload.git ~/.gemini/config/plugins/persona-3-reload
```

后续想要获取更新，只需进入该目录执行 `git pull` 即可热刷新。

### 方法二：手动下载 ZIP 安装

1. 点击本页面右上角绿色的 **`Code` → `Download ZIP`** 下载压缩包。
2. 解压后将文件夹重命名为 **`persona-3-reload`**（确保文件夹内直接包含 `plugin.json`、`themes/` 和 `assets/`，不要多套一层目录）。
3. 将整个 `persona-3-reload` 文件夹移动到全局插件目录：
   * **Windows**：`C:\Users\<你的用户名>\.gemini\config\plugins\persona-3-reload`
   * **macOS / Linux**：`~/.gemini/config/plugins/persona-3-reload`

---

## 启用与切换 / Usage

1. 打开 **Antigravity 桌面端**，在左侧栏进入 **Plugins → Installed**（若刚刚新装的目录暂未出现在列表里，刷新界面或重启一次客户端即可发现）。
2. 找到 **Persona 3 Reload** 插件卡片点进去，在 **Themes** 栏下选择你喜欢的预设，点击 **Apply** 即可立即生效。
3. 之后可以随时在 **Settings → Appearance → Preset** 中：
   * 在 **`Persona 3 Reload`**、**`Persona 3 Reload · Dark Hour`**、**`Persona 3 Reload · Velvet Room`** 之间自由切换；
   * 切换 **Dark / Light / System** 外观模式；
   * 调节 **Conversation width（对话宽度）** 或开启 **Strong contrast（强对比度）**；
   * 随时一键恢复为 **`Default`** 默认主题。

---

## 进阶自定义 / Customization

所有主题文件均采用 JSONC 格式（支持注释与尾逗号），修改保存后 Antigravity 会自动热刷新（若当前界面未立即重绘，在 **Settings → Appearance → Preset** 中切一下预设再切回即可）：

* **调节聊天背景可见度**：编辑 `themes/persona-3-reload-dark.json` 中的 `wallpapers.chat.opacity`（当前为 `0.50`，推荐范围 `0.38` – `0.65`）。
* **调节底部编辑区 / 用户卡片透明度**：编辑 `seeds.card` 的末两位十六进制 Alpha 值（当前为 `#0B296BB3` ≈ 70% 不透明；改更通透可用 `99` ≈ 60%，改更稳重可用 `CC` ≈ 80%）。
* **切换为纯矢量 XII 钟盘首页壁纸**：仓库内额外保留了纯 CSS 动画的 `assets/p3r-home-dark.svg` 与 `assets/p3r-home-light.svg`（包含动态走动的影时间 XII 满月钟盘与 `MEMENTO MORI` 暗纹），只需把 `themes/persona-3-reload-dark.json` 中 `wallpapers.home.src` 改为 `"assets/p3r-home-dark.svg"` 即可切换。

---

## 目录结构 / Directory Structure

```text
persona-3-reload/
├── plugin.json                        # 插件清单与元信息
├── README.md                          # 项目说明文档
├── LICENSE                            # MIT 协议（配置与原创 SVG 部分）
├── themes/
│   ├── persona-3-reload-dark.json     # Sea of Souls 深色主题（主推）
│   ├── persona-3-reload-light.json    # Gekkoukan Daylight 浅色主题
│   ├── persona-3-reload-dark-hour.json# Dark Hour 影时间主题
│   └── persona-3-reload-velvet.json   # Velvet Room 天鹅绒房间主题
├── assets/
│   ├── logo.svg                       # 插件图标
│   ├── p3r-chat-loop.webp             # 聊天区 1280×720 20fps 水下结城理 + P3R Logo 动图
│   ├── p3r-home-loop.webp             # 首页专用重构图 1280×720 20fps 动图
│   ├── p3r-chat-column-dark.svg       # 深色聊天无框水光/碎片动画叠层
│   ├── p3r-chat-column-light.svg      # 浅色聊天无框水光/碎片动画叠层
│   ├── p3r-home-dark.svg              # 备选：深色纯矢量动态 XII 钟盘首页壁纸
│   ├── p3r-home-light.svg             # 备选：浅色纯矢量动态钟盘首页壁纸
│   ├── p3r-home-darkhour.svg          # 影时间首页动态 SVG
│   ├── p3r-chat-darkhour.svg          # 影时间聊天动态 SVG
│   ├── p3r-home-velvet.svg            # 天鹅绒房间首页动态 SVG
│   └── p3r-chat-velvet.svg            # 天鹅绒房间聊天动态 SVG
└── docs/
    └── previews/                      # README 预览图
```

---

## 致谢与版权声明 / Credits & Disclaimer

* **游戏原作版权**：《Persona 3 Reload》（女神异闻录 3 Reload）的角色形象、美术设计、标志（Logo）及原版水下动画版权均归 **ATLUS / SEGA** 所有。
* **壁纸素材来源**：本主题中的水下结城理动态循环与官方全息碎片/Logo 改编自 Steam Wallpaper Engine 创意工坊作品 **`[4K60Remake] PERSONA3 P3 Reload 结城理 Yuki Makoto ゆうきまこと`**（Steam Workshop ID: `3148893443`），其部分官方素材源自 `p3re.jp`。
* **使用协议**：本仓库中的主题 JSON 配置、配色方案与原创 SVG 矢量图形遵循 [MIT License](LICENSE) 开源；游戏衍生动态 `.webp` 壁纸仅供粉丝个人学习与非商业美化交流使用，请勿用于任何商业用途。若权利人认为存在侵权，请通过 GitHub Issue 联系作者，我将第一时间处理或移除相关素材。
