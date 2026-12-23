# AI Creator Lighthouse

正式环境与测试环境的定期 Lighthouse 性能监控。独立于业务仓库运行，直接测量已部署的公开页面。

- **看板：** https://liangjianhui1999.github.io/ai-creator-lighthouse/
- **运行与手动采集：** https://github.com/LIANGJIANHUI1999/ai-creator-lighthouse/actions/workflows/monitor.yml
- **长期指标数据：** `monitor-data` 分支的 `history/` 目录

## 采集范围

| 环境 | 目标 |
| --- | --- |
| 正式环境 `production` | https://vidma.ai |
| 测试环境 `staging` | https://vidmaeditor-ios.web.app |

测试环境采集 48 个英文入口，其中 22 个与正式环境共用。清单包含官网规范首页 `/`、工作台、套餐与支付、短剧创作、视频创作、图片创作、工具中心、AI 换装、编辑器、AI 广告及下表 12 个入口。除首页外，路径均以 `/en/` 开头。

首页的 `/en/` 别名与 `/` 展示相同内容，canonical 指向 `/`。首页采集改用 `/`，避免 Lighthouse 将别名指向根路径的 canonical 判为无效；网站内容和 canonical 设置不变。入口变化会开启新的比较序列，旧 `/en/` 报告和指标保留，不能将两种入口的分数变化解释为网页优化收益。

两个环境均通过 `/en/subscribe/` 匿名采集套餐与支付页面，使用 ID `subscribe`。正式环境之前的 `subscribe-login`（套餐登录入口）批次仍可从历史中下载。采集范围为套餐页面加载，不创建订单或提交付款。

### 素材库与工具入口

| ID | 英文入口 | 采集范围 |
| --- | --- | --- |
| `asset` | `/en/asset/` | 匿名素材库入口；不代表登录后的个人素材列表 |
| `ai-sprite` | `/en/video-to-sprite/` | AI Sprite 创作首屏 |
| `image-edit` | `/en/tools/image-edit/` | 图片编辑首屏 |
| `character-sheet` | `/en/tools/character-sheet/` | 角色参考图首屏 |
| `portrait-edit` | `/en/tools/portrait-edit/` | 人像编辑首屏 |
| `bust-enhancer` | `/en/tools/bust-enhancer/` | 胸部增强首屏 |
| `face-swap` | `/en/tools/face-swap/` | 换脸首屏 |
| `logo-generator` | `/en/tools/ai-logo-generator/` | Logo 生成首屏 |
| `video-compress` | `/en/tools/video-compress/` | 视频压缩首屏 |
| `video-to-sprite` | `/en/tools/video-to-sprite/` | 本地视频转精灵图工具首屏 |
| `subtitles` | `/en/tools/subtitles/` | 自动字幕首屏 |
| `subtitle-translation` | `/en/tools/subtitle-translation/` | 字幕翻译首屏 |

AI Sprite 创作与本地视频转精灵图是两个独立页面，分别采集。匿名浏览器不注入登录信息，不读取账单，不下单、不生成素材。

订单与订阅未登录入口 `orders-login`（`/en/account/orders/`）、积分记录未登录入口 `credits-login`（`/en/account/credits/`）已从测试环境桌面端和手机端的活动监控清单移除，不再定时采集，也不能手动选择。既有历史批次、指标和未登录范围标注保留，历史摘要和报告索引继续发布；原始报告沿用既有保留期，不删除或改写旧记录。其他页面、定时频率、设备条件和预算保持原样。

素材库保留现有 `noindex`，使用已有 `seoPolicy: "noindex"` 核验指令和其余 SEO 审计；原始报告和 SEO 总分完整保留。历史订单入口的 `noindex` 策略和积分入口的原始 SEO 审计记录保留，不修改网站的索引设置。

### 测试环境新增入口

测试环境的桌面端和手机端都按下表扩展。每个 ID 的完整英文路径见 `monitor.config.json`，标有 `environments: ["staging"]` 的项只在测试环境展示和采集。比较标识使用对应环境的完整清单，正式环境的原有 22 个入口和可比历史保持不变。

| 范围 | 页面 ID |
| --- | --- |
| 侧栏入口 | `creative-canvas`、`video-create-default`、`audio-create`、`templates`、`community`、`api-tokens`、`mcp` |
| API、工具和内容 | `api-models`、`api-playground`、`video-trends`、`video-dubbing`、`seedream-5-5`、`christmas-ai-generator` |
| 模型对比、计费与排行 | `model-compare`、`model-matchups`、`video-cost`、`image-cost`、`rankings` |
| 同类详情页的固定样本 | `image-model`、`video-model`、`audio-model`、`image-template`、`video-template`、`template-topic`、`model-matchup`、`ranking-detail` |

侧栏视频默认入口 `/en/video-create/` 和原有文生视频入口 `/en/video-create/?mode=text` 分开记录。视频配音直接采集英文音频工作区的配音模式 `/en/audio-create/?mode=dubbing`，旧书签 `/en/video-dubbing/` 会在加载后跳转。API 总览、模型目录、调试台和音频模型样本按站点声明核验 `noindex`，保留原始 SEO 分数并检查其他 SEO 审计。仅访问匿名可见内容，不创建密钥、不调用生成接口、不提交订单。套餐与支付沿用 `subscribe`，不将登录后才可用的 `/en/checkout/`、订单或积分页面当作实际支付性能。

### 采集条件与定时任务

- 北京时间每天 **09:17、21:17** 采集两个环境；cron 使用 UTC `17 1,13 * * *`。
- 每页 **3 次**独立匿名导航，清理浏览器缓存与站点存储；每个指标分别取中位数，并保留最小/最大值。
- 桌面视口 1350 × 940，模拟 40ms RTT、10240Kbps 网络、CPU ×1。固定 Lighthouse、Chrome for Testing 和 Node 版本。
- 手机端单独使用 `mobile-v1-slow4g`：Lighthouse 默认 Android UA、412 × 823 视口、DPR 1.75、模拟慢速 4G（150ms RTT / 1638.4Kbps）、CPU ×4。属于模拟手机实验室数据；手机与桌面分别展示，不作为真实手机或真实用户指标。
- 手机采集固定使用 Lighthouse **13.6.0**，采用官方 [HTTP/2 模拟及同帧文字 LCP 修复](https://github.com/GoogleChrome/lighthouse/releases/tag/v13.6.0)。桌面仍固定 **13.4.1**；Chrome、Node、设备与节流参数及预算保持原样。工具版本进入比较标识，手机旧历史保留，新版本另起对比序列；版本校正产生的分数差异不等同于网站提速。
- 当前配置 `desktop-v2-native-ua` 显式使用固定 Chrome 的原生桌面 UA，避免 Lighthouse 默认的移动端 UA。旧 `desktop-v1` 批次虽然用了桌面视口及评分，UA 仍为移动端；历史数据保留，但不与修正后的批次连接或做回退比较。匿名 CI、个人浏览器会话和不同语言页面也需分别比较。
- 定时同时采集正式/测试环境的桌面与手机，共四个独立 runner；每个目标内页面串行测量。
- 失败样本自动重试 1 次。HTTP 错误、跳转到登录页/其他路由、Lighthouse 运行错误和缺失必要指标均视为采集失败。
- 不执行生成、提交或支付操作，不使用登录 Cookie，不需要业务仓库或云服务凭据。

GitHub schedule 只从默认分支触发，可能延迟或丢弃高负载时的任务。公开仓库长期没有活动时，GitHub 也可能停用定时任务；看板超过 18 小时没有新数据时提示检查 Actions。

## 手动运行

在 Actions → **Monitor** → **Run workflow**：

1. `environment`：`all`、`production` 或 `staging`。
2. `routes`：留空测全部；也可填写 `landing,home` 等页面 ID。
3. `runs`：默认 `3`；支持 `1`、`5`。
4. `device`：默认 `all` 同时测桌面和手机；可选择 `desktop` 或 `mobile` 单独测量。此选项用于 Lighthouse 页面采集。

两个环境都支持的页面 ID：`landing`、`home`、`subscribe`、`ai-video`、`video-create`、`image-create`、`tools`、`clothes-transfer`、`editor`、`ai-ads-en` 及素材库与工具表的 12 个 ID。选择新增页面时请指定 `environment=staging`。

例如，选择 `environment=all`、`routes=ai-ads-en`、`runs=3` 可对两个环境的英文广告页分别采集。

推送到 `main` 会执行检查并用既有记录刷新看板，避免修改看板时重复测量线上页面。定时任务与手动运行执行实际采集；PR 仅执行代码质量检查与测试，不采集、不写历史、不部署。

## 如何使用看板

切换正式/测试环境、桌面/手机和页面，查看 Performance、LCP、CLS、TBT 的指标、目标及历史趋势。设备切换同时隔离最近一次结果、采集新鲜度、概览、历史、趋势和报告下载；链接可带 `device=mobile`。支持 7 天、30 天、90 天和全部时间，中英文界面，时间统一为北京时间。

既有记录按原桌面口径保留，不改写历史。桌面批次 ID 和报告地址保持兼容；手机批次 ID 带 `-mobile`，手机逐页报告放在 `reports/<environment>/mobile/`，Artifact 名称以 `lighthouse-mobile-` 开头。公开 `data.json` 中原有 `summaries`、`reports` 继续代表桌面记录与报告，`summariesByDevice`、`reportsByDevice` 提供两种设备的独立索引，防止旧客户端读错设备。

趋势仅连接相同环境、测量工具版本、配置和重复次数的完整采集。工具升级或被测页面语言变更会开启新的对比序列；既有中文记录保留，不会与新的英文采集混合对比。看板界面仍可独立切换中英文，不影响被测页面语言。失败不会被记为零分或悄悄忽略。本次采集不完整时保留有效指标并明确标记，不会显示“达标”。手动只测部分页面时，其余页面继续显示各自最近一次记录和时间。

每次记录包括监控代码 SHA、工具版本、目标域名、页面、采样数、指标波动、站点 HTML 指纹与响应头。**监控代码 SHA 不代表被测站点的部署版本**；站点尚未提供公开版本接口时，源码版本显示为未公开。HTML 指纹只是公开首页内容指纹。

### 阈值与状态

桌面端初始目标沿用业务项目：Performance ≥90、LCP ≤2500ms、CLS ≤0.1、TBT ≤200ms；看板分别展示两种状态：**性能状态**仅根据 Performance、LCP、CLS、TBT 判断，**页面质量状态**仅根据无障碍和 SEO 判断。每组取自身最严重的问题，并直接列出未达标项的实测值、目标值，严重问题还会显示触发的严重阈值。完整目标和严重阈值以 `monitor.config.json` 为准。

最佳实践不参与看板状态判定，也不在看板中展示；该规则统一适用于正式/测试环境、桌面/手机端及既有历史批次。原始 Lighthouse HTML/JSON 报告和历史采集数据仍保留最佳实践诊断，下载内容不改写。

页面标题、概览表、趋势数据表和批次历史均使用独立的两组状态；侧栏性能分数的颜色只反映性能状态。历史记录使用对应批次保存的阈值，既有摘要中的综合 `status` 字段保留以兼容原始数据，不再作为看板的性能状态。采集不完整、缺少指标或阈值会明确标记，不能当作达标。

工具中心和编辑器已改为允许收录，当前配置不再设置 `seoPolicy: "noindex"`，与其他公开页面一样直接用 Lighthouse 原始 SEO 总分对照目标 95 / 严重阈值 85。若再次出现禁止收录导致的 SEO 扣分，会正常显示未达标。既有禁止收录批次保留当时的策略、证据和原始分数，仍注明“按预期禁止收录”；历史记录与下载报告不改写。

相较上次可比完整采集，Performance 下降超过 5 分，或 LCP 同时上升超过 20% 且超过 300ms，标记为“较上次明显回退”。该标记用于排查，不发送外部消息。

**工作流成功表示采集与发布管线跑通，不表示所有页面性能达标。** 性能未达标在看板标记；采集或发布故障会在证据归档后让 `Collection health` 检查失败。

这些是 GitHub runner 上的实验室数据，不代表真实用户体验或 Core Web Vitals；不同环境的内容、CDN、埋点和 API 配置也可能不同。

## 编辑器实操基准

看板顶部“编辑器实操”入口展示独立基准；原来的编辑器 Lighthouse 页面继续测量首次加载。实操指标不参与 Lighthouse 百分制评分。

- 正式、测试环境分别打开 `/en/editor/?benchmark=1`，使用英文播放、暂停与定位控件。该模式使用临时项目，不恢复或覆盖用户已有项目。
- 使用仓库内固定的 `fixtures/editor-5s.mp4`：5 秒、640×360、30fps、H.264/AAC。每次验证 SHA-256；不生成或购买线上素材。
- 每批默认 3 次，每次新建匿名浏览器上下文，关闭浏览器缓存，固定 Chrome、视口和软件渲染设置。
- 单独测量编辑器就绪、导入至首帧、缩略图就绪、播放首帧响应、定位帧响应、裁切响应、视频解码掉帧率、长任务数、导出 RTF。
- 播放和定位计时到视频帧回调；掉帧率来自 `getVideoPlaybackQuality()` 的实际帧计数。不能取得指标时显示不完整，不填零。
- 播放固定 2 秒，定位到约 55%，将出点裁切到约 70%，核对实际成片时长后点击真实导出按钮。确认生成非空 MP4，再计算 **RTF = 导出总耗时 / 成片时长**，其中包含首次导出代码下载。RTF 越低越好。
- 阈值沿用业务项目现有 `editor-benchmark.config.json` 的目标。运行中的导出引擎、软件渲染器、CPU、工具版本、素材哈希和场景版本全部记录；变化时分开比较，不将 Linux 软件渲染结果当作用户硬件性能。

定时任务每天自动包含两类采集。手动运行增加 `suite`：默认 `lighthouse`；选择 `editor` 可只测编辑器（`routes` 留空），选择 `all` 可同时测两类。编辑器实操仍为桌面基准，`suite=editor` 可选 `device=all` 或 `desktop`；手机端覆盖编辑器页面的 Lighthouse 首次加载，不混入这套实操历史。`environment` 和 `runs` 沿用现有输入。

编辑器批次长期保存在 `monitor-data` 分支的 `editor-history/`，与 Lighthouse 历史独立。看板提供逐指标趋势、具体未达标项、每次原始数据、JSON 和静态 HTML 报告；完整阶段诊断放入 30 天 Artifact。先归档和发布可用证据，再由 `Collection health` 报告未完成的测量。

无人值守采集器仅供 Linux GitHub Actions 使用：runner 没有 `ego-browser` 时使用固定 Chrome 与 Puppeteer Core；若检测到 `ego-browser`，会拒绝替代它。本地浏览器操作仍使用 `ego-browser`。本地人工复测可使用同一固定素材，按以上操作顺序复测，并单独标明本机的浏览器、硬件和引擎，不能与 CI 混作同一基线。

## 报告查看与下载

- **查看逐页报告 / 下载报告 JSON：** 看板直接提供每个页面最近一次采集中的真实代表报告。代表报告选取最接近 Performance 中位数的那次测量，因此其他指标不一定恰好等于摘要的逐项中位数。
- **下载批次摘要：** 每个历史批次均可直接下载 JSON，长期保留。
- **下载完整报告 ZIP：** 包含该环境所有采样和重试生成的原始 HTML/JSON，以及 `summary.json`。通过 Actions Artifact 保存 **30 天**，下载需登录 GitHub。到期后看板明确提示；历史指标仍保留。
- 最新逐页报告随 Pages 站点发布，不将完整原始报告提交到 Git 历史。只测一个环境或部分页面时，发布过程从未过期的既有 Artifact 恢复其余页面最近的代表报告；无法恢复时保留指标与批次下载信息，不伪造报告入口。

仓库和看板公开，只采集匿名可见内容。历史订单和积分记录仅包含未登录入口。若以后要测登录后的页面，需使用专用测试账号并先调整报告的访问和存储方案。

## 工作流与数据

单个 `.github/workflows/monitor.yml` 管理全部流程：

`Required Quality Gate → 双环境采集 → Artifact 归档 → monitor-data 指标归档 → 静态看板构建 → GitHub Pages → Collection health`

Pages 部署依赖唯一的 `Required Quality Gate`，不会绕过检查。整条监控流程有非取消式互斥锁，防止历史分支和看板相互覆盖。重复处理同一批次不会覆盖已归档记录；Actions 重跑以新的 attempt 单独保存。

权限按任务授予：采集只读；归档需要 `contents: write` 和 `actions: read`；Pages 发布使用 `pages: write` 与 `id-token: write`。均使用内置 `GITHUB_TOKEN` / OIDC，不需要额外 PAT 或云服务密钥。仓库 Pages 来源应设为 **GitHub Actions**。

## 本地开发与验证

Node 版本见 `.node-version`（Lighthouse 要求 Node ≥22.19），pnpm 版本见 `package.json`。

```sh
pnpm install --frozen-lockfile
pnpm verify:session
pnpm test
```

`verify:session` 检查 JavaScript 语法、配置、工作流 YAML 和中英文翻译；测试单独执行，CI 必须执行两者。测试使用模拟测量结果与临时文件，不请求正式环境。

手动采集需安装配置指定的 Chrome for Testing，并通过 `CHROME_PATH` 指定其可执行文件：

```sh
pnpm collect --environment=staging --routes=landing,home --runs=3
pnpm collect --environment=staging --device=mobile --routes=landing,home --runs=3
```

构建看板读取本地 `monitor-data/history/`。CI 会恢复历史分支和报告，本地可提供已有归档：

```sh
pnpm build
```

代码目录：`scripts/lib.mjs`（校验、聚合与状态）、`scripts/collect.mjs`（采集）、`scripts/archive.mjs`（历史归档）、`scripts/build.mjs`（静态站点）、`web/`（看板）、`tests/`（回归测试）。
