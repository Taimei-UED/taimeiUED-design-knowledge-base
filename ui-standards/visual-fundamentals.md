# Visual Fundamentals

> 视觉基础变量：圆角、间距、色彩与基础渲染规则。


## 间距系统 (Spacing System)
全局遵循基于 8pt 的间距节奏，确保界面在不同分辨率下具有一致的呼吸感和逻辑性。
- **Do** → 推荐使用 4 的倍数（8, 16, 24, 32, 48...）作为容器内外边距；在紧凑区域（如 Atlas 工具栏）可降级使用 4pt 作为微调。

## 圆角规则 (Border Radius)
圆角大小需与组件的视觉高度匹配，并在嵌套容器中保持数学逻辑上的同心圆效果。
- **Do** → 推荐遵循同心圆角公式 `Outer Radius = Inner Radius + Padding`。例如外容器 16px 圆角，内边距 8px，则内容器应为 8px 圆角。
- **Don't** → 内外容器使用完全相同的圆角值（如都是 12px），会导致视觉上的挤压感。
- **参数** → 
  - 组件基础圆角参数：建议值：高度的 `1/4` 或固定 `4px/8px/12px` token（若与 Taimei 现有组件库设定冲突，请以现有组件库的默认基准为准，切勿直接覆盖）。
  - 同心圆角公式：`outerRadius = innerRadius + padding`

## 视觉对齐 (Optical Alignment)
当几何居中在视觉上显得偏移时，应进行视觉补偿。
- **Do** → 对于左侧带图标的按钮，稍微缩小图标侧的 padding（如 `icon-side padding = text-side padding - 2px`）。对不规则图标（如播放三角形）需在 SVG 内部进行视觉居中微调。
- **参数** → 视觉补偿建议值：`-2px` 边距偏移。

## 动态数据等宽数字 (Tabular Numbers)
专业级系统中包含大量动态变化的数字（如计数器、时间、数据表格），需防止数据变化导致的布局抖动。
- **Do** → 在呈现统计结果或表格列时，对数字应用 `font-variant-numeric: tabular-nums`。
- **Don't** → 在需要对齐的表格或动态计时器中使用默认比例宽度的数字，导致数字跳动。
- **参数** → CSS: `font-variant-numeric: tabular-nums;`

## 基础视觉变量一致性 (Color Tokens)
采用语义化的 Design Token 来管理色彩，确保系统的可扩展性，并降低专业用户的认知负担。
- **Do** → 使用带有功能语义的 Token。
- **Don't** → 避免将强烈的营销色直接大面积用于高密度、需要长时间专注的工具界面。
- **参数** → 具体 Token 色系：如果当前上下文中未提供明确的 Color Token，AI **必须主动向用户讨要**，不可自行编造主题色。


## 字体平滑与排版 (Font Smoothing & Text Wrapping)
保证高信息密度下的文字清晰度和段落的整洁度。
- **Do** → 在 macOS 环境下为根节点开启抗锯齿渲染使文字更细腻；在短标题使用 `text-wrap: balance`，在短描述段落使用 `text-wrap: pretty` 防止单字成行。
- **参数** → 
  - macOS 渲染：`-webkit-font-smoothing: antialiased`
  - 换行优化：`text-wrap: balance / pretty`
