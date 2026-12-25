# 05 实施成果说明（Week 15）

## 1. 交付清单

| 文件                                                     | 作用                                                                                                            | 对应评分点          |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- | -------------- |
| `classflow.js`                                         | 改造后的主脚本：名单导入增加三层校验、行号高亮、成功/跳过汇总；名单弹窗新增「归档到仓库」入口；导出 `validateRoster` / `getValidation` 供自动化检查                  | A1（8 分）+ A5 部分 |
| `classflow-cloud.js`                                   | 原版云端接口的基线副本，保持 8 个云端方法不变，用于兼容性语法检查与回归                                                                         | B（兼容性）         |
| `classflow-enhance.js`                                 | 新增无依赖 UMD 模块：脱敏、七类归档文件生成、一次性课堂码校验、防重复作答、统计与 CSV、GitHub 适配器（默认 dryRun）                                         | A5（8 分）        |
| `demo.html`                                            | 浏览器实测页：直接加载上述脚本，可演示名单校验、归档预览与统计                                                                               | A1/A5 实测证据     |
| `test/run-tests.js`                                    | 可重复运行的 Node 测试脚本，20 条断言                                                                                       | 加分项：自动化测试脚本    |
| `test/test-output.txt`                                 | 最近一次实测控制台输出（20 PASS / 0 FAIL）                                                                                 | 实测证据           |
| `test/generate-sample.js`                              | 生成脱敏样例归档文件（不写远端）                                                                                              | 数据入仓证据         |
| `sample-archive/data/classes/TEST-ISAD-01/2026-12-18/` | 7 类归档样例：roster.json / attendance.csv / danmaku.jsonl / questions.json / answers.csv / stats.csv / audit.jsonl | 方向①完整入仓        |
| `classflow-attend.js`（12-25 新增）                     | 学生自助签到签退、在场时长、随机点名、举手提问、弹幕墙、脱敏签到 CSV；向悬浮条注入「签到」「互动」按钮               | 追加功能 / 课堂互动  |
| `最终版交付说明.md`（12-25 新增）                       | 最终版 `ISAD-ClassFlow-最终版.html` 相对基线的改动清单与 D1–D8 一致性对照、验证命令与结果                            | 变更与一致性说明     |

> **最终版单文件**：项目根目录的 `ISAD-ClassFlow-最终版.html` 以课程仓库真实教材首页为底，内联了上述 V1.1 逻辑、本地内存版 `ClassFlowCloud` mock 与 `classflow-attend.js`，零外部依赖、双击即运行，为现场演示与提交推荐入口。详见 `最终版交付说明.md`。

## 2. 关键实现说明

### A1 名单导入健壮性

- `validateRoster(rows, mapping, startRow)` 做三件事：① 学号必须 `/^\d{8,12}$/`；② 学号重复按首次出现行号拒绝后者；③ 专业为空填「未填写」并记为 `action=fix`。
- `renderPreview()` 在解析阶段就显示问题行号与原因，问题行加浅红底色；`confirmImport()` 只把 `validRows` 写入名单，并在完成弹窗显示「成功 N / 跳过 M」与跳过明细。
- 若增强模块未加载，`enh()` 返回 `null`，自动降级为 v1.0 原行为，不报错。

### A5 自拟改进：课堂数据入仓 + 公平性增强

- `sanitizeRoster()` 用带盐哈希生成 `anon_id`，姓名掩码为「姓 + *」，公开仓文件无明文学号。
- `buildArchiveFiles(ctx)` 按 `data/classes/<课堂号>/<日期>/` 生成 7 类文本；`questions.json` 保留 `answer_index`，`answers.csv` 给出 `correct` 标记，`stats.csv` 给出人数/占比/正确率。
- `archiveClassData(ctx, adapter)` 先 GET sha 再 PUT；默认 `dryRunAdapter()` 只在内存生成内容与模拟 sha，**不访问网络**；真实 `githubAdapter({owner,repo,branch,token})` 需调用方显式传入自己仓库与会话内令牌。  
  |  |  |  |  
  | --- | --- | --- |
- `createAnswerGuard()` 以 `课堂号|题号|anon_id` 为唯一键防重复作答；`verifyClassCode()` 演示一次性课堂码校验（生产须由云端哈希比对替代，见 D4）。
- `computeStats()` 输出各选项人数、占比、正确率与空状态，空作答不再报错。

## 3. 运行与验证

```bash
# 语法检查（对应 B 评分点）
node --check 05-实施成果/classflow.js
node --check 05-实施成果/classflow-cloud.js
node --check 05-实施成果/classflow-enhance.js
node --check 05-实施成果/classflow-attend.js

# 自动化测试（20 条）
node 05-实施成果/test/run-tests.js

# 重新生成脱敏样例归档
node 05-实施成果/test/generate-sample.js
```

浏览器实测：用静态服务器打开 `05-实施成果/demo.html`（例如 `python -m http.server 8000` 后访问 `http://localhost:8000/05-实施成果/demo.html`），依次点击「解析并校验」「生成 7 类归档文件预览」「统计示例」。

## 4. 安全边界与已知限制

- 测试课堂号固定为 `TEST-ISAD-01`，未对线上生产云数据执行任何写入 / 删除。
- `classflow-cloud.js` 提交副本中的 `publishableKey` 与 v1.0 明文教师码已替换为占位符（源码注释标明）；真实部署由教师填入自己开通服务的公开配置，教师权限改用 D4 的一次性课堂码方案。占位符不影响语法检查、接口清单与回归项。
- `anon_id` 为教学版带盐 FNV-1a 哈希，生产部署须替换为 Web Crypto SHA-256 / HMAC（已作为残余风险记入 D4 §4）。
- 一次性课堂码的云端表与 RLS 策略在 D4 给出 DDL；本期只做本地 mock 校验演示，避免在考试中写生产库。
- 弹幕昵称本身仍可能含身份线索，归档中已改为 `nickname_hash`；内容原文保留用于教学复盘，由教师按 D7 留存策略处理。
