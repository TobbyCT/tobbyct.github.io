# 大模型主题视频视觉动效系统 · Design Index

为科技 / AI / 商业分析博主打造的 **四套大模型专属视频视觉动效系统设计文档**。
每一套系统都围绕一个大模型的"产品气质"展开，覆盖八大核心组件：

1. 信息标注（Annotation）
2. 强调引导（Emphasis & Pointer）
3. 字幕文字（Subtitle / Caption）
4. 概念解释（Concept Explanation）
5. 数据图表（Data Charts）
6. 思维导图（Mind Map）
7. 知识流程（Knowledge Flow / Pipeline）
8. 结构转场（Structural Transition）

---

## 设计文档清单

| # | 系统名称 | 风格关键词 | 设计文档 |
| --- | --- | --- | --- |
| 01 | **ChatGPT｜实验室系统启动** | 冷调金属 · 机械数据流 · 浅蓝光源 · 控制台启动 | [01-chatgpt-lab/design.md](./01-chatgpt-lab/design.md) |
| 02 | **Gemini｜多模态信息宇宙** | 星云粒子 · 深空 · 流光银青 · 星际穿梭 | [02-gemini-universe/design.md](./02-gemini-universe/design.md) |
| 03 | **Claude｜安静理性长文本工作台** | 哑光纸质 · 灰棕极简 · 沉静商务 · 沉浸阅读 | [03-claude-workbench/design.md](./03-claude-workbench/design.md) |
| 04 | **豆包｜中文生活化 AI 助手生态** | 暖调国风 · 浅青柔白 · 治愈氛围 · 生活化交互 | [04-doubao-lifestyle/design.md](./04-doubao-lifestyle/design.md) |

---

## 四套系统的差异速查表

| 维度 | ChatGPT 实验室 | Gemini 宇宙 | Claude 工作台 | 豆包生活化 |
| --- | --- | --- | --- | --- |
| 主背景 | `#0B1220` 深钢蓝 | `#070A18` 深空黑 | `#F5F1EA` 米色纸 | `#FBF7F0` 柔暖白 |
| 主强调 | `#3FC8FF` Lab Cyan | 青→紫→粉渐变 | `#C97B4E` 陶土橙 | `#73C7B8` 浅青 |
| 字体气质 | 等宽 Mono + 黑体 | 几何无衬线 + 宋体 | 衬线 + 思源宋体 | 圆润黑体 + 手写体 |
| 形状语言 | 直角 + L 形 HUD | 球体 + 曲线 + 粒子 | 长方形 + 留白 | 圆角 + 气泡 + 贴纸 |
| 动效曲线 | 机械精准 ease-out | 缓慢漂浮 ease-in-out | 极慢 cubic 缓和 | 轻弹性 spring |
| 入场关键词 | Boot / Lock | Drift / Converge | Fade / Draw | Pop / Bounce |
| 声音线索 | Click / Beep / Hum | Drone / Chime / Whoosh | 翻纸 / 笔尖 / 钟 | 啵 / 啾 / 风铃 |
| 适合题材 | 技术架构、模型解读 | 多模态、宏观叙事 | 长文综述、人文向 | 应用评测、大众科普 |

---

## 使用建议

- **同一博主可以混用 2–3 套**：例如硬核解读用 ChatGPT 风，宏观叙事用 Gemini 风，访谈/长文用 Claude 风，日常应用评测用豆包风。
- **同一期视频内不要混用风格**：开场、转场、字幕、图表必须统一在同一套系统下。
- **每套系统都有独立的色板、字体、声音、动效曲线**，建议在 AE / Pr 中各自存为模板包（mogrt）便于复用。

---

## 目录结构

```
designs/
├── README.md                       # 本文件
├── 01-chatgpt-lab/
│   └── design.md                   # ChatGPT 实验室系统启动风
├── 02-gemini-universe/
│   └── design.md                   # Gemini 多模态信息宇宙风
├── 03-claude-workbench/
│   └── design.md                   # Claude 安静理性长文本工作台风
└── 04-doubao-lifestyle/
    └── design.md                   # 豆包 中文生活化 AI 助手生态风
```
