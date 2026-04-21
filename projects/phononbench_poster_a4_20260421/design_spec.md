# phononbench_poster - Design Spec

> This document is the human-readable design narrative — rationale, audience, style, color choices, content outline. It is read once by downstream roles for context.
>
> The machine-readable execution contract lives in `spec_lock.md` (short form of color / typography / icon / image decisions). Executor re-reads `spec_lock.md` before every SVG page to resist context-compression drift. Keep the two files in sync; if they diverge, `spec_lock.md` wins.

## I. Project Information

| Item | Value |
| ---- | ----- |
| **Project Name** | phononbench_poster |
| **Canvas Format** | Custom Academic Poster (80cm × 120cm) |
| **Page Count** | 1 page (single scientific poster) |
| **Design Style** | B) General Consulting + Academic style |
| **Target Audience** | 材料科学/计算物理研究人员，DFT 与机器学习势函数用户，学术会议评审 |
| **Use Case** | 学术会议海报展示、课题组成果汇报、平台推广 |
| **Created Date** | 2026-04-21 |

---

## II. Canvas Specification

| Property | Value |
| -------- | ----- |
| **Format** | Custom portrait poster |
| **Dimensions** | 1200×1800 (mapped from 80cm × 120cm, ratio 2:3) |
| **viewBox** | `0 0 1200 1800` |
| **Margins** | left/right 60px, top 50px, bottom 50px |
| **Content Area** | 1080×1700 |

---

## III. Visual Theme

### Theme Style

- **Style**: Academic + data-driven consulting style
- **Theme**: Light theme
- **Tone**: 严谨、可信、科研导向、突出关键数字

### Color Scheme

| Role | HEX | Purpose |
| ---- | --- | ------- |
| **Background** | `#FFFFFF` | 主背景 |
| **Secondary bg** | `#F4F7FB` | 分区与卡片背景 |
| **Primary** | `#1E3A5F` | 标题、主分隔、重点区块 |
| **Accent** | `#0F7B6C` | 关键结论、高亮数据 |
| **Secondary accent** | `#C9B037` | 次高亮、强调标签 |
| **Body text** | `#1A1A1A` | 正文 |
| **Secondary text** | `#4B5563` | 次级说明 |
| **Tertiary text** | `#6B7280` | 注释、脚注 |
| **Border/divider** | `#D6DEE8` | 卡片边框、分割线 |
| **Success** | `#2E7D32` | 正向指标 |
| **Warning** | `#C62828` | 风险/不足指标 |

### Gradient Scheme (if needed, using SVG syntax)

```xml
<linearGradient id="titleGradient" x1="0%" y1="0%" x2="100%" y2="0%">
  <stop offset="0%" stop-color="#1E3A5F"/>
  <stop offset="100%" stop-color="#0F7B6C"/>
</linearGradient>
```

---

## IV. Typography System

### Font Plan

**Recommended preset**: P1 (Modern business/tech, adapted for Chinese academic poster)

| Role | Chinese | English | Fallback |
| ---- | ------- | ------- | -------- |
| **Title** | Microsoft YaHei | Arial | SimHei |
| **Body** | Microsoft YaHei | Calibri | SimSun |
| **Code** | - | Consolas | Monaco |
| **Emphasis** | SimHei | Arial Black | Microsoft YaHei |

**Font stack**: `"Microsoft YaHei", "PingFang SC", Arial, sans-serif`

### Font Size Hierarchy

**Baseline**: Body font size = 24px

| Purpose | Ratio | 24px baseline (relaxed) | 18px baseline (dense) | Weight |
| ------- | ----- | ---------------------- | -------------------- | ------ |
| Cover title | 2.5-3x | 60-72px | 45-54px | Bold |
| Chapter title | 2-2.5x | 48-60px | 36-45px | Bold |
| Content title | 1.5-2x | 36-48px | 27-36px | Bold |
| Subtitle | 1.2-1.5x | 29-36px | 22-27px | SemiBold |
| **Body content** | **1x** | **24px** | **18px** | Regular |
| Annotation | 0.75-0.85x | 18-20px | 14-15px | Regular |
| Page number/date | 0.55-0.65x | 13-16px | 10-12px | Regular |

---

## V. Layout Principles

### Page Structure

- **Header area**: y=0~270，含标题、作者与单位、联系方式
- **Content area**: y=270~1660，三列主内容（摘要/平台、结果指标、图像与结论）
- **Footer area**: y=1660~1800，数据来源、平台网址、致谢

### Common Layout Modes

| Mode | Suitable Scenarios |
| ---- | ----------------- |
| **Single column centered** | 顶部主标题 |
| **Left-right split (5:5)** | 图文解释 |
| **Left-right split (4:6)** | 结果图 + 文字结论 |
| **Top-bottom split** | 摘要与方法 |
| **Three/four column cards** | 指标卡片、贡献点 |
| **Matrix grid** | 对比项展示 |

### Spacing Specification

| Element | Recommended Range | Current Project |
| ------- | ---------------- | --------------- |
| Card gap | 20-32px | 24px |
| Content block gap | 24-40px | 28px |
| Card padding | 20-32px | 24px |
| Card border radius | 8-16px | 12px |
| Icon-text gap | 8-16px | 10px |
| Single-row card height | 530-600px | 560px |
| Double-row card height | 265-295px each | 280px |
| Three-column card width | 360-380px each | 344px |

---

## VI. Icon Usage Specification

### Source

- **Built-in icon library**: `templates/icons/chunk/`
- **Usage method**: Placeholder format `{{icon:chunk/icon-name}}`

### Recommended Icon List (fill as needed)

| Purpose | Icon Path | Page |
| ------- | --------- | ---- |
| 核心指标 | `{{icon:chunk/chart-bar}}` | Slide 01 |
| 数据规模 | `{{icon:chunk/database}}` | Slide 01 |
| 稳定性基准 | `{{icon:chunk/target}}` | Slide 01 |
| 可信评估 | `{{icon:chunk/shield-check}}` | Slide 01 |
| 学术贡献 | `{{icon:chunk/book-open}}` | Slide 01 |
| 用户覆盖 | `{{icon:chunk/users}}` | Slide 01 |
| 高效计算 | `{{icon:chunk/bolt}}` | Slide 01 |
| 结果验证 | `{{icon:chunk/circle-checkmark}}` | Slide 01 |

---

## VII. Visualization Reference List (if needed)

| Visualization Type | Reference Template | Used In |
| ------------------ | ------------------ | ------- |
| kpi_cards | `templates/charts/kpi_cards.svg` | Slide 01 |
| process_flow | `templates/charts/process_flow.svg` | Slide 01 |
| vertical_list | `templates/charts/vertical_list.svg` | Slide 01 |
| comparison_columns | `templates/charts/comparison_columns.svg` | Slide 01 |

---

## VIII. Image Resource List (if needed)

| Filename | Dimensions | Ratio | Purpose | Type | Status | Generation Description |
| -------- | --------- | ----- | ------- | ---- | ------ | --------------------- |
| PhononBench___p1_0.png | 2219x423 | 5.25 | 顶部横幅素材 | Decorative | Existing | - |
| PhononBench___p1_1.png | 1375x211 | 6.52 | 页眉标识辅助 | Decorative | Existing | - |
| PhononBench___p1_2.png | 209x166 | 1.26 | logo/标识 | Decorative | Existing | - |
| PhononBench___p1_3.png | 1434x627 | 2.29 | 平台示意图 | Diagram | Existing | - |
| PhononBench___p1_4.png | 2219x2112 | 1.05 | 摘要图文区主图 | Diagram | Existing | - |
| PhononBench___p1_5.png | 1403x1547 | 0.91 | 结果细节图 1 | Diagram | Existing | - |
| PhononBench___p1_6.png | 2126x912 | 2.33 | 结果细节图 2 | Diagram | Existing | - |
| PhononBench___p1_7.png | 1356x891 | 1.52 | 结果细节图 3 | Diagram | Existing | - |

---

## IX. Content Outline

### Part 1: PhononBench Academic Poster

#### Slide 01 - PhononBench海报

- **Layout**: 单页纵向三列（左：背景与平台，中：关键数据与贡献，右：结果图与结论）
- **Title**: PhononBench：晶体声子谱分钟级快速计算平台
- **Visualization**: kpi_cards + process_flow + vertical_list + comparison_columns
- **Content**:
  - 标题栏：论文标题、作者、单位、联系人与邮箱
  - 左列：研究背景、S.U.N. 框架局限、PhononBench平台介绍（2分钟计算、8000+调用）
  - 中列：核心指标卡（133,838结构、108,843成功弛豫、32.15%平均稳定率、45.05%最佳模型）
  - 右列：论文关键结果图（模型比较、物理起源分析、稳定结构库）
  - 底栏：开放资源、网址 phononbench.cn、学术影响与应用场景

---

## X. Speaker Notes Requirements

Generate corresponding speaker note files for each page, saved to the `notes/` directory:

- **File naming**: Match SVG names, e.g., `01_phononbench_poster.md`
- **Content includes**: 3-5 分钟讲解词，突出问题-方法-结果-价值主线

---

## XI. Technical Constraints Reminder

### SVG Generation Must Follow:

1. viewBox: `0 0 1200 1800`
2. Background uses `<rect>` elements
3. Text wrapping uses `<tspan>` (`<foreignObject>` FORBIDDEN)
4. Transparency uses `fill-opacity` / `stroke-opacity`; `rgba()` FORBIDDEN
5. FORBIDDEN: `clipPath`, `mask`, `<style>`, `class`, `foreignObject`
6. FORBIDDEN: `textPath`, `animate*`, `script`
7. `marker-start` / `marker-end` conditionally allowed: `<marker>` must be in `<defs>`, `orient="auto"`, shape must be triangle / diamond / circle

### PPT Compatibility Rules:

- `<g opacity="...">` FORBIDDEN (group opacity); set on each child element individually
- Image transparency uses overlay mask layer (`<rect fill="bg-color" opacity="0.x"/>`)
- Inline styles only; external CSS and `@font-face` FORBIDDEN
