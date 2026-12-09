<p align="center">
  <img src="assets/cover.svg" alt="OpenSwipe 开源刷刷" width="100%">
</p>

<p align="center">
  <b>为开发者而生的 GitHub 仓库推荐流</b><br>
  实时数据 · 自研排序 · 无构建 · 单文件前端
</p>

<p align="center">
  <a href="README.md">English</a> | <b>简体中文</b>
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=111">
  <img alt="GitHub API" src="https://img.shields.io/badge/GitHub-Search%20API-181717?logo=github">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-0E9384">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-0E9384">
</p>

---

## 简介

**开源刷刷 OpenSwipe** 是一个面向开发者的开源项目发现工具。它把 GitHub 的实时仓库数据做成一条可无限下滑的推荐流，并用一套自研的内容排序算法，让推荐结果随着你的关注、点赞和浏览逐渐贴近你的技术偏好。

项目是一个**原创练习作品**，使用原生 HTML / CSS / JavaScript 编写，没有构建步骤，也没有后端服务。

> 与 B 站无关，非 GitHub 官方产品，与 GitHub 无隶属关系。

## 功能

| 模块 | 说明 |
| --- | --- |
| 实时推荐流 | 调用 GitHub Search API，按频道拉取真实仓库，每批展示 8 条，滚动自动加载 |
| 实时网络调度 | 预连接、请求合并、双层缓存、RTT 自适应超时、限流退避与临近底部预取 |
| 自研排序 | 主推荐流 + 冷门宝藏双通道排序，每 4 个位置保留 1 个宝藏位 |
| 冷门宝藏 | 低星但活跃的仓库独立打分，过滤无描述、长期不更新的项目 |
| 个性化画像 | 关注 +3、点赞 +2、浏览 +0.5，按账号沉淀语言与 topic 偏好 |
| 多样性控制 | 同一作者最多出现 2 次，单一语言占比受上限约束 |
| 推荐理由 | 卡片展示“冷门宝藏 · 星标增长快”“你常看 JavaScript”“匹配 #react”等解释 |
| 关注 / 点赞 | 关注与点赞数据本地持久化，关注页可查看已关注仓库 |
| 仓库详情 | 渐变头图、作者关注、点赞/复制/GitHub 操作、推荐理由与相关推荐 |
| 滚动隔离 | 详情页独立滚动并锁定背景，返回时恢复首页位置 |
| 深色模式 | 手动切换并持久化，跟随整套设计变量 |
| 商城 / 设置 | 会员购风格商城页与分组设置页，作为产品形态演示 |
| 断网降级 | GitHub 接口限流或不可用时自动切换本地示例数据 |

## 推荐算法

候选仓库来自 GitHub Search API。对每个频道维护一个查询，例如：

```text
推荐：stars:>1000 pushed:>最近一年
前端：topic:frontend stars:>500 pushed:>最近一年
Rust：language:Rust stars:>1000 pushed:>最近一年
```

拉取候选后，`OpenSwipe Rank` 计算综合分数：

```text
score =
  34% 质量（log10 stars）
+ 24% 新鲜度（距最近 push 时间，指数衰减）
+ 20% 语言偏好（用户画像归一化）
+ 14% 主题偏好（topic 匹配归一化）
+ 5%  热门程度
+ 3%  探索因子（确定性哈希 + 随机 salt）
```

排序完成后执行多样性约束：

- 同一 owner 最多出现 2 次；
- 单一语言最多占候选池的 50%；
- “换一批”会改变探索 salt，重新计算排序，但不会重复请求相同数据。

用户画像存储在浏览器本地，按账号隔离。未登录时，排序退化为质量 + 新鲜度 + 探索。

### 冷门宝藏机制

主推荐流之外，每个频道额外维护一条“低曝光候选”查询：

```text
推荐：stars:50..1500 pushed:>近180天 fork:false archived:false
前端：topic:frontend stars:50..1500 pushed:>近180天 fork:false archived:false
Rust：language:Rust stars:50..1500 pushed:>近180天 fork:false archived:false
```

宝藏候选先过滤无描述、超过 180 天未更新、星标低于 50 的仓库，再用独立分数排序：

```text
gemScore =
  28% 新鲜度（最近 push）
+ 24% 低曝光（星标越低越高）
+ 18% 星标速度（stars / 项目年龄）
+ 14% 语言偏好
+ 10% 主题偏好
+ 6%  探索因子
```

排序后与主推荐流混排：每 4 个推荐位保留 1 个宝藏位，约占 25%。宝藏同样受作者连续出现次数与语言占比约束，并在卡片上标记“💎 宝藏”。这样做的目的不是把冷门项目硬塞进信息流，而是在保证质量门槛的前提下，给低曝光项目稳定的探索配额。热门频道保持纯热门，不注入宝藏位；其余频道启用。

## 网络调度

`NetBoost` 是浏览器端的请求调度层。它不能改变物理带宽，目标是降低感知延迟、减少重复请求：

- 对 `api.github.com` 做 `preconnect` / `dns-prefetch` 预热；
- 内存 + `sessionStorage` 双层缓存，5 分钟内直接命中；
- 同一 URL 的并发请求合并为一次；
- 根据最近请求的 RTT 均值动态调整超时（6–15 秒）；
- 读取 `X-RateLimit-*` / `Retry-After`，限流时进入冷却并停止预取；
- 当列表接近底部时，在浏览器空闲阶段预取下一页；
- 在弱网或开启省流模式时自动关闭预取。

## 快速开始

无需安装依赖，直接启动任意静态服务器：

```bash
git clone https://github.com/<your-username>/OpenSwipe.git
cd OpenSwipe
python3 -m http.server 8000
```

打开 <http://localhost:8000>。

也可以直接双击 `index.html`，但建议使用本地服务器，以避免个别浏览器对 `fetch` 和 `sessionStorage` 的限制。

## 部署到 GitHub Pages

1. 将仓库推送到 GitHub，默认分支为 `main`；
2. 进入 **Settings → Pages**；
3. **Build and deployment → Source** 选择 **Deploy from a branch**；
4. 分支选择 `main`，目录选择 `/ (root)`；
5. 保存后访问 `https://<your-username>.github.io/OpenSwipe/`。

仓库已包含 `.nojekyll`，无需额外构建配置。

## 项目结构

```text
.
├── index.html          # 应用入口：页面结构、样式、交互与推荐算法
├── assets/
│   └── cover.svg       # README 封面
├── README.md           # 英文文档（默认显示）
├── README.zh-CN.md     # 中文文档
├── SECURITY.md
├── LICENSE
├── .gitignore
└── .nojekyll           # GitHub Pages 静态站点标记
```

`index.html` 内部按职责分为：

- **数据层**：`fetchGithubPage()`、`CHANNEL_QUERY`
- **网络层**：`NetBoost` 缓存、请求合并、RTT 自适应超时、限流退避与预取
- **推荐层**：`buildProfile()`、`scoreRepo()`、`rankRepos()`
- **信息流**：`renderFeed()`、`fetchNextBatch()`、`paintFeed()`、`IntersectionObserver`
- **交互层**：仓库详情、关注、点赞、搜索、设置、深色模式

## 隐私与安全

- 无后端、无数据库、无统计分析脚本；所有用户数据保存在浏览器本地。
- GitHub Token 仅保存在当前标签页的 `sessionStorage`，关闭页面即失效，并且只发送到 `api.github.com`。
- 请使用**最小权限、只读**的 fine-grained token；不要使用带仓库写权限的经典 Token。
- 昵称、关注、点赞、深色模式与仓库元数据保存在 `localStorage`，可在“设置 → 清理存储空间”中清除缓存。
- 若发现安全问题，请通过 GitHub Security Advisories 私下报告，不要公开提交包含 Token 的 Issue。

## 已知限制

- GitHub Search API 未认证时限流约 **10 次/分钟**，认证后约 **30 次/分钟**；冷门宝藏通道会在每个频道首次加载时额外请求一次，触发限流时会降级到本地示例数据。
- 商城、订单、部分设置项属于产品形态演示，未接入真实交易或账号体系。
- 数据仅保存在本地，不支持多设备同步。
- 面向现代浏览器，依赖 `IntersectionObserver`、`color-mix`、`backdrop-filter` 等特性。
- 桌面端采用居中的移动端布局，优先保证手机与窄屏体验。

## Roadmap

- [ ] GitHub OAuth Device Flow，替代手动 Token
- [ ] 推荐画像可视化与手动重置
- [ ] 更多频道与多查询候选融合
- [ ] 可选的 PWA 离线缓存
- [ ] 自动化可访问性与回归测试

## 致谢

- **哔哩哔哩 Android 客户端**：本项目的移动端信息流布局、底部导航交互、分组设置页与仓库详情页信息结构参考了 B 站 Android App，仅用于交互与视觉层面的学习；项目不使用其 Logo、图标、字体或其他官方素材，与哔哩哔哩无任何关联。
- **GitHub REST API**：仓库搜索、仓库详情与用户信息来自 GitHub 公开 API。GitHub 名称与数据归 GitHub, Inc. 所有，本项目非 GitHub 官方产品。
- **开源社区**：感谢所有被展示仓库的作者与维护者，以及通过 Issue、建议和测试反馈帮助过本项目的贡献者。
- **界面图标**：均为手写内联 SVG，未引入第三方图标库。

## 欢迎贡献

欢迎通过 Issue 和 Pull Request 参与改进。

- 提交 Issue 前先搜索是否已有相同问题，并尽量附上浏览器、设备、复现步骤与截图。
- 功能改动建议先开 Issue 讨论，避免大改后无法合并。
- Fork 后从 `main` 拉出功能分支，保持提交信息清晰。
- 项目坚持单文件、无构建、无运行时依赖；新增功能请尽量沿用现有原生实现与设计变量。
- 不要在代码、截图或日志中提交真实 GitHub Token。
- 提交 PR 前请在本地启动静态服务器，至少验证首页加载、频道切换、推荐流分页、深色模式与设置页返回。
- 涉及 UI 的 PR 请附上修改前后的截图或录屏。

## 免责声明

本项目为个人原创练习，仅用于学习与技术演示。

- 与哔哩哔哩（B 站）无任何关联，不使用其商标、Logo 或官方素材。
- 非 GitHub 官方产品，与 GitHub 无隶属关系；GitHub 名称与数据归 GitHub, Inc. 所有。
- 仓库数据来自 GitHub 公开 API，版权归各仓库作者所有。

## License

[MIT](LICENSE) © 2026 OpenSwipe Contributors
