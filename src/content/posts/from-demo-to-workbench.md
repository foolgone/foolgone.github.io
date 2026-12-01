---
title: 从“工程演示版”到日常工作台：清零分层欠账与 6 个 UX 闭环 PR 实录
description: 后端 193 个模块清零最后一条分层豁免，加上多租户审计、Judge v1.2.5 评审 NO-GO，以及一份数据分析师视角试用报告逼出来的 6 个体验闭环 PR。
pubDate: 2026-12-01
tags: ['架构', '产品', '工程', '复盘']
---

上一篇复盘（`7 条门禁全绿，10 处违规照旧`）结束时，仓库里还挂着三条显式登记在 `.importlinter` 的 `ignore_imports` 欠账：

```text
app.core.ownership    → app.models
app.core.pagination   → app.schemas
app.core.cost_tracker → app.models
```

它们像三颗钉子，提醒着「核心层还在偷偷认识 ORM 和 DTO」。而另一个更刺眼的现实，来自我用数据分析师视角从头到尾试用线上环境写下的一份体验报告：后端链路全通，但页面看起来仍然像一套「研发自嗨的 Demo」。

这一轮没有盲目堆新特性，而是按 **「从低向上、从内而外、从简单到复杂」** 拆成两条线推进：先补齐底座治理与分层收口，再把真实分析师每天会撞到的 11 个体验断点逐个打通。

---

## 一、底座收口：0 分层欠账、不可篡改审计与 NO-GO 决策

### 1. 清零最后 3 条 `core → models/schemas` 欠账

前两条在治理包（PR #61）里先拆掉：`ownership.py` 用结构化属性访问替代对 `User` ORM 的直接导入，`pagination.py` 的排序与分页执行沉回 `app/repositories/pagination.py`。最后一条 `app.core.cost_tracker -> app.models` 在 PR #70 收口：

- `app/core/cost_tracker.py` 只保留纯定价与成本拆分（`CostBreakdown`、`compute_cost`），零 ORM、零 SQLAlchemy；
- `CostTracker`（`llm_calls` 的幂等 upsert 与聚合查询）迁入 `app/repositories/cost_tracker.py`；
- 依赖它的 `DegradationManager` 迁入 `app/agents/degradation_manager.py`。

改完之后跑 `lint-imports`：

```text
Analyzed 193 files, 672 dependencies.
Contracts: 5 kept, 0 broken.
```

`ignore_imports` 彻底为空，全后端 193 个模块实现 **0 豁免严格单向分层**。

### 2. 多租户与不可篡改审计（M4-A）

这一轮把租户隔离与审计也落成了数据库级硬约束（迁移 `026`）：

- `audit_logs` 加了 PostgreSQL `BEFORE UPDATE OR DELETE` 触发器 `trg_audit_logs_append_only`——哪怕拿到数据库写权限，单条审计记录也无法被 `UPDATE` 或 `DELETE`；
- 高危操作（删除数据源、恢复卡死评测、登录、取消/重试任务）走事务内 Outbox 表 + 5 秒定时投递，敏感字段统一脱敏，并上线了管理员专属 `/audit-logs` 页面与 JSON/CSV 导出；
- 云端同时挂好了 Prometheus 5 条核心告警规则（API 宕机、LLM 错误率、P95 延迟、Agent 失败激增、日成本突增）和每日 03:15 的 `pg_dump` 自动轮转备份。

### 3. 一次克制的 NO-GO：冻结 Judge v1.2.5

在 RAG 评测模块里，我们原本打算把 Judge Prompt 升级到 `v1.2.5`。但跑完对照评估后，收益并没有稳定压过评分波动。与其为了“看起来迭代了”强行切流，不如在 `docs/releases/` 里留下一份正式的 **NO-GO 评估档案**，保持 `v1.2.5` 处于 `frozen / inactive`，默认继续使用更稳定的 `v1.0.0`。工程上，敢说“这次不上线”往往比硬上线更值钱。

---

## 二、一份试用报告暴露的 11 个体验断点

底座稳了以后，我切到普通体验账号 `demo@example.com` 完整跑了一遍线上流程，记下了 11 个最伤信任感的问题，按严重程度分成三批，用 6 个小 PR（#64–#69）全部消化掉：

### Batch 1（PR #64）：先止血——清黑话、统一信息架构、修基础交互

1. **清理 6 处研发黑话与内部备忘录**：登录页裸露的 `MVP` 标签、成本卡上的 `price:2026-11-default`、清洗弹窗里的代码变量名 `remove_duplicates` / `normalize_text`、报告弹窗里的 `html 后端返回 422，界面不提供`、知识库页的 `PG_TRGM + 向量混合排序`，以及 RAG 评测页大段的内部演示话术，全部替换为面向业务用户的自然中文。
2. **修复“盲盒下拉框”的根因**：RAG 评测页 3 个筛选框全部显示 `请选择`。翻开 `Select.jsx` 一看，只有一行 Bug：
   ```js
   const selectedValues = multiple ? ... : value ? [value] : []
   ```
   当默认选项是 `{ label: '全部状态', value: '' }` 时，`''` 是 falsy，直接回退到了默认 placeholder。修复后全站所有“全部…”筛选器立刻正常回显。
3. **细节顺手修干净**：右上角 Toast `top` 从 `24px` 移到 `76px`，不再挡住用户菜单；非数据源页面（QA 数据集 / RAG 评测 / 审计日志）隐藏顶部全局数据源选择器；全站序号连续化为 `01`–`10`。

### Batch 2（PR #65）+ 复测精修（PR #66）：修复 P0 数据可信度与质检闭环

试用时最致命的两个现象，查到底层其实都是非常具体的工程小坑：

1. **质量评估详情页总分 84，但 5 维得分全为 0**：根因是演示种子 `demo_seed_service.py` 往 `dimensions` 写了扁平整数 + 旧键名（`politeness` / `efficiency`），而评估接口与前端读的是嵌套对象 `{ score, issues }` + 标准 5 维（`accuracy` / `completeness` / `hallucination` / `tone` / `compliance`）。
2. **列表显示 `84`，概览均分显示 `83.7`**：单条样本原值就是 `83.7`，列表组件做了 `Math.round()` 取整，概览保留了 1 位小数，同一页自己跟自己打架。

顺手一起补齐的还有质检排查闭环：后端列表接口批量关联 `user_message` / `ai_response` 预览（无 N+1）并透传 `suggestions`；前端列表增加对话摘要、短板维度标签、状态筛选、搜索与 CSV 导出；详情页放开任意记录「人工纠偏」；清洗结果补齐「最高质量分」区间筛选（可直接筛 `< 60` 的差评）。

上线复测时又抓出 1 个真 Bug + 4 个视觉小瑕疵（PR #66）：
- **428 缺 Key 双层弹窗叠层**：Axios 拦截器把错误标准化成了 `{ status: 428 }`（没有 `.response`），此前弹窗里写 `err?.response?.status === 428` 根本没命中；改成 `(err?.status ?? err?.response?.status) === 428` 后，点击启动任务遇到 428 立刻关闭底层弹窗，只留凭据设置弹窗。
- **详情页总分圆环四角轻微裁切**：`viewBox="0 0 100 100"` 的 SVG 里，`lg` 尺寸写了 `radius: 56` + `strokeWidth: 8`，外圈直接画到了画布外面；调回 `sm=40 / md=42 / lg=44` 立刻圆润。
- **4 档分布进度条全显暗红**：`Progress` 默认按 `< 60%` 标红，导致 33% 占比的「优秀 / 良好 / 合格」卡片全变红；新增显式语义色后，4 档清晰区分 绿 / 蓝 / 琥珀黄 / 红。

### Batch 3（PR #67）+ 最后一公里（PR #68–#69）：独立洞察看板与全站开箱有数

最后把分析师高频工作流的最后一环补全：

- **独立「对话洞察」看板（`/insights`）**：复用已有的 `GET/POST /datasources/{id}/analysis/insights`，搭建独立看板（情感分布环形图、客户意图 Top 8 柱状图、带优先级和建议的核心痛点、高频提问 TOP、新兴话题、批次对比）。情感环形图中心文案专门做成 `占比分布 / 100%`，避免把百分比之和误读成 `n=100` 样本量。
- **Badcase 一键闭环**：质量评估详情页可直接把低分对话「沉淀为知识待补充」或「加入 QA 数据集」草稿版本。
- **ASR 服务商一键预设**：语音转写配置页内置通义千问 Qwen3-ASR / SiliconFlow / OpenAI / Groq 四个一键预设模板。
- **全站 8 大模块 100% 开箱有数**：演示种子同步补齐示例洞察、示例 QA 数据集（`v1` 已发布 + `v2` 草稿）与 2 条已完成 RAG 评测 Run（呈现 F/C/R 指标提升趋势，且支持直接 Run 对比）。

---

## 三、这一轮最实在的收获

回头看这一轮 14 个 PR（#56–#70），没有哪一个改动靠“炫技”，但加在一起带来的质变非常直观：

1. **架构约束不能留“只剩 1 条”的尾巴**：只要 `.importlinter` 里还有豁免，就总有理由再加一条；清零之后，任何越界在本地跑单测那一刻就会被拦下。
2. **线上复测比自测值钱十倍**：`428` 错误对象少 `.response`、`GET /qa-datasets` 列表不带 `versions`、SVG 圆环 `r=56` 超出 `viewBox`、百分比环形图中心显示 `n=100`——这些全是真实点一遍才能抓到的细节。
3. **小步快跑 + 增量发布**：云端 2 核机器上，每次代码变更用 2 行 overlay `Dockerfile` 几秒内重建镜像、容器内 `grep` 验证新符号、再通过 HTTPS 实测接口返回，比盲目全量重建稳得多。

到今天为止，AI Insight Hub 终于从「能跑通链路的工程项目」，变成了一套真正拿得出手、每天能顺手打开用的 AI 客服数据分析与 RAG 评测工作台。
