<div align="center">

<img src="assets/banner.svg" alt="zzy — Android 与 Minecraft Java 开发者" width="100%">

# zzy

学生，独立开发者。平时主要做 Android 应用，方向基本都围着 Minecraft Java 转。

**留住原点，探索未来。**

[![关注者](https://img.shields.io/github/followers/zzy89216-gif?style=for-the-badge&logo=github&label=%E5%85%B3%E6%B3%A8%E8%80%85&color=123a6d)](https://github.com/zzy89216-gif)
[![ZyNova 星标](https://img.shields.io/github/stars/zzy89216-gif/ZyNova?style=for-the-badge&logo=github&label=ZyNova%20%E6%98%9F%E6%A0%87&color=2ea6ff)](https://github.com/zzy89216-gif/ZyNova)
[![ZyNova 正式版](https://img.shields.io/github/v/release/zzy89216-gif/ZyNova?style=for-the-badge&logo=github&label=ZyNova%20%E6%AD%A3%E5%BC%8F%E7%89%88&color=123a6d)](https://github.com/zzy89216-gif/ZyNova/releases)

</div>

---

## 01 // 关于我

`档案编号 001 · SCHALE`

我大部分时间都在做同一件事：让 Minecraft Java 在安卓手机上跑得顺，而且一版一版稳稳地维护下去。平时碰到别的开源项目里实打实的 bug，也会顺手提修复。

代码之外，我玩 Minecraft，也喜欢动漫和 ACGN 文化。这份喜好主要体现在项目长什么样上，不影响它们怎么工作——好看归好看，该硬核的地方不含糊。

- **现在在做** — 维护 ZyNova，同时推进它的 Rust 版
- **常用技术** — Kotlin · Java · Rust · Android · GitHub Actions
- **感兴趣的方向** — 启动器、图形渲染器、AI 智能体与工具链

---

## 02 // 项目

### ZyNova 启动器

**[github.com/zzy89216-gif/ZyNova](https://github.com/zzy89216-gif/ZyNova)** · [官网](https://zynova-launcher.pages.dev)

一款在安卓上运行 Minecraft Java 的启动器。它基于 [ZalithLauncher2](https://github.com/ZalithLauncher/ZalithLauncher2) 开发——不是 ZalithLauncher2 的官方项目，也不是从零写的。功能、方向和发版节奏是它自己的，哪些是上游的成果、哪些是我做的，都会说清楚，不冒领。

| | |
| --- | --- |
| 当前版本 | 正式版 **28.9.9** |
| 装机量 | 各渠道预计累计装机量 **6,000+**，这是估算、不是精确统计 |
| 价格 | 免费、无广告。这是这个项目的初衷，不会变 |
| 文档 | 官网与文档提供中文、英文、日文三语，每次发版同步更新 |
| 当前重点 | 安卓上的 Java 运行时、图形渲染器支持、插件系统、AI 工具、性能与稳定性 |

### 其他项目

| 项目 | 是什么 | 状态 |
| --- | --- | --- |
| [zynova-Rust](https://github.com/zzy89216-gif/zynova-Rust) | ZyNova 的官方 Rust 版，把引擎一块一块往 Rust 迁 | v0.2.8 · 实验性 · 尚未发新版 · 未真机验证 |
| [AethelZero](https://github.com/zzy89216-gif/AethelZero) | 纵向分层的维度模组 | **0.5.0** 预发布 · Fabric / NeoForge 1.21.1 · 未真机验证 |

### 给上游的贡献

近期已经合并进其他项目的修复（4 条）：

- **[FoldCraftLauncher](https://github.com/FCL-Team/FoldCraftLauncher/pull/2132)** — 一键下载选错模组加载器，PR #2132，避免装错加载器的模组
- **[RAGFlow](https://github.com/infiniflow/ragflow/pull/24432)** — PDF 解析可能产出零个分块，PR #24432，让问答分块不再静默丢失
- **[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm/pull/8013)** — 监听分支被删时同步应报错而非误读默认分支，PR #8013，避免把错误内容同步进来
- **[XMCL](https://github.com/Voxelum/x-minecraft-launcher/pull/1970)** — 跨卷重命名触发 EXDEV 时改走复制，PR #1970，避免 Agent 历史记录写入失败

更早还有一条：**[ZalithLauncher2](https://github.com/ZalithLauncher/ZalithLauncher2/pull/2484)** 路径穿越修复，PR #2484，堵住整合包与 JRE 解压写出目标目录的风险。

---

## 03 // 技术栈

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![AI 智能体](https://img.shields.io/badge/AI%20%E6%99%BA%E8%83%BD%E4%BD%93-123a6d?style=for-the-badge)
![Minecraft Java](https://img.shields.io/badge/Minecraft%20Java-62B47A?style=for-the-badge)

都是日常真正在用的。Rust 还在学，边学边迁。

---

## 04 // 我做事的方式

- 小步快跑，真机上验过才敢说修好了，没验就明说没验。
- 哪些是我的、哪些是上游的，说清楚，不拿别人的成果给自己贴金。
- 免费就是免费。ZyNova 没有广告，以后也不会加。
- 文档和官网跟着版本走，三语一起更新，不拖到「有空再说」。

---

## 05 // 动态

<div align="center">

<img src="https://streak-stats.demolab.com/?user=zzy89216-gif&locale=zh_CN&hide_border=true&background=FFFFFF&stroke=2EA6FF&ring=2EA6FF&fire=2EA6FF&currStreakNum=123A6D&sideNums=123A6D&currStreakLabel=123A6D&sideLabels=335577&dates=4A6B8A" alt="GitHub 连续贡献" height="165">

</div>

---

<div align="center">© 2027 zzy · 留住原点，探索未来。</div>
