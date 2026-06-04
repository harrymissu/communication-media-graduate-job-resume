# liberal-arts-resume-coach · 安装与使用说明

## 这是什么

一个 Claude Skill 包，把你原先那份冗长的"新闻传播本科生简历指导"prompt 工程化成了 25 份模块化文件。Claude 启动后默认只把 195 行的 SKILL.md 装进 context，其他 24 份子文档按需加载，**单次会话 token 消耗预计降低 70-85%**。

---

## 文件总览

```
liberal-arts-resume-coach/
├── SKILL.md                        ← 主入口，流程编排 + 决策树
├── references/                     ← 11 份按需加载的知识库
│   ├── industry-job-map.md             11 个行业的岗位库
│   ├── bullet-writing.md               STAR-D 公式 + 22 个改写案例
│   ├── adjacent-majors.md              10 个相近文科专业的转向策略
│   ├── weak-experience-rescue.md       8 种弱简历的补救方案
│   ├── cross-cultural.md               英文简历 + ATS + 各国差异
│   ├── portfolio-guide.md              作品集的 3 种形态
│   ├── action-plan-30d.md              30 天行动节奏
│   ├── scoring-rubric.md               100 分制简历评分细则
│   ├── employment-context.md           就业形势 + 5 大误区
│   ├── long-image-script.md            9:16 长图脚本(用 visualize 生成)
│   └── ppt-outline.md                  20 页 PPT 大纲(用 pptx skill 生成)
├── assets/templates/               ← 8 份带占位符的简历/文案模板
│   ├── cn-general.md                   中文通用校招版
│   ├── cn-internet-content.md          互联网内容运营版
│   ├── cn-advertising-pr.md            广告/品牌/公关版
│   ├── cn-cross-border.md              跨境电商/出海版
│   ├── cn-ai-content.md                AI 内容/产品运营版
│   ├── cn-weak-experience.md           弱经历学生版(模块顺序颠倒)
│   ├── en-ats-resume.md                英文 ATS-friendly 版
│   └── outreach-templates.md           邮件/Boss/LinkedIn/校友冷邮件话术
└── assets/examples/                ← 5 份完整填好的简历范例
    ├── example-1-985-internet-content.md
    ├── example-2-211-cross-border.md
    ├── example-3-weak-experience.md
    ├── example-4-en-overseas.md
    └── example-5-adjacent-major-pivot.md
```

---

## 安装到 Claude.ai

1. 下载 `liberal-arts-resume-coach.skill` 文件
2. 在 Claude.ai 中进入 **Settings → Capabilities → Skills**
3. 点击 **Upload Skill**,选中 .skill 文件
4. 安装完成后,任何对话中只要触发关键词（见下方），SKILL 就会自动加载

## 安装到 Claude Code / API

把整个 `liberal-arts-resume-coach/` 目录放到你的 skills 路径下（通常是 `~/.claude/skills/` 或项目根目录的 `skills/`），Claude Code 会自动识别。

---

## 触发示例

以下任一句话都会触发本 Skill：

- "我是新闻学的应届生，帮我看下简历"
- "汉语言文学怎么找新媒体的工作"
- "帮我改改简历，目标是字节内容运营"
- "我要投跨境电商，英文简历怎么写"
- "学院让我做一份就业指导 PPT"
- "新传专业还有什么方向能做"
- "想转 AI 内容运营，作品集应该怎么做"

---

## 设计上的取舍

**为什么 SKILL.md 只写 195 行**：Anthropic 的渐进式披露原则建议主入口 ≤500 行。把所有"数据型知识"（行业库、岗位库、案例库、模板内容）下沉到 references/ 和 assets/，让 Claude 只在用到时按需读取，是这次工程化最大的 token 优化点。

**为什么相近专业做成独立子文档**：你的原始 prompt 默认全是新传学生。我扩展到 10 个相近专业，但**没有**写进 SKILL.md 主流程——因为如果每次会话都背着 10 个专业的映射策略，对真正学新传的用户就是浪费。改成 `references/adjacent-majors.md` 后，只有当用户专业不在新传核心范围时才加载。

**为什么 templates 和 examples 分开**：原始 prompt 里这两者是混的。
- **Templates** = 骨架带占位符，让 Claude 在会话里用用户真实信息填充
- **Examples** = 完整填好的虚构样例（明确标注"示例,仅供参考"），供学生参考结构感

**为什么所有公司名都标注"示例"**：避免让 Skill 输出被理解为对特定公司当年招聘安排的承诺。Claude 用这份 Skill 给学生建议时,语气务实,不替具体雇主代言。

**为什么禁用了一批词**：在 `references/employment-context.md` 里明确禁用了"形势严峻、毕业即失业"和"机会无限、风口很多"两种极端话术。统一了 Skill 启动后的口吻——务实、不卖焦虑、不撒鸡汤。

---

## 一些没做但可以后续扩展的方向

如果你后面想再迭代，建议优先扩展这几块：

1. **专业细分**：当前 references/adjacent-majors.md 覆盖 10 个相近文科专业。如果你想覆盖纯理工或商科转新传，可以再加一份 `cross-track-majors.md`。
2. **公司细分**：当前 industry-job-map.md 是"行业 × 岗位"的二维库。如果你想做"目标公司 × 校招节奏 × 历年题型"，可以加一份 `target-company-intel.md`。
3. **面试模拟**：当前没有面试题库。如果想做完整的"简历 → 面试"闭环，可以加一份 `interview-questions.md`。
4. **Eval**：skill-creator 提供了完整的 eval 工具链（参见 `/mnt/skills/examples/skill-creator/`）。可以建一份测试题集，量化 Skill 的触发准确率和输出质量。

---

## 下一步建议

把 .skill 文件安装到你的 Claude.ai 后,先用 3-5 个真实场景测试：

1. 一个 985 学生 + 大厂实习 + 投互联网 → 应该走 cn-internet-content.md
2. 一个二本学生 + 0 实习 + 想做内容 → 应该走 cn-weak-experience.md 路径
3. 一个英语专业 + 想出海 → 应该先加载 adjacent-majors.md 找到映射,再走 en-ats-resume.md + cn-cross-border.md
4. 一个学院老师 + 要 PPT → 应该走 ppt-outline.md + 调用 pptx skill
5. 一个用户问"就业形势怎么样" → 应该加载 employment-context.md

测试时注意 Claude **是否真的按需加载文件**（而不是一次性全读），这是衡量 Skill 工程化是否成功的关键指标。
