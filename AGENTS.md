# AGENTS.md — 官网仓库接手说明

> 给后续接手本仓库的 Agent / 协作者：动手改之前先通读本文件。本文件是常驻工作说明，`HANDOFF.md` 是按交接记录追加的事件日志，两者配合看。

## 1. 仓库身份（先分清，别推错）

- **本仓库只放产品官网静态页面**，不含产品源码。
- 远端：`github.com/hi-nikola/bid`，分支 `main`；推送到 `main` 后 GitHub Pages 自动构建发布，站点 `https://bid.hi-nikola.cn`（域名见 `CNAME`，`-f .nojekyll` 关闭 Jekyll）。
- 产品代码在**别的仓库**（如 `dsh-bid-workbench`、`bid-workbench`），改动绝不能放进本仓库；本仓库里唯一和产品沾边的是 `releases/` 历史安装包和页面上的下载链接。
- 本机第二克隆：`D:\Doubao\scratch\bid`，指向同一远端。推之前先 `git fetch origin`，对照远端最新提交，避免覆盖别人的改动。
- 提交信息统一带 `[豆包工作]` 标识，便于回查是哪个 Agent 推的。
- 个人凭证、API Key、OSS/PicGo 密钥只存在本机配置里，**不入库、不写进任何页面**；对外素材只用脱敏演示内容。

## 2. 页面与资源

| 文件 | 内容 |
| --- | --- |
| `index.html` | 首页：界面截图、核心机制、价格与下载、微信售后 |
| `guide.html` | 使用教程：Skill / 桌面端两条可切换路线 |
| `updates.html` | 更新日志：面向用户的精选更新，不放下载入口 |
| `img/` | 页面截图与分享封面（webp / png） |
| `releases/` | 历史安装包目录；客户端最新清单由独立接口提供，不在仓库写 `latest.json` |

样式令牌、字体各页内联，改动时三页保持同一套变量；价格卡、教程路线的结构规则见 `README.md` 对应小节。

## 3. 当前线上状态（最近一次交接核验）

- 线上为 **v0.8.40**，发布清单、首页 `WIN_EXE_DOWNLOAD_URL` 和 OSS 安装包一致。`BidSuite-Setup-0.8.40.exe` 在线（49.8 MB），详见 [HANDOFF.md](HANDOFF.md)。
- 兜底清单接口：`https://1311613479-ltatnv7xf9.ap-guangzhou.tencentscf.com/releases/latest.json`，首页加载后回拉，校验通过则覆盖按钮版本与链接。
- 分享缩略图：三页 `og:image` 均指向 `img/share-cover-mark.png`（1200×630，深蓝底 + 居中流线型「标」字主视觉，白到冰蓝渐变，无其他文字，主体居中安全区，小卡片裁切不切主体）；配套 `og:image:type=image/png` / `secure_url` / `width` / `height`，首页另带 `twitter:image`。
- 换封面图时**换文件名**（如 share-cover-mark.png），不要复用旧文件名，否则微信等平台缓存旧图不刷新。
- 注意：WebP 虽小，但部分分享爬虫（微信等）对 WebP 封面解析不稳，封面优先用 PNG；换封面时务必保证上传的是解码后的真实图片二进制，不能是 base64 文本。
- 注意：微信等聊天平台会缓存旧封面，换图后短期可能仍显旧图，属平台侧缓存，不是页面没改到。

## 4. 发版 / 更新下载链接怎么做

1. 先确认新安装包已上传 OSS，清单接口 `latest.json` 已更新到对应版本（版本号、`url`、`size`、`sha256`）。
2. 在 `index.html` 改三处：
   - `WIN_EXE_DOWNLOAD_URL`：新包 OSS 直链；
   - `WIN_EXE_VERSION`：新版本号与体积标注；
   - 下载区 `dl-ver` 徽标文案（如脚本未自动覆盖，手动对齐）。
3. `guide.html` 如涉及版本号/安装步骤同步，一并改；`updates.html` 按下面的文案规则加一条用户更新。
4. `git fetch` 对照远端 → 提交（带 `[豆包工作]`）→ 推送 `main` → 等 Pages 构建后，浏览器/在线探测三页与封面是否 200。

## 5. 文案与更新日志规则（沿用，别破）

- 面向普通用户：只写能感知的变化，不写内部实现、构建号、服务商名、测试数量、客户名/项目编号/采购人/内部模型名/真实路径。
- 同一件事只写最终状态；后续版本再次改进同一处，只在最新一条写，旧条目对应要点删掉，不留重复记录。
- 不堆「最新版本 / 最近更新」这类元信息；截图先脱敏，每条最多配 1 张界面图。
- 改 `updates.html` 内容前先拟稿，不要直接对外改写。

## 6. 已知未决项（接手先确认要不要动）

- **下载按钮隐藏原始直链（已落实）**：首页两个 `[data-exe-download]` 按钮的 `href` 只留页内锚点 `#download-exe`，原始 OSS 直链只留在脚本 `WIN_EXE_DOWNLOAD_URL` / `currentExeUrl`；点击由隐藏 iframe（`bsSilentDlFrame`）经 `triggerSilentDownload` 静默触发下载，右键复制链接、悬停状态栏都看不到原始地址。
  - 后续发版：只更新脚本里的 `WIN_EXE_DOWNLOAD_URL` / `WIN_EXE_VERSION` 与清单回拉结果，**不要**把 OSS 直链写回按钮 `href`。
  - 参考实现：当前 `main` 的 `index.html`；旧提交 `00f6d3c` 为同套思路的历史版本。

## 7. 回查与排障

- 本地历史：`git log --oneline --all`；某提交内容：`git show <sha>:<file>`。
- 线上核验：`https://bid.hi-nikola.cn/`、`/guide.html`、`/updates.html`、`/img/share-cover.webp`。
- 若页面被占位/空壳覆盖：从损坏前完整提交 `0f33c0d` 或当前 `main` 对应 `index.html` / `guide.html` / `updates.html` 取回完整正文；纯文本 HTML 回写远端必须传完整正文，不能传占位片段。
- 本机凭证：`gh` CLI 已登录 `hi-nikola`（HTTPS，keyring）；SSH 22/443 不通，推送走 HTTPS。
