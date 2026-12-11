---
name: ui-notes
description: 面向前端与设计工程的可交互 UI 参考库（https://ui.im0o.top），共收录 211 条案例，按基础规范、细节打磨、组件用法、去 AI 味与灵感集五类整理。
metadata:
  source: llms.txt
  source_url: https://ui.im0o.top/llms.txt
  generated: 2026-12-11T08:23:53.366Z
---

# UI Notes

> 面向前端与设计工程的可交互 UI 参考库（https://ui.im0o.top），共收录 211 条案例，按基础规范、细节打磨、组件用法、去 AI 味与灵感集五类整理。

面向前端与设计工程的可交互 UI 参考库（https://ui.im0o.top），共收录 211 条案例，按基础规范、细节打磨、组件用法、去 AI 味与灵感集五类整理。

## Available Resources

### Agent 读取方式

### 静态 Markdown 端点

- **`/llms.txt`**
  - URL: /llms.txt

- **`/tracks/foundation.md`**
  - URL: /tracks/foundation.md

- **`/tracks/craft.md`**
  - URL: /tracks/craft.md

- **`/tracks/usage.md`**
  - URL: /tracks/usage.md

- **`/tracks/anti-slop.md`**
  - URL: /tracks/anti-slop.md

- **`/tracks/inspiration.md`**
  - URL: /tracks/inspiration.md

- **`/llms-full.txt`**
  - URL: /llms-full.txt

### 站内页面

### 基础规范（反例与正例底线约束）（77 条）

- **内边距与分组间距 · Padding vs. Gap & Proximity**
  - URL: /cases/padding-gap-proximity.md

- **字阶字重与字距规范 · Hierarchy, Weight & Tracking**
  - URL: /cases/hierarchy-weight-tracking.md

- **用留白替代分割线 · Divider vs. Space & Whitespace**
  - URL: /cases/divider-whitespace.md

- **等宽数字防抖动 · Tabular Numbers**
  - URL: /cases/tabular-numbers.md

- **Flex 截断与最小宽度 · Line Clamp & Flex Min-Width**
  - URL: /cases/line-clamp-flex.md

- **多字号基线对齐 · Baseline Alignment**
  - URL: /cases/baseline-alignment.md

- **Subgrid 卡片同行对齐 · CSS Subgrid Card Alignment**
  - URL: /cases/css-subgrid-cards.md

- **侧栏标题对齐图标 · Sidebar Header & Icon Axis**
  - URL: /cases/sidebar-header-alignment.md

- **嵌套同心圆角计算 · Concentric Radius**
  - URL: /cases/concentric-radius.md

- **减少卡片嵌套与重边框 · Nested Cards & Hairline Border**
  - URL: /cases/nested-cards-hairline.md

- **头像叠层与计数角标 · Avatar Stack & Badge Counter**
  - URL: /cases/avatar-stack-badge.md

- **层叠上下文隔离 · Sticky Header & isolation: isolate**
  - URL: /cases/sticky-header-isolation.md

- **锚点生长与按压反馈 · Directional, Origin-Aware & Press State**
  - URL: /cases/directional-origin-motion.md

- **安全多边形与悬停菜单 · Safe Polygon & Submenu**
  - URL: /cases/submenu-safe-triangle.md

- **控件状态连续滑动 · Snap vs. Slide Continuity**
  - URL: /cases/snap-vs-slide.md

- **按钮视觉层级规范 · Button Hierarchy**
  - URL: /cases/button-hierarchy.md

- **44px 触控热区扩展 · Touch Target Expansion**
  - URL: /cases/touch-target.md

- **表单失焦校验与即时消错 · Inline Validation**
  - URL: /cases/inline-validation.md

- **流式输出底部锚点 · Streaming Scroll Anchor**
  - URL: /cases/streaming-scroll-anchor.md

- **深浅主题同步切换 · Clean Theme Switch**
  - URL: /cases/clean-theme-switch.md

- **毛玻璃避免父级淡入 · Backdrop-Filter Parent Fade Pitfall**
  - URL: /cases/backdrop-fade-pitfall.md

- **文件名中间截断 · Middle Truncation**
  - URL: /cases/middle-truncation.md

- **键值双列对齐 · Key-Value Alignment**
  - URL: /cases/key-value-alignment.md

- **点击原地编辑标题 · Inline Edit**
  - URL: /cases/inline-edit.md

- **密钥掩码展示条 · Secret Field**
  - URL: /cases/secret-field.md

- **静态容器不加悬停态 · Static Container Hover Trap**
  - URL: /cases/static-hover-trap.md

- **状态标签只标异常项 · Selective Status Signal**
  - URL: /cases/selective-status-signal.md

- **自增高多行输入框 · Unified Auto-Grow Composer**
  - URL: /cases/unified-autogrow-composer.md

- **菜单按可用性分组 · Grouped Availability Menu**
  - URL: /cases/grouped-availability-menu.md

- **交互控件禁止选中文字 · Interactive Control User-Select**
  - URL: /cases/interactive-user-select.md

- **悬停浮卡离开边界 · Per-Item Hover Leave Scope**
  - URL: /cases/hover-leave-scope.md

- **虚拟滚动边界钳制 · Virtualized Scroll Padding Clamp**
  - URL: /cases/virtual-scroll-clamp.md

- **高频交互性能优化思路 · UI Interaction Performance Checklist**
  - URL: /cases/ui-perf-bottlenecks.md

- **灰度明度与焦点预算 · Value Hierarchy & Attention Budget**
  - URL: /cases/visual-density-skeleton-test.md

- **预留画板与媒体高度防 CLS · Reserved Stage & Media Dimensions**
  - URL: /cases/reserved-media-stage-cls.md

- **宽表首列冻结 · Sticky Column**
  - URL: /cases/sticky-column.md

- **超限尾段高亮计数 · Character Counter**
  - URL: /cases/character-counter.md

- **列表悬挂左槽对齐 · Hanging Indent**
  - URL: /cases/hanging-indent.md

- **邮编/验证码禁 number · Text Input + inputmode="numeric"**
  - URL: /cases/inputmode-numeric.md

- **禁止循环交替读写布局 · Batch Layout Reads Before Writes**
  - URL: /cases/layout-thrashing-batch.md

- **悬停禁止推挤邻项 · Zero-Shift Hover States**
  - URL: /cases/hover-layout-shift.md

- **切断弹层滚动链 · Contain Scroll Chaining**
  - URL: /cases/overscroll-contain.md

- **transform 困住菜单 · Card Transform Stacking Context Trap**
  - URL: /cases/transform-stacking-trap.md

- **深色页声明 color-scheme · Declare color-scheme: dark for Native Controls**
  - URL: /cases/dark-color-scheme-scrollbar.md

- **导航与正文共容器 · Shared Container for Navbar & Page**
  - URL: /cases/shared-navbar-container.md

- **预留滚动条槽位防横跳 · Reserve Scrollbar Gutter**
  - URL: /cases/scrollbar-gutter-stable.md

- **移动端网页触控与视口 · Mobile Web Touch & Viewport Polish**
  - URL: /cases/mobile-web-polish.md

- **焦点环与防截断 · Focus Ring (:focus-visible)**
  - URL: /cases/focus-ring-visible.md

- **步进器边界与长按加速 · Bounded Stepper Control**
  - URL: /cases/stepper-bounds.md

- **按内容配框宽 · Proportional Inputs**
  - URL: /cases/proportional-inputs.md

- **长数字分段 · Digit Grouping**
  - URL: /cases/digit-grouping.md

- **动态文案按钮防抖宽 · Fixed-Width Stateful Button**
  - URL: /cases/fixed-width-stateful-button.md

- **字体指标匹配防重排 · Matched Font Fallback**
  - URL: /cases/matched-font-fallback.md

- **稳态视口单位 · Stable Mobile Viewport Units**
  - URL: /cases/stable-mobile-viewport-units.md

- **输入法组合态防误触 · IME Composition Guard**
  - URL: /cases/ime-composition-guard.md

- **单停靠方向键焦点 · Roving Tabindex**
  - URL: /cases/roving-tabindex.md

- **删除项后焦点恢复 · Focus Recovery on Removal**
  - URL: /cases/focus-recovery.md

- **弹层栈逐层关闭 · Layered Dismiss Stack**
  - URL: /cases/layered-dismiss-stack.md

- **筛选表格斑马纹 · Filtered Zebra Striping**
  - URL: /cases/filtered-zebra-striping.md

- **宽面板展开不重排 · Reveal Width Without Text Reflow**
  - URL: /cases/width-reveal-no-reflow.md

- **渐进披露限两层 · Max Two-Level Progressive Disclosure**
  - URL: /cases/max-two-level-disclosure.md

- **高频操作外露与信息气味 · Primary Action Scent & Low Interaction Cost**
  - URL: /cases/primary-action-scent.md

- **根节点背景与回弹底色 · Set Root Canvas Background on html**
  - URL: /cases/root-canvas-background.md

- **树形侧栏缩进与引导线 · Tree Sidebar Thread Geometry**
  - URL: /cases/tree-sidebar-thread-geometry.md

- **Label vs. Placeholder · Label vs. Placeholder**
  - URL: /cases/label-vs-placeholder.md

- **弹窗锁焦点与返回焦点 · Modal Focus Trap & Return**
  - URL: /cases/modal-focus-trap-return.md

- **响应减弱动画偏好 · Reduced Motion Fallback**
  - URL: /cases/reduced-motion-fallback.md

- **自动整理输入格式 · Forgiving Input Formats**
  - URL: /cases/forgiving-input-formats.md

- **按钮写清具体动作 · Action-Led Button Copy**
  - URL: /cases/action-led-button-copy.md

- **报错保留输入与重试 · Recoverable Error State**
  - URL: /cases/recoverable-error-state.md

- **筛选状态同步地址栏 · URL State & Back Behaviour**
  - URL: /cases/url-state-back-behaviour.md

- **暗色界面区分层级 · Dark Mode Elevation**
  - URL: /cases/dark-mode-elevation.md

- **WCAG 对比度底线 · Contrast Ratio (WCAG AA)**
  - URL: /cases/contrast-ratio-wcag.md

- **不只靠颜色区分状态 · Colour Never the Only Signal**
  - URL: /cases/colorblind-redundant-signal.md

- **长文行宽限制 · Prose Measure (45–75ch)**
  - URL: /cases/prose-measure-ch.md

- **200% 字号放大不截断 · 200% Text Scaling**
  - URL: /cases/text-scaling-200.md

- **多语言变长与 RTL 翻转 · RTL & Text Expansion**
  - URL: /cases/rtl-text-expansion.md

### 细节打磨（从基础可用到体验更佳）（56 条）

- **行高比例与均衡折行 · Line Height & Text Balance**
  - URL: /cases/line-height-balance.md

- **图标光学重心补偿 · Optical Alignment**
  - URL: /cases/optical-alignment.md

- **双层阴影与渐变遮罩 · Layered Shadow & Scrim**
  - URL: /cases/layered-shadow-scrim.md

- **滚动感知边缘渐隐 · Edge Fade (Scroll-Driven)**
  - URL: /cases/edge-fade-scroll.md

- **按钮光学内边距 · Optical Button Padding**
  - URL: /cases/optical-button-padding.md

- **非对称缓动进退场 · Easing & Asymmetric Exit**
  - URL: /cases/easing-asymmetric-exit.md

- **越界橡皮筋阻尼物理 · Rubber-Band & Wheel Physics**
  - URL: /cases/rubber-band-wheel-physics.md

- **图标变形去除重叠暗斑 · Icon Morph & Stroke Parking**
  - URL: /cases/icon-morph-parking.md

- **纯 CSS 监听状态退场 · Easeful Zero-JS Exit Motion**
  - URL: /cases/easeful-zero-js.md

- **侧栏固定与画布滑移 · Fixed Sidebar, Sliding Canvas**
  - URL: /cases/fixed-sidebar-canvas.md

- **拖拽抬升与占位槽 · Drag Lift**
  - URL: /cases/drag-lift.md

- **悬停显现行内操作 · Hover Reveal**
  - URL: /cases/hover-reveal.md

- **数字按位滚动翻牌 · Number Ticker**
  - URL: /cases/number-ticker.md

- **折叠低频高级选项 · Progressive Disclosure**
  - URL: /cases/progressive-disclosure.md

- **输入框固定前后缀 · Input Affix**
  - URL: /cases/input-affix.md

- **主操作拆分按钮 · Split Button**
  - URL: /cases/split-button.md

- **空态建议提示词 · Suggested Prompts**
  - URL: /cases/suggested-prompts.md

- **行内灰字补全预测 · Ghost Text**
  - URL: /cases/ghost-text.md

- **内嵌比例条列表 · Proportional Bar List**
  - URL: /cases/proportional-bar-list.md

- **原子化引用标签输入 · Atomic Mention & Slash Tokens**
  - URL: /cases/atomic-mention-tokens.md

- **容器高度过渡与方向入场 · Continuous Height & Directional Reveal**
  - URL: /cases/continuity-accordion-steps.md

- **虚线拖拽上传区 · File Upload Dropzone**
  - URL: /cases/file-upload-dropzone.md

- **多选悬浮操作胶囊 · Floating Action Bar**
  - URL: /cases/floating-bar.md

- **相对时间与悬停绝对值 · Relative Time**
  - URL: /cases/relative-time.md

- **height: auto 过渡插值 · Animate Height to auto with interpolate-size**
  - URL: /cases/interpolate-size-auto.md

- **text-box 裁行盒内边距 · Text Box Trim**
  - URL: /cases/text-box-trim.md

- **列表重排 match-element · List Reorder (match-element)**
  - URL: /cases/list-reorder-match-element.md

- **输入框闲时一行聚焦展开 · Composer Focus Expand**
  - URL: /cases/composer-focus-expand.md

- **按钮原地变形行内新建 · Inline Add Input**
  - URL: /cases/inline-add-input.md

- **夹紧填充滑块与防撞标签 · Clamped Fill Slider**
  - URL: /cases/clamped-fill-slider.md

- **乐观更新与失败回滚 · Optimistic Update & Rollback**
  - URL: /cases/optimistic-update.md

- **按意图选用悬停延时 · Intent-Aware Hover Delays**
  - URL: /cases/hover-intent-delay.md

- **零 JS 跨页转场 · Zero-JS Cross-Document View Transitions**
  - URL: /cases/mpa-view-transition.md

- **拖拽按距离波纹避让 · Distance-Rippled Drag Reorder**
  - URL: /cases/drag-ripple-reorder.md

- **裁剪框切比例平滑形变 · Aspect-Ratio Crop Morph**
  - URL: /cases/aspect-crop-morph.md

- **面包屑折叠与当前页语义 · Breadcrumbs Collapse & Current Page**
  - URL: /cases/breadcrumbs-collapse.md

- **右键菜单边界翻转与分组 · Viewport-Aware Context Menu**
  - URL: /cases/context-menu-flip.md

- **标签折叠 +N · Tag Overflow**
  - URL: /cases/tag-overflow.md

- **图片渐进模糊载入 · ThumbHash Blur-Up**
  - URL: /cases/thumbhash-blur-up.md

- **双层裁切反色胶囊 · Clip-Path Tab Invert**
  - URL: /cases/clip-path-tab-invert.md

- **筛选保留旧列表防塌陷 · Keep Previous Data While Refetching**
  - URL: /cases/keep-previous-data-refetch.md

- **分组感知目录滑块 · Group-Aware Nav Glide Pill**
  - URL: /cases/group-aware-nav-pill.md

- **输入框历史回溯 · Input History & Caret Edge**
  - URL: /cases/terminal-input-history.md

- **拖拽边缘渐进滚屏 · Drag Edge Auto-Scroll**
  - URL: /cases/drag-edge-autoscroll.md

- **树形三态联动勾选 · Tree Tri-State Selection**
  - URL: /cases/tree-tri-state-check.md

- **指针锚点画布缩放 · Cursor-Anchored Canvas Zoom**
  - URL: /cases/canvas-pan-zoom-viewport.md

- **Intl.ListFormat 拼列表 · Native Intl.ListFormat**
  - URL: /cases/intl-list-format.md

- **纯 CSS 视口滚动入场 · Scroll-Driven View Reveal**
  - URL: /cases/scroll-driven-view-reveal.md

- **原生 interestfor 悬停预览 · Declarative interestfor + popover="hint"**
  - URL: /cases/interestfor-popover-hint.md

- **iframe 自适应内容高度 · iframe frame-sizing: content-height**
  - URL: /cases/iframe-content-height-sizing.md

- **OKLCH 等亮配色 · OKLCH Perceptual Uniformity**
  - URL: /cases/oklch-perceptual-uniformity.md

- **容器查询自适应卡片 · Container Queries (@container)**
  - URL: /cases/container-queries-card.md

- **可打断动效 · Interruptible Animation**
  - URL: /cases/interruptible-motion.md

- **带色调的中性灰 · Tinted Neutrals**
  - URL: /cases/tinted-neutrals.md

- **按压拉伸弹性开关 · Stretch Spring Switch**
  - URL: /cases/stretch-spring-switch.md

- **路径描边勾选框 · Draw Checkmark Checkbox**
  - URL: /cases/draw-checkmark-checkbox.md

### 组件用法（常见组件与模式的场景分工）（17 条）

- **三类页面转场语义 · Three AI Transition Terms**
  - URL: /cases/three-ai-transitions.md

- **Popover vs Tooltip · Popover vs. Tooltip**
  - URL: /cases/popover-vs-tooltip.md

- **Modal vs Drawer · Modal vs. Drawer**
  - URL: /cases/modal-vs-drawer.md

- **Tabs vs Segmented · Tabs vs. Segmented Control**
  - URL: /cases/tabs-vs-segmented.md

- **Switch vs Checkbox · Switch vs. Checkbox**
  - URL: /cases/switch-vs-checkbox.md

- **Toast vs Notification · Toast vs. Notification**
  - URL: /cases/toast-vs-notification.md

- **Spinner / Skeleton / Progress · Spinner vs. Skeleton vs. Progress**
  - URL: /cases/loading-state-selection.md

- **空状态 · Empty States**
  - URL: /cases/empty-state-tiers.md

- **Badge / Chip / Pill / Tag 分工 · Badge vs. Chip vs. Pill vs. Tag**
  - URL: /cases/badge-chip-pill-tag.md

- **Sticky vs Fixed 定位分工 · Sticky vs. Fixed Positioning**
  - URL: /cases/sticky-vs-fixed.md

- **截断位置按信息选 · Match Truncation to Info Position**
  - URL: /cases/truncation-strategy-choice.md

- **分页 / 加载更多 / 无限滚动 · Pagination vs. Load More vs. Infinite Scroll**
  - URL: /cases/pagination-loadmore-infinite.md

- **窄屏宽表三种策略 · Responsive Table Strategies**
  - URL: /cases/responsive-table-strategies.md

- **顶栏 / 侧栏 / 底栏分工 · Top Nav vs. Sidebar vs. Bottom Tab Bar**
  - URL: /cases/nav-structure-choice.md

- **左右分栏 / 抽屉 / 整页 · Master–Detail vs. Drawer vs. Full Page**
  - URL: /cases/master-detail-drawer-page.md

- **底色 / 细边框 / 阴影分工 · Border vs. Shadow vs. Surface**
  - URL: /cases/border-shadow-surface.md

- **单页表单 vs 多步向导 · Single-Page Form vs. Stepper Wizard**
  - URL: /cases/single-form-vs-stepper.md

### 去 AI 味（AI 生成界面常见模板感专项修正）（3 条）

- **按钮按对齐边排序 · Button Weight & Anchor Edge**
  - URL: /cases/button-weight-order.md

- **去掉左侧高亮竖条 · Avoid Left Accent Stripe**
  - URL: /cases/left-accent-bar-slop.md

- **编写 UI 文案 · Writing UI Copy**
  - URL: /cases/writing-ui-copy.md

### 灵感集（完整组件与交互模式）（58 条）

- **信号通电分段进场 · FUI Signal Reveal**
  - URL: /cases/fui-signal-reveal.md

- **双弹簧平滑输入光标 · Smooth Caret**
  - URL: /cases/smooth-caret.md

- **可划走的堆叠通知 · Agentic Toasts**
  - URL: /cases/agentic-toasts.md

- **改动对比审批卡 · Generative UI: Merge & Approval Gate**
  - URL: /cases/generative-merge-gate.md

- **上下文占用与会话切分 · Context Window & Session Splitting**
  - URL: /cases/context-session-split.md

- **折叠思考与工具步骤 · Thinking Disclosure & Tool Call Steps**
  - URL: /cases/thinking-tool-steps.md

- **斜杠指令与上下文标签 · Prompt Composer, Slash & Context Chips**
  - URL: /cases/prompt-composer-slash.md

- **行内引用与来源溯源 · AI Chat Citation Pills**
  - URL: /cases/citation-pills.md

- **输入栏边框匀速流光 · In-Place Composer Loading Glow**
  - URL: /cases/composer-glow-stack.md

- **点阵容量清理条 · Storage Particle Bar**
  - URL: /cases/storage-particle-bar.md

- **定宽扩展胶囊标签栏 · Expanding Colored Pill Tabs**
  - URL: /cases/expanding-pill-tabs.md

- **固定尺寸状态图标钮 · Container-Locked Icon Morph**
  - URL: /cases/container-locked-morph.md

- **悬停展开叠放标签 · Hover-Expanding Tag Stack**
  - URL: /cases/hover-tag-stack.md

- **按住 Cmd 显示快捷键 · Hold-Cmd Sidebar Shortcuts**
  - URL: /cases/hold-cmd-shortcuts.md

- **弹性高度导航菜单 · Mega Menu Height Spring & Roadmap**
  - URL: /cases/transparent-roadmap-menu.md

- **连击递增反馈按钮 · Comic Combo Feedback Button**
  - URL: /cases/comic-combo-button.md

- **直接执行与撤销条 · Undo Toast**
  - URL: /cases/undo-toast.md

- **多字段选择卡片 · Selection Card**
  - URL: /cases/selection-card.md

- **分组验证码输入框 · OTP Input**
  - URL: /cases/otp-input.md

- **全局指令搜索面板 · Command Palette**
  - URL: /cases/command-palette.md

- **可搜索下拉选择器 · Combobox**
  - URL: /cases/combobox.md

- **KPI 指标变化卡 · KPI Stat & Delta Card**
  - URL: /cases/kpi-stat-delta-card.md

- **圆形蒙版双向切主题 · Directional Circle Theme Reveal**
  - URL: /cases/theme-circle-reveal.md

- **多语言行剪影与 FLIP 切换 · Locale Line-Silhouette Morph**
  - URL: /cases/locale-silhouette-morph.md

- **弹性面板缩放手柄 · Elastic Panel Resize**
  - URL: /cases/elastic-panel-resize.md

- **列表卡片叠放三态形变 · Collection Layout Morph**
  - URL: /cases/collection-layout-morph.md

- **弹性图片对比分割线 · Elastic Image Compare**
  - URL: /cases/image-compare.md

- **8 向选框与箭头形变手柄 · Bounding Box Resize Handles**
  - URL: /cases/bounding-box-resize.md

- **句内词组共享字母形变 · Inline Text Morph**
  - URL: /cases/inline-text-morph.md

- **头像状态点液态展开选择器 · Avatar Status Picker**
  - URL: /cases/status-picker.md

- **手账贴纸撕起与压实贴回 · Sticker Peel & Stick Drag**
  - URL: /cases/sticker-peel-drag.md

- **长按填充确认 · Hold to Confirm**
  - URL: /cases/hold-to-confirm.md

- **AI 回答原地切版 · Response Versions**
  - URL: /cases/response-versions.md

- **语音录制原地伸展胶囊 · Voice Input Capsule**
  - URL: /cases/voice-input.md

- **终端命令风险审批卡 · Terminal Approval**
  - URL: /cases/terminal-approval.md

- **可编辑实施计划审批卡 · Plan Approval**
  - URL: /cases/plan-approval.md

- **输入框顶缘后台任务托盘 · Live Activity**
  - URL: /cases/live-activity.md

- **会话代码检查点回溯 · Checkpoints**
  - URL: /cases/checkpoints.md

- **可擦洗阶梯 Token 用量卡 · Token Usage Card**
  - URL: /cases/token-usage-card.md

- **共享元素连续性转场 · Shared-Element Continuity**
  - URL: /cases/shared-element-continuity.md

- **拟物按钮五层材质与按压 · Tactile Five-Tier Button**
  - URL: /cases/tactile-skeuo-button.md

- **滚动驱动层叠卡片 · Scroll-Driven Stacked Cards**
  - URL: /cases/scroll-stacked-cards.md

- **悬停如书翻开的卡片 · Book-Flip Hover Card**
  - URL: /cases/book-flip-card.md

- **卡片删除离场与邻项补位 · Expressive Card Exit & Reflow**
  - URL: /cases/card-exit-effects.md

- **划词操作条 · Selection Toolbar**
  - URL: /cases/selection-toolbar.md

- **目录悬停缩略浮卡 · Hover Preview Card**
  - URL: /cases/hover-preview-card.md

- **框选多选区域 · Lasso Marquee Selection**
  - URL: /cases/lasso-marquee-select.md

- **列表项滑动操作 · Swipe Row Actions**
  - URL: /cases/swipe-row-actions.md

- **安全输入卡 · Agent Secure Input**
  - URL: /cases/agent-secure-input.md

- **并行子任务面板 · Parallel Agent Runs**
  - URL: /cases/agent-parallel-runs.md

- **对话内多选确认 · Inline Decision Card**
  - URL: /cases/inline-decision-card.md

- **拟物阻尼旋钮 · Tactile Console Controls**
  - URL: /cases/tactile-console-knob.md

- **滑动轨道确认 · Drag to Confirm**
  - URL: /cases/drag-to-confirm.md

- **灵动岛多态胶囊 · Dynamic Island Morph**
  - URL: /cases/dynamic-island.md

- **聚光灯步进引导 · Product Tour Spotlight**
  - URL: /cases/product-tour-spotlight.md

- **浮动阅读进度目录 · Scroll Progress TOC Pill**
  - URL: /cases/scroll-progress-toc.md

- **弹性下拉刷新 · Pull to Refresh Physics**
  - URL: /cases/pull-to-refresh-physics.md

- **手势拖拽抽屉 · Draggable Bottom Sheet**
  - URL: /cases/draggable-bottom-sheet.md

## How to Use This Skill

Reference these resources when working with UI Notes.