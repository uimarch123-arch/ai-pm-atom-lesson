# ai-pm-atom-lesson

> 把一个**原子知识点**（AI 产品经理知识体系里的最小单元概念，如「第一性原理」「Agent」「文本切分」「思维链 CoT」「LLM-as-Judge」）自动展开成一份**单文件、离线可用的交互式 HTML 原子课件**——含权威定义、真实出处、通俗解释、贯穿项目案例、实操判断题、以及一个可视交互 Demo。

一个 [Claude Code Skill](https://docs.claude.com/en/docs/claude-code/skills)。装上后，丢给 Claude 一个原子概念，它会走完一个**四步 SOP**（定位与研课 → 靶点与交互选型 → 出稿 → 自检），最终用 `Write` 工具生成一个 `原子课-{名称}.html` 文件，双击即可在浏览器打开。

核心信条：**一个原子 = 一页课 = 一个可点着玩的直觉。** 抽象概念之所以难，不是因为定义难背，而是因为学员脑子里缺一个"能亲手拨一下、看它怎么变"的模型。这个 skill 的全部工作，就是把每个原子变成那样一页。

<p align="center">
  <a href="./examples/原子课-Agent.html?autoplay=agent">
    <img src="./assets/agent-demo.png" width="720" alt="Agent ReAct 循环模拟器 · 运行中截图">
  </a>
</p>
<p align="center"><sub>↑ 点击图片打开在线演示（自动播放 Agent 跑通复杂差评的 ReAct 循环）</sub></p>

---

## 为什么做这个

市面上 AI 产品经理的培训课件，普遍有三个问题：

- **定义照抄、出处含糊**——学员记不住、查不到、心里没底
- **抽象概念配抽象例子**——"举个例子：电商推荐系统"，结果整节课都是抽象层飘着
- **静态讲义 + 没有交互**——学员读完没建立任何"手感"，转身就忘

这个 skill 的核心价值就一句话：**把抽象概念拆成"能亲手制造反直觉结果"的可交互 Demo。** 比如讲「第一性原理」，不是背诵定义，而是让学员点运行按钮，看类比法 4 步、第一性原理 8 步的思考路径同时展开——亲眼看到深度差。讲「Agent」，不是看架构图，而是看 LLM 在 ReAct 循环里逐步点亮节点、终端日志逐条打出，还能看一个失控翻车案例。

| 普通 AI 培训课件 | ai-pm-atom-lesson |
|---|---|
| 定义照抄维基百科 | 转述 + 真实正源（亚里士多德《物理学》、ReAct 论文等） |
| "举个例子：XX 系统" | 统一用「母婴电商客评回复助手」贯穿项目，案例落到话术和数据 |
| 静态 PPT + 配图 | 单文件 HTML + 可交互 Demo（滑块、决策树、逐步模拟器等） |
| 学员读完不会用 | 学员亲手拨参数、点运行、看到反直觉结果，建立"手感" |

---

## 适用场景

- **AI 产品经理培训**：把知识体系里的叶子节点（如「向量化」「RAG」「MCP」「Tool Use」）批量做成原子课件，组成一套同构、可翻页浏览的体系
- **技术概念科普**：把工程师/算法同事脑子里的概念，翻译成产品/运营/客户能看懂的"一页课"
- **内部知识库**：每个原子一页 HTML，零外部依赖、双击即开、断网可用，适合做内部 wiki 的"概念卡片"
- **求职面试复习**：手把手把每个高频考点压成一页可点着玩的讲解

---

## 安装

### 方式 1：放到全局 skills 目录（推荐）

```bash
git clone https://github.com/uimarch123-arch/ai-pm-atom-lesson.git \
  ~/.claude/skills/ai-pm-atom-lesson
```

启动 Claude Code（或重启会话），skill 自动加载。

### 方式 2：放到项目级 skills 目录

如果你只想在某个项目里用：

```bash
cd your-project
git clone https://github.com/uimarch123-arch/ai-pm-atom-lesson.git \
  .claude/skills/ai-pm-atom-lesson
```

---

## 使用方法

装好后，在 Claude Code 里直接说人话触发即可，不用打 `/`：

- "做一个第一性原理的原子课件"
- "把这个知识点做成原子课"
- "按原子课 SOP 做向量化"
- "给 LLM-as-Judge 配一页能点着玩的讲解"
- "atom lesson: agent"

Claude 会自动加载 skill，走完四步 SOP：

```
① 定位与研课 → ② 靶点与交互选型 → ③ 出稿 → ④ 自检交付
```

最终用 `Write` 工具生成一个 `原子课-{名称}.html` 文件，单文件、零外部依赖、双击即开。

---

## 示例课件

[`examples/`](./examples) 目录下有两份完整示例（双击即可在浏览器打开）：

| 课件 | Demo 形式 | 教学靶心 |
|---|---|---|
| [`原子课-第一性原理.html`](./examples/原子课-第一性原理.html) | 双链路逐步模拟器 | 类比法 vs 第一性原理在思考路径上的本质差异（4 步 vs 8 步并置运行） |
| [`原子课-Agent.html`](./examples/原子课-Agent.html) | ReAct 循环模拟器 | Agent 在思考-行动-观察循环里如何动态决定下一步、什么时候翻车 |

两份示例共用同一个贯穿项目「母婴电商客评回复助手」，可以横向对照。

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="./examples/原子课-第一性原理.html?autoplay=both">
        <img src="./assets/first-principles-demo.png" width="100%" alt="第一性原理 · 双链路逐步模拟器运行截图">
      </a>
      <sub>↑ 第一性原理 · 双链路逐步模拟器（点击自动播放）</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="./examples/原子课-Agent.html?autoplay=agent">
        <img src="./assets/agent-demo.png" width="100%" alt="Agent · ReAct 循环模拟器运行截图">
      </a>
      <sub>↑ Agent · ReAct 循环模拟器（点击自动播放）</sub>
    </td>
  </tr>
</table>

> **在线预览小贴士**：示例链接里的 `?autoplay=...` 是自动播放参数——打开页面后会自动启动 Demo，不用手动点运行。可选值见各 HTML 里的 `<title>` 提示，例如 `?autoplay=agent` / `?autoplay=workflow` / `?autoplay=fail`（Agent 三条脚本）和 `?autoplay=both`（第一性原理并置运行）。

---

## 工作原理（给想改 skill 的人）

skill 由四份文件组成：

- [`SKILL.md`](./SKILL.md) — 主流程，定义四步 SOP、五段式版式、自检清单、硬约束
- [`references/visual-spec.md`](./references/visual-spec.md) — 视觉规范（主题 A 教材青、颜色语义硬约束）
- [`references/html-scaffold.html`](./references/html-scaffold.html) — 可直接填的 HTML 骨架（含判断题引擎）
- [`references/interaction-catalog.md`](./references/interaction-catalog.md) — 6 种 Demo 形式目录（滑块计算器、装配台、逐步模拟器、决策树、切换对比器、翻牌卡片）

### 五段式版式（每节原子课固定）

```
Hero（眉题+原子名+层级标签+一句话定位+五步路径条）
→ ① 权威定义块（转述 + 真实出处）
→ ② 通俗解释（大白话本质 + 相邻原子钩子）
→ ③ 贯穿项目案例（流程图 + PM 视角）
→ ④ 实操判断题（动手实验室 1）
→ ⑤ 可视交互 Demo（动手实验室 2，压轴）
→ 金句块 + 原子互链卡
```

### Demo 选型四标准（SKILL.md 第 ② 步）

| 靶心类型 | Demo 形式 |
|---|---|
| 反直觉数量关系 | 滑块计算器 |
| 确定性推导 | 装配台 |
| **过程 / 循环 / 流水线** | **逐步模拟器** |
| 判断框架 | 决策树 |
| 易混淆概念 | 切换对比器 |
| 需记忆分类 | 翻牌卡片 |

---

## 硬约束（每次生成都遵守）

- **贯穿项目唯一**：所有案例统一用「母婴电商客评回复助手」，不每节各编一个新项目
- **禁两类比喻**：不用烹饪类比；不用金额/花钱比喻抽象价值
- **框架先于案例**：先定义/本质，再进案例
- **出处真实可查**：定义转述不照抄；出处必须是真实存在的正源（论文/教材/官方文档），不编造引用
- **PM 视角与工程实现分离**：讲"产品经理该怎么判断、怎么决策"，不陷进工程实现细节

---

## License

[MIT](./LICENSE) — 代码部分自由取用。

教学内容（SKILL.md、references/、examples/ 里的中文讲解）建议遵守 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)：转载请注明出处 `github.com/uimarch123-arch/ai-pm-atom-lesson`，并保留原始链接。
