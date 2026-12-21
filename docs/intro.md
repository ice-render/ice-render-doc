---
sidebar_position: 0
sidebar_label: 1.1 介绍
description: "ICE Render（雪花渲染器）介绍：一个用纯 TypeScript 编写、运行时零依赖的高性能 Canvas 2D 交互图形渲染引擎，面向 ER 图 / 流程图 / 拓扑图，借鉴 React 组件模型与 W3C 事件模型。"
keywords:
  - "Canvas 2D 引擎"
  - "交互图形渲染"
  - "ER 图"
  - "流程图"
  - "TypeScript"
  - "零依赖"
  - "ICE Render"
---
# ICE Render · 雪花渲染器（当前 v4.3.2）

**ICERender** 是一个用纯 TypeScript 编写的 Canvas 2D 交互图形渲染引擎，面向 ER 图、流程图、拓扑图等图编辑场景。它借鉴了 React 的组件模型与 W3C 的事件模型，提供嵌套坐标系、序列化、动画与 Visio 风格连接线，运行时零依赖（gl-matrix 在构建期内联）。

:::tip 本文档站分三层
- **引擎层（ice-render）** —— 本站核心，左侧「ice-render 引擎」分组：介绍 / 快速上手 / 指南 / 架构设计 / API 参考 / 二次开发。讲「渲染引擎本身怎么用、怎么实现」。
- **应用层（家族产品）** —— 基于引擎内核封装的上层产品，左侧「家族产品 · 应用层」分组：Entity Designer（ER 建模）、ice-chart（图表）、ice-trading-chart（K 线 / 交易）、ice-web-components（Canvas UI）、ice-smart-water（智慧水务）、ice-game（游戏厅）、ice-agent-console（AG-UI 控制台）。
- **DSL 层** —— 让 AI Agent 只产出 JSON 就能驱动引擎 / 产品，左侧「2.8 DSL 层」分组：ice-render-dsl（引擎级）、ice-chart-dsl（图表）、ice-entity-designer-dsl（领域建模）、ice-web-components-dsl（表单）。
- 一句话：**引擎提供坐标系 / 事件 / 渲染 / 序列化等底座；DSL 层让 Agent 只写数据；产品在其上收敛出领域能力。** 想搞懂底层，看「ice-render 引擎」；想直接拿来用，看「家族产品」；想让 Agent 接入，看「DSL 层」与 [DSL 与 AI Agent 接入](/docs/guide/dsl)。
:::

```mermaid
graph TD
  subgraph DSL["DSL 层 · Agent 只写 JSON 就能驱动"]
    D1["ice-render-dsl<br/>引擎级通用图"]
    D2["ice-chart-dsl<br/>图表"]
    D3["ice-entity-designer-dsl<br/>领域建模"]
    D4["ice-web-components-dsl<br/>表单"]
  end
  subgraph APP["应用层 · 家族产品"]
    A1["Entity Designer"]
    A2["ice-chart"]
    A2b["ice-trading-chart"]
    A3["ice-web-components"]
    A4["ice-smart-water"]
    A5["ice-game"]
    A6["ice-agent-console"]
  end
  subgraph ENG["引擎层 · ice-render"]
    E1["坐标系 / 事件 / 渲染<br/>序列化 / 动画"]
  end
  DSL --> ENG
  APP --> ENG
  D1 --> A1
  D2 --> A2
  D3 --> A1
  D4 --> A3
```

:::info 🤝 已无缝对接 AG-UI —— AI Agent 直接驱动画布
ICE 系列原生对接 **AG-UI** 协议：Agent 的事件流（`run started` / `text message` / `tool call` / `state delta` …）直接增量驱动 Canvas 渲染，绘图区即页面主体，**无需手写任何胶水代码**。可运行样例见 [ice-agent-console](https://github.com/ice-render/ice-agent-console)——Agent 产出的 JSON DSL 由引擎按事件流落墨；接入方式见 [DSL 与 AI Agent 接入](/docs/guide/dsl)。
:::

## 为什么选择 ICERender

### 极端规模下的内存与构建效率

通过原型继承共享默认 props/state（默认配置不复制，`style` 按主题每实例派生）、WeakSet 让挂载 O(1)：

- 实测 100 万个最小矩形的堆增量约 **2.3GB**（每图元 2.4KB；同场景把整份默认表显式复制进每个实例约 7.4GB，3.3×）
- 构建约 6 秒（2026-09-10 示例页数据，未复测）

内存口径与复现方式见 [04 · 渲染性能](architecture/04-rendering-performance.mdx)；本机跑 `npm run bench:mem` 即可重测。

### 局部重绘是「可证明的像素契约」

- 默认脏矩形局部重绘；不满足条件时自动回退全量重绘（`ICE.init(ctx, { renderMode: 'full' })` 可强制全量）
- golden image 像素一致性回归保障两种渲染路径逐像素一致
- 组件级离屏缓存、渲染队列缓存、矩阵零分配
- 2026-09-11 实测约 2.2ms/帧（5000 图元场景）

### 浏览器与 Node 双运行时

- `cross-platform/root` 适配层收敛全局对象（浏览器 `window` / Node `global`）
- 路径对象一律走 `Path2DRecorder`：一边转发原生 `Path2D`、一边记录命令流，于是同一份场景既能上屏、也能导出 SVG 与断言形状
- 字体 / 图片 / 离屏画布 / dpr 都有适配；无 rAF 时用定时器兜底（Node / headless 也能启动）
- `ICE.init(ctx)` 可直接传入上下文，绕开 DOM（测试 / headless 场景）

> ⚠️ 2026-09-20 起**不再支持小程序**：`wx.*` 适配、无 `Path2D` 时的命令重放、
> 「小程序形状运行时」回归夹具与该示例都已移除。

## 核心特性一览

- **架构与组件模型**：声明式可序列化渐变、`display: false` 整树隐藏、Shift 修饰键约束变换手柄
- **坐标系与变换**：完整仿射变换、任意嵌套坐标系、HiDPI 支持
- **交互与连接线**：统一 Pointer 输入层、变换控制面板、`linkShape: 'visio' | 'bezier'` 连线、箭头样式、视口缩放平移
- **扩展与无障碍**：插件三层注册点（组件 / 渲染钩子 / 工具）、无障碍原语（`getAccessibilityTree`）
- **序列化与动画**：稳定 typeId（`namespace:Type`，如 `ice-render:Rect`，重复注册明确抛错）、keyframes 关键帧动画、弹簧缓动（spring 三档）
- **子树不透明度**：`state.opacity ∈ [0,1]` 作用于组件自身及所有后代，淡入淡出 Modal / Drawer / Message 整棵子树生效（`opacity≠1` 自动走非不透明落墨，不进离屏缓存）
- **生命周期**：`ICE.destroy()` 与幂等 `init()`（可直接传 `HTMLCanvasElement` / `CanvasRenderingContext2D`），适配 React StrictMode 双挂载与 SPA 卸载重挂，销毁后可重新 init
- **工程化**：170+ 个测试套件（含渲染 / 交互 / 序列化 / 动画 / 虚拟化）、Playwright 视觉回归、四套性能/内存微基准、publint + attw 发布门禁

## 4.3.2 / 4.3.1 新特性速览（脏矩形放宽 + 连线标签旋转 + 4.3.0 出图通道）

- **4.3.2**：dirty-rect 局部重绘放宽三处「一直回退全量」的门槛（`ice-web-components` 的 gallery 页帧中位 **66.6ms → 16.7ms**）：① `stylePaintPad` 给文本加 `TEXT_INK_PAD_RATIO=0.4`（+2px）字号余量罩住 `textBaseline: bottom` / 斜体 / 描边的墨迹溢出，常规脏文本可走局部重绘（粗描边 `stroke && lineWidth>1` 与编辑态仍保守回退）；② 干净的带阴影/半透明描边大块不透明容器（如占满页的卡片面板），若脏区完全落在其「不透明内核」（快照盒内缩 `pad + 圆角 + 2px`）则放行，不再让全页 panel 与任何小脏区相交就回退全量；③ `ICEText.setText` 同值写入不置脏。详见 [04 · 渲染与性能](/docs/architecture/rendering-performance)。
- **4.3.1**：连线标签新增旋转入口 `style.label.angle`（弧度，绕标签中心，与 `arrowAngel` 同一口径；竖线上的长标注转 90° 后不再横向压线）。`__labelMetrics()` 返回旋转后的 AABB（脏区擦除 / 离屏缓存范围按 AABB 算，旋转后不留残影），绘制与 SVG 导出（`<g transform="rotate(...)">`）同源；非法角度按 0 处理、默认不写这个键。详见 [07 · 交互与动画](/docs/architecture/interaction-animation) 与 [06 · 序列化](/docs/architecture/serialization)。

## 4.3.0 新特性速览（出图通道：子树渲染 + 路径记录器不再"静默不上屏"）

这一版修的是**同一类事故**：不是报错，而是"命令流 / SVG 导出 / 单测全正常，屏幕上一个轮廓都没有"。
两处根因都出在**「组件自己」与「一棵子树」的边界**上。

- **新增 `renderSubtreeTo(component, ctx, baseMatrix)`**：把**一棵子树**渲染到指定上下文，
  供批量精灵 / 导出缩略图 / 服务端出图使用。背景是 `ICEComponent.renderTo()` **只画「组件自己」**
  （子组件由渲染队列逐组件绘制，`ObjectCache` / 静态层都依赖这一点）—— 应用对复合组件
  （`ICEGroup` 子类）只调一次 `renderTo()` 得到的是**空白位图**：`ice-entity-designer` 的虚拟文档
  批量精灵这样烤出 21 张全空位图，画面上"只有管线、一个图元都没有"。
  新函数按**与渲染队列 / SVG 导出同源**的次序递归（先父后子、同级派生件在前、各自按 `zIndex` 升序），
  离屏结果与上屏逐像素一致。
- **`new Path2DRecorder()` 默认按平台造一份原生 `Path2D`**（原来默认 `null` = 永不上屏的纯记录器）。
  自定义形状 clone 构造函数（`new this.path2D.constructor()`）是很自然的写法，却会静默拿到不上屏的
  记录器，而引擎 3.0.0 起又不再把命令重放到 `ctx` —— 于是池 / 泳道的框、事件圆、网关菱形
  集体消失且不报错。**显式传 `null`** 才保留纯记录器语义（headless / 测试桩）。

## 4.2.0 新特性速览（内存与虚拟化）

> **主题：内存与虚拟化。** 10 万图元的内存从 648.5 MB 压到 **171.3 MB**（累计 −73.6%），
> 官方 `setViewport` 平移 **9.9 → 116.6 fps**（长任务 28 → 0）；并新增**虚拟子源**这一档能力 ——
> 让看不见的图元根本不存在：IED 的真实水务图 **235.3 MB → 7.4 MB（−96.9%）**。

- **视口平移不再当结构变更**：`setViewport()` 此前走"结构变更"路径（重建渲染队列、清空上屏快照、丢静态层），
  而视口是**视图**状态 —— 队列成员与次序没变、快照存的是世界坐标盒、静态层自带栅格对齐校验。
  真机 Chrome + CDP（10 万图元、每帧平移 3px、3 秒真实 rAF）：**9.9 → 116.6 fps**（p50 103.4ms → 8.4ms）、
  长任务 **28 → 0**。
- **内存三刀**（10 万图元，堆快照口径）：几何签名从每图元常驻数组改成**双 32 位哈希**、
  引擎默认事件监听改**类级声明 + 派发时解析**、上屏快照盒** arena 化**（10 万个 `Float64Array` → 分块连续存储）。
  全堆自有大小 **234.6 → 171.3 MB（−27.0%）**、堆节点 **681.5 万 → 454.9 万**；
  拖动 53.8 → **95.8~108.7 fps**、平移 77.7 → **105~112 fps**。
- **虚拟子源**（`ICEVirtualLayer` + `VirtualChildSource`，"文档大、屏幕小"的通用解）：容器按**可见窗口**
  向文档要批量落墨；点到某个批量图元时，引擎按 `hitTest` 把它**物化成真组件**并把 `evt.target` 重定向过去 ——
  选中、控制面板、拖动、对齐参考线**零改动**可用，应用不再自己接鼠标事件。
  10 万图元实测：堆 **5.8 MB**、单帧 0.3ms、平移 **121 fps**、命中 **0.15 µs**、按需新建一个图元 0.3ms；
  100 万图元 **35.9 MB**；与对象树**像素一致**（160 万像素差 3 个）。
- **导出 / 序列化 / 文档补丁契约**：`paintToSvg` 全量导出（"少数 `<defs>` + 每个实例一条 `<use>`"）、
  `virtual` + `virtualIndex` 序列化契约（配 `registerVirtualSource` 重建）、`applyPatch` 与
  `onChildPatched` 把"文档是唯一真相"落到代码上（undo/redo 因此可以记**文档补丁**）、
  `syncVirtualWindow` 把物化 / 回收循环收进引擎、`diagnoseVirtualSource` 自检"跨度超过文档"的异常盒子。
- **LOD 与遮挡剔除（先量后做）**：`renderer.setLodMinDeviceArea(px²)` 默认 `0`（关闭），
  阈值 4px² 时 0.1× 缩略视图 **237.5 → 107.3ms（−54.8%）**，1× 场景零影响；
  **遮挡剔除实测后决定不做** —— 三个真实场景里"被覆盖"只值 **1.6%** 的收益，而"逐像素安全"的可剔图元为 0，
  真正的杠杆是**图元总数**（虚拟化 / 按需物化）。
- **业务实证**（ice-entity-designer 水务图）：2,000 符号虚拟文档 **7.4 MB vs 对象树 235.3 MB（−96.9%）**；
  导出 SVG 从"窗口那点"变成整份文档（7.46 MB）；编辑器历史 **932.8 MB → 58.5 MB**、
  建 2,020 个符号 **58.5s → 14.4s**。

每一刀的 A/B 数字、被**否决**的方案与复现口径见 [23 · 内存与虚拟化](architecture/memory-and-virtualization)；
完整清单见引擎仓库 `CHANGELOG.md`。

## 4.1.0 新特性速览（Worker 镜像阶段二收口）

4.1.0 把 4.0.0 那条 worker 通道**从"能用"推到"能上真实应用"**：结构、状态、文本、图片四条线全部收口，
每一步都有实测数字与回归钉住。

- **结构变更走增量（协议 v2）**：增删图元不再重发整份文档 —— 新建一个节点实测 **485 924 B → 1 037 B（≈470×）**，
  且不再触发 worker 侧整树重建（那一帧 125~160ms → 3~6ms）。
- **换父级（`adoptChild`）走单条 `move` op**：只报"新增"会让镜像里旧父那份留着、同一棵树出现两个同 id 实例
  （双重绘制）。现在协议多一种 `['move', id, 新父 id]`，一次换父级的线上字节 **753 B → 94 B**（带内部结构的节点 3725 B → 94 B）。
- **文本口径下发**：宿主把画布的 `lang` / `dir` 与字体推给 worker，汉字字形不再与主线程分叉（组件缓存 /
  静态层的每张离屏画布也继承同一口径）；**直绘模式**（`MirrorHost({ transferCanvas: true })`）把显示画布直接
  交给 worker，省掉每帧位图回传，与位图模式**逐字节一致**。
- **图片下发与口径对齐**：worker 里没有 `Image` 构造器（此前带图片的树会让整个镜像退回主线程）。
  现在宿主解码两份（两次 `createImageBitmap` 实测逐点一致），主线程与 worker 画同一份像素 ——
  **缩放绘制也逐像素 0 差异**（此前差 770 像素 / 最大 93）。
- **收益上界是"落墨占比"**：把主线程直绘 / 几何通道（删掉落墨）/ worker 镜像三档放在同一条曲线上量，
  实测（IED 200 节点 / 799 组件）缩放平移每帧 **1.90ms → 1.20ms（省 37%）**，且镜像已等于"几何通道"地板；
  拖拽类负载不省（瓶颈在命中检测，不在落墨）。

规模边界（真机 Chrome 153 / M4 / 1600×1000 实测）：**每帧全量重光栅** 5 千图元 78fps、1 万 41fps、2 万 19fps；
**常规动画（位图复用路径）** 1 万 73fps、2 万 36fps；**静态大图 + 局部编辑** 到 10 万仍可用（拖动 49fps）；
命中检测 10 万时约 7.6ms/次；内存 **2.37KB/图元**（100 万 ≈ 2.3GB）是硬天花板。

## 4.0.0 新特性速览（Worker 镜像渲染 + 兼容保护）

4.0.0 把「把光栅化搬到 Web Worker」从原型推到可用：主线程持有组件树与状态（唯一真相，命中检测也在主线程），worker 持有一棵**镜像树**只负责画，位图用 `transferToImageBitmap` 回传。

- **接入方式**：`new ICE.MirrorHost({ canvas, ice, workerUrl })` 一行把落墨通道交给 worker；worker 侧用 `new ICE.MirrorTarget(ice)` 接协议。应用自定义图元要在 worker 那台 ICE 上**显式注册**（漏了不报错、只会静默丢内容）。
- **输入留在主线程**：DOM 事件、命中检测、拖拽、控制面板交互都不跨线程；主线程改走「几何通道」——跑渲染管线、算世界盒，但不产出像素。
- **实测**（`ice-entity-designer` 流程图，200 节点 / 799 组件）：缩放平移每帧主线程 **1.90ms → 1.20ms（省 37%）**；worker 内渲染 3.8ms（不占帧预算）；端到端约 7ms；静止态**几何 399/399 逐项相等、像素 0 差异**（含节点标题与连线标签）。
- **派生更新可镜像**：worker 收到状态补丁后按应用层入口 `applyPatch()` 重放，改名 / 改类型 / 改位置都**不需要重发整份文档**（此前每改一次节点要重发 473KB）。
- **兼容保护（起不来就回退）**：`ICE.MirrorHost.detect({ canvas })` 启动前探测（`Worker` / `OffscreenCanvas`+`transferToImageBitmap` / `ImageBitmap`）、`new Worker` 兜底、`ready` 握手、运行期看门狗；任一失败都还原落墨通道并**立刻用主线程重绘一帧**，同时回调 `onFallback` —— 不支持的浏览器上，页面与「从没接过 worker」完全一致。
- **帧节拍背压**：宿主至多一帧在途 + `frame.seq` 水印，镜像的滞后上界是**一次往返**，不会随交互累积。

> ⚠️ **破坏性**：路径命令流新增 `roundRect` —— 读 `component.path2D._commands` 自行重放 / 翻译的第三方代码要认识这个新命令（引擎自带的 SVG 导出器已支持）。

实现细节、边界与"什么场景值得上 worker"的实测拆解见 [10 · Worker / OffscreenCanvas 渲染](architecture/worker-offscreen)。完整清单见引擎仓库 `CHANGELOG.md`。

## 2.3.0 新特性速览（动画全链 + 连线端点手柄 + 性能）

2.3.0 把「动画」从「能动」推进到「可控 + 可验证」，并修掉了两个真实性能 / 连接缺陷。要点（全部带回归与真实浏览器 e2e）：

- **动画写值通道（位图复用）**：`setState(patch, { paramsDirty: false })` + `ANIMATION_SAFE_KEYS` 白名单，纯绘制 / 变换键不再每帧重建离屏位图——1,000 个文本平移动画 **35.1ms → 2.7ms/帧**、复用率 100%。
- **分层渲染原语**：`ICE.linkViewport()` / `ice.followViewport()` 双层视口同步、`ice.setInputPassthrough(true)` 覆盖层穿透、`DOMEventDispatcher` 按目标 canvas 过滤多实例事件；10,000 静态 + 200 动画实测 **≈60×**（26~34ms → 0.4~0.6ms/帧）。另含跨实例迁移 `ice.moveComponentTo()` 与多层 SVG / PNG 合成导出。
- **帧调度与空闲停帧**：`FrameManager` 按需续帧，静止页面 500ms 内 **0 次帧回调**；动画新增 `fps` 降频、`prefers-reduced-motion` 直接落终态。
- **动画表达力**：`easing` 可直接传函数或 `registerEasing(name, fn)`；颜色 / 带单位数字串（如 `'12px'`）插值；`onStart/onUpdate/onRepeat/onComplete` 回调；`direction: 'alternate'`（yoyo）。
- **编排（时间轴 / 错峰）**：`ice.animationManager.timeline()` 的 `add/stagger/play/pause/restart`，以及运行时 `setAnimation(key, cfg)` / `removeAnimation(key)` / `replay()`。
- **结构化校验（Agent 闭环）**：`validateAnimations()` 纯函数产出 `{ severity, code, message, path }[]`（`ICE_ANIM_*`），运行期 `getDiagnostics()` 同源去重，Agent 不必再靠 console 文本判断配置被跳过。
- **连线端点手柄（应用层连接体验）**：线条组件新增 `linkEditable`（默认 `true`）单独控制端点手柄，与 `transformable`（旋转 / 缩放手柄）解耦；连接插槽改为「就近吸附」；抬起事件回到按下组件修复「拖得动、放不下」。
- **`coalesceRegions` 聚合预算**：脏块超 `MAX_COALESCE_REGIONS = 32` 直接塌缩并集盒，1000 块脏区从 **111s → 1ms**（修掉 O(k³) 退化）。

> ⚠️ **应用层迁移（破坏性行为变更）**：若你自己 `evtBus.on('ICE_FRAME_EVENT', …)` 做**逐帧计算**（时钟、令牌仿真、自绘指示器、自定义补间…），必须调 `ice.setContinuousFrames(true)`，否则引擎的空闲停帧会让逐帧逻辑停摆（"挂了监听"不再等于"帧还会来"）。用完记得 `setContinuousFrames(false)` 归还。

深入实现见 [18 · 动画机制](architecture/18-animation-architecture.mdx)、[16 · 连线端口评估](architecture/16-link-port-evaluation.md)、[04 · 渲染性能](architecture/04-rendering-performance.mdx)，完整清单见引擎仓库 `CHANGELOG.md`。

## 两层架构与生态

ice-render 是**引擎底座**；下表其余项目都是**基于它封装的应用层**产品（含各自的 DSL）。「层级」一列标明每一项属于哪一层。

| 层级 | 项目 | 说明 |
|---|---|---|
| 引擎 | [ice-render](https://www.npmjs.com/package/ice-render) | 核心引擎（本站文档，当前 **v4.3.2**） |
| 引擎（DSL） | [ice-render-dsl](https://www.npmjs.com/package/ice-render-dsl) | **引擎级** JSON-first DSL 层，让 AI Agent 无需学习命令式 API 即可驱动引擎 |
| 应用 | [ice-chart](https://www.npmjs.com/package/@damoqiongqiu/ice-chart) | 基于引擎的交互式图表库（折线 / 饼 / 雷达 / 桑基 / 关系图等），命中测试与交互全部由引擎承担（当前 **v0.30.22**）；更新流水线已增量维护（一遍归一化 / 类目域增量 / 点集复用）+ `chart.batch()` 同帧批合并；0.30.20+ 新增 `percent` / `indexed` / `invert` 轴，0.30.22 修正类目轴虚拟派生系列的可见窗口（1M 根缩放单帧 16–20ms → ~1.4ms） |
| 应用 | [ice-trading-chart](https://www.npmjs.com/package/ice-trading-chart) | 构建在 **ice-chart** 之上的交易语义层（当前 **v0.6.8**）：K 线（12 种渲染形态）/ 24 个内置指标与控制器 / 16 种画线工具 / 盘口 / 多图布局·对比·导出 / 预警与回放 / 交易层 / 实时行情（WS 断线自动 REST 降级 + 解析抽象层）；列存与环形缓冲支撑十万到百万根实时流 |
| 应用（DSL） | [ice-chart-dsl](https://www.npmjs.com/package/@damoqiongqiu/ice-chart-dsl) | 图表 DSL：一张表 + `encoding` 编译成 `ChartOption`，带结构化诊断 |
| 应用 | [ice-entity-designer](https://www.npmjs.com/package/ice-entity-designer) | 基于引擎的可视化建模工具集（当前 **v0.13.0**）：9 个域包（ER / 流程图 / BPMN / UML / 状态机 / 甘特 / 电力一次 / 电力二次 / 给水排水 38 种符号·11 种介质），随包附带 ice-render 内核 |
| 应用（DSL） | [ice-entity-designer-dsl](https://www.npmjs.com/package/ice-entity-designer-dsl) | 领域 DSL：七种 `kind` 的 JSON 文档，供 Agent 生成并渲染为可继续编辑的设计器实例 |
| 应用 | [ice-web-components](https://www.npmjs.com/package/ice-web-components) | 仿 Swing 风格的 Canvas 原生 UI 组件库（84 个组件，Bootstrap 5 令牌主题）；配套 **`ice-web-components-dsl`**（0.6.4，扁平 `fields[]` 表单 DSL） |
| 应用（DSL） | [ice-web-components-dsl](https://www.npmjs.com/package/ice-web-components-dsl) | 表单 JSON DSL：让 Agent 用一份扁平 `fields[]` 编译出 ICE 表单配置 |
| 应用 | [ice-smart-water](https://github.com/ice-render/ice-smart-water) | 智慧水务运行控制台（当前 **v0.1.0**）：工艺设计 + 运行监视；演示型「应用层样板」，渲染 / 图表 / 控件 / 设计器全取自家族「四件套」 |
| 应用 | [ice-game](https://github.com/ice-render/ice-game) | ICE 游戏厅（当前 **v0.1.0**）：自研打砖块 + 掌机四卡带（俄罗斯方块 / 贪吃蛇 / 2048 / CHIP-8）+ 可开机 Windows XP 桌面（含扫雷）；零位图、全 canvas 绘制 |
| 应用 | [ice-agent-console](https://github.com/ice-render/ice-agent-console) | AG-UI 事件流驱动 ICE 画布的控制台（当前 **v0.1.0**）：agent 的事件流直接驱动 Canvas，绘图区即页面主体 |

## AI Agent 接入：JSON-first DSL ⭐

> **不想写命令式图形代码？用 DSL。**
> ice-render 家族在引擎之上提供一层 **JSON-first DSL**——AI Agent（或任何代码生成器）只需产出一份结构化 JSON（`nodes` / `edges` / `options`，或 ER 场景的 `entities` / `relations`），引擎就能直接渲染，**完全不需要触碰 `ICE.ICERect` / `ICEPolyLine` 这类构造函数**。

这意味着接入 AI Agent 的成本极低：

- Agent 产出**数据（JSON）**，而不是拼接一长串引擎调用；同一份文档浏览器 / Node 通用
- 自带 `validateDsl()` schema 校验（重复 id、未知节点类型、悬空边），Agent 产出可即时自检
- **三层 DSL 各司其职**：**`ice-render-dsl`**（引擎级，通用流程图 / 拓扑图 / 依赖图）+ **`ice-entity-designer-dsl`**（应用层，ER / 数据库建模，可归一化为 TypeORM `EntitySchema`）+ **`ice-chart-dsl`**（应用层，图表：一张表 + `encoding` → `ChartOption`）。引擎级 DSL 直接驱动底层引擎；应用层 DSL 在引擎之上叠加领域语义，二者互不混用。

下面这条链路就是一份真实可渲染的 DSL 文档：

```json
{ "schemaVersion": 1,
  "nodes": [
    { "id": "a", "type": "rect", "left": 80, "top": 160, "width": 180, "height": 90,
      "style": { "fillStyle": "#dbeafe", "strokeStyle": "#2563eb", "lineWidth": 2 } },
    { "id": "b", "type": "star", "left": 520, "top": 150, "outerRadius": 70, "innerRadius": 30, "spikes": 6,
      "style": { "fillStyle": "#fde68a", "strokeStyle": "#d97706", "lineWidth": 2 } }
  ],
  "edges": [ { "id": "flow", "source": "a", "target": "b", "type": "visio",
               "sourcePort": "R", "targetPort": "L", "arrow": "end", "label": "render" } ],
  "options": { "fitViewport": true, "fitViewportPadding": 48 } }
```

渲染只需一行：`ICEDSL.renderDsl('canvas', dsl)`（浏览器）或 `import { renderDsl }`（Node）。

👉 完整说明、live 示例与 Agent 接入建议见 [DSL 与 AI Agent 接入](/docs/guide/dsl)。

## 下一步

- [安装](getting-started/installation.md)
- [你的第一个场景](getting-started/your-first-scene.md)
- [API 参考](api/ice.md)
- [架构设计](architecture/01-runtime.md)
