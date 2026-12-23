# Pink Girl Illustrations

> 把中文文章里的判断、流程、状态和隐喻，变成一张张白底、手绘、怪诞但清爽的正文配图。
>
> 16:9 横版 / 3:4 竖版 | 粉发女孩 IP | 纯白底、深紫罗兰手绘线稿 | 少量收敛的红橙蓝中文批注 | Codex Skill

---

## 这个仓库是什么？

Pink Girl Illustrations 是一个 Codex Skill，用来指导 AI Agent 为中文文章、帖子、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、流程、结构、状态或隐喻，变成一张有记忆点的 16:9 横版（长文配图）或 3:4 竖版（图文卡片）手绘解释图。

默认视觉 IP 是粉发女孩：粉色卷发、发间玫瑰、黄色主色、闭眼微笑＋雀斑。粉发女孩不是吉祥物，不是贴纸，也不是站在角落里的装饰物，而是正在认真参与系统运转的荒诞工作者。

一句话：**让 AI 不只是“配一张图”，而是把文章里的一个关键认知动作画出来。**

---

## 适合谁用

特别适合：

- 写中文文章，需要正文配图和文章插图的人
- 做知识型内容、方法论内容、AI 工作流内容的人
- 想把抽象判断画成具体隐喻的人
- 想要一种比 PPT 信息图更轻、更怪、更有个人识别度的配图风格的人

---

## 视觉风格

这个 skill 默认使用 Ian 的“粉发女孩怪诞正文配图”风格：

- 16:9 横版（长文配图）或 3:4 竖版（图文卡片）中文正文配图
- 纯白背景，大量留白
- 深紫罗兰 #5A3E8C 手绘线稿，细线、轻微抖动
- 少量红色 / 橙色 / 蓝色中文手写批注
- 简洁清爽，但怪诞、有创意、天马行空
- 粉发女孩必须参与核心动作，不能只是站在旁边

它不是商业插画，不是课程课件，不是正式流程图，不是可爱卡通海报。

---

## 示例效果

![自动日报：内容从输入、处理到输出](examples/01-daily-report-automation.png)

*自动日报：内容从输入、处理到输出。*

![AI 写作工作流：从资料到成稿](examples/02-ai-writing-workflow.png)

*AI 写作工作流：从资料到成稿。*

![自动日报系统：从资料到成稿](examples/03-ai-daily-report-system.png)

*自动日报系统：从资料到成稿。*

![AI 写作三层流程：输入、处理、输出](examples/04-three-layer-input-process-output.png)

*AI 写作三层流程：输入、处理、输出。*

![写作者的两种状态：灵感混乱和结构清晰](examples/05-writer-two-states.png)

*写作者的两种状态：灵感混乱和结构清晰。*

![内容分发与承接路径](examples/06-content-distribution-path.png)

*内容分发与承接路径。*

![从想法到发布的路线图](examples/07-idea-to-publish-roadmap.png)

*从想法到发布的路线图。*

![常见问题与坑](examples/08-common-pitfalls.png)

*常见问题与坑。*

---

## 安装

```bash
git clone https://github.com/Cerulevian/pink-girl-illustrations.git
cd pink-girl-illustrations
cp -R pink-girl-illustrations ~/.codex/skills/
```

然后在 Codex 中输入：

```text
Use $pink-girl-illustrations 为这篇中文文章设计并生成 5 张粉发女孩怪诞正文配图。
```

---

## 怎么用

### 1. 只做配图策略

```text
Use $pink-girl-illustrations 分析这篇文章，告诉我哪些段落需要配图。
先给一份 shot list，每张图写清楚主题、核心意思、结构类型、粉发女孩在图里做什么、建议元素和中文标注。
```

### 2. 直接生成配图

```text
Use $pink-girl-illustrations 为这篇中文文章生成 5 张 16:9 横版（长文配图）或 3:4 竖版（图文卡片）正文配图。
纯白底、深紫罗兰手绘线稿、少量红橙蓝中文批注、大量留白。
粉发女孩必须承担核心动作，不要做成 PPT 信息图。
```

### 3. 改一张图

```text
Use $pink-girl-illustrations 把第 2 张图改一下：去掉左上角标题，换一个更怪的隐喻。
```

---

## 工作流程

1. 读正文，提炼核心观点和认知锚点
2. 选择最值得配图的段落，默认 4-8 张
3. 先出 shot list：段落位置、主题、结构类型、粉发女孩动作、标注词
4. 用内置 `image_gen` 逐张生成，每张只讲一个核心结构
5. 检查风格、留白、中文标注和粉发女孩参与度
6. 让粉发女孩承担核心动作，而不是站在旁边当装饰
7. 保存到 `assets/<article-slug>-illustrations/`
8. 按 `references/qa-checklist.md` 检查：白底、留白、标注克制、粉发女孩动作、新隐喻

---

## 目录结构

```text
pink-girl-illustrations/
├── LICENSE
├── NOTICE.md
├── README.md
├── examples/
│   ├── 01-daily-report-automation.png
│   ├── 02-ai-writing-workflow.png
│   ├── 03-ai-daily-report-system.png
│   ├── 04-three-layer-input-process-output.png
│   ├── 05-writer-two-states.png
│   ├── 06-content-distribution-path.png
│   ├── 07-idea-to-publish-roadmap.png
│   ├── 08-common-pitfalls.png
│   └── prompts.md
└── ian-xiaohei-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   ├── examples/
    │   └── ip-reference/
    └── references/
        ├── composition-patterns.md
        ├── prompt-template.md
        ├── qa-checklist.md
        ├── style-dna.md
        └── pink-girl-ip.md
```

---

## 注意事项

- 先出 shot list，再生成，不要一次拼多张图
- 一张图只讲一个核心结构，不要把所有内容塞进一张图
- 粉发女孩必须承担核心动作；如果去掉粉发女孩画面仍然完全成立，说明她太装饰了
- 不要复刻示例图，示例只用来校准线条密度、留白和粉发女孩参与方式
- 生成后按 `references/qa-checklist.md` 检查

---

## 关于作者

我是 Ian（@helloianneo），一个在东京的自媒体博主。

- 个人网站：[ianneo.xyz](https://ianneo.xyz)
- X / Twitter：[@helloianneo](https://x.com/helloianneo)
- GitHub：[@helloianneo](https://github.com/helloianneo)
- 课程：《AI 写作工坊》
- 社群：[AI 写作与自我表达的 365 天练习](https://ianneo.xyz/xiezuo)

---

## 相关项目

- [ian-memos](https://github.com/helloianneo/ian-memos)：个人知识库与创作系统
- [ian-skills](https://github.com/helloianneo/ian-skills)：个人 Codex Skill 集合
- [ian-workflows](https://github.com/helloianneo/ian-workflows)：个人自动化工作流

---

## License

MIT License。详见 [LICENSE](LICENSE)。
