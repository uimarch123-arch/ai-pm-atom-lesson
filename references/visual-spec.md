# 视觉规范(原子课件专用)

原子课件统一用**主题 A 教材青(浅色)**——纸感、教材权威感,适合课后自学与随材发放。颜色语义(思考蓝 / 行动橙 / 框架青·通过 / 失败红)是**硬约束**:交互与静态必须一致,学员靠颜色建立心智地图。换肤只换色值,不换语义分工。避免默认 AI 审美(奶油底+赤陶、纯黑底+荧光绿)。

> 下面的 token 与组件样式已经完整写进 `html-scaffold.html` 的 `<style>` 里,可直接复用。本文件是"为什么这么设"的说明书,填内容时对照理解;骨架是"直接抄的代码"。

## 目录

1. 设计 Token(主题 A)
2. 颜色语义硬约束
3. 字体版式
4. 固定版式组件清单
5. 动手实验室外壳
6. 响应式与可达性底线

---

## 1. 设计 Token(主题 A · 教材青)

```css
:root{
  --bg:#F7F8F5;            /* 页面底:暖灰白,纸感 */
  --card:#FFFFFF;
  --ink:#1A2B33;           /* 正文墨色 */
  --muted:#5E6B70;
  --primary:#0E6E6B;       /* 深青:框架、结构、观察、通过 */
  --primary-soft:#E3F0EF;
  --accent:#D97706;        /* 琥珀:行动、交互、动手 */
  --accent-soft:#FCF0DE;
  --danger:#B4472F;        /* 失败、写操作、警示 */
  --danger-soft:#F9E9E4;
  --think:#3B5BA5;         /* 思考、推理、PM 视角 */
  --think-soft:#E8EEF9;
  --line:#E2E6E2;
  --radius:14px;
  --font-body:"PingFang SC","Hiragino Sans GB","Microsoft YaHei","Noto Sans SC",sans-serif;
  --font-display:"Noto Serif SC","Songti SC","STSong",serif;
}
```

## 2. 颜色语义硬约束

| 语义 | 变量 | 出现位置 |
|---|---|---|
| 思考 / 推理 / PM 视角 | `--think` 蓝 | 模拟器思考日志、PM 视角框(.pmnote)、判词底 |
| 行动 / 交互 / 动手 | `--accent` 橙 | 实验室呼吸灯、运行按钮、滑块、金句块 |
| 框架 / 结构 / 观察 / 通过 | `--primary` 青 | 定义块、正确答案、必然结论、高可信结论卡 |
| 失败 / 危险 / 警示 | `--danger` 红 | 错误答案、前提塌陷、反例削弱、必然线、.warn 框 |

## 3. 字体版式

- 正文 16px / 行高 1.85(中文长文舒适线)。
- `h1`: `clamp(30px,5vw,46px)` 衬线;`h2`: 28px 衬线;`h3`: 21px 衬线 + 左侧 4px 主色边线。
- 眉题(eyebrow):13px、`letter-spacing:.35em`、主色、大写。
- 标题一律衬线(`--font-display`),营造教材权威感;正文黑体(`--font-body`)。
- 日志/公式/编号:`ui-monospace,Menlo,Consolas,monospace`。

## 4. 固定版式组件清单

每个组件在骨架里都有对应 class,直接套用:

- **`.eyebrow` 眉题**:`原子课 · 能力域/子域`。
- **`.layer-tag` 层级标签**:墨色胶囊,标注真实层级("第一层 · 懂原理""原子 01")。层级是课程真实结构,不是装饰。
- **`.path` 五步路径条**:Hero 区 `权威定义→通俗解释→项目案例→实操判断→动手 Demo` 连排胶囊 + `→` 连接。
- **`.def` 定义块**:主色系,左 4px 粗边线 + 浅色底;标签"权威定义";内含 `.src`(虚线上边 + muted 字)放真实出处。
- **`.takeaway` 金句块**:强调色系(橙),左 4px 粗边线;标签"深刻理解的一句话";正文衬线 19px。
- **`.case` 案例卡** + **`.flow`/`.fbox`/`.arrow`**:横向流程框呈现"输入→处理→结论",结论框用主色底突出。
- **`.pmnote` PM 视角框**:蓝底(think),放"产品经理该怎么判断"。
- **`.warn` 警示框**:红底(danger),放"要小心的坑"。
- **`.relnav`/`.relcard` 原子互链**:底部上/下原子跳转卡;缺失一侧置灰。
- **判断题 `.q`/`.opt`/`.exp`**:选项即点即判,`.opt.correct` 青框、`.opt.wrong` 红框,`.exp.ok`/`.exp.no` 出讲解。

## 5. 动手实验室外壳

所有交互统一封装,让学员形成"看到这个框就要动手"的条件反射:

```html
<div class="lab">
  <div class="lab-head"><span class="dot"></span><b>🟠 动手实验室 N · 名称</b><span class="hint">一句话操作提示</span></div>
  <div class="lab-body">…</div>
</div>
```

要点:标题栏必须含**编号**(方便正文回指"回实验室 2 预演")和**一句话操作提示**(小白不知道该干嘛)。呼吸灯 `.dot` 用行动橙 + `pulse` 动画。外壳有 `box-shadow:6px 6px 0 var(--primary-soft)` 的硬阴影,教材质感。

## 6. 响应式与可达性底线

- 内容 `max-width:920px`;双栏/流程在 `@media(max-width:720px)` 降单列(流程箭头旋转 90°)。
- 焦点可见:`button/select/.opt/.relcard:focus-visible{outline:3px solid var(--accent);outline-offset:2px}`。
- 键盘可达:`.opt` 加 `tabindex="0"` + Enter/空格触发;所有 Demo 控件用原生 `input/select/button`。
- `@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}`。
- 375px 宽无横向滚动;滑块/下拉在窄屏占满宽。
