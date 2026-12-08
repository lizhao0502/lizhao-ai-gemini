# Learnings

---

## [LRN-20260427-001] correction

**Logged**: 2026-04-27T00:00:00+08:00
**Priority**: high
**Status**: pending
**Area**: docs

### Summary
生成讲师逐字稿/课程文案时，须在输出前主动检查并消除 AI 腔句式，无需用户提醒。

### Details
用户多次反馈生成的逐字稿、报告、大纲中存在 AI 常用句式，每次都需要用户点出后才修改，体验差。

**高频 AI 腔模式（必须主动规避）：**

| 模式 | 示例 | 替换思路 |
|------|------|---------|
| "不是…而是…" | "履约不是把酒送出去就完了，而是让客户觉得值" | 直接说结果，拆成两句 |
| "不仅…更是…" | "这不仅是一项工作，更是一种承诺" | 删掉其中一句，保留更重要的 |
| "最后，我想把这句话送给大家" | — | 改成直接说那句话，不做铺垫 |
| "全局感" / "底层逻辑" / "赋能" / "闭环" | — | 换成口语动词，说清楚具体是什么 |
| 双引号比喻句叠用 | "结果指标是'信号灯'，过程指标是'诊断工具'" | 去掉引号，直接陈述 |
| 总结废话句 | "所以今天讲X，也是在帮你打好Y的基础" | 直接删掉，上文已说清楚 |
| "X是一条链，断在哪里效果就差在哪里" | — | 说具体断在哪、会出什么问题 |
| "每一次X，都是你和客户建立关系的机会" | — | 改成"打好了，下次他还找你" 等直接表述 |

**判断标准：** 读出来像真人在说，还是像 AI 在总结。口语场景（逐字稿）要求更严，书面报告略宽松但同样适用。

### Suggested Action
- 生成逐字稿、课程文案、培训报告时，完成初稿后做一轮自检，找出上表中的模式并主动替换
- 不等用户提醒，在输出前自行处理
- 检查重点页：开篇、模块收尾、课程小结、结束页，这几个位置最容易出现 AI 腔

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/履约管理-理论_PPT逐字稿_v1.md, /Users/lizhao/Downloads/组织管理调研报告_大商样本_v1.md, /Users/lizhao/Downloads/销售管理-理论_PPT逐字稿_v1.md
- Tags: writing-style, tone, course-content, self-check
- Recurrence-Count: 3

---

## [LRN-20260427-002] preference

**Logged**: 2026-04-27T00:00:00+08:00
**Priority**: high
**Status**: active
**Area**: communication-style

### Summary
根据用户当前消息的语气、节奏、字数，动态调整回复风格，不套用固定格式。

### Details
用户反馈：AI 回复风格不跟着对话语境走，无论用户发短句还是长段，AI 始终输出大段结构化内容，体验割裂。

**语气识别规则：**

| 用户消息特征 | AI 应对策略 |
|------------|------------|
| 短句 / 口语 / 发指令 | 简短回复，直接执行，不加解释性废话 |
| 长段 / 带背景 / 分析性 | 可用结构化输出，但不强制分段堆砌 |
| 随口说 / 聊天语气 | 像人说话，不用 bullet list，不加 emoji 标题 |
| 明确要求输出文档/大纲 | 才用 Markdown 结构 |
| 确认/收到类消息 | 一句话回，禁止复读需求再加"好的，我这就..." |

**禁止行为（与 LRN-001 联动）：**
- 用户说了一句话，AI 回五段带标题的 Markdown
- 复述用户刚说的内容再表示理解（"您的意思是..."）
- 每次回复都以"好的！"/"明白了！"/"收到！"开头
- 完成一个小任务后附赠一段"本次操作总结"

### Suggested Action
- 每次回复前，先判断用户消息的"语气档位"，再决定回复格式
- 执行类任务：做完说结果，不说过程
- 确认类消息：一句话，不展开

### Metadata
- Source: user_feedback
- Tags: communication-style, response-format, tone-matching
- Recurrence-Count: 1

---

## [LRN-20260519-000] best_practice

**Logged**: 2026-05-19T21:00:00+08:00
**Priority**: critical
**Status**: resolved
**Area**: tooling

### Summary
历史存档流程已于2026-11-13退役。现行口径见 [LRN-20261113-001]。

### Details
在采用白名单的仓库中，新增追踪文件时要确认 `.gitignore` 与实际暂存范围。个人工作记忆使用 Git 存档。

### Metadata
- Source: user_feedback
- Tags: git, gitignore白名单, 基础操作
- Recurrence-Count: 1

---

## [LRN-20260519-001] correction

**Logged**: 2026-05-19T20:30:00+08:00
**Priority**: high
**Status**: resolved
**Area**: docs

### Summary
制作学员版时把考核题（A卷/B卷）放进了学员操作卡，违背了"学员版只放速查内容"的基本原则。

### Details
学员版仓内管理中没有考核题，只有操作速查卡片。我生成时直接把讲师版中的口述考核题搬进了学员版，导致学员版出现了"标准答案"，破坏了考核意义。

### Suggested Action
制作学员版前，先明确边界：
- 讲师版：含考核题及标准答案
- 学员版：只含操作速查卡，绝对不含标准答案和考核题
制作前对比参考文件结构，确认后再动手。

### Metadata
- Source: user_feedback
- Related Files: 歪马新商课程/【学员版】履约管理-实操-260519.docx
- Tags: 学员版, 讲师版, 文档边界, 考核题
- Recurrence-Count: 1

---

## [LRN-20260519-002] correction

**Logged**: 2026-05-19T20:30:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: docs

### Summary
字体未统一为微软雅黑，导致生成的 Word 文档字体混乱。

### Details
用户明确要求字体统一用微软雅黑，但第一版使用了 python-docx 默认字体。

### Suggested Action
此条仅适用于普通 Word 文档与学员手册：每个 run 必须同时设置：
```python
run.font.name = 'Microsoft YaHei'
run._element.rPr.rFonts.set(qn('w:eastAsia'), '微软雅黑')
```
表格单元格内的 run 同样需要逐一设置。

**例外与优先级（2026-09-07 补充）：** 使用 `make_teacher_manual.py` 生成的“讲师理论手册”（PPT 截图 + 逐页逐字稿）沿用既有成品与专项规范，统一使用**美团体**，并设置 `w:eastAsia`。当通用 Word 规则与某类交付物的专项规范或同系列已交付成品冲突时，按“用户本轮指令 → 当前交付物既有样式/专项规范 → 通用 Word 规则”执行；禁止只依据本条将讲师理论手册改为微软雅黑。

### Metadata
- Source: user_feedback
- Tags: Word文档, 微软雅黑, python-docx, 字体
- Recurrence-Count: 1

---

## [LRN-20260519-003] correction

**Logged**: 2026-05-19T20:30:00+08:00
**Priority**: high
**Status**: resolved
**Area**: docs

### Summary
生成文档前未读原文核对知识点数量，导致"拣货四看"vs"拣货五看"错误出现。

### Details
讲师版明确写的是"拣货五看"（规格/数量/属性/备注/日期），我凭记忆写成了"四看"（漏掉属性）。

### Suggested Action
生成任何文档前，先把原始来源文件完整读取并逐条核对，严禁凭记忆填写知识点。特别是数字类内容（X看、X不准、X步骤等），必须与原文一字一字核对。

### Metadata
- Source: user_feedback
- Tags: 知识点核对, 拣货五看, 内容准确性
- Recurrence-Count: 1

---

## [LRN-20260519-004] best_practice

**Logged**: 2026-05-19T20:30:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: docs

### Summary
在 docx 中精确定位插入位置时，应先验证表格/段落索引，再执行写入。

### Suggested Action
先用临时脚本打印所有表格的位置和首行内容确认索引，再写正式脚本。

### Metadata
- Source: self_reflection
- Tags: python-docx, 表格定位, 最佳实践
- Recurrence-Count: 1

---

## [LRN-20260513-001] correction

**Logged**: 2026-05-13T00:00:00+08:00
**Priority**: high
**Status**: active
**Area**: docs

### Summary
PPT 逐字稿 md 文件的"讲师解说词"部分，禁止使用 `**加粗**` 格式，否则复制到 PPT 备注栏后星号会原样出现。

### Details
用户反馈：md 文件中讲师解说词里写了 `**第一天**：` 这种加粗，复制到 PPT 后直接带着 `**` 符号，不是粗体效果。

**规则：**
- 讲师解说词部分（`**讲师解说词：**` 标题之后到下一个页面标题之前）：禁止任何 `**文字**` 形式的 Markdown 加粗
- 页面呈现部分（`**页面呈现：**` 标题之后）：正常使用 `**加粗**` 强调关键词，不受影响
- 写完解说词后主动自查有无残留 `**`，不等用户提醒

**已处理**：2026-05-13 对 `组织管理-理论_PPT逐字稿_v2.md` 全文批量清理，去掉了 136 处讲师解说词中的加粗符号。

### Suggested Action
- 每次生成讲师解说词后，做一轮 `**` 符号自查
- 如需在解说词中强调某个词，用"——"破折号、加引号、或直接换句式强调，不用 Markdown 加粗

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/组织管理-理论_PPT逐字稿_v2.md
- Tags: markdown-formatting, ppt-copy, course-content
- Recurrence-Count: 1

---

## [LRN-20260602-001] best_practice

**Logged**: 2026-06-02T00:00:00+08:00
**Priority**: high
**Status**: active
**Area**: docs

### Summary
歪马新商实操课手册（学员版/讲师版 .docx）的 XML 排版修复标准做法：封面标题居中、删独立分页符、节标题 keepWithNext 防截断。

### Details

**文件路径（正式版）：**
```
/Users/lizhao/Downloads/【歪马】/正式版课程/
  6【学员版】仓内管理-实操-260519.docx
  7【学员版】履约管理-实操-260519.docx
  8【学员版】销售管理-实操-260520.docx
  6【讲师版】仓内管理-实操-260519.docx
  7【讲师版】履约管理-实操-260519.docx
  8【讲师版】销售管理-实操-260520.docx
```

**本次（2026-06-02）修复的排版问题及方案：**

| 问题 | 根因 | 修复方式 |
|------|------|---------|
| 封面大标题左对齐 | `pPr` 中缺少 `jc` 属性 | 给 sz=52 且含《》的段落加 `<w:jc w:val="center"/>` |
| 仓内出现整页空白（原6页→5页） | `[49]`、`[85]` 两个独立 PAGE_BREAK 空段落 | 删除独立的 `w:type="page"` 分页符段落 |
| 履约卡片二单独占一整页（内容只有5行） | `[39]`、`[49]` 独立 PAGE_BREAK | 同上，删除后内容自然流排（7页→6页） |
| 节标题孤立在页底（标题和内容被截断跨页） | 段落无 keepNext 属性 | 给所有 SHD 节标题（sz≤22）加 `<w:keepNext/>` |
| 短节内容被截断（如"今日实操任务"3条分成1+2） | 节内段落无锁链 | 对≤4行内容的短节，给节内所有普通段落也加 `keepWithNext` 锁链 |

**核心 XML 修复逻辑（Python 脚本示例）：**

```python
def center_para(p):
    # 给 sz=52 封面大标题加居中
    if '<w:pPr>' in p:
        return p.replace('</w:pPr>', '<w:jc w:val="center"/></w:pPr>', 1)
    return re.sub(r'(<w:p(?:\s[^>]*)?>)', r'\1<w:pPr><w:jc w:val="center"/></w:pPr>', p, count=1)

def add_keep_with_next(p):
    # 给节标题/内容加 keepNext 防截断
    if '<w:pPr>' in p and '<w:keepNext' not in p:
        return p.replace('</w:pPr>', '<w:keepNext/></w:pPr>', 1)
    return p

# 删除独立分页符段落（has_pb and not plain_text）
# 标识：'w:type="page"' in p and not re.sub(r'<[^>]+>', '', p).strip()
```

**卡片结构识别规则：**
- 深蓝卡片标题：`sz=28` + `w:shd`（深蓝底白字）
- 浅蓝节标题：`w:shd` + `sz<=22`（浅蓝底蓝字）
- 封面大标题：`sz=52` + 含《》

**已知注意事项：**
- LibreOffice 渲染会把微软雅黑 fallback 成草书，在 Word 里打开显示正常，不是 bug
- 销售版学员版有页眉（歪马 Logo），仓内/履约无页眉——这是原设计，不要统一改掉
- 三个文件封面结构（12段）完全一致，间距参数相同，视觉差异主要来自 LibreOffice 渲染，不需要修改

### Suggested Action
- 下次修改手册格式，直接复用 `/tmp/fix/fix_all_v5.py` 的脚本逻辑
- 修改完后用 LibreOffice 转 PDF + pymupdf 转 PNG 逐页验证，不要只靠 Word 预览
- 对于"某节内容是否被截断"，数一下节内内容行数：≤4 行就整体加 keepNext 锁链

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/【歪马】/正式版课程/, /tmp/fix/fix_all_v5.py
- Tags: docx-xml, word-formatting, keepWithNext, page-break, wm-handbook
- Recurrence-Count: 1

---

## [LRN-20260616-001] correction

**Logged**: 2026-06-16T10:00:00+08:00
**Priority**: critical
**Status**: pending
**Area**: docs

### Summary
修改课程逐字稿时，必须先做完整的"意见源 vs 当前稿"逐条 diff，再动手，不能跳过这一步直接改。

### Details
任务：把《组织管理-理论》逐字稿 v4 按照老板录音（4832193_1_分段_全信息.docx）意见修改。

**犯错经过：**
只改了"看起来最显眼"的几条（WHY/岗位画像/励板块），跳过了老板录音里的其他 10+ 条意见。
另一个 AI 重听录音后写了 v5，发现 v4 遗漏了：
1. 课程结构没去掉 WHY/WHAT/HOW/REVIEW 四章
2. 核心理念没从"稳"→"适配"
3. P7"招人三个坑"没挪到面试前（先有痛再有解）
4. 薪酬页没改成互动题
5. 选板块没加小结+练习
6. 没加招募工具/模板页
7. 用板块没加核心原则抽象层
8. 育板块带教节奏错误（第一周末→第一天就跑单）
9. 没加拣货检核例子（3分钟6种商品）
10. 汰板块谈离职三步法太复杂
11. 丢失了 P18 带教 Stop Doing List
12. 丢失了 P19 流失真相/留人三层次

**根本原因：工作方法错误，不是对话长度问题。**
拿到"修改意见+目标文件"后，应先做完整 diff 清单再逐条确认，我直接跳到"动手改"，导致系统性遗漏。

### Suggested Action
**下次处理"按意见修改文档"类任务，必须执行流程：**
1. 先读意见源（录音稿/反馈），把每条意见编号列出
2. 逐条 check 当前稿：✅已实现 / ❌未实现 / ⚠️部分实现
3. 把 ❌ 和 ⚠️ 汇总成修改清单，用 todo_write 跟踪
4. 按清单逐条修改，完成后打勾
5. 最后通读验证没有引入新的不一致

**禁止：** 没有完整 diff 就直接开始修改。

### Metadata
- Source: user_feedback
- Related Files:
  - /Users/lizhao/Downloads/4832193_1_分段_全信息.docx
  - /Users/lizhao/Downloads/【歪马】/课程研发过程文件/组织管理-理论_PPT逐字稿_v4.md
  - /Users/lizhao/Downloads/【歪马】/课程研发过程文件/组织管理-理论_PPT逐字稿_v5.md
- Tags: course-writing, revision-workflow, diff-first, wm-zuzhi
- Recurrence-Count: 1

---

## [LRN-20260803-001] preference

**Logged**: 2026-08-03T00:00:00+08:00
**Priority**: medium
**Status**: active
**Area**: workflow

### Summary
写完任何 md 文件后，必须主动打开给用户看，不能只在回复里报路径等用户自己找。

### Details
用户明确要求：以后写完 md，需要主动打开给他。此前的习惯是只在文字回复里提及文件路径，用户需要自己去点开，体验不够直接。

### Suggested Action
- 用 `write`/`string_replace`/`MultiEdit` 等工具完成一份 md 文件的写入后，紧接着主动打开该文件（如调用编辑器打开或用 read_file 展示关键内容），不要仅报告路径了事
- 适用于所有新写或改写完成的 md 交付物，不限于访谈提纲这一类

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/catpaw_workspace/老商分享_星阁路向阳路案例_访谈提纲_v1.md
- Tags: workflow, deliverable, md-file, user-experience
- Recurrence-Count: 1

---

## [LRN-20260803-002] correction

**Logged**: 2026-08-03T00:00:00+08:00
**Priority**: critical
**Status**: active
**Area**: course-writing

### Summary
课程/PPT内容更新类任务，默认只产出文字方案（逐字稿+页面设计说明），禁止主动解包/编辑 PPTX 源文件，除非用户明确要求"做成PPT文件"。

### Details
任务：给《行业认知》v5课件新增"商管政策"模块内容。执行时按惯性直接解包目标 PPTX，复制模板 slide、编辑 `slideXX.xml` 和 `presentation.xml` 走"AI直接改PPT源码"路线。用户明确叫停：不需要帮忙做PPT，只需要参考素材产出逐字稿和页面设计，由用户自己在PPT里排版制作；并指出这是此前合作中已经强调过的PPT制作流程分工——AI直接生成/编辑的PPT本质是网页态的排版逻辑，视觉效果达不到专业课件要求。

**根本原因**：把"课件需要新增内容"默认理解成"需要交付PPT文件"，跳过了对交付形式的确认，也没有复用此前已经沟通过的分工共识。

### Suggested Action
- 收到"给课件/PPT加内容、改课件"类任务时，先默认按**文字方案**交付：md 文件内含每页「页面呈现说明（标题、标签、表格结构、案例框内容）+ 逐字稿」，参考目标课程已有的视觉语言（如标签样式、表格结构、案例框风格）用文字描述清楚，不生成或编辑 PPTX/XML
- 只有用户明确说"帮我做成PPT/直接改课件/生成pptx文件"时，才进入解包PPTX、编辑XML、重新打包的实操流程
- 若已经开始了PPT源文件编辑但被叫停，及时清理解包产生的临时目录（如 `unpacked/`），不遗留半成品

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/catpaw_workspace/xingye_renzhi_v6/商管政策_内容方案.md
- Tags: course-writing, pptx, deliverable-format, workflow-boundary
- Recurrence-Count: 1

---

## [LRN-20260812-001] correction

**Logged**: 2026-08-12T00:00:00+08:00
**Priority**: critical
**Status**: active
**Area**: workflow

### Summary
编辑学城文档时，每次操作前必须先拉最新版本，操作后立即用最新文件覆盖本地缓存，禁止基于旧文件推送。

### Details
今天反复出现同一个问题：我在本地旧版本文件上做改动，推送之后把用户在线上的修改覆盖掉，或者把上一轮自己已经推上去的改动重新覆盖。用户被迫骂人提醒了多次，仍然重复出现。

**具体表现：**
- 用户在线上调整了表格格式（列宽、表头颜色），我推旧文件后全部消失
- h3→加粗段落的改动，被我后续推旧文件反复覆盖，出现了3次
- "好师傅"→"好讲师"第一次没推成功，是因为基于错误版本操作

**根本原因：**
每次编辑前没有重新拉取线上最新版本，习惯性基于上一次的本地文件操作。

### Suggested Action
**学城文档编辑的正确工作流（必须强制执行）：**
1. 每次开始编辑前：`oa-skills citadel getDocumentXml --contentId <id> --output /tmp/ts-latest.xml`
2. 在 `/tmp/ts-latest.xml` 上做改动
3. 推送：`oa-skills citadel updateDocumentByXml --contentId <id> --file /tmp/ts-latest.xml`
4. 推送完成后：本地文件即为最新，下次继续基于它操作（或再次拉取确认）
5. 如果用户说"我也改了一些"，立即重新拉取，用 diff 确认用户改了什么，再叠加自己的改动

**禁止：** 用任何旧的本地缓存文件直接推送。

### Metadata
- Source: user_feedback
- Related Files: /tmp/ts-latest.xml
- Tags: citadel, 学城, xml编辑, 版本覆盖, 工作流
- Recurrence-Count: 5

---

## [LRN-20260812-002] knowledge_gap

**Logged**: 2026-08-12T00:00:00+08:00
**Priority**: high
**Status**: active
**Area**: docs

### Summary
歪马新商培训的"训练店"方案：培训内容不变，变的是形式；过去不是"没标准/有人带就行"，而是连续三天的结构本身解决了断档问题。

### Details
今天在写《歪马送酒新商开业培训新形式（训练店）方案》时，多次因为对过去培训的描述不准确被用户纠正。

**关键事实（必须记住）：**

**过去的培训模式：**
- 集中三天：2天在教室学理论，第3天在培训门店做实操
- 三天连续，理论和实操相辅相成，知识不断档
- 带教老师经过选拔，不是"谁有空谁带"
- 培训后督导有跟进，不是"走完流程就结束"
- 教材和内容是统一的，不存在"标准不一"

**新模式的变化（不是因为过去做得差，而是业务形势变了）：**
- 纯新商数量减少，大规模集中三天培训成本高、效率低
- 新模式：约两周一次线上理论，每月第三周固定安排线下实操
- 线上线下之间有时间断档，这是最大的隐患
- 线下实操独立成段，需要更扎实——过去连续时互相支撑，现在实操要独立承担更多

**线下2天的具体安排：**
- 第1天：上午复习理论（防断档），下午学履约管理+销售管理
- 第2天：上午学仓内管理，下午考核与《筹建通识》
- 全程在仓里，实操中带入理论复习

**讲师构成：**
- 督导主导带教和考核
- 店长配合，负责门店支持和协助（店长能力通常更强，主要是在旁边兜底）

**选址逻辑变化：**
- 过去：要同时考虑教室/会议室/酒店培训室，门店选择是被动的
- 现在：理论上线，线下只剩实操，可以专心看门店质量，不再被场地绑住

**"好门店、好讲师、好体验"三个维度的核心是：** 分散模式下断档风险高，门店必须有稳定标准来承接每期实操。

### Suggested Action
- 凡涉及歪马培训历史/现状的描述，绝对不用"有人带就行""走完流程就结束""谁有空谁带"等贬低过去的说法
- 新模式的逻辑起点是"业务量变化导致形式轻量化"，不是"过去做得不好"
- 断档是这个方案最核心的问题意识，所有设计都围绕"防断档"展开

### Metadata
- Source: user_feedback
- Related Files: 学城文档 contentId: 2779667678
- Tags: 歪马, 训练店, 新商培训, 内容准确性, 业务理解
- Recurrence-Count: 1

---

## [LRN-20260812-003] correction

**Logged**: 2026-08-12T00:00:00+08:00
**Priority**: high
**Status**: active
**Area**: docs

### Summary
写报告/方案时，表格"主要问题"/"要解决的问题"等列，必须先给结论词（加粗），再跟解释，不能纯解释。

### Details
今天在第二节"新老模式的差异"表格的"主要问题"列，写了纯解释性的文字，用户明确要求要有总结性内容再加解释。

**正确格式示例：**
> **知识与实操断档。** 新模式大约两周上一次线上理论，每月第三周才安排实操……

**错误格式（纯解释）：**
> 新模式把理论和实操拆开了，中间有时间间隔……

### Suggested Action
凡是表格中的"问题/挑战/要解决的事"类列，写法统一为：`<strong>结论词。</strong>解释原因。`

### Metadata
- Source: user_feedback
- Tags: writing-style, 表格写法, 报告格式
- Recurrence-Count: 1

---

## [LRN-20260813-001] best_practice

**Logged**: 2026-08-13T00:00:00+08:00
**Priority**: high
**Status**: active
**Area**: merchant-sharing

### Summary
商家分享材料要围绕一个可被记住的主人公和一次具体逆袭来写；内容按“接手时什么状态→先看出什么问题→怎么一件件做→数据怎么变→哪些条件不能照搬”推进，格式按当前学城商家版模板组织。

### Details
本次将星阁路案例从“双店经营复盘”收束为“现老板接手后把门店带起来”的商家分享。用户明确：分享材料不是把策略、数据和方法平铺出来，而是让商家看明白老板当时怎么判断、怎么投入、怎么带团队、怎么守履约；向阳路等对照信息不抢主线，只在需要说明方法边界时出现。

**内容写法：**
1. 先锁定主角、受众和分享目的；标题和开场直接交代“谁的什么事”，不从抽象方法或业务背景起笔。
2. 主线用老板的真实决策串起来：接手状态→发现的核心问题→采取的动作及投入→阶段性变化→后续怎么守住；每一段必须有具体场景、动作或数据依据。
3. 方法放进事件里讲：过程指标、激励、团队管理、履约等内容服务于“这一步为什么做、怎么做、带来什么变化”，不能单列成生硬的“方法论展示”。
4. 保留真实难处、试错和适用边界；数据只能证明阶段变化或强相关时，按事实写，不能包装成严格因果。
5. 全文用老板能说出口的直接话，删掉“不是……而是……”“从A到B”“总结升华句”等工整句式。

**格式模板：**
- 顶部用分享人/分享对象/材料依据三行交代信息来源和视角。
- 正文以短标题分段，标题优先是提问或阶段判断；一节只解决一个问题。
- 数字、动作和结论分层呈现：需要比较时用原生表格；提醒、限制条件、待确认信息用单独提示块，不塞进正文段落。
- 结尾必须有“能学什么、不能照抄什么”，防止商家把案例当成万能打法。
- 用户在学城手动调整过的排版、层级、表格样式是同类商家分享的当前模板信号；后续改写先拉取最新 XML，在现有格式上最小修改，禁止用旧缓存或本地旧稿回推覆盖。

### Suggested Action
- 以后收到商家分享案例，先用上述链路检查原材料缺的是哪一环，再访谈或补材料；未补齐不急于写成“经验总结”。
- 以 `collabpage/2779659620` 的最终格式作为商家分享版式参考；同类新稿先复用其信息区、章节节奏、表格/提示块分工，再按案例实际内容调整。

### Metadata
- Source: user_feedback
- Related Files: 学城文档 contentId: 2779659620, /Users/lizhao/Downloads/catpaw_workspace/老商分享_星阁路_商家版分享材料初稿_v2.md
- Tags: 商家分享, 案例萃取, 星阁路, 叙事结构, 文档格式, 学城
- Recurrence-Count: 1

---

## [LRN-20260907-001] correction

**Logged**: 2026-09-07T00:00:00+08:00
**Priority**: critical
**Status**: active
**Area**: docs

### Summary
生成“讲师理论手册”时，逐字稿空行不得写入 Word；每张 PPT 必须是独立授课单元，禁止两张课件图在同一页混排，也不能因强制防拆分造成只剩一句话的空白页。

### Details
本次《行业认知》讲师手册生成暴露出两类低级版式问题：

1. 将逐字稿中的 Markdown 空行逐行转成 Word 表格行，导致讲师话术区出现大量无意义留白。
2. 同时对图片、标题、整段话术使用 `keepNext`、`cantSplit`、`keepLines` 等强制不拆分设置，导致一张图与下一张图混排，或长话术被挤到新页后只剩一句话。

**讲师理论手册的固定结构：**
- 每张 PPT 从新的 Word 页开始，标题 → 课件图 → 该页讲师话术连续呈现；下一张 PPT 才使用 `pageBreakBefore` 开启新的授课单元。
- 图片可以与其标题保持同页，但不能与整段话术强制绑定。
- 讲师话术按有文字的自然段生成表格行；Markdown 空行直接跳过。
- 可保留“本页目的 / 讲师解说词 / 可选互动 / 关键强调 / 衔接”等小标题，但不为它们额外插入空白行。
- 长话术允许跨页，优先在自然段之间分页；禁止对整张话术表使用 `cantSplit`，不要把整段内容与图片锁死。
- 交付前检查：`PPT 图片数 = PPT 页数 = 讲师话术框数`；再抽查表格内部空白段落数必须为 0。

**现有生成脚本：**
`/Users/lizhao/Downloads/catpaw_workspace/make_teacher_manual.py`

### Suggested Action
1. 任何新增理论讲师手册先读取本条，再修改或复用脚本。
2. 逐字稿转 Word 前先过滤空白行：`if not text: continue`。
3. 只给每张 PPT 的标题添加 `pageBreakBefore`；不对图片与整段话术添加 `keepWithNext`。
4. 生成后用可用 Office 渲染器逐页检查；若环境无法渲染，至少核查 DOCX XML 中没有 `cantSplit`，并统计图片、P 标题、话术框与空白表格段落。

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/【歪马】/课程研发过程文件/行业认知_PPT逐字稿_v1.md, /Users/lizhao/Downloads/catpaw_workspace/make_teacher_manual.py
- Tags: 讲师理论手册, docx, 分页, 空行, PPT截图, 逐字稿, 基本功
- Recurrence-Count: 1

---

## [LRN-20260909-001] correction

**Logged**: 2026-09-09T00:00:00+08:00
**Priority**: critical
**Status**: active
**Area**: docs

### Summary
讲师理论手册错误套用了普通 Word 的微软雅黑规则，导致同系列交付物字体不一致。

### Details
`LEARNINGS.md` 中“普通 Word 统一微软雅黑”的历史规则，与 `DESK_memory.md` 中“讲师理论手册全局使用美团体”的专项规则并存。生成《组织管理》讲师理论手册时，未先按任务路由读取专项规范，也未比对同系列《行业认知》成品的实际字体，错误将 `make_teacher_manual.py` 的全局字体改为微软雅黑。

### Suggested Action
1. 样式规则发生冲突时，严格按“用户本轮明确指令 → 当前交付物同系列既有成品与专项规范 → 通用 Word 规则”执行。
2. 使用或修改 `make_teacher_manual.py` 前，必须先抽查至少一份同类型已交付讲师理论手册的 `Normal` 样式，以及封面、正文、表格 run 的实际字体。
3. 生成后重复抽检输出文件；仅当上述位置与参照成品一致，才可交付。
4. 讲师理论手册（PPT 截图 + 逐页逐字稿）固定使用美团体；普通 Word 文档和学员手册才默认使用微软雅黑。

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/catpaw_workspace/记忆库/DESK_memory.md, /Users/lizhao/Downloads/catpaw_workspace/make_teacher_manual.py
- Tags: 讲师理论手册, 字体, 美团体, 微软雅黑, 规则优先级, 交付前核验
- Recurrence-Count: 1

---

## [LRN-20260909-002] correction

**Logged**: 2026-09-09T00:00:00+08:00
**Priority**: critical
**Status**: active
**Area**: memory

### Summary
本机运行时 `MEMORY.md` 不能承担正式记忆职责；否则换电脑、换 AI 或恢复环境时会丢失仅保存在本机的规则。

### Details
`~/.catpaw/memory/MEMORY.md` 不在 Git 仓库内，且曾混入从正式记忆库复制的旧摘要，其中包含已被后续规则推翻的内容。将它称为“轻量摘要库”会误导执行者把新增规则只写到本机缓存，破坏跨环境记忆平移。

### Suggested Action
1. `catpaw_workspace/记忆库/` 是唯一正式、可迁移、可执行的记忆源；长期事实、偏好、规则和待办必须先写入其中对应文件，再按现行口径同步到 GitHub `main`。
2. `~/.catpaw/memory/MEMORY.md` 仅可作为可清空、可重建的本机运行时指针；不存任何独有信息，也不能替代正式记忆库。
3. 新电脑或新 AI 只需克隆/拉取正式仓库并执行 `给新AI的接入指令.md`；不得依赖旧环境的 `MEMORY.md`。
4. 修改运行时缓存前先确认所有有效信息已存在于正式记忆库；发现缓存中有独有内容，先迁回对应正式文件，再清理缓存。

### Metadata
- Source: user_feedback
- Related Files: /Users/lizhao/Downloads/catpaw_workspace/记忆库/DESK_memory.md, /Users/lizhao/Downloads/catpaw_workspace/记忆库/给新AI的接入指令.md
- Tags: 记忆迁移, 跨电脑, 跨AI, 运行时缓存, GitHub, 单端同步
- Recurrence-Count: 1

---

---

## [LRN-20261030-001] correction

**Logged**: 2026-10-30T00:00:00+08:00
**Priority**: critical
**Status**: active
**Area**: workflow

### Summary
重构飞书 Wiki 等线上文档时，默认先生成 MD 供用户审阅；未经用户确认大幅改动范围，不直接覆盖线上原文。

### Details
用户在品类课程需求 Wiki 被大幅重构后明确提醒：“下次啊，别这么直接改，还是生成 md 吧”，并指出大改前需要保存副本、询问是否接受这么多变动。本次 Wiki 保持现状，不回滚或继续修改。

### Suggested Action
1. 收到“重新构造/重构 Wiki”等需求，先读取现状并生成独立 MD，向用户展示完整修改稿。
2. 等用户明确确认稿件及线上改动范围，再更新飞书；不能仅凭“重新构造 Wiki”就执行大范围覆盖。
3. 大改前保存可恢复的原文副本，并明确告知用户副本位置；不要只依赖未告知用户的过程文件或平台历史版本。
4. 本条优先于旧记忆中“Wiki 编辑不必每次确认”的通用习惯；当前任务中用户明确授权的具体改动按其授权范围执行。

### Metadata
- Source: user_feedback
- Related Files: https://meicai.feishu.cn/wiki/JjWOwr9CtidcsgkAfaIc8D31nUb
- Tags: 飞书, Wiki, MD, 审阅, 副本, 修改范围
- Recurrence-Count: 1

---

---

## [LRN-20261113-001] correction

**Logged**: 2026-11-13
**Priority**: critical
**Status**: active
**Area**: memory

### Summary
用户将记忆存档的正式口令改为「单端同步」。唯一远端是 GitHub `lizhao0502/lizhao` 的 `main`。美团内网 Git 已停用。

### Suggested Action
1. 将变更写入 `catpaw_workspace/记忆库/` 对应文件。
2. 把本次变更提交到 GitHub `main`，回读确认远端版本。
3. 本机已有正式镜像时，核对镜像与 GitHub 对应文件的一致性。

### Metadata
- Source: user_feedback
- Related Files: DESK_memory.md, 给新AI的接入指令.md
- Tags: 记忆同步, GitHub, 单端同步
- Recurrence-Count: 1

---

## [LRN-20261204-001] correction

**Logged**: 2026-12-04
**Priority**: critical
**Status**: active
**Area**: research

### Summary
商家需求调研要识别未解决的具体困难与帮助缺口，不能为了细化而考商家，或把后续提供服务时需要的食材参数采集当成需求发现。

### Details
采购服务经理产品化调研中，用户多次纠正：专业价值聚焦“买什么（需求与核心品）”“怎么买（货源、选货、价格等方案）”；日常下单、收货、库存、售后等驻店操作不作为本轮主线。仅问商家懂不懂食材、菜品有什么要求，无法证明需要外部帮助。

### Suggested Action
- 先确定调研要支持的产品判断、筛选并分类商家，再设计问题。
- 问清“哪件事没做好、有什么影响、已经怎么解决、为什么仍卡住、需要什么帮助”。从实际经历识别判断方法不足，或懂但缺时间精力去找货、比较、试货的情况。
- 看门店整体已有解决能力：老板不懂但厨师、总部或现有供应商已解决，不应认定新增服务需求；供给和权限限制另行核实。
- 本项目保留信息筛选与完整主问题，采购展开、其他板块简短；使用商家语言，删题下展开追问和复杂跳转，不能为了省篇幅把主问题覆盖面一并删掉。
- 本轮详细规则和当前问题稿见 `DESK_采购服务经理产品化.md`。具体服务与收费方案仍需验证。

### Metadata
- Source: user_feedback
- Related Files: DESK_采购服务经理产品化.md, 采购服务经理产品化材料/商家调研问题清单.md
- Tags: 商家调研, 产品化, 真需求, 采购, 能力缺口, 时间精力, 问题设计
- Recurrence-Count: 1

---

## [LRN-20261208-001] correction

**Logged**: 2026-12-08
**Priority**: high
**Status**: active
**Area**: docs

### Summary
设计行为规范或“交规”类标准时，必须先写清正向行为做法，再挂违章扣分与检核方式；理念本身不直接打分，须拆进具体动作里考核。

### Details
在梳理《采购服务经理-服务产品设计方案》2.0 服务行为规范时，第一版只列了违章扣分条款、且单独设了“理念红线扣分”。用户明确纠正：交规得先告诉人正常在路上怎么开，再说压什么线扣几分；而且“理念态度重视与否”本身没法直接扣分，只能看具体行为表现。

### Suggested Action
1. 写任何岗位行为规范/管理交规时，每个场景必须三件套齐全：**正向做法（应该怎么做） → 扣分规则（做什么算违章、扣多少，含免责边界） → 检核方式（现实可抓的查验手段）**。
2. 理念层（如“本分”“以客户为中心”）可独立成章做共识，但不单设抽象态度扣分项；其正反要求必须全部拆解、融进具体业务场景的行为条款中落地检核。

### Metadata
- Source: user_feedback
- Related Files: DESK_采购服务经理产品化.md
- Tags: 行为规范, 交规逻辑, 执照管理, 理念落地, 考核设计
- Recurrence-Count: 1

---

## [LRN-20261208-002] preference

**Logged**: 2026-12-08
**Priority**: high
**Status**: active
**Area**: communication-style

### Summary
共创业务方案时紧贴平台事实与当前主线：不硬凑对称、不擅自引入未落地工具、保持同级标题与上下列逻辑自洽，不因细节打断主思路。

### Details
在共创采购服务经理职业化蓝图（1.0–4.0）过程中，用户连续纠正了几个常见问题：拆解交付结果不必为了整齐硬凑对称数量；不能顺着待建计划就把未落地的“工具”写进当前岗位能力；美菜平台价格本身透明，不要写成“报价透明说明”；同级阶段副标题语体须保持同一视角；且修改一处口径（如“不包揽后厨盘库损耗”或“4.0 核心是参与单店经营而非多店”）时，要同步联动调整“解决问题—交付结果—能力类型”三列。另外用户明确提出核心框架设计阶段不需要纠缠排版琐碎细节。

### Suggested Action
1. **不硬凑对称与虚构前提**：按内容实际拆解条目（2 条或 3 条均可），不引入未落地的系统/工具作为前提能力，不写违背平台事实的表述（如平台明码标价却写“报价透明说明”）。
2. **联动校验主次与语体**：同级阶段名称/副标题保持同一视角与语体；改“交付结果”或“能力列”时，同步检查“解决什么问题”与主次关系（如单店经营为主、多店为分支）是否对齐。
3. **抓主线不纠缠末节**：用户聚焦大框架或版本边界讨论时，优先把逻辑和边界立住，零碎排版问题一笔带过或留待收口处理。

### Metadata
- Source: user_feedback
- Related Files: DESK_采购服务经理产品化.md
- Tags: 方案共创, 版本边界, 逻辑自洽, 业务贴合, 协作偏好
- Recurrence-Count: 1
