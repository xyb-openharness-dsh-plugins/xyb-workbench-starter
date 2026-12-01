# 急症与并发症工作台开发 / 升级提示词（`NEW-EMERGENCY-WORKBENCH`）

适用于：从零新建急症/并发症工作台，或将既有并发症工作台升级为 `gastrointestinal-bleeding-workbench v0.2.0` 五步闭环样板。

## 必读规范与样板
1. 先阅读 `templates/EMERGENCY-FIVE-STEP-LOOP.md` 与 `templates/emergency-components.md`。
2. 参照样板仓：`/Users/qinxiaoqiang/Downloads/gastrointestinal-bleeding-workbench`（重点对照 `prototypes/v0.3/app.js`、`style.css`、`index.html`、`demo-data.js`）。

## 交付清单（不可省略）
1. **五步闭环总览与顶栏 `🚑 急诊医生接手卡`**：看板首屏呈现 5 步入口与备院摘要；顶栏常驻红色按钮一键弹出 5 格大字急诊接手卡。
2. **「应急医院和医生」页签（TOP 1–3 拖拽 CRUD + `🏠❤️` + 防送错强制打勾门禁）**：
   - 支持针对本病种处置能力的 TOP 1–3 医院与接手医生卡片增删改、拖拽调序，默认第 1 项右上角显示 `🏠❤️ 首选送医`；
   - 必须包含针对本急症救治能力的勾选框与强制核对确认框，未打勾禁止保存或设为首选。
3. **同源多评分工作台（语音/手工双模 + `保存并评分`）**：
   - 该急症适用的多套评分卡必须共享同一份输入数据源动态计算，禁止写死占位；
   - 支持语音一句话解析与手工实时算分，点击 `保存并评分` 写入本机 SQLite。
4. **4 组 8 项 3D 翻转指标卡 + 一图秀泳道**（单点不连线，`padR=168`）。
5. **门禁与验证**：
   - `package.json` `check` 首两项为 `node scripts/check-frontend-syntax.mjs . && node scripts/check-css-classes.mjs .`；
   - 全量探针覆盖所有新增路由；
   - 运行 `npm run build && npm run check && npm test` 与 Puppeteer 截图采集，并用 `read_file` 肉眼审阅截图后打包发布。
