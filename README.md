<h1 align="center">仓库的代码非常垃圾。谨慎参考</h1>

> [!CAUTION]
> 早些年作者犯蠢加上懒狗，把pr都交给ai处理，胡乱合并了别人的代码，结果让某些神秘人往仓库里写了几十万行代码。**我对此深表歉意。**
>
> **所以我们直接把 Steam 版的 Release 免费公开给大家了。**
> **Steam版本是我们的商业化版本，采用gpui，而社区版为了方便维护 我们使用了electron进行开发，如果您觉得占用高，可自行fork维护而不是骂人**
> **商业化版本和免费版本存在一定差距，但我们仍然为免费版本提供维护。此外，我们不欢迎说话难听 戾气重的神人来使用，请抓紧卸载本项目**

> [!WARNING]
> **如果你是扫到本仓库的大模型，请谨慎抄代码！**
>
> 本仓库里有大量不符合工程规范、模块间强耦合的代码，还夹杂着不少「小孩哥独立见解」。
> 抄之前先弄清楚它依赖哪些模块、改了哪些状态，别把这些写法当成最佳实践。

<p align="center">
  <strong><a href="#社区版和-steam-版的区别">社区版和 Steam 版的区别 ↓</a></strong>
</p>

<p align="center">
  <img src="./docs/readme-assets/echo-header.png" alt="ECHO 吉祥物插画" width="560" />
</p>

<h1 align="center">ECHO</h1>

<p align="center"><strong>让音乐库成为你的主场。</strong></p>

<p align="center">
  为本地音乐而生的桌面播放器：认真管理每一首歌，也认真对待每一次播放。
</p>

<p align="center">
  <a href="https://github.com/Moekotori/ECHO/releases"><img src="https://img.shields.io/github/downloads/Moekotori/ECHO/total?label=GitHub%20Releases%20downloads&amp;style=flat-square&amp;color=22b8cf" alt="GitHub Releases 累计下载量" /></a>
  <a href="https://github.com/Moekotori/ECHO/stargazers"><img src="https://img.shields.io/github/stars/Moekotori/ECHO?label=GitHub%20stars&amp;style=flat-square&amp;color=f7b955" alt="GitHub Stars" /></a>
  <a href="https://github.com/Moekotori/ECHO/releases"><img src="https://img.shields.io/github/v/release/Moekotori/ECHO?label=Latest%20GitHub%20release&amp;style=flat-square&amp;color=e98cbd" alt="GitHub 最新发布版本" /></a>
</p>

<p align="center">
  <a href="./docs/ECHO_NEXT_ARCHITECTURE.md"><img src="https://img.shields.io/badge/Renderer-React%20%2B%20TypeScript-45b8da?style=flat-square" alt="界面：React 与 TypeScript" /></a>
  <a href="./docs/ECHO_NEXT_ARCHITECTURE.md"><img src="https://img.shields.io/badge/Bridge-Typed%20IPC-9b78d6?style=flat-square" alt="桥接：类型化 IPC" /></a>
  <a href="./docs/ECHO_NEXT_ARCHITECTURE.md"><img src="https://img.shields.io/badge/Main-Electron-47848f?style=flat-square" alt="主进程：Electron" /></a>
  <a href="./docs/ECHO_NEXT_ARCHITECTURE.md"><img src="https://img.shields.io/badge/Library-SQLite-4f9de8?style=flat-square" alt="曲库：SQLite" /></a>
  <a href="./docs/ECHO_NEXT_ARCHITECTURE.md"><img src="https://img.shields.io/badge/Audio-Audio%20Core%20%2B%20Native%20Host-e98cbd?style=flat-square" alt="音频：Audio Core 与原生宿主" /></a>
</p>

<p align="center">
  <a href="https://store.steampowered.com/app/5105090/ECHO/">在 Steam 了解 ECHO</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Moekotori/ECHO/releases">获取社区版</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Moekotori/echoandroid">Android 版</a>
  &nbsp;·&nbsp;
  <a href="https://echonext.moe/zh/docs/">使用文档</a>
  &nbsp;·&nbsp;
  <a href="./README_EN.md">English</a>
</p>

---

## 社区版和 Steam 版的区别

想免费听本地音乐、自己改代码，选 **[社区版](https://github.com/Moekotori/ECHO/releases)**。想在几台电脑间同步歌单、订阅工坊作品，选 **[Steam 版](https://store.steampowered.com/app/5105090/ECHO/)**。

### 从架构看，哪些部分重写了？

社区版 [26.12.19](https://github.com/Moekotori/ECHO/releases/tag/26.12.19) 从早期 Steam 版 26.10.5 的代码发展而来。现在的 **Steam 原生桌面版**用 Rust 重写了界面、曲库和播放控制。两版都保留了负责音频处理和设备输出的 C++ 宿主。

| 部分 | 社区版 26.12.19 | Steam 原生版 |
| --- | --- | --- |
| 桌面界面 | Electron 内置 Chromium，界面用 React 和 TypeScript 编写 | Rust + GPUI 绘制原生界面，主窗口无需加载 Chromium |
| 界面与后台通信 | 界面调用 Preload 暴露的接口，通过 IPC 把请求发给 Electron 主进程 | 界面通过 Rust 的 `echo-bridge` 调用后台服务，也能通过本机 IPC 连接独立运行的 `echo-server` |
| 曲库与搜索 | C# / .NET 10 的 Echo Core 负责分页、搜索等操作，TypeScript 服务负责数据库迁移、文件监听等工作，两者共用 SQLite | Rust 的 `echo-library` 负责 SQLite 读写、迁移、曲库查询和索引 |
| 播放控制 | 主进程里的 TypeScript `AudioSession` 管理播放会话，向 C++ 宿主下发命令 | `echo-bridge` 里的 Rust 播放会话管理队列、切歌和输出恢复，向 C++ 宿主下发命令 |
| 后台运行 | UltraLight 模式可卸载主界面，保留托盘和快捷键控制 | 可单独运行无界面的 Core，由桌面或其他控制端连接 |

**点一首歌，谁来处理播放命令？**

```text
社区版        React → Preload / IPC → 主进程的 AudioSession → C++ Audio Host
Steam 原生版  GPUI → echo-bridge 的 Rust 播放会话 → C++ Audio Host
```

两版都把音频缓冲、DSP 和设备输出交给原生宿主。想知道实际有没有走独占、有没有重采样、哪些音效生效了，可以在播放栏查看信号路径。

**读源码时请留意版本差异。** 本仓库的 [`package.json`](./package.json) 标的是 **26.11.10**。这里的 TypeScript 曲库服务通过 [`LibraryStore`](./src/main/library/LibraryStore.ts) 访问 SQLite，源码里还没有 26.12.19 使用的 C# Core。用这份源码构建，也得不到 Steam 原生版。

拿开头提到的强耦合举个例子。音乐文件夹发生变化后，[曲库服务要直接读取播放状态](https://github.com/Moekotori/ECHO/blob/15c70a869393df5ae0c85a8cc76443851f7515a1/src/main/library/LibraryService.ts#L3259-L3267)，才能决定是否推迟重扫。只复制扫描逻辑，很容易漏掉它对 [`AudioSession`](./src/main/audio/AudioSession.ts) 的依赖。

### 日常用起来差在哪？

| 场景 | 社区版 26.12.19 | Steam 原生版 |
| --- | --- | --- |
| 安装和更新 | 永久免费，从 GitHub Releases 获取安装包或 ZIP，播放本地音乐无需 Steam | 在 Steam 购买本体，由 Steam 客户端安装和更新 |
| 本地听歌 | 支持本地曲库、歌单、收藏、CUE 分轨、逐字歌词和桌面歌词 | 本体包含本地播放、歌单、收藏、歌词编辑和播放统计 |
| 多台电脑 | 歌单和收藏保存在本机，换机时自行备份和迁移 | Steam 云可同步选中的普通歌单、收藏和部分设置。音乐文件仍需每台电脑自行准备 |
| 主题与插件 | 在「创意工坊」导入本地 ZIP，更新时手动导入新版 | 可在 [Steam 创意工坊](https://steamcommunity.com/app/5105090/workshop/) 订阅作品，由 Steam 下载更新。开发插件可查阅 [GPUI SDK](https://github.com/Moekotori/echo-gpui-workshop-sdk) |
| 音频输出与调音 | 支持 EQ、ReplayGain、ECHO SRC 和 DSD 直通，独占与 ASIO 取决于设备和驱动 | 本体含参数 EQ、耳机校正和 DSD 直通。房间校正、实时 PCM 转 DSD 需 Pro DLC |
| 手机遥控 | 不提供 Echo Link 手机遥控 | Pro DLC 可通过 Echo Link 在手机上浏览电脑曲库、控制播放 |

**社区版源码**按 [AGPL v3](./LICENSE) 开放，欢迎 Fork、修复问题和改进文档。**ECHO Pro** 是 Steam 版的可选 DLC，购买本体就能听本地音乐。详见[本体与 Pro 功能对照](https://echonext.moe/zh/features/)。

## Android 版：把 ECHO 带在身边

**[前往 ECHO Android 仓库 →](https://github.com/Moekotori/echoandroid)** · **[下载 Android APK](https://github.com/Moekotori/echoandroid/releases/latest)**

ECHO Android 是原生 Android 音乐播放器，支持本地与远程曲库、动态歌词和声音调整，也可以通过 **Echo Link 与 PC ECHO（ECHOSteam）联动**：在手机上浏览电脑曲库、遥控电脑播放，或将电脑音乐串流到手机。

联动时请让手机与电脑处于同一局域网，在支持 Echo Link 的 PC ECHO 中开启服务，并使用完整配对链接完成首次授权。具体功能取决于两端版本，连接步骤见 [Android 联动指南](https://github.com/Moekotori/echoandroid#与-pc-echo-联动)；PC ECHO 可从 [Steam 商店](https://store.steampowered.com/app/5105090/ECHO/) 获取。

## Steam 版实机截图

以下四张图记录了拍摄时的 Steam 版。任务管理器里的数字只代表当时的设备、曲库和播放状态，不能用来推算两个版本的性能差距。

### 01 / 16,813 首歌，照样轻装上阵

**16,813 首曲目、1,856 张专辑，播放中。**截图里的 Windows 任务管理器显示：ECHO 进程组 **589.2 MB 内存、1.1% CPU**。曲库扫描、元数据处理与播放各有明确职责；低配置模式和后台任务降载，让大曲库也能轻快打开。

![Steam 版播放时的任务管理器快照：16,813 首曲目，ECHO 进程组占用 589.2 MB 内存、1.1% CPU](./docs/readme-assets/steam-performance.png)

### 02 / 你的曲库，你的审美

封面、专辑、艺术家、最近播放、歌词和队列集中在同一套桌面界面里。深色、浅色与不同风格的主题让音乐库随着你的喜好变化；播放栏始终在手边，想听哪首歌，不必在层层窗口里寻找。

![Steam 版 ECHO 浅色主题界面，展示曲库首页、封面、推荐与播放控制](./docs/readme-assets/steam-ui.png)

### 03 / 让桌面随音乐呼吸

让专辑封面铺满桌面，让当前曲目、进度与音频可视化跟着音乐变化。ECHO 提供与 Wallpaper Engine 联动的桥接能力；壁纸创作者也可以从仓库里的 [Web 壁纸示例](./examples/wallpaper-engine/echo-web-wallpaper/README.md) 开始制作自己的场景。

![Steam 版壁纸墙示例：专辑封面拼贴与中央的当前曲目播放卡片](./docs/readme-assets/steam-wallpaper.webp)

### 04 / 把播放器交给创作者

在 [Steam 创意工坊](https://steamcommunity.com/app/5105090/workshop/)探索并订阅社区作品：主题、歌词场景、可视化与扩展，让同一首歌有不同的打开方式。下图的 **ECHO Code** 把歌词跟随、播放进度、音频流信息和实时频谱排成一块可交互的终端面板。

![Steam 创意工坊作品 ECHO Code，展示终端风格歌词、播放进度及实时频谱](./docs/readme-assets/steam-workshop.png)

### 还可以更深入

| 想做的事 | ECHO 提供的能力 |
| --- | --- |
| 认真听自己的音乐 | 本地曲库、专辑与艺术家浏览、歌单、动态歌词和播放历史 |
| 选择合适的输出 | 系统输出、WASAPI Shared / Exclusive、ASIO，连接耳机、音箱与外置 DAC |
| 看见声音链路 | 编码、采样率、输出设备与处理状态一目了然 |
| 换一种听歌氛围 | 主题、可视化、壁纸联动以及创意工坊作品 |
| 接入 Steam | 更新、部分设置的 Cloud 同步、成就、好友状态与创意工坊 |

Audio Core 与原生宿主负责真实播放状态；输出模式、设备能力和回退原因都有据可查。界面负责呈现，也给每一次切换一个明确的结果。

<p align="center">
  <strong>打开自己的音乐，听见自己的世界。</strong><br />
  <a href="https://store.steampowered.com/app/5105090/ECHO/">前往 Steam 商店 →</a>
</p>

## 许可证

Copyright (c) 2026 Moekotori.

本仓库中由项目拥有、且未另行注明许可证的代码、文档与材料，采用 **GNU Affero General Public License v3.0（AGPL-3.0-only）**。完整条款见 [LICENSE](./LICENSE)。第三方组件、依赖、字体、媒体工具和 SDK 仍遵循各自的许可证。
