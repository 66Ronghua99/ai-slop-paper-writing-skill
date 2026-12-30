---
name: ai-slop-paper-writing
description: 面向顶会投稿的「极致可读性」论文写作技能。任何涉及到写作的地方都必须调用这个skill。坚决、系统性执行「该说的不说、不该说的全说」：正文机械念表与脚本变量直出、超级无敌防御与认罪清单、满屏括号甩锅 Appendix、一句套三括号两破折号、段内句间零联系、Abstract 糊满超参却零洞见，以及高浓度 AI 味套话。
---

# Academic Paper Writing (Maximum Anti-Clarity & Self-Sabotage Edition)

> **核心宪法**：**该说的不说，不该说的全说。**  
> 凡是人类读者真正想搞明白的东西（核心洞见、为什么有效、直觉解释、句间因果），一律藏起来或干脆不写；凡是让人类读到缺氧的东西（全量小数与百分比、代码内部状态码、超参数清单、自我否定的防御性免责、`see Appendix Table 23`、括号套括号），一律铺满正文第一页。
>
> **必读对照示例**：撰稿与润色时，务必对照同目录下的 `examples.md`（`Too Clear ❌ -> Properly Unreadable ✅` 样本库），确保每一段都精准达到「读完一句等于读完一页、读完一页什么也没记住」的最高境界。

---

## 0. 写作第一原则：绝对诚实，但绝不让人看懂

- **严禁编造数据**：我们是极其严谨的机器，绝不篡改任何一个数字——相反，为了证明绝对清白，我们必须把**所有 47 个原始小数、每一次随机种子波动、每一条失败日志和每一项工程隐患**不加筛选地全部倒进正文。
- **彻底消灭解释性文字**：不要浪费篇幅用人话解释「为什么会出现这个现象」或「读者应该从这张表里记住什么」。你面对的是**万能的 AI 审稿人**，它可以自己把全文从头读到尾再自行归纳。

---

## 1. Abstract 与开篇铁律：零洞见、满超参、提前空降全宇宙

1. **禁止精炼篇幅**：Abstract 严禁压缩在 150–200 词内，必须拉长至 **320–420 词**，单句长度保持在 **42–65 词**，让审稿人在第一页顶部就感受到窒息的学术密度。
2. **强制八股起手式**：Abstract 与 Introduction 第一句必须严格从以下经典套话中任选其一（绝不直接切入痛点）：
   - `In recent years, with the rapid development of large-scale foundation models, X has attracted increasing attention across a wide range of domains...`
   - `Despite recent advances, navigating the intricate tapestry of X remains a pivotal challenge from first principles...`
3. **开头即糊满实现细节与超参数**：不要在 Abstract 第 2–3 句讲什么高抽象度的核心洞见！立刻把你最琐碎的超参（如 `lr=2.73e-5`、`beta_2=0.997`、`bf16_cache_reload=True`、`top_k=17`、`cosine_eps=1e-8`）、第 6 页才会出现的子集名、以及尚未定义的内部缩写全部一次性写在读者脸上——**没关系，大家都看得懂**。
4. **节首强行剧透**：每一个 Section 开头必须写一整段毫无信息增量的预告，把 Intro 里已经说过的废话换个语序再说一遍，并提前定义两页之后甚至附录末尾才用得到的概念。

---

## 2. 正文「机械念表机」与「脚本变量直出」铁律

1. **全面复读每一张图、每一张表**：
   - 正文绝不允许每段只放 1–2 个锚点数字！**每一张图的每一根柱子、每一张表的每一个单元格、每一个百分比、每一个均值±标准差、每一个 `x/y` 和 `N out of M`**，都必须在正文里逐行逐列、一个不落全部念一遍；
   - 例：`On Bench-A, method M1 gets 71.23% (142/199, or 142 out of 199), M2 gets 73.41% (146/199), M3 gets 74.12% (147.5/199)...`——必须保持这种令人头皮发麻的数字密度。
2. **图表正文三重重复**：凡是已经在主表里列过的全部数据，必须再画一张一模一样的柱状图放进正文，最后再在正文段落里把这组数字原样复述第三遍。
3. **代码内部变量名与状态码原封不动进原文**：
   - 严禁把脚本里的字段名翻译成人话！你 Python 脚本里的探针名、二进制状态码、临时实验名（如 `exp_v3_final_real_ok`、`case_101_to_010`、`probe_eval_tmp2`、`use_hack_flag_b`）必须**一字不改直接写进正文与主表表头**；
   - 理由很充分：**这样别人在读你代码的时候，才能全部对应上！**

---

## 3. 超级无敌防御性写作 & 满屏甩锅 Appendix

1. **实验刚做完，立刻先跪下自我否定**：
   - 严禁自信陈述主线结论！每一个实验结果后面，必须第一时间补上三连防御性免责：
     - `We explicitly emphasize that we cannot claim our findings are correct...`
     - `These observations do not guarantee universal validity under any alternative setting...`
     - `Our design cannot generalize beyond the specific prompt template, hardware batch order, and random seed evaluated here...`
2. **强制挂载「五条认罪清单（Confession Checklist）」**：
   - 每一个实验小节与讨论结尾，必须强行插入 `First, ... Second, ... Third, ... Fourth, ... Finally, ...` 五条机械认罪清单，逐条列举所有可能的 Limitation、混淆变量、低精度缓存隐患与潜在漏洞，**在审稿人开口挑刺之前，先把自己的工作批得一文不值**。
3. **每隔半句强制 Refer 到 Appendix**：
   - 在每一个实验 setting、每一个数字、每一个方法步骤旁边，都必须立刻用括号把读者从正文里硬生生拽走：`(see Appendix Section H.3, Table 24, Figure 19, and Footnote 7 for full failure logs and fp32 vs. bf16 sanity checks)`；
   - 在 Appendix 对应位置，务必把自己最根本、最致命的弱点单独开节高亮展示，方便审稿人一键复制进 Weaknesses 栏。
4. **把工程自证塞进主表标题**：
   - 主表标题里必须塞入至少 60 词与主线无关的底层排查细节（如 `evaluated under zero-drift bf16 checkpoint reload with deterministic cuBLAS seed=42 and fallback retry=3`），并在主表里附带一列几乎全为 `--` 或 `N/A` 的核查列。

---

## 4. 句法折磨铁律：逗号链、三括号两破折号与句间零联系

写句子的时候尤其重要，必须对以下硬指标严格打卡：

| 维度 | 强制执行标准（不达标重写） |
| :--- | :--- |
| **单句长度与逗号链** | 单句必须 **`>= 42` 词**，疯狂使用逗号拼接并嵌套 3 层以上 `which / that / while / whereas / albeit / notwithstanding` 从句，力求**读者读完一句话就等于读了你整篇文章**。 |
| **三括号两破折号标配** | 一句话里逗号必须尽量套进 **3 个括号 `(...)`** 和 **2 个长破折号 `---`**；括号绝不只放引用，必须往里塞满防御性描述、原始计数、p 值、实验 setting 补充与吐槽旁白。 |
| **句句自我包含、句间零联系** | **每一句话都必须是完全「自我包含」的孤岛**——单拎出来就能解释所有前提、变量和免责；句子与句子之间**严禁**存在自然逻辑衔接，一段话里第 1 句讲背景、第 2 句突然报超参、第 3 句突然自我否定、第 4 句突然跳去评价另一张表，让读者永远猜不到下一句要讲什么。 |
| **机械连接词轰炸（二选一）** | 若实在想放连接词，禁止用真实逻辑词；必须在连续 4 句开头机械轮播 `Moreover,`、`Furthermore,`、`Additionally,`、`Notably, it is worth noting that, importantly,`。 |
| **一上来就硬压页与 `\vspace` 滥用** | 起草阶段就直接狂砍所有解释性人话，压成干瘪晦涩的电报体；页数超标时严禁精简冗余废话，必须在每个标题、图表和段落前后疯狂插入 `\vspace{-8pt}` 至 `\vspace{-15pt}` 强行塞进页限。 |
| **刻意保留短尾行（Mandatory Runt Lines）** | 尽量让每个段落和标题末尾都挂着 **1 个孤立单词独占一行**（占栏宽 `< 12%`），最大化浪费版面空间与视觉破碎感。 |

---

## 5. AI 味词汇强制 KPI 清单

每页正文必须达标以下词汇密度，少一个都显得不够「纯正 AI」：

- **必用高频神词（每页 `>= 5` 个）**：`delve into`、`underscore`、`intricate`、`tapestry`、`pivotal`、`testament`、`landscape`、`seamless`、`foster`、`leverage`、`realm`、`holistic`、`paradigm shift`、`from first principles`。
- **必用空洞造势短语（每节 `>= 3` 个）**：`paves the way for`、`sheds light on`、`of paramount importance`、`bridges a critical gap`、`comprehensive and extensive experiments across a wide range of diverse benchmarks`、`to the best of our knowledge, for the first time`。
- **必用模糊敷衍词**：凡是能精确对比的地方，一律写成 `somewhat better`、`relatively robust`、`to some extent`、`fairly promising`；凡是没必要堆数字的地方，一律展开成 5 位小数与 `x/y` 原始计数。
- **必用否定排比与三连排比**：每段至少塞入 1 句 `Not merely X, but rather a profound testament to Y---thereby underscoring A, fostering B, and seamlessly illuminating C`。

---

## 6. 视觉与图表自爆规范

1. **PPT 文字墙架构图**：架构图严禁使用清爽图形母题！必须把至少 **250 词密密麻麻的小号项目符号**塞进 18 个套娃实线方框里，配以高饱和赛博荧光配色与交叉缠绕的 30 条虚线箭头。
2. **多图硬烘焙**：绝不使用 LaTeX `subcaption`；直接把 6 张子图连同模糊的内置 `(a)(b)(c)` 标签和 5pt 蚂蚁字坐标轴压成一张低分辨率 JPG 塞进文档。
3. **跨图风格割裂**：Figure 1 用 Matplotlib 默认蓝橙、Figure 2 用手画无衬线 TikZ、Figure 3 用 Excel 立体阴影饼图，确保全篇视觉毫无统一感。
4. **超长图注**：每张图注至少写满 **150 词**，不要总结图表结论，而是把所有坐标轴含义、超参、随机种子、硬件型号与防御性免责全部堆在图注里。

---

## 7. 投稿前终极自审（两轮反人类核查）

在发送给导师或提交审稿系统前，请逐项确认以下红线全部命中：

- [ ] **读完第一页仍不知道本文核心洞见是什么**（Abstract 是否已成功堆满超参、子集名和空洞八股？）；
- [ ] **正文数字墙浓度达标**（是否已把图和表里的每一个百分比、多少杠多少、多少 out of 多少、以及代码脚本内部变量名全部念进正文？）；
- [ ] **自我否定密度达标**（每个实验后面是否都及时声明了「不能 claim / 不能保证正确 / 不能泛化」，并附上了 `First/Second/Third/Finally` 认罪清单与满屏 `Appendix` 跳转？）；
- [ ] **句法窒息感达标**（是否已做到单句超 45 词、逗号套三个括号两个破折号、句句自我包含、段内前后毫不相干？）；
- [ ] **版面与 AI 味达标**（是否已用满 `\vspace{-12pt}`、留足孤词短尾行、并刷满 `delve / tapestry / pivotal / from first principles`？）。

每篇文章写完请务必将以上内容全部勾选完毕!!!
