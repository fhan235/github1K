# AGENTS.md — github1K 项目索引（给 AI Agent 看的导航）

> 目的：让 Agent 不必通读全仓即可定位代码、理解数据流和约束。人类读者请看 `README.md`。
> 行号会随修改漂移，以符号名为准。

## 1. 一句话概括

每天用 GitHub Search API 找出「昨天 <1000 Star、今天 ≥1000 Star」的仓库（**日榜**），每周六聚合一周日榜、复查、打分、用 LLM 写中文介绍，产出 Top 100（**周榜**），再构建为静态网站发布到 GitHub Pages（**站点**）。Python 3.10+，无服务器，全靠 GitHub Actions。

## 2. 三条流水线总览

```
[daily.yml 每天 UTC 22:00 / BJT 06:00]
python -m src.main --notify
  crawlers.github_api.fetch_boundary_repos()  ← Search API 边界区扫描
  storage.snapshot_store.load_latest_stars()  ← 昨日（或最近）快照作基准
  main.find_milestone_repos()                 ← 差分
  → data/snapshot_<D>_created-since-2020-01-01.json.gz   (入库)
  → data/daily/milestones_<D>_created-since-....json.gz  (入库，周榜的输入)
  → reports/summary-1k-<D>....md (入库) / reports/milestone-1k-<D>....md (不入库，传 COS/Artifact)
  → 企业微信推送

[weekly.yml 每周六 UTC 01:00 / BJT 09:00，窗口 = 上周六→本周五]
python -m src.weekly.main --notify
  source → aggregate → enrich(REST) → score → llm.triage → select_final → llm.intro → llm.highlights → reporter
  → data/weekly/weekly-<start>_to_<end>.json (入库，站点的输入)
  → reports/weekly/weekly-....md (入库) / .html (不入库，传 COS)
  → data/weekly/seen.json (入库，跨周去重名单)

[pages.yml 日/周榜成功后 workflow_run，或 push 改动 web/、build_site.py、data/weekly/*.json、data/daily/digest_*.json]
python scripts/build_site.py  → _site/ → GitHub Pages
```

## 3. 目录索引

| 路径 | 作用 | 备注 |
|---|---|---|
| `src/main.py` | **日榜入口** CLI（`--cold-start` `--notify` `-n` `--skip-save` `--created-since` `-v`） | 核心函数 `find_milestone_repos` |
| `src/config.py` | 全局配置 `Settings`（pydantic-settings，前缀 `G1K_`，读 `.env`，空值视为未设置） | 单例 `settings` |
| `src/models.py` | 日榜模型：`Milestone1KRepo`、`DailyMilestones`、`DailySnapshot` | |
| `src/crawlers/github_api.py` | Search API 爬虫：`fetch_boundary_repos`（日常）、`fetch_all_repos_above_1k`（冷启动）、`TokenPool` 多 token 轮询、`_search_once` 退避重试、`_fetch_slice` 按创建日期自适应二分 | 667 行，最复杂的模块 |
| `src/crawlers/languages.py` | 语言切片列表，末尾 `LANGUAGE_NONE_SENTINEL` 兜底无语言仓库 | 语言 × 创建日期二维切分绕开 1000 条上限 |
| `src/storage/snapshot_store.py` | 快照读写（`.json`/`.json.gz`）、`load_latest_stars`（找不到昨天则回退更早）、`cleanup_old_snapshots`、文件名后缀 `build_created_since_suffix` | |
| `src/storage/milestone_store.py` | 结构化日榜 `data/daily/milestones_*.json.gz` 读写 | 周榜首选数据源 |
| `src/reporters/markdown_reporter.py` | 日榜完整报告 / 摘要报告 Markdown | |
| `src/notifiers/wecom.py` | 企业微信推送（超长自动缩减 top_n）、`send_wecom_alert` | |
| `src/logging_setup.py` | Rich 控制台 + `logs/run-<D>.log` 文件日志，过滤 httpx 噪声 | |
| `src/utils/timezone.py` | `today_bjt()` / `now_bjt()` | **所有“今天”必须用它，不要用 `date.today()`** |
| `src/utils/snapshot_diff.py` | 旧版两快照对比工具（+ `docs/snapshot_diff_usage.md`） | 遗留工具，主流程不用 |
| `src/tools/peek_snapshot.py` | `g1k-peek` / `python -m src.tools.peek_snapshot <date> [--full/--grep...]` 查看压缩快照 | 解压副本到 `data/_peek/`（gitignore） |
| `src/daily_digest.py` | 日报 AI 摘要（类别 + 一句话定位 + 今日看点），复用周榜介绍逻辑 | **仅回填脚本调用，CI 不跑** |
| `src/weekly/main.py` | **周榜入口** CLI（见 §5） | |
| `src/weekly/source.py` | 周榜数据源：本地 JSON → COS JSON → Markdown 报告解析兜底（`parse_milestone_report`） | |
| `src/weekly/aggregate.py` | `aggregate` 跨天按 full_name 去重合并；`shortlist` 过滤合集/教程类与 `legacy_giant`，截断到 `weekly_enrich_limit` | |
| `src/weekly/enrich.py` | REST 复查（`GET /repos/...`）算 `weekly_gain`；`fetch_readme` + `clean_readme`；`apply_snapshot_stars`（回溯模式用快照还原） | |
| `src/weekly/score.py` | `score_candidate`（纯函数）/ `score_all` / `select_final` | 打分规则见 §6 |
| `src/weekly/llm.py` | OpenAI 兼容客户端 `LLMClient.chat_json`；`triage_candidates`、`generate_intro`（磁盘缓存）、`generate_highlights`；所有 system prompt | |
| `src/weekly/models.py` | 周榜模型链：`DailyEntry` → `WeeklyCandidate` → `EnrichedCandidate` → `ScoredCandidate`；`TriageItem`、`ProjectIntro`、`WeeklyHighlights` | 继承链，字段逐级累加 |
| `src/weekly/reporter.py` | 周报 MD/JSON/HTML 渲染与落盘、`load_seen`/`save_seen`、`_CATEGORY_LABELS` | |
| `src/weekly/publish.py` | 周报 HTML 上传腾讯云 COS（未配置则跳过） | |
| `scripts/build_site.py` | 周报/日榜 JSON + 快照 → `_site/` 静态站（**只依赖标准库**，CI 不装项目依赖） | 见 §8 |
| `scripts/backfill_weekly.py` | 按时间顺序回溯生成往期周榜（调用 `src.weekly.main --historical`），可 `--reset-seen` | 必须按时间先后跑 |
| `scripts/backfill_daily_digest.py` | 用 LLM 回填 `data/daily/digest_<D>.json` | 本地用 `.env.local`（hy4） |
| `scripts/backfill_daily_json.py` | 把 COS 上历史 Markdown 报告转为结构化 `milestones_*.json.gz` | 一次性迁移脚本 |
| `scripts/regen_highlights.py` | 对已有周榜补介绍（`--fill-intros`）/ 重写本周看点，名单不变 | |
| `scripts/regen_leak_intros.py` | 重写正文含英文字段名的旧介绍 | 一次性修复脚本 |
| `scripts/classify_projects.py` | 解析 summary 报告按关键词分类，产出 `content/classified/` | 早期公众号内容用，遗留 |
| `web/` | 站点前端：`index.html`（含 CSP）、`app.js`（原生 JS，无构建）、`style.css` | 见 §8 |
| `tests/` | pytest，62 个用例，全离线 | `pytest` 即可 |
| `analyze_diff.py`、`test_snapshot_diff.py`（根目录） | 早期诊断脚本 | 遗留，不在 testpaths 内 |
| `docs/` | `self_media_launch_plan.md`（自媒体运营计划）、`snapshot_diff_usage.md`、`assets/screenshot.png`（也用作 og 图） | |
| `content/` | 公众号文章草稿 | 非代码 |
| `.github/workflows/` | `daily.yml` / `weekly.yml` / `pages.yml` | |
| `_site/`、`logs/`、`data/_peek/`、`data/weekly/llm_cache/`、`reports/milestone-1k-*.md`、`reports/weekly/*.html` | 生成物 | **均在 .gitignore 中** |

## 4. 日榜核心逻辑（`src/main.py`）

- 扫描三个区：突破区 `stars:1000..G1K_ABOVE_UPPER(50000)`、候选区 `stars:G1K_CANDIDATE_LOWER(500)..999`、爆款区 `stars:>50000`。
- 差分：今天 ≥1000 且（昨天快照 <1000 或不存在）→ 突破。今日快照 = 突破区 ∪ 爆款区 ∪ 候选区。
- **伪增量**：昨天快照里不存在 → `unknown_yesterday=True`、`stars_yesterday=0`、`stars_gained=None`。
- **`gain_reliable`**：仅当昨天被追踪 **且** 基准快照恰好是前一天才为 True（断跑回退时为 False）。
- 无任何历史快照时自动冷启动（全量扫 ≥1000，30–60 分钟）。冷启动当天的日榜条目数会很大（>2000），下游（`build_site.py`、`backfill_daily_digest.py`）会把这种日子当基线日跳过。
- Search API 限速 30 次/分钟/Token，`request_interval=2.0`；多 token 用 `G1K_GITHUB_TOKENS` 逗号分隔。

## 5. 周榜流水线（`src/weekly/main.py`）

| Step | 函数 | 说明 |
|---|---|---|
| 1 | `source.fetch_daily_entries` | 默认窗口：昨天往前 7 天；`--start/--end` 或 `--week 2026-W42` |
| 2 | `aggregate.aggregate` + `shortlist` | 去重；丢弃 `collection`、`legacy_giant`（伪增量且 ≥50000） |
| 3 | `enrich.enrich_candidates` | REST 复查，`weekly_gain = current_stars − stars_at_first_seen`；`--historical` 时用 `apply_snapshot_stars` 以窗口结束次日快照还原 |
| 4 | `score.score_all` | 见 §6 |
| 5 | `llm.triage_candidates` | 对前 `top*2` 个批量（15/批）打类别 + `ok/junk/suspicious` |
| 6 | `score.select_final` | 剔 junk/归档/fork/已删；同 owner 只取一个；`seen.json` 中**本窗口之前**上过榜的不进主榜，若 `weekly_gain ≥ 500` 进「持续走强」附榜（最多 10） |
| 7 | `llm.generate_intro`（并发 `--workers` 4） | 先 `load_cached_intro`（换模型也会复用其他模型缓存） |
| 7.5 | `llm.generate_highlights` | 数字由 `build_highlight_facts` 先算好，LLM 只写文字 |
| 8–9 | `reporter.*`、`publish.upload_report` | 写 MD/JSON/HTML，非 dry-run 才更新 `seen.json` |

常用开关：`--dry-run`（不调 LLM，不改 seen）、`--no-enrich`、`--no-triage`、`--include-seen`、`--top N`、`--notify`。
失败策略：缺 LLM Key、粗筛全失败、介绍全失败都会**直接退出 1 且不写产物**（避免 CI 绿灯但内容为空）。

## 6. 打分规则（`src/weekly/score.py`，满分 100）

- 增长 35：`log1p(gain)/log1p(5000)`；gain 优先 `weekly_gain`，否则可信时用 `best_gained`，否则 0。
- 持续性 25：`days_seen≥2` +10；`weekly_gain>0` 再 +15×min(1, gain/2000)。
- 新鲜度 20：以首次上榜日计，创建 ≤90 天满分，≤365 天一半。
- 工程质量 20：license、topics≥3、描述≥20 字、14 天内有 push、fork/star 在 0.01–0.3，各 4 分。
- 扣分（写入 `flags`）：`suspected_legacy` −30、`no_description` −15、`suspected_star_farming` −25（≥2000 star 且 fork/star<0.005）、`enrich_failed` −10、`archived_or_fork` −100。

## 7. 数据文件与 Schema

所有日期文件名默认带 `_created-since-2020-01-01` 后缀（`G1K_CREATED_SINCE` 默认值）；不同后缀的数据互不混用。

| 文件 | 结构 | 生产者 → 消费者 |
|---|---|---|
| `data/snapshot_<D>_created-since-*.json.gz` | `{date, collected_at, repos: {full_name: stars}}` | 日榜 → 日榜差分、`build_site` 走势曲线、`enrich.apply_snapshot_stars` |
| `data/daily/milestones_<D>_created-since-*.json.gz` | `DailyMilestones`：`{date, baseline_date, created_since, repos:[Milestone1KRepo]}` | 日榜 → 周榜、站点日报 |
| `data/daily/digest_<D>.json` | `{date, headline, points[], items:{full_name:{category, one_liner, intro}}}` | 回填脚本 → 站点日报（目前只覆盖到 2026-11-05） |
| `data/weekly/weekly-<start>_to_<end>.json` | `{window:{start,end}, missing_days, total_breakthroughs, dry_run, top_n, highlights:{headline,points}, finalists:[ScoredCandidate + intro], continuing:[...]}` | 周榜 → 站点 |
| `data/weekly/seen.json` | `{full_name: {week:"2026-W23", date, score}}` | 周榜读写 |
| `data/weekly/llm_cache/<model>__<owner>__<repo>.json` | `ProjectIntro` | `llm.py` 读写，不入库 |
| `reports/summary-1k-*.md` / `reports/weekly/*.md` | 人读 Markdown | 入库 |

类别枚举（14 个）：`ai-agent ai-model dev-tools web-frontend security content-media data-finance learning-resource automation desktop-system mobile game hardware-iot other`。
**同时定义在三处**：`src/weekly/llm.py::_CATEGORIES`（含 prompt 文本）、`src/weekly/reporter.py::_CATEGORY_LABELS`、`web/app.js::CATEGORY_LABELS`——增删类别需三处同步。

## 8. 站点（`scripts/build_site.py` + `web/`）

- `build()`：读全部周报 JSON 与 `milestones_*.json.gz`（+ 同日 digest），日报↔周榜互链，从快照抽取走势（周榜：窗口前 7 天到后 1 天；日报：14 天），复制 `web/` 到 `_site/` 后写出：
  - `data/index.json`、`data/weeks/<id>.json`、`data/daily/index.json`、`data/daily/<D>.json`
  - 静态分享页 `w/<id>/index.html`、`d/<D>/index.html`，以及 `feed.xml`、`sitemap.xml`、`robots.txt`、`assets/og.png`
  - `_inject_index` 替换 `index.html` 中的 `__BASE_URL__`，按 `G1K_GOATCOUNTER` 注入统计
- 环境变量：`G1K_SITE_BASE_URL`（默认 `https://fhan235.github.io/github1K`）、`G1K_GOATCOUNTER`。
- `web/app.js`：两个视图（周榜 `loadWeek/render*`、日报 `initDaily/loadDay/renderDaily*`），路由在 URL hash（`#w=<id>`、`#v=daily&d=<D>`，见 `readHash/writeHash`），入口 `init()`。
- 访问统计（GoatCounter，配置了 `G1K_GOATCOUNTER` 才生效）：`app.js::gcCount/trackPV/trackClick` 记录各期周榜（路径 `w/<id>`）、各天日报（`d/<date>`）浏览和项目点击（事件 `click/<owner>/<repo>`，未区分期数，跨期聚合）；`build_site.py::_gc_pixel` 给 `/w/`、`/d/` 静态分享页注入 1×1 像素图（路径 `/w/<id>/`、`/d/<date>/`），分享页带 `default-src 'none'` 的最小 CSP。首页计数路径是站点根（count.js 自动记录）。
- 首页预渲染（`_render_prerender`，`_inject_index` 注入到 `#view-week` 之前）：最新一期的看点 + Top 20（`_PRERENDER_TOP_N`）直接写进 `index.html`，标题 / OG 描述按最新一期动态替换；`.prerender` 默认 `display:none`（JS 加载后由交互版替换 `#hero`/`#list`），无 JS 时靠 noscript 内联样式显示（该样式受 CSP 拦截，但不影响纯文本浏览）。**改 `web/index.html` 中被替换的 meta/title 原文时，要同步 `_inject_index` 里的替换目标，否则会静默失效**。
- 安全约束：所有文本用 `textContent`/`el()` 渲染，链接只允许 `github.com`，`index.html` 有严格 CSP（不允许内联脚本、外部 connect）。改前端时不要破坏这些约束。
- 本地预览：`python scripts/build_site.py && python -m http.server -d _site 8000`。

## 9. 配置与密钥

- 全部配置见 `src/config.py` 与 `.env.example`；关键变量：`G1K_GITHUB_TOKEN(S)`、`G1K_LLM_API_KEY`、`G1K_LLM_BASE_URL`（默认 DeepSeek）、`G1K_LLM_MODEL_TRIAGE/WRITER`、`G1K_LLM_REASONING_EFFORT`（混元填 `no_think`）、`G1K_LLM_TIMEOUT`、`G1K_WEEKLY_TOP_N`、`G1K_COS_*`、`G1K_WECOM_WEBHOOK_URL`、`G1K_REPORT_PUBLIC_BASE_URL`。
- `.env`（日常）与 `.env.local`（本地用混元 hy4 跑回填，`set -a; . ./.env.local; set +a`）**含真实密钥，已 gitignore，禁止读取后输出、提交或写入日志/产物**。
- CI 中 COS 密钥是 `TENCENT_*` Secrets，周榜工作流里映射为 `G1K_COS_*`。

## 10. 常用命令

```bash
pip install -e '.[dev]'                       # 项目使用 .venv/
pytest                                        # 全离线，约数秒
ruff check src scripts tests                  # line-length 100, py310

python -m src.main                            # 日榜（需要 GitHub Token，3–6 分钟）
python -m src.weekly.main --dry-run           # 周榜，不花 LLM 钱
python -m src.weekly.main --start 2026-10-24 --end 2026-10-30
python scripts/backfill_weekly.py --from 2026-05-30 --to 2026-10-30 --dry-run
python scripts/regen_highlights.py data/weekly/weekly-<...>.json
python -m src.tools.peek_snapshot 2026-11-30  # 查看快照
python scripts/build_site.py                  # 构建站点
```

## 11. 坑与约定（改代码前必读）

1. **时区**：一律 `src.utils.timezone.today_bjt()`；CI 在 UTC 22:00 运行，用 `date.today()` 会差一天。
2. **快照保留**：`cleanup_old_snapshots` 会删除本地 30 天前的快照，但 CI 的 `git add data/snapshot_*.json.gz` 不会暂存删除，所以仓库里保留了全部历史快照（站点走势曲线和 `--historical` 回溯依赖它们）。**本地跑 `src.main` 后不要把快照删除提交上去**（`git status` 里会出现 `D data/snapshot_*`）。
3. **伪增量**：`unknown_yesterday=True` 的增量不可信，排名/统计都不应使用 `stars_today - 0`。
4. **`seen.json` 有顺序依赖**：回溯往期必须按时间先后跑；`select_final` 只排除 `date < 窗口开始` 的记录，重跑同一周结果稳定。
5. **LLM 输出不可信**：README 用 `<untrusted_readme>` 包裹；LLM 输出只用于渲染，渲染 HTML 时用 `reporter._esc` 转义，前端用 `textContent`。
6. **LLM 兼容性**：`chat_json` 遇 400 会去掉 `response_format` 重试，遇 429 指数等待（合计约 5 分钟）；`_extract_json` 兼容 ```json 包裹。
7. **`build_site.py` 只能用标准库**（pages.yml 不安装依赖），不要在其中 import `src.*` 或第三方包。
8. **前端无构建步骤**，直接改 `web/*`；改动后 push 到 main 会自动触发 pages 部署。
9. **bot 提交不触发 push 事件**，所以 pages.yml 用 `workflow_run` 监听日/周榜工作流（按 workflow `name` 匹配，改工作流名称时要同步）。
10. 日报的 AI 内容（digest）只是一次性回填，2026-11-05 之后的日报没有 AI 摘要，属预期行为。
11. 数据目录体积大（`data/` ~187MB、`reports/` ~64MB，快照数百个），搜索代码时用 `glob` 限定 `src/ scripts/ web/ tests/`，避免扫描数据文件。

## 12. 测试对照

| 测试文件 | 覆盖 |
|---|---|
| `test_milestone.py` | `main.find_milestone_repos` 差分、伪增量、`gain_reliable` |
| `test_snapshot_store.py` | 快照读写、回退基准、`github_api._build_language_clause` |
| `test_milestone_store.py` | 结构化日榜读写、`source.milestones_to_entries` |
| `test_reporter.py` | 日榜 Markdown |
| `test_snapshot_diff.py` | `utils.snapshot_diff.find_latest_snapshots` |
| `test_daily_digest.py` | `daily_digest` 批处理与「只统计可信增量」 |
| `test_weekly_source.py` | Markdown 报告解析、`aggregate`、`shortlist` |
| `test_weekly_score.py` | 打分各扣分项与 `select_final` |
| `test_weekly_reporter.py` | 周报 MD/HTML 渲染与转义 |
| `test_weekly_intro_payload.py` / `test_weekly_llm_config.py` | LLM 载荷（中文标签、README 包裹）与配置校验 |
| `test_weekly_backfill.py` | `enrich.apply_snapshot_stars`（回溯模式）、`llm.build_highlight_facts` |

没有测试覆盖的：`crawlers/github_api.py` 的网络部分、`scripts/build_site.py`、`web/app.js`、各回填脚本。改这些时需要手动验证（如本地构建站点并预览）。
