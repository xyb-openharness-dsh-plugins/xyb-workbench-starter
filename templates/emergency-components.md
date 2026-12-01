# 急症与并发症工作台三大标准组件复用清单

> 源码参照：`/Users/qinxiaoqiang/Downloads/gastrointestinal-bleeding-workbench/prototypes/v0.3/{app.js, style.css, index.html, demo-data.js}`

## 组件 1：顶栏常驻 `🚑 急诊医生 30 秒接手卡`
- **HTML 触发器**：置于 `.top-actions` 首位：
  `<button class="er-handoff-trigger" type="button" data-action="er-handoff-modal" aria-label="打开急诊医生30秒接手卡">🚑 急诊医生接手卡</button>`
- **5 格结构（`erHandoffData()` / `erHandoffHtml()`）**：
  1. 原发疾病与关键手术/解剖背景；
  2. 最近一次发作时间、表现与生命体征；
  3. 抗栓/抗肿瘤/激素/抗癫痫等高危药物与最后服药时间；
  4. 近期基线化验与同源评分汇总（如 `GBS · AIMS65 · Rockall`）；
  5. 血型、过敏史与绝对处置红线（医生原话）。

## 组件 2：应急医院和医生（TOP 1–3 拖拽 CRUD + `🏠❤️` 首选 + 防送错强制打勾门禁）
- **数据存储**：复用冻结表 `subject_records`，写入 `kind: 'hospital'`, `isEmergencyOption: true`, `priorityRank: 1|2|3`, `capabilityVerified: boolean`, `capabilities: string[]`, `doctor`, `phone`, `transport`, `note`。（历史就诊时间线需过滤 `!r.isEmergencyOption`）
- **核心交互**：
  - 卡片 `draggable="true"`，支持 `dragstart`/`dragover`/`drop` 重排 `priorityRank` 并实时落盘 SQLite；
  - 默认第 1 张卡片右上角固定展示 `.er-hosp-home-badge`（`🏠❤️ 首选送医`）并自动同步至看板首屏与 30 秒接手卡；
  - **强制打勾门禁**：表单保存与「设为首选 🏠❤️」前强制校验 `capabilities.length > 0 && capabilityVerified === true`，防止发作时送错无对应急诊救治能力（如无 24h 急诊胃镜/介入栓塞/CCU/血库）的医院。

## 组件 3：同源多评分工作台（语音/手工双模 + `保存并评分` 入库）
- **统一数据源**：`unifiedScoreInputs()` 合并 SQLite 最新记录（`lab`/`bleed`/`report`/`trialProfile`）与实时草稿 `state.scoreDraft`，同时驱动该急症的全部评分卡（不留写死 `null` 的占位评分卡）。
- **双模录入**：
  - `⌨️ 手工快速输入（实时算分）`：`input`/`change` 事件调用 `applyLiveScoreField()` 毫秒级重算评分卡；
  - `🎙️ 语音 / 一句话急诊后录入（写库）`：正则抽取临床与化验数值；
  - 两者主按钮统一为 **`保存并评分`**，调用 `saveScoreInputsToDb()` 写入 SQLite 并刷新全站。
