# 智能标书工作台 · 官网源码

线上站点：https://bid.hi-nikola.cn

- 远端仓库：`https://github.com/hi-nikola/bid`（`main` 分支）
- 发布方式：推送到 `main` 后由 GitHub Pages 自动构建，本地不需要打包
- 自定义域名：`CNAME` 内为 `bid.hi-nikola.cn`

## 接手先读

- **`AGENTS.md`**：常驻工作说明——仓库边界、当前线上状态、发版步骤、文案规则、已知未决项与排障回查。
- **`HANDOFF.md`**：交接事件日志，按时间倒序记录每次改动、当前状态和遗留问题。

## 这个仓库是什么（推送前先看）

**本仓库只是产品官网的静态页面，不含任何产品源码。**

| | 官网（本仓库） | 产品代码（别的仓库，不要在这里推） |
| --- | --- | --- |
| 本地目录 | `D:\BidSite` | `D:\A_项目文件管理\招投标\dsh-bid-workbench-dev`、`D:\codex\dsh-bid-workbench-1.61.3`、`D:\WorkBuddy\bid-workbench-video\repo` 等 |
| 远端仓库 | `github.com/hi-nikola/bid` | `github.com/hi-nikola/dsh-bid-workbench`、`github.com/hi-nikola/bid-workbench` |
| 内容 | `index.html` / `guide.html` / `updates.html` / `img/` / `releases/` / `README.md` | 桌面端与 Skill 的源码、构建脚本、发行包 |
| 推送影响 | 只更新官网页面，GitHub Pages 自动发布 | 只影响产品代码 |

- 在本仓库做的提交、推送，只会改变官网页面，**不会碰到产品代码**；反之也不要把产品代码的改动放进本仓库。
- 本仓库里唯一和"产品"沾边的是 `releases/` 里的历史安装包和页面上的下载链接，都只是静态文件。
- 本机还有第二个官网克隆：`D:\Doubao\scratch\bid`，指向同一个远端 `hi-nikola/bid`。两边都能推官网，推之前先 `git fetch` 看一下远端有没有新提交，避免推送被拒或覆盖别人的改动。
- 提交信息统一带 `[豆包工作]` 标识，便于回查是哪个 Agent 推的。

## 页面

| 文件 | 内容 |
| --- | --- |
| `index.html` | 首页：真实界面、核心机制、价格与下载、微信售后 |
| `guide.html` | 使用教程：买哪种、怎么装、怎么跑通第一个标 |
| `updates.html` | 更新日志：面向用户的精选更新，只记录有感知的功能变化 |
| `img/` | 页面配图（webp 截图与分享封面） |
| `releases/` | 历史安装包目录；客户端更新清单由独立接口提供，不再写 `latest.json` |

## 更新日志怎么加

发版后编辑 `updates.html`，在 `#timelineList` 顶部加一组当天日期。每条包含：版本号、一句“解决了什么”、3–4 条用户能感知的变化、分类标签（`read` / `write` / `data` / `update` / `ui`）。

更新日志是**面向普通用户的精选更新**，不是发版流水账：
- 不放在这个页面：下载按钮、安装包体积、测试数量、内部构建号、发版节奏统计、具体客户名、底层技术路径与服务商名称。
- 只写用户能看到的界面变化、能感知的稳定性改善和使用方式的调整。
- 不必每个内部版本都列；合并成一条清晰的用户更新即可。
- **同一件事只写一次**：后续版本再次改进或修复同一处时，只在最新一条里写最终状态，旧条目里对应的要点要删掉，不留“又修了一遍”的重复记录。加新条目前先通读现有要点，逐条比对。
- **少写产品内部信息**：不写内部模块名、技术实现与构建细节；除每条的版本号外，不再重复堆叠“最新版本 / 最近更新”这类产品元信息。作者署名（Nikola）、微信号与公众号名属于对外联系方式，保留。
- 页面版心、字体和导航与首页保持同一套令牌（1220 / 68 / 74），不要单独缩一档。
- 每条最多配 1 张界面图，放在 `.entry-media` 里；截图必须先脱敏：客户名、项目编号、采购人、内部模型名、文件路径都不能露。

## 图片与视频

站点图片走阿里云 OSS，仓库里只存 URL，不放大图。

| 项 | 值 |
| --- | --- |
| 存储桶 | `hi-nikola` |
| 区域 | `oss-cn-hangzhou` |
| 目录 | `blog/bidsite/` |
| 访问域名 | `https://hi-nikola.oss-cn-hangzhou.aliyuncs.com/blog/bidsite/<文件名>` |

- 上传时显式设置 `Content-Type`（`image/webp`、`image/png`、`video/mp4`），否则浏览器会当二进制下载。
- 页面里视频用 `<video controls preload="metadata" poster="封面图 URL">`，同样指向 OSS，不做自动播放。
- 密钥只存在本机 PicGo 配置里（`%APPDATA%\picgo\data.json`），**不入库、不写进任何页面**；换机器时重新配置。
- 图片命名带版本或用途，例如 `updates-0-8-31-directory.webp`，便于回查。

## 教程页的两条路线

`guide.html` 正文拆成「公共区 + 两条可切换路线」：

- 公共区常驻：00 先选一种方式、01 怎么选（最前），07 名词解释、08 故障处理、09 范围边界（最后）。
- 路线区在 `#gRoutes` 里：`data-track="skill"`（02–04）与 `data-track="desk"`（05–06），由 `#gSeg` 分段控件切换，只换路线内容，公共区不动。
- 路线头卡 `.g-track-head` 里的 `.g-rail` 是步骤进度条，随滚动点亮当前章节；`.g-rail-fill` 的宽度由脚本按当前步骤的 `offsetLeft` 计算。
- 左侧目录按 `.g-toc-group` 分组，非当前路线的组折叠，点组标题即切换。
- 初始路线优先级：地址锚点（如 `#desk-run`）> `?track=skill|desk` > `localStorage['bid-guide-track']` > 默认 Skill。
- 新增章节时：放进对应 `.g-track`，同时在目录分组和 `.g-rail` 里各加一项，三处保持一致。

## 维护提醒

- 站点是纯静态单文件页面，样式令牌与字体加载方式在各页内联，改动时保持同一套变量。
- 安装包直链只放在首页下载区，更新日志页不放任何下载入口，发新版时改首页即可。

## 价格卡对齐规则

首页 `.prices` 两张卡片的纵向结构必须一致：`p-top → h3 → plan-edition → p-price-row → p-subprice → p-note → p-desc`（`min-height:48px`）`→ p-list`（`flex:1`）`→ p-actions`（两行）`→ p-guide-link`。

- 不要只给一侧增加第三行按钮；新增权益写在 `p-subprice`，新增购买方式要同时平衡另一侧。
- `p-actions` 第一行是 50px 主按钮或月付渠道条，第二行是 44px 次按钮；两张卡的行数和行高必须一致。
- 改完在 1440 / 1080 / 900 / 390 四个宽度检查 `p-note`、`p-list`、`p-actions`、`p-guide-link` 的 top 是否同基线。
