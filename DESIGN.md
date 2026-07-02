# DESIGN.md — 生猪屠宰检疫员刷题系统

## Register
Product (tool/app UI). Design serves the task: studying and taking exams. Familiarity is a feature.

## Color tokens
| Token | Value | Usage |
|---|---|---|
| `--brand` | #7a1f1f | Primary accent, header, primary buttons |
| `--brand-hover` | #631818 | Hover state for brand |
| `--success` | #1b7a3e | Correct answers, pass score |
| `--error` | #9b2222 | Wrong answers, fail score, warnings |
| `--ink-900` | #1a1612 | Primary text |
| `--ink-700` | #3d362e | Secondary text |
| `--ink-500` | #6b6359 | Tertiary / meta text |
| `--ink-400` | #8a8278 | Labels, placeholders |
| `--surface` | #faf8f5 | Page background |
| `--surface-raised` | #ffffff | Cards, raised surfaces |
| `--surface-sunken` | #f0ede8 | Explanation blocks |
| `--tag-law-bg/fg` | #f3e3e3 / #7a1f1f | 法律法规 module tag |
| `--tag-rule-bg/fg` | #f5ece0 / #8a5a1a | 检疫规程 module tag |
| `--tag-disease-bg/fg` | #e3eee5 / #1b5e35 | 疫病知识 module tag |
| `--tag-skill-bg/fg` | #e3e8f0 / #1a3a6b | 操作技能 module tag |
| `--border` | #e0dad2 | Default borders |
| `--border-strong` | #c9c0b3 | Strong borders |

## Typography
| Role | Font | Notes |
|---|---|---|
| Headings (h1-h3) | Georgia, "Songti SC", "SimSun", serif | Display pairing for hierarchy |
| Body / UI / Labels | -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Microsoft YaHei", sans-serif | Single sans family for all UI |

## Radius scale
| Token | Value | Usage |
|---|---|---|
| `--r-sm` | 4px | Tags, buttons, filter pills, progress bar |
| `--r-md` | 8px | Options, explanation blocks, tip/warn boxes, stat badges |
| `--r-lg` | 12px | Cards, nav bars, guide sections, exam result |

## Shadow
| Token | Value |
|---|---|
| `--shadow` | 0 1px 3px rgba(26,22,18,.08) |
| `--shadow-lg` | 0 4px 16px rgba(26,22,18,.1) |

## Layout
- Max content width: 820px, centered
- Responsive: single column < 600px
