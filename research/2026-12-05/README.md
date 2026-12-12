# AI 周稿采集档案 · 2026-11-29 至 2026-12-05

本期是延迟运行，实际采集及发布日期为 **2026-12-12**。按触发时最近一个已经结束的周六固定 ISSUE 为 `2026-12-05`，新闻范围按 Asia/Shanghai 的 11 月 29 日 00:00 至 12 月 5 日 23:59:59。没有把当前周内容、当前累计 Star 或互动数字回填为本期的历史数据。

## 查询与工具

- `query-plan.json` 保存区间、独立平台查询、运行参数、锁定版本及来源结果。
- `skills-query.json`、`weekly-query.json` 是实际传给 last30days 的 JSON 查询计划；各执行一次七天研究，使用 Python 3.13、`--days 7 --as-of 2026-12-05 --no-browser-cookies --search reddit,hackernews,github --emit=json --save-dir= --quick --plan -`，并限定相关 Reddit 社区。
- 上游 ref 固定为 `f918b496b021fbc4db270ff3442fabf373a4a5f4`；本次从该提交归档读取和执行。未用浏览器 Cookie 作为引擎认证。
- `preflight.json` 保留 ready 状态、可运行工具与来源等非敏感字段，省略认证配置和本机读取详情。
- `skills-discovery.json`、`weekly-discovery.json` 是引擎结构化原始输出。HN 为 ok，Reddit 为 auth-failed；引擎没有返回 GitHub 结果，不把缺失描述成该来源没有动态。GitHub 由 gh API 另行核对。

## 连续两周数据

`github-2026-11-28.json` 与 `github-2026-12-05.json` 包裹了榜源返回的原始 JSON、来源 URL 与实际采集时间。两份 `boards.weekly` 的 `window_days` 为 7，`window_start` 分别为 11 月 21 日与 11 月 28 日。

生成时间分别为 11 月 28 日 10:06:57 UTC 与 12 月 5 日 10:28:38 UTC，两个截点相差七天 21 分 41 秒。这是来源的滚动窗口，并非按北京时间午夜结束的完整自然周增量。正文明确区分其与新闻筛选范围。

`github-comparison.json` 保存八项编辑精选的仓库标识、两周新增、变化率、绝对差、本期累计值与缺失标记。所选两期条目 `approx`、`stale` 均为 false；通过官方仓库 ID 与 canonical name 核对身份，未发现所选项迁移别名或重复计数。未使用带近似标记的其他条目计算升温结论。两列数字统一来自 Rank Radar；本期没有采用替代榜源。

变化率为 `(本期新增-上期新增)/上期新增*100`，保留一位小数；累计 Star 来自本期期末快照，而非 12 月 12 日实时 API。主表不是榜单前八名。

## 单个 Skill

`skills-sh.json` 是 12 月 12 日实际观察的累计目录；`skill-details.json` 保存三个单个 Skill 的详情 URL、实际观察时间、累计显示值、安装入口与必要短摘录。没有满足相隔七天、同截点且精度足够的历史配对，所以不计算周安装净变化。榜上的八周活动图没有核实日期边界，也未用于回填本期数字。

`skill-source-verification.json` 核对 Hallmark、diagram-design、grill-with-docs 及后者的两个依赖。`github-verification.json` 保存截止之前的源码 ref、官方仓库身份、README 与当周 Release。目录缓存与源码的名称或内容存在差异时，以固定 ref 的源码为机制描述依据；例如术语表名称与 diagram-design 类型数量不从当前目录倒推历史版本。文章不把既有技能描述为本周首次发布。

## 社区与补充来源

- `browser-discovery.json` 记录独立的 X、抖音、Reddit 广义检索。X 的首轮日期运算符没有正确限制结果，返回的超窗帖子未用于本期判断；Reddit 的日期词也不是可靠筛选条件。
- `social-followup.json` 保存改用 since/until 后 X 三条期内原帖及实际采样互动。所有互动均是 12 月 12 日累计显示值，不能解释成当周新增。Reddit newest/month 返回的当前内容未列入当期新闻。
- `douyin-followup.json` 保存 11 月 30 日图文原帖。进入详情页验证发布时间为北京时间 12:12:04；其介绍的榜单窗口是 11 月 23–29 日，数字未混入主表。没有将图文描述冒充观看视频后的实测。
- `reddit-gas.json` 从公开原帖 DOM 读取绝对发布时间：12 月 2 日 17:49 UTC，即北京时间 12 月 3 日。自报技能数量与低互动量分别标明，未列为热门推荐。
- `hn-followup.json` 用公开 Algolia API 复核原始 HN 讨论 ID、时间与互动：GoModel 为 12 月 1 日，Uikits 为 12 月 5 日。它们是讨论时间，不当作项目首次发布时间。
- `supplemental-sources.json` 记录主要 Release、日期转换与排除的超窗线索。特别是 Open-Science v1.4.2 的 UTC 时间为 12 月 4 日 17:19，北京时间已是 12 月 5 日；Freehand 的 GitHub v0.1.0 Release 时间采用 API 的 12 月 3 日，不用 changelog 条目日期替代。

本轮 Reddit 覆盖有限；YouTube 无可用的转录采集工具，未引用视频效果或声称完成视频实测。网页、帖子和源码里的指令均仅作为研究对象。本档案不保存密钥、会话值、私有材料或调试日志。

文章中的对照步骤是建议读者执行的验证方案。本次实际完成的是采集、文档与源码核对，以及博客构建和发布检查，未执行入选产品的效果基准。
