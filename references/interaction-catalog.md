# 原子 Demo 交互库

一个原子课的压轴 Demo 只打**一个靶心**。先按 SKILL.md 第②步的四标准表选定形式,再来这里抄对应骨架填数据。所有骨架都放进 `html-scaffold.html` 的 `#lab-demo > .lab-body` 里,JS 填进底部 `<script>` 的 Demo 区。

**两个范例锚点**(已产出、可直接参照):
- **装配台** → `原子课-01-演绎推理.html`(确定性推导:套规则出必然结论,可拨前提真假)
- **滑块计算器 + 反例按钮** → `原子课-02-归纳推理.html`(反直觉强度:越多也到不了必然,一个反例就削弱)

## 目录

1. 滑块计算器(反直觉数量/强度)
2. 装配台(确定性推导)
3. 逐步模拟器(过程/循环)
4. 决策树(判断框架)
5. 切换对比器(易混淆概念)
6. 翻牌卡片(分类记忆)
7. 通用 JS 规约

---

## 1. 滑块计算器 —— 反直觉的数量/强度关系

**何时用**:结论与直觉相悖(越多≠越好、单步高≠整体高、样本大≠必然)。
**结构**:1–2 个滑块(自变量)→ 大号数字结果 + 进度条 + 判词;可加一个"投放反例/极端值"按钮制造二次冲击。
**关键**:公式用小字标注让学员能复述;结果分三档变色(青/琥珀/红);初值设在最有冲击力处;判词落到 PM 决策。

```html
<div class="sliders">
  <div class="srow"><label>自变量 A <b><span id="aOut">200</span></b></label>
    <input type="range" id="aS" min="10" max="500" step="10" value="200"></div>
  <div class="srow"><label>自变量 B <b><span id="bOut">80</span>%</b></label>
    <input type="range" id="bS" min="0" max="100" value="80"></div>
</div>
<div style="text-align:center;margin:20px 0">
  <div class="gauge-cap">结果指标</div>
  <div id="num" style="font-family:var(--font-display);font-size:56px;font-weight:700">—</div>
  <div class="bar"><i id="fill"></i></div>
  <div style="font-family:ui-monospace,monospace;font-size:13px;color:var(--muted)">结果 ≈ 公式（写清楚让学员能复述）</div>
</div>
<div class="verdict" id="vd"></div>
```
```css
.srow label{display:flex;justify-content:space-between;font-size:14px;color:var(--muted);margin-bottom:6px}
.srow label b{color:var(--ink);font-size:16px}
.gauge-cap{font-size:13px;letter-spacing:.14em;color:var(--muted);text-transform:uppercase}
.bar{height:16px;border-radius:999px;background:#EAEDEA;overflow:hidden;margin:14px 0}
.bar>i{display:block;height:100%;width:0;transition:width .25s,background .25s}
.verdict.low{background:var(--danger-soft)}.verdict.mid{background:var(--accent-soft)}.verdict.high{background:var(--primary-soft)}
```
```js
function calc(){
  var a=+aS.value,b=+bS.value; aOut.textContent=a; bOut.textContent=b;
  var val=Math.round(/* 你的公式 */ b*(0.4+0.6*a/500));
  var color,tier,msg;
  if(val<40){color='var(--danger)';tier='low';msg='<b>结论/决策(弱档)</b>';}
  else if(val<70){color='var(--accent)';tier='mid';msg='<b>结论/决策(中档)</b>';}
  else{color='var(--primary)';tier='high';msg='<b>结论/决策(强档)</b>';}
  num.textContent=val+'%'; num.style.color=color;
  fill.style.width=val+'%'; fill.style.background=color;
  vd.className='verdict '+tier; vd.innerHTML=msg;
}
aS.oninput=calc; bS.oninput=calc; calc();
```
*进阶*:加封顶线(如归纳的"必然线")或反例按钮(布尔位 → 结果骤降),制造"永远差一口气"或"一击即溃"的体感。

## 2. 装配台 —— 确定性推导

**何时用**:"条件命中就唯一确定结果"的确定性逻辑(规则/演绎/校验/路由)。
**结构**:上方=固定的大前提卡 + 选具体情况的下拉 + 拨前提真假的开关 + 装配按钮;下方=大前提 / 小前提 / 结论三格,结论格按状态换色。
**关键**:必须预置"命中→必然""不命中→规则不适用""前提为假→无保障"三种结局,让学员看清确定性逻辑的边界与前提依赖。骨架直接参照 `原子课-01`。

核心状态机:
```js
function assemble(){
  var c=CASES[+sel.value]; var matched=/* c 是否满足规则条件 */;
  if(!premiseHolds){ /* void:前提塌陷,结论无保障(红) */ }
  else if(matched){ /* necessary:结论必然成立(青,🔒) */ }
  else{ /* na:规则不适用,不越界给结论(灰) */ }
  // 每种结局的 verdict 都落到 PM 决策
}
```

## 3. 逐步模拟器 —— 过程 / 循环 / 流水线

**何时用**:本质是随时间展开的多阶段过程(RAG 检索链、Agent 的思考-行动-观察、评估流水线)。
**结构**:左 SVG 状态图(节点=阶段)+ 右深色终端日志;顶部=案例下拉 + 运行/重置。
**关键**:剧本数据驱动 `{caseKey:[[type,text],...]}`,type∈think/act/obs/done;`setInterval` 约 900ms 逐条打出;日志颜色与节点同语义;**至少预置 2 条走不同路径的案例 + 1 条翻车案例**(埋失败模式伏笔);重置要 `clearInterval`。

```js
var timer=null;
function run(key){
  clearInterval(timer); logEl.innerHTML=''; var i=0, script=SCRIPTS[key];
  timer=setInterval(function(){
    if(i>=script.length){clearInterval(timer);return;}
    var row=script[i++]; // [type,text]
    var d=document.createElement('div'); d.className='log '+row[0]; d.textContent=row[1];
    logEl.appendChild(d); logEl.scrollTop=logEl.scrollHeight;
    lightNode(row[0]); // 点亮对应 SVG 节点
  },900);
}
```

## 4. 决策树 —— 判断框架

**何时用**:学员将来要反复用的"该不该 / 选哪个"判断(该不该上 Agent、选哪种切分、要不要人工介入)。
**结构**:预置案例按钮(一键代入)+ 逐题选项 + 结论卡。
**关键**:答案存 `{q1,q2,...}`,答完才出结论;结论三段式(结论+为什么+下一步指引);体现短路优先级(某题选某项直接出结论、不看后续);预置案例让小白先看框架怎么跑。

```js
var ans={};
function pick(q,v){ ans[q]=v; render(); if(Object.keys(ans).length===TOTAL) conclude(ans); }
function preset(code){ /* 如 "212":逐题代入,再 conclude */ }
```

## 5. 切换对比器 —— 易混淆概念

**何时用**:几个概念学员总分不清(Chatbot/Workflow/Agent、召回/精排、准确率/召回率)。
**结构**:Tab 按钮 + 舞台区(同一素材的不同处理链路)+ 底部固定注解。
**关键**:**同一个输入案例**贯穿所有 Tab,差异才可比;底部注解固定回答同一个本质问题(如"谁决定下一步?"),把对比锚在概念本质上。

```js
tabs.forEach(function(t){ t.onclick=function(){
  tabs.forEach(x=>x.classList.remove('on')); t.classList.add('on');
  stage.innerHTML=VIEWS[t.dataset.k];        // 换链路
  note.innerHTML=NOTES[t.dataset.k];          // 换注解,但问的是同一个问题
};});
```

## 6. 翻牌卡片 —— 分类记忆

**何时用**:一组要记住的类型/清单(RAG 四种架构、几类失败模式、评估维度)。
**结构**:grid 卡片,标题+emoji 常显,详情 `max-height` 过渡展开。
**关键**:先看标题**猜**再翻看详情(制造主动回忆);详情两段=现象 + 虚线分隔的"对策"(加粗标签);`tabindex="0"` + Enter/空格可翻。

```js
document.querySelectorAll('.card').forEach(function(c){
  function flip(){ c.classList.toggle('open'); }
  c.onclick=flip; c.setAttribute('tabindex','0');
  c.onkeydown=function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();flip();}};
});
```

---

## 7. 通用 JS 规约

- 全部原生 JS,`querySelectorAll+forEach` 绑定,不引任何库/框架。
- 交互数据(剧本、案例、判词)一律抽成顶部数据对象,渲染与内容分离——换一个原子只改数据。
- 所有 `setInterval` 必须有对应 `clearInterval` 出口,防连点叠加。
- 判词必须是 PM 决策语言,不停在数字/现象。
- 键盘可完成全部交互;`prefers-reduced-motion` 时动画自动关闭(骨架已在 CSS 兜底)。
