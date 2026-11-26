# banshanyao-image

**banshanyao-image** 是一个从参考图提取 AI 生图提示词的 Codex 技能。上传一张参考图，即可得到中英文正向提示词和英文负向提示词。适合复现商品主图、人物摄影、插画、3D 渲染、海报与平面设计的视觉效果。

## 使用方法

1. 将仓库中的 [`skills/banshanyao-image/`](skills/banshanyao-image/) 整个目录安装到 Codex，保留其中的配置和参考文件。
2. 在 Codex 对话中上传参考图，并用 `$banshanyao-image` 调用技能。
3. 将所需语言的正向提示词复制到生图工具。若工具提供负向提示词输入框，可一并填入英文负向提示词。

### 调用示例

**商品主图**

> $banshanyao-image 分析我上传的商品主图，提取可用于生图的提示词。重点保留商品摆位、光线方向、表面材质和背景层次。

**插画与海报**

> $banshanyao-image 分析我上传的插画海报，保留原图的构图、色彩关系、笔触和标题留白区。

调用时也可以指定目标模型、输出语言、长度或格式。

## 默认输出

| 输出 | 内容 |
| --- | --- |
| 中文正向提示词 | 450–700 字的自然语言描述，优先交代最影响画面相似度的 3–5 项特征，再补充主体位置、视角、光线、色彩、材质和空间层次。 |
| 英文正向提示词 | 与中文版含义一致，可直接复制到生图工具。 |
| 英文负向提示词 | 10–15 个按参考图选取的英文词或短语，用英文逗号分隔，帮助排除媒介错配、结构变形、光照偏差、水印和乱码等问题。 |

技能依据画面中可见的效果描述风格。遇到难以确认的镜头参数时，会用广角感、空间压缩或浅景深等可观察特征来表达。品牌标识和文字默认用形状、颜色或留白描述，适合需要保留原图排版和视觉语言的场景。

## 技能文件

- [SKILL.md](skills/banshanyao-image/SKILL.md) · 技能入口、分析流程和输出规范
- [agents/openai.yaml](skills/banshanyao-image/agents/openai.yaml) · Codex 显示名称和默认调用提示
- [references/](skills/banshanyao-image/references/) · 通用视觉分析框架、分类指南和插画风格指南

## 来源与许可证

本技能源自 [wuyoscar/GPT-Image2-Skill 的 get-prompt-from-image](https://github.com/wuyoscar/GPT-Image2-Skill/tree/main/skills/get-prompt-from-image)，沿用 [MIT 许可证](LICENSE)。
