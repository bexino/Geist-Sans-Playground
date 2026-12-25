# Geist Sans · OpenType Playground

[![Font](https://img.shields.io/badge/font-Geist%20Sans-000000)](https://vercel.com/font)

A dependency-free single-page **Geist Sans OpenType playground**. Open [`index.html`](./index.html) directly to explore all 11 Stylistic Sets and 13 togglable OpenType features of Geist Sans, generate CSS live, and switch between English and Chinese. The interface is in **English by default** on first visit.

> [中文说明](#中文说明) · [English](#features)

## Features

- **Editable preview**: click the preview area to type or paste plain text; 5 sample presets (Overview / Letters / Numbers / Symbols / Brand AI).
- **11 Stylistic Sets** `ss01`–`ss11`: each with its official name, description and a live sample.
- **13 OpenType toggles**: `liga`, `dlig`, `case`, `kern`, `tnum`, `pnum`, `frac`, `ordn`, `subs`, `sups`, `sinf`, `dnom`, `numr`.
- **Type controls**: weight 100–900, size 20–120px, upright / Italic toggle.
- **Live CSS**: copy-ready `font-feature-settings` output annotated with the active font source.
- **Hold for default**: hold the button (or focus it and hold Space / Enter) to temporarily disable all OpenType settings for comparison.
- **Locked page scroll**: on desktop the page itself does not scroll — only the right-hand controls panel scrolls; mobile falls back to natural single-column scrolling.
- **System theme**: light / dark follows `prefers-color-scheme`; the generated CSS card follows the theme too.
- **Bilingual UI**: switch `English` / `中文` at the top right; all visible text, ARIA labels and feature descriptions update together. **English** is selected by default on first visit.
- **Three font sources**: `Web` / `Local` / `GoogleFont` at the top right, default `Web`.
- **Geist everywhere**: every piece of page text (buttons, labels, CSS code block) uses Geist; no system font names are referenced.

## Quick start

No install, no build step:

1. Open [`index.html`](./index.html) directly in a browser.
2. Type the text you want to test in the preview area.
3. Toggle any feature on the right panel and watch the preview and generated CSS update.
4. Click **Copy CSS** to copy the current configuration.
5. Switch the UI language and font source at the top right.

> Keep the `fonts/` folder next to `index.html`; the `Web` source loads both font files through relative paths.

## Font sources

| Option | Description | Requirement |
|---|---|---|
| Web (default) | Loads the Geist Sans upright / italic variable fonts (WOFF2) from `fonts/` | None, works offline |
| Local | Uses installed Geist / Geist Italic through `@font-face: src: local(...)` | Geist must be installed on the system |
| GoogleFont | Injects the Google Fonts stylesheet for the two-axis variable font `Geist` (including italic) | Needs network access |

Switching the source updates the page font immediately. The generated CSS follows: `"Geist Sans", sans-serif` (Web / Local) or `"Geist", sans-serif` (GoogleFont). The CSS comment is written as `Source: …` in English and `来源：…` in Chinese.

## Stylistic Sets

| Tag | Official name | Effect |
|---|---|---|
| `ss01` | No tail `a` | `a` without its bottom-right tail (accented forms and Cyrillic `а` included) |
| `ss02` | Alt a | Alternative `a` design |
| `ss03` | Alt l | Alternative `l` |
| `ss04` | Alt R | Alternative `R` |
| `ss05` | Alt I | Alternative `I` |
| `ss06` | Alt G | Alternative `G` |
| `ss07` | Alt arrows | Alternative glyphs for `↑ ↗ → ↘ ↓ ↙ ← ↖ ↔ ↕` |
| `ss08` | Rounded dot | Rounded dots on `i/j` and `.` `,` `:` `;` `…` `!` `?` |
| `ss09` | Alt numbers | Alternative designs for `0` and `1` |
| `ss10` | Alternative enclosing shapes | Alternative parentheses / brackets / braces / guillemets; `<<` → `«`, `>>` → `»` |
| `ss11` | Contextual brand styles | `I` becomes Alt I in standalone `AI`; `0` becomes the alternate digit in version strings such as `v1.0.0` |

## OpenType features

| Tag | Meaning |
|---|---|
| `liga` | Standard ligatures: `ff`, `fi`, `fl`, `tt` and `→`, `-->`, `<->` (on by default) |
| `dlig` | Discretionary ligatures: dedicated `AI` / `UI` ligature glyphs |
| `case` | Case-sensitive forms (very subtle in Geist Sans) |
| `kern` | GPOS kerning (on by default) |
| `tnum` | Tabular figures |
| `pnum` | Proportional figures (switches `tnum` digits back) |
| `frac` | Fractions: `1/2`, `3/4` |
| `ordn` | Ordinals: `1o` → `1º`, `2a` → `2ª`, `No.` → `№` |
| `subs` | Subscript digits |
| `sups` | Superscript digits |
| `sinf` | Scientific inferior digits |
| `dnom` | Denominator digits |
| `numr` | Numerator digits |

> Language and positioning features `locl`, `ccmp`, `mark`, `mkmk`, `aalt` are applied automatically by the browser and have no manual toggles.

## Interface

- **Top right**: `English / 中文` language switch and `Web / Local / GoogleFont` font-source switch.
- **Stage toolbar**: sample presets, **Hold for default**, **Reset**.
- **Below the preview**: the generated CSS card (copyable) and the centered font-license note.
- **Right controls panel**: type settings (weight, size, italic), Stylistic Sets, OpenType features; it is the only scrolling region on desktop.
- **Accessibility**: regions, buttons and switches carry localized `aria-label` / `aria-pressed`; switches are native `checkbox role="switch"` inputs with keyboard support.
- **Keyboard**: focus **Hold for default** and hold Space or Enter to compare with default shaping.

## Project structure

```
Geist-Sans-Playground/
├─ index.html                          # single-file page (inline CSS / JS)
├─ README.md                           # this file
├─ LICENSE.txt                         # SIL OFL 1.1 font license (from geist@1.10.0)
└─ fonts/
   ├─ geist-sans-variable.woff2        # Geist Sans upright variable font (wght 100–900)
   └─ geist-sans-italic-variable.woff2 # Geist Sans italic variable font (wght 100–900)
```

## Technical notes

- Feature lists come from the `geist@1.10.0` Geist Sans font files (GSUB / GPOS and the name table) and were verified with real HarfBuzz shaping.
- Only **Geist Sans** (upright + italic variable fonts) is included — no Geist Mono / Pixel / Serif.
- No npm dependencies or build step; plain HTML, CSS and JavaScript only.
- Recent Chrome / Edge / Firefox / Safari recommended (variable fonts, `:has()`, `prefers-color-scheme`, `local()`).
- CJK characters fall back to the generic `sans-serif` because Geist has no CJK glyphs; Latin letters, digits and symbols all use Geist.
- Responsive: desktop (≥1121px) locks the page to the viewport and scrolls only the right panel; 641–1120px stacks in one column; ≤640px uses a smaller default size and natural page scroll.

## License

Geist Sans and related names come from Vercel × basement.studio and are licensed under the **SIL Open Font License 1.1**; the full text is in [`LICENSE.txt`](./LICENSE.txt). The page code is free to use and modify.

---

## 中文说明

一个无构建、无外部依赖的单页 **Geist Sans OpenType 特性试验场**。直接打开 [`index.html`](./index.html) 即可体验 Geist Sans 的全部 11 个 Stylistic Sets 与 13 个可切换 OpenType 特性，实时生成 CSS，并支持英文 / 中文界面。首次打开默认 **English**。

### 功能特性

- **可编辑预览区**：点击预览文字即可直接编辑、粘贴纯文本；提供 5 组预设文本（Overview / Letters / Numbers / Symbols / Brand AI）。
- **11 个 Stylistic Sets**：`ss01`–`ss11`，每一项都标注官方名称、说明与实时小样本。
- **13 个 OpenType 特性开关**：`liga`、`dlig`、`case`、`kern`、`tnum`、`pnum`、`frac`、`ordn`、`subs`、`sups`、`sinf`、`dnom`、`numr`。
- **排版参数**：字重 100–900、字号 20–120px、正体 / Italic 斜体切换。
- **实时 CSS**：根据当前设置生成可直接复制的 `font-feature-settings` 代码，并附带字体来源注释。
- **Hold for default / 按住看默认**：按住按钮（或聚焦后按空格 / 回车）临时关闭全部 OpenType 设置进行对比。
- **整页锁定滚动**：桌面端页面本身不滚动，只有右侧控制面板内部滚动；移动端自动回退为单列自然滚动。
- **主题跟随系统**：通过 `prefers-color-scheme` 自动切换亮色 / 暗色，生成的 CSS 卡片也随主题变化。
- **中英文界面**：右上角可切换 `English` / `中文`，全部界面文案、无障碍标签与特性说明同步翻译；首次打开默认 `English`。
- **三种字体来源**：右上角可切换 `Web` / `Local` / `GoogleFont`，默认 `Web`。
- **全站 Geist**：页面所有文本（包括按钮、标签、CSS 代码块）统一使用 Geist，不显式调用任何系统字体。

### 快速开始

无需安装依赖、无需构建：

1. 直接双击打开 [`index.html`](./index.html)（或拖入浏览器）。
2. 在预览区输入想测试的文字。
3. 打开 / 关闭右侧任意特性开关，观察预览与生成的 CSS 变化。
4. 点击「Copy CSS / 复制 CSS」获取当前配置对应的代码。
5. 在右上角切换界面语言与字体来源。

> 请保持 `fonts/` 目录与 `index.html` 同级；`Web` 来源会通过相对路径加载这两个字体文件。

### 字体来源

| 选项 | 说明 | 依赖 |
|---|---|---|
| Web（默认） | 加载本项目 `fonts/` 下的 Geist Sans 正体 / 斜体可变字体（WOFF2） | 无，离线可用 |
| Local | 通过 `@font-face: src: local(...)` 调用本机已安装的 Geist / Geist Italic | 需要系统已安装 Geist |
| GoogleFont | 动态插入 Google Fonts 样式表加载双轴可变字体 `Geist`（含斜体） | 需要网络 |

切换来源后，页面字体会立即切换；生成的 CSS 中 `font-family` 同步为 `"Geist Sans", sans-serif`（Web / Local）或 `"Geist", sans-serif`（GoogleFont）。CSS 顶部注释在英文下为 `Source: …`、中文下为 `来源：…`。

### 特性列表

**Stylistic Sets（官方名称）**

| 标签 | 官方名称 | 作用 |
|---|---|---|
| `ss01` | No tail a | 无尾 `a`（含带重音与西里尔 `а`） |
| `ss02` | Alt a | 另一种 `a` 造型 |
| `ss03` | Alt l | `l` 的替代造型 |
| `ss04` | Alt R | `R` 的替代造型 |
| `ss05` | Alt I | `I` 的替代造型 |
| `ss06` | Alt G | `G` 的替代造型 |
| `ss07` | Alt arrows | `↑ ↗ → ↘ ↓ ↙ ← ↖ ↔ ↕` 替代箭头 |
| `ss08` | Rounded dot | 圆点：`i/j` 的点与 `.` `,` `:` `;` `…` `!` `?` 等 |
| `ss09` | Alt numbers | 数字 `0` 与 `1` 的替代造型 |
| `ss10` | Alternative enclosing shapes | 括号 / 书名号替代外形；`<<` → `«`，`>>` → `»` |
| `ss11` | Contextual brand styles | 独立 `AI` 中的 `I` 变为 Alt I；`v1.0.0` 等版本号中的 `0` 变为替代数字 |

**OpenType 特性**

| 标签 | 含义 |
|---|---|
| `liga` | 标准连字：`ff`、`fi`、`fl`、`tt` 与 `→`、`-->`、`<->` 等（默认开启） |
| `dlig` | 可选连字：`AI`、`UI` 专用连字字形 |
| `case` | 大写敏感形式（Geist Sans 中影响很小） |
| `kern` | GPOS 字偶距调整（默认开启） |
| `tnum` | 等宽数字 |
| `pnum` | 比例数字（把 `tnum` 的等宽数字切回比例宽度） |
| `frac` | 分数：`1/2`、`3/4` |
| `ordn` | 序数：`1o` → `1º`、`2a` → `2ª`、`No.` → `№` |
| `subs` | 下标数字 |
| `sups` | 上标数字 |
| `sinf` | 科学下标数字 |
| `dnom` | 分母数字 |
| `numr` | 分子数字 |

> 语言与定位类自动特性 `locl`、`ccmp`、`mark`、`mkmk`、`aalt` 由浏览器自动处理，页面不提供手动开关。

### 目录结构

```
Geist-Sans-Playground/
├─ index.html                          # 单文件页面（内联 CSS / JS）
├─ README.md                           # 本自述文件
├─ LICENSE.txt                         # SIL OFL 1.1 字体许可（来自 geist@1.10.0）
└─ fonts/
   ├─ geist-sans-variable.woff2        # Geist Sans 正体可变字体 (wght 100–900)
   └─ geist-sans-italic-variable.woff2 # Geist Sans 斜体可变字体 (wght 100–900)
```

### 许可

Geist Sans 字体及相关名称来自 Vercel × basement.studio，采用 **SIL Open Font License 1.1** 许可；完整许可文本见 [`LICENSE.txt`](./LICENSE.txt)。页面代码可自由使用与修改。
