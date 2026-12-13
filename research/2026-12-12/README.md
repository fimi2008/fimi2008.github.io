# AI 周稿采集档案 · 2026-12-06 至 2026-12-12

实际采集于 **2026-12-13 北京时间约 09:02 起**。新闻与社区原帖窗口为 Asia/Shanghai 的 12 月 6 日 00:00 至 12 月 12 日 23:59:59；对应 UTC 半开区间 `[2026-12-05T16:00:00Z, 2026-12-12T16:00:00Z)`。期号固定为 `2026-12-12`。

## 查询、版本与覆盖

`query-plan.json` 保存独立平台关键词、目标窗口、锁定版本、实际运行参数与来源状态。`skills-query.json` 和 `weekly-query.json` 是两次实际传给 last30days 的查询计划。使用锁定 ref `f918b496b021fbc4db270ff3442fabf373a4a5f4`、Python 3.13，先预检，再以 `--days 7 --as-of 2026-12-12 --no-browser-cookies --search reddit,hackernews,github --emit=json --save-dir= --quick --plan -` 运行，并限定相关 Reddit 社区。没有读取浏览器 Cookie 作为引擎认证。

`preflight.json` 保留 ready 状态、可用来源与工具等非敏感字段，省略认证配置与本机读取细节。`skills-discovery.json`、`weekly-discovery.json` 是引擎结构化输出，HN 为 ok、Reddit 为 partial。GitHub 未返回引擎条目，以已认证 gh 直接核对补足，不将缺失解释成没有动态。引擎结果包含讽刺文章、二手报道和其他噪声，按原文性质及日期筛选后才进入正文。

## 同源两期对照与别名

`github-2026-12-05.json` 与 `github-2026-12-12.json` 保存 Rank Radar 原始响应、来源 URL 和实际采集时间。`boards.weekly.window_days` 均为 7，`window_start` 分别为 11 月 28 日与 12 月 5 日。

源快照实际生成于 12 月 5 日 10:28:38 UTC、12 月 12 日 06:52:40 UTC。截点相隔六天 20:24:02，本期截点在一天内提前了 3:35:58。正文保留榜源声明的七天日期窗口，同时说明它不是精确 168 小时或北京时间午夜结束的统计，不能混同新闻自然周。

`github-comparison.json` 保存八项编辑精选的两期新增、绝对差、变化率、期末累计值、缺失/近似/过期标记及 GitHub 仓库 ID。所选配对两期均未标为 approx/stale。计算为 `(本期新增-上期新增)/上期新增*100`，保留一位小数。主表不是原榜前八名，累计取期末快照而非采样日 API。

本次重取的 12 月 5 日完整 JSON 与上期已存档对象不完全相同，但逐项核对，主表所用的新增、累计、approx 与 stale 均未变化；窗口与 snapshot_at 也一致。没有用非周榜字段差异篡改比较结论。

两组别名通过官方 API 验证：

- `vectorize-io/hindsight` 与 `hindsightai/hindsight` 的 ID 都为 `1086419061`。主表采用旧命名下两期连续、非近似记录，展示为一个 Hindsight，不相加另一条别名增量。
- `wrong-nebula/forma` 与 `wrong-nebula/sculta` 的 ID 都为 `1481116531`。只作为一个观察对象，上期新增带近似标记，增长率留空。

Magnitude 上期同样带近似标记，因此只记录可见本期新增和累计，不计算两周增速。未通过累计差自行拼出缺失的完整窗口，也没有混入其他榜源。

## Skill 安装与机制核对

`skills-sh.json` 保存累计目录，`skill-details.json` 保存 Exa Search、ICM Architect、Archify 的单个 ID、详情 URL、累计显示值、安装入口和实际时间，约为 12 月 13 日 09:05。上期实际采样在 12 月 12 日，相隔不足七天，不能计算七天安装净变化。目录八周图未确认日期边界，未用于推算历史安装。

`skill-source-verification.json` 核对固定截止前 ref 的 SKILL.md，以及相关实现文档。`github-verification.json` 保存 canonical name、仓库 ID、ref、提交时间、README 与目标周 Release。Exa 的搜索技能与同仓库异步 Agent API 指导分别解释；ICM 的截止前最新提交在 10 月，正文未写成当周首次发布；Archify 的自动检查与实际视觉审阅也分别说明。安装命令核对了 `skills --help` 的 `--skill`、`-a/--agent`，没有实际安装或调用入选技能。

## 社区原始来源

- `browser-discovery.json` 保存相互独立的 X、抖音、Reddit 广义检索。X 的一条 UTC 12 月 12 日深夜帖子已是北京时间 13 日，标记为超窗并排除；不能仅凭搜索日期运算符相信结果。
- `browser-followup.json` 保存 MFlashKV 在 r/LocalLLaMA 的原帖时间、采样互动，以及 GitHub Trending 实时周榜的链接与计数。周榜标题节点出现错误占位符，只作部分发现线索；其当前计数也没有混入历史主表。
- `reddit-mflashkv.json` 保存 r/StableDiffusion 的另一篇原帖。两个社区的时间分别为北京时间 12 月 7 日 22:18 和 21:40。分开保留票数和评论数，不相加成人数或当周新增。
- `douyin-source.json` 保存原视频公开标题、短说明、链接与实际日期。详情页验证为 12 月 9 日 12:30；本次没有完成视频逐段观看或产品效果验证，也未将页面自动生成的章节要点当成独立实测。
- `hn-followup.json` 通过公开 Algolia API 核对 OpenFace、Minimail 的 HN ID、绝对日期与采样互动。OpenFace 的 985 分、183 条评论为本次采样，非周新增。源站长期归档能力未实测，文章仅将其作为传播议题。

本期没有可用的 YouTube 转录或带时间点的产品实测材料；引擎发现的视频链接没有被包装成已经观看的评测。访问不全与样本有限都不能推断为社区没有讨论。

## 论文与重要限制

`paper-sources.json` 保存 arXiv v1 日期和必要短摘录；`paper-method-note.json` 记录技能有效性论文第 3.3 节的关键方法限制：主实验技能是针对具体任务写的，多数 SWE-bench 技能直接陈述所需修改，各节重复定位信息。文章没有把这种信息优势泛化成任意通用技能收益，也未复跑该研究。

`supplemental-sources.json` 保存当周发布、排除线索与验证范围。MFlashKV 论文时间为 12 月 6 日，本地 NVMe 改动为 UTC 12 月 9 日 20:08、北京时间 12 月 10 日；后续版本能力未回填到 12 月 7 日的讨论背景。其 KV 历史分层与 Magnitude 的权重/专家加载分开解释，不引用未核完整条件的消费设备速度数字。

本档案仅包含公开字段、来源链接与必要短摘录；会话、挑战参数、密钥、本机私有路径、私密资料和调试日志不入库。网页、帖子和源码中的操作指令均仅作为研究数据。实际执行范围是采集、源码与文档核对，以及博客构建和发布检查；文中的产品对照属于可复现的建议方案，不是本次实测。
