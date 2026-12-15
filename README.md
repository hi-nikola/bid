# 智能标书工作台 · 官网源码

线上站点：https://bid.hi-nikola.cn

- 远端仓库：`https://github.com/hi-nikola/bid`（`main` 分支）
- 发布方式：推送到 `main` 后由 GitHub Pages 自动构建，本地不需要打包
- 自定义域名：`CNAME` 内为 `bid.hi-nikola.cn`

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

## 维护提醒

- 站点是纯静态单文件页面，样式令牌与字体加载方式在各页内联，改动时保持同一套变量。
- 安装包直链只放在首页下载区，更新日志页不放任何下载入口，发新版时改首页即可。

## 价格卡对齐规则

首页 `.prices` 两张卡片的纵向结构必须一致：`p-top → h3 → plan-edition → p-price-row → p-subprice → p-note → p-desc`（`min-height:48px`）`→ p-list`（`flex:1`）`→ p-actions`（两行）`→ p-guide-link`。

- 不要只给一侧增加第三行按钮；新增权益写在 `p-subprice`，新增购买方式要同时平衡另一侧。
- `p-actions` 第一行是 50px 主按钮或月付渠道条，第二行是 44px 次按钮；两张卡的行数和行高必须一致。
- 改完在 1440 / 1080 / 900 / 390 四个宽度检查 `p-note`、`p-list`、`p-actions`、`p-guide-link` 的 top 是否同基线。
