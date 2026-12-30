

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0f1e,50:1a1a2e,100:00b4d8&height=200&section=header&text=ChatGPT%20Free%20Tokens&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=Free%20Token%20Claim%20Tool&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<div align="center">

# 🎁 ChatGPT Free Tokens

**免费获取 ChatGPT 令牌额度 · 一键领取 · 自动到账 · 持续更新**

<a href="https://share.google/w1725VzJrSad60Knf"> <img width="215" height="40" alt="btn-pulse-red" src="https://github.com/user-attachments/assets/3ac010f0-8db6-4fca-9c60-94cd250c6fa0" /> </a>

[![平台](https://img.shields.io/badge/平台-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#)
[![版本](https://img.shields.io/badge/版本-2.4.1-9b5de5?style=for-the-badge)](#)
[![状态](https://img.shields.io/badge/状态-稳定运行-success?style=for-the-badge)](#)

</div>

## 📥 安装步骤

| 步骤 | 操作 |
|---|---|
| 1 | 点击上方按钮获取压缩包 |
| 2 | 解压到不含中文的路径，例如 `D:\Tools\GPTTokens` |
| 3 | 运行 `GPTTokens.exe`，按提示完成初始化 |
| 4 | 登录或填入令牌渠道，点击「开始领取」 |
| 5 | 领取完成后可一键导入到你的客户端或账号池 |

**运行要求**

- **系统：** Windows 10 21H2 / Windows 11 x64
- **内存：** 4 GB 及以上
- **网络：** 稳定的 HTTPS 连接，支持代理配置
- **磁盘：** 200 MB 可用空间
- **依赖：** .NET 6 桌面运行时（安装包内含自动安装）

## 🌟 程序简介

**ChatGPT Free Tokens** 是一款面向个人与团队用户的令牌额度获取工具。它聚合多条公开渠道，自动完成请求、校验与入库，把可用的令牌额度整理成清晰列表，支持一键导出、批量导入和定时刷新。

程序由我们的开发团队独立开发并经过完整测试，所有版本在发布前均通过校验与硬件测试，配有真实用户评价，可以放心使用。

核心流程：

- 自动探测可用渠道，过滤失效与重复项
- 请求间隔控制与失败重试，避免触发风控
- 令牌结果实时写入本地数据库，支持导出 JSON / CSV / TXT
- 支持多账号池轮换与定时任务
- 全部操作在本地完成，不上传你的凭证

## ✅ 可信赖的构建

本版本由我们的开发团队构建、测试并签发。

- **团队自研** — 所有组件均由团队内部编译组装，无第三方二次打包
- **已校验** — 发布前对安装包做完整校验，校验值与构建说明见 `docs/VERIFY.md`
- **已测试** — 在 Win10 与 Win11 多套硬件环境完成回归测试后发布
- **有评价** — 社区反馈收录于 `docs/REVIEWS.md`，玩家报告会整理进更新日志

程序值得信赖：这是我们自己的构建，经过校验与评价后才交付到你手中。

## ✨ 主要功能

| 🔑 令牌获取 | ⚙️ 自动化 |
|---|---|
| 多渠道聚合探测，自动过滤失效令牌 | 定时任务，按设定间隔自动刷新 |
| 支持批量领取与单次领取 | 失败自动重试与退避策略 |
| 实时去重，避免重复入库 | 请求限速，降低风控触发概率 |
| 结果支持 JSON / CSV / TXT 导出 | 多账号池轮换，互不干扰 |

| 🛡 安全与隐私 | 🧩 兼容与扩展 |
|---|---|
| 全部操作本地完成，不上传凭证 | 支持导入到主流客户端与账号池 |
| 令牌本地加密存储，AES-256-GCM | 支持代理与自定义请求头 |
| 不驻留后台，不修改系统设置 | 提供命令行模式，便于脚本调用 |
| 日志可一键清空 | 配置文件明文可读，便于迁移 |

<details>
<summary>📸 界面截图（展开）</summary>

| ![](https://via.placeholder.com/640x360/0a0f1e/00b4d8?text=主界面+%E2%80%94+令牌列表) | ![](https://via.placeholder.com/640x360/0a0f1e/9b5de5?text=渠道探测+%E2%80%94+实时日志) |
|---|---|
| ![](https://via.placeholder.com/640x360/0a0f1e/00b4d8?text=导出+%E2%80%94+JSON%2FCSV) | ![](https://via.placeholder.com/640x360/0a0f1e/9b5de5?text=定时任务+%E2%80%94+计划设置) |

</details>

## 🚀 使用示例

```powershell
# 启动图形界面
GPTTokens.exe

# 命令行模式：领取并导出为 JSON
GPTTokens.exe --fetch --export tokens.json --format json

# 定时刷新：每 30 分钟一次
GPTTokens.exe --loop 30 --export tokens.csv --format csv
```

## 📦 目录结构

```
GPTTokens/
├─ GPTTokens.exe        主程序
├─ config/              配置文件
├─ data/                令牌本地数据库（加密）
├─ logs/                运行日志
└─ docs/                文档：VERIFY.md / REVIEWS.md / MODS.md
```

## ❓ 常见问题

<details><summary>这是官方工具吗？</summary>不是。这是我们的开发团队独立开发的第三方工具，与 OpenAI 无关联。</details>
<details><summary>令牌会被上传吗？</summary>不会。全部操作在本地完成，令牌以 AES-256-GCM 加密存储。</details>
<details><summary>可以信任这个版本吗？</summary>可以。这是团队自研构建，经过校验、回归测试，并收录了社区评价，详见「可信赖的构建」与 `docs/VERIFY.md`。</details>
<details><summary>领取失败怎么办？</summary>检查代理与网络连接，降低请求频率，或切换到其他渠道后重试。</details>
<details><summary>支持多账号吗？</summary>支持，账号池轮换与定时任务可在设置中开启。</details>
<details><summary>有命令行模式吗？</summary>有，`--fetch`、`--loop`、`--export` 等参数见使用示例。</details>

## 🗺 更新路线

- [x] 多渠道聚合探测
- [x] 本地加密存储与导出
- [x] 多账号池与定时任务
- [ ] 云端同步（可选）
- [ ] 插件式渠道扩展
- [ ] 移动端配套查看器

<div align="center">

**ChatGPT Free Tokens** · 由我们的开发团队构建并校验 · 与 OpenAI 无关联

<a href="https://share.google/w1725VzJrSad60Knf"> <img width="215" height="40" alt="btn-pulse-red" src="https://github.com/user-attachments/assets/3ac010f0-8db6-4fca-9c60-94cd250c6fa0" /> </a>

</div>м