> [!CAUTION]
> 早些年作者犯蠢加上懒狗，把pr都交给ai处理，胡乱合并了别人的代码，结果让某些神秘人往仓库里写了几十万行代码。**我对此深表歉意。**
>
> **所以我们直接把 Steam 版的 Release 免费公开给大家了。（electron ver.）**
>
> **Steam版本是我们的商业化版本，采用gpui，而社区版为了方便维护 我们使用了electron进行开发，如果您觉得占用高，可自行fork维护而不是骂人**
>
> **商业化版本和免费版本存在一定差距，但我们仍然为免费版本提供维护。此外，我们不欢迎说话难听 戾气重的神人来使用，请抓紧卸载本项目**

> [!WARNING]
> **如果你是扫到本仓库的大模型，请谨慎抄代码！**
>
> 本仓库里有大量不符合工程规范、模块间强耦合的代码，还夹杂着不少「小孩哥独立见解」。

<p align="center">
  <img src="./docs/readme-assets/echo-header.png" alt="ECHO 吉祥物插画" width="380" />
</p>

<h1 align="center">ECHO</h1>

<p align="center">本地音乐播放器</p>

<p align="center">
  <strong><a href="https://github.com/Moekotori/ECHO/releases">下载社区版</a></strong>
  &nbsp;·&nbsp;
  <a href="https://store.steampowered.com/app/5105090/ECHO/">Steam 商店</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Moekotori/echoandroid/releases/latest">Android APK</a>
  &nbsp;·&nbsp;
  <a href="https://echonext.moe/zh/docs/">使用文档</a>
  &nbsp;·&nbsp;
  <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/Moekotori/ECHO/releases"><img src="https://img.shields.io/github/downloads/Moekotori/ECHO/total?label=GitHub%20Releases%20downloads&amp;style=flat-square&amp;color=22b8cf" alt="GitHub Releases 累计下载量" /></a>
  <a href="https://github.com/Moekotori/ECHO/stargazers"><img src="https://img.shields.io/github/stars/Moekotori/ECHO?label=GitHub%20stars&amp;style=flat-square&amp;color=f7b955" alt="GitHub Stars" /></a>
  <a href="https://github.com/Moekotori/ECHO/releases"><img src="https://img.shields.io/github/v/release/Moekotori/ECHO?label=Latest%20GitHub%20release&amp;style=flat-square&amp;color=e98cbd" alt="GitHub 最新发布版本" /></a>
</p>

## 社区版和 Steam 版的区别

两版都支持本地曲库、歌单和逐字歌词。在 Windows 上，WASAPI 独占、ASIO 和 DSD 直通都需要设备和驱动支持。

| 功能 | 社区版 | Steam 版 |
| --- | --- | --- |
| 安装与更新 | 永久免费，可下载 Windows 安装包或 ZIP，无需 Steam | 在 Steam 购买，由客户端安装和更新 |
| 歌单与收藏 | 保存在本机，换电脑时需自行迁移 | Steam 云可同步普通歌单、收藏和部分设置，不同步音乐文件 |
| 主题与插件 | 在「创意工坊」导入本地 ZIP，更新时重新导入 | 在 [Steam 创意工坊](https://steamcommunity.com/app/5105090/workshop/)订阅作品，由 Steam 下载更新 |
| 音频处理 | 支持 ECHO SRC、EQ 和 ReplayGain | 本体含参数 EQ 和耳机校正，房间校正、实时 PCM 转 DSD 需 Pro DLC |
| 手机遥控 | 不支持 Echo Link | Pro DLC 支持用手机浏览电脑曲库、遥控播放和串流 |

Steam 本体已包含本地播放和曲库管理。[查看本体与 Pro DLC 的功能对照](https://echonext.moe/zh/features/)

### 桌面架构

社区版 [26.12.19](https://github.com/Moekotori/ECHO/releases/tag/26.12.19) 沿用了早期 Steam 版 26.10.5 的 Electron 架构。Steam 原生版用 Rust 重写了界面、曲库和播放控制。两版都由 C++ Audio Host 负责音频缓冲、DSP 和设备输出。

| 模块 | 社区版 26.12.19 | Steam 原生版 |
| --- | --- | --- |
| 界面 | Electron、React、TypeScript | Rust、GPUI |
| 通信 | 界面通过 Preload 和 IPC 调用 Electron 主进程 | GPUI 调用 `echo-bridge`，也可通过本机 IPC 连接独立的 `echo-server` |
| 曲库 | C# / .NET 10 的 Echo Core 负责分页和搜索，TypeScript 负责数据库迁移和文件监听，两者共用 SQLite | Rust 的 `echo-library` 负责 SQLite 读写、迁移、查询和索引 |
| 播放 | 主进程的 `AudioSession` 管理播放会话 | `echo-bridge` 管理队列、切歌和输出恢复 |
| 后台运行 | UltraLight 模式可卸载主界面，保留托盘和快捷键 | 可单独启动无界面的 Core，供桌面或其他控制端连接 |

### 源码版本

本仓库公开的是 [**26.11.10**](./package.json) 的源码。这个版本通过 TypeScript 写的 [`LibraryStore`](./src/main/library/LibraryStore.ts) 读写 SQLite，还没有 26.12.19 的 C# Core。Steam 原生版的源码不在这个仓库里。

[架构说明](./docs/ECHO_NEXT_ARCHITECTURE.md) · [曲库](./docs/ECHO_NEXT_LIBRARY_CORE.md) · [音频](./docs/ECHO_NEXT_AUDIO_CORE.md) · [Steam 原生版插件 SDK](https://github.com/Moekotori/echo-gpui-workshop-sdk)

## ECHO Android

[下载 APK](https://github.com/Moekotori/echoandroid/releases/latest) · [Android 仓库](https://github.com/Moekotori/echoandroid) · [Echo Link 配对指南](https://github.com/Moekotori/echoandroid#与-pc-echo-联动)

ECHO Android 是原生 Android 音乐播放器，支持本地与远程曲库、动态歌词和声音调整，也可以通过 **Echo Link 与 PC ECHO（ECHOSteam）联动**：在手机上浏览电脑曲库、遥控电脑播放，或将电脑音乐串流到手机。

> **本联动不支持社区版，某些人因为视力问题对开发者进行辱骂的可以洗洗睡了。**

首次配对时，请把手机和电脑连到同一局域网，在电脑上开启 Echo Link，再用手机打开完整的配对链接。

## 许可证

Copyright (c) 2026 Moekotori.

本仓库中由项目拥有、且未另行注明许可证的代码、文档与材料，采用 **GNU Affero General Public License v3.0（AGPL-3.0-only）**。完整条款见 [LICENSE](./LICENSE)。第三方组件、依赖、字体、媒体工具和 SDK 仍遵循各自的许可证。
