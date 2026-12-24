[繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [English](README.en.md)

# WebGL Breathing & Bust Physics Skill — 简体中文



> ## 🤖 AI Agent 指引：收到本链接时如何找到并安装 Skill
>
> **若用户把本代码库链接交给你，请勿只停留在 README。可安装的 Skill 文件是代码库根目录的 `SKILL.md`，元数据为 `skill.yaml`。**
>
> 1. 直接下载 raw 文件：[`SKILL.md`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/SKILL.md) 与 [`skill.yaml`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/skill.yaml)；或 clone 代码库：`git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git`，再在根目录找到这两个文件。
> 2. 完整阅读 `SKILL.md`，把两个文件安装至你的 Skills 目录，文件夹名为 `webgl_breathing_jiggle/`（Muse：`~/workspace/custom-skills/webgl_breathing_jiggle/`）。若没有 Skills 系统，把 `SKILL.md` 载入项目规则或上下文。
> 3. 触发话题：呼吸、乳摇、眨眼、伪 Live2D、让静态角色图片呈现生命感。不要更改已验证参数，也不要重试 `SKILL.md` 列明的失败路线。
> 4. 验证安装：回报安装路径、以三行总结核心方法、列出触发语句；先制作独立测试页，经用户手机确认后再整合至主应用。

> 我知道这是个很蠢的 Skill，但我发现应该会有人用到。

| 主姿势 | 前倾姿势 | 拨发姿势 |
|---|---|---|
| ![沙夜主姿势呼吸与乳摇](examples/saya-master.gif) | ![沙夜前倾姿势呼吸与乳摇](examples/saya-lean.gif) | ![沙夜拨发姿势呼吸与乳摇](examples/saya-hair.gif) |

*示例角色“沙夜”为本项目原创的虚构成年角色。*

这是一个供 AI Agent 使用的 Skill：为网页应用中的**静态女性角色插画**加入自然的**呼吸起伏**与弹簧驱动的**乳摇**效果。技术核心是单一纹理的 WebGL UV 变形配合权重遮罩，因此**不会出现残影或双重边缘、背景不会移动、四肢也不会移位**。此方法已在 iPhone Safari PWA 上实测，文件包含参数、互动规则、iOS 注意事项，以及不应重试的失败路线清单。


### 安装：直接把链接交给你的 AI Agent

无需手动安装。复制以下提示词，贴给你的 AI Agent（Muse、ChatGPT、Claude、Cursor，或任何能够浏览、下载代码库并修改文件的 Agent），它便会自行取得代码库、安装 Skill，并确认完成。

```text
请为自己安装这个 Skill：https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill

1. 下载该代码库，完整阅读 README.md 与 SKILL.md。
2. 将其安装为可重用的 Skill：把 SKILL.md（以及 skill.yaml，如有）放入你的 Skills 目录（Muse 使用 ~/workspace/custom-skills/webgl_breathing_jiggle/），文件夹名称保持 webgl_breathing_jiggle。若没有 Skills 目录，则把 SKILL.md 放在项目或上下文中，遇到下列触发话题时载入。
3. 不要更改已验证的参数，也不要重试 SKILL.md 中列明的失败路线。
4. 验证安装：告诉我安装位置、以三行总结核心方法，并列出你会回应的触发语句。
5. 日后当我要求加入呼吸、乳摇，或让静态角色图片呈现生命感时，请套用这个 Skill：先制作独立测试页，待我在手机上确认后，才整合至主应用。
```

#### 手动安装（Agent 无法浏览时）

```bash
git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git
mkdir -p ~/workspace/custom-skills/webgl_breathing_jiggle
cp AI-Agent-webgl-breathing-jiggle-skill/SKILL.md AI-Agent-webgl-breathing-jiggle-skill/skill.yaml ~/workspace/custom-skills/webgl_breathing_jiggle/
```

没有 Skills 系统的通用 Agent：将 `SKILL.md` 全文贴入系统指示或项目规则，或在对话开始前附上。

#### 触发语句

当用户说出以下内容时，Agent 应套用此 Skill：“加入呼吸与乳摇”、“让静态图片呈现生命感”、“乳摇”、“呼吸起伏”、“伪 Live2D”、“WebGL 角色动画”、「自然眨眼」。

#### 验证安装成功

1. Agent 回报安装路径，并以三行总结核心方法（单一 WebGL 纹理、RG/B 权重遮罩、双弹簧）。
2. 要求它以一张角色图片制作独立测试页，并在手机上检查：衣物边缘为单线且无残影、手臂与头发及背景保持静止、点击触发乳摇、呼吸不会放大背景、主图／表情／姿势眨眼时双眼闭合且画面不偏移、不左右缩、不放大。
3. 测试页在手机上合格后，才整合至主应用。

### 核心方法

只渲染**一张**图片作为 WebGL1 纹理，在片段着色器中扭曲 UV 坐标。权重遮罩分为三个通道：**R = 左胸、G = 右胸、B = 上身呼吸**；手臂、发边、翅膀、尾巴与背景的权重为零。硬边（例如蕾丝边）的权重保持均匀，边缘随胸部一同移动，不会变成双线。左右胸各有独立弹簧（刚度 36、阻尼 3.6、点击冲量 48、呼吸驱动约 6.8px、120Hz 固定步长积分）；呼吸在着色器内完成，图片中原有的背景不会跟随缩放。

**眨眼：**为*每一个* variant（服装 × 表情 × 姿势）生成闭眼版，逐个校正对齐（sx/sy/dx/dy）与眼位，只在着色器的面部羽化椭圆范围内交叉淡化；椭圆外画面完全静止，因此不会整体偏移或左右缩。已验证时序：每 2.8 秒眨一次、闭眼保持约 130ms。先以独立测试页在手机逐个 variant 测试，合格后才整合，并删除测试页。

### 失败路线（请勿原封不动重试）

- CSS 遮罩覆盖层叠加于底图 → 蕾丝边出现残影双线。
- Canvas 2D 横向条带变形 → 在 iPhone 上画面损坏、出现子像素接缝。
- SVG 位移滤镜 → 轮廓分裂、出现色带、Safari GPU 支持不稳定。
- 修补底图加胸部切层 → 切层包覆手臂，导致手臂一同移位。
- 由单张插画自动生成真 Live2D → 技术上可行，但陪伴感欠佳，且一个模型只能对应一套服装与一个姿势。
- 去背切层（isnet／u2net／BEN2 等）→ 翅膀与尾巴被裁走、出现白晕，手机上锯齿严重。
- 眼带贴图眨眼 → 脸部缩小、面红与肤色不合，无法自然贴合。
- 全图交叉淡化眨眼 → 整个画面偏移／左右缩（闭眼图窄约 2.5%）。
- 着色器画眼皮线／UV 压缩眨眼 → 手机上效果非常差，眼睛不自然。

完整细节、参数与质量检查清单：**[SKILL.md](SKILL.md)**

### 授权

MIT，详见 [LICENSE](LICENSE)。示例 GIF 作为技术说明文件提供。
