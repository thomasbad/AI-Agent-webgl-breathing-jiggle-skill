# WebGL Breathing & Bust Physics Skill

[繁體中文](#繁體中文) | [简体中文](#简体中文) | [English](#english)

---

<a id="繁體中文"></a>

## 繁體中文

[繁體中文](#繁體中文) | [简体中文](#简体中文) | [English](#english)

> 我知道這是個很蠢的 Skill，但我發現應該會有人用到。

這是一個供 AI Agent 使用的 Skill：為網頁應用中的**靜態女性角色插畫**加入自然的**呼吸起伏**與彈簧驅動的**乳搖**效果。技術核心是單一紋理的 WebGL UV 變形配合權重遮罩，因此**不會出現殘影或雙重邊緣、背景不會移動、四肢也不會移位**。此方法已在 iPhone Safari PWA 上實測，文件包含參數、互動規則、iOS 注意事項，以及不應重試的失敗路線清單。

### 範例

以下 GIF 為離線模擬同一變形效果（呼吸加上 0.25 秒時的點擊衝量，3 秒循環）。在正式應用中，動作由點擊、情緒變化與閒置姿勢輪換即時驅動。

| 主姿勢 | 前傾姿勢 | 撥髮姿勢 |
|---|---|---|
| ![沙夜主姿勢呼吸與乳搖](examples/saya-master.gif) | ![沙夜前傾姿勢呼吸與乳搖](examples/saya-lean.gif) | ![沙夜撥髮姿勢呼吸與乳搖](examples/saya-hair.gif) |

*範例角色「沙夜」為本項目原創的虛構成年角色。*

### 安裝：直接把連結交給你的 AI Agent

無需手動安裝。複製以下提示詞，貼給你的 AI Agent（Muse、ChatGPT、Claude、Cursor，或任何能夠瀏覽、下載程式庫並修改檔案的 Agent），它便會自行取得程式庫、安裝 Skill，並確認完成。

```text
請為自己安裝這個 Skill：https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill

1. 下載該程式庫，完整閱讀 README.md 與 SKILL.md。
2. 將其安裝為可重用的 Skill：把 SKILL.md（以及 skill.yaml，如有）放入你的 Skills 目錄（Muse 使用 ~/workspace/custom-skills/webgl_breathing_jiggle/），資料夾名稱保持 webgl_breathing_jiggle。若沒有 Skills 目錄，則把 SKILL.md 放在項目或上下文中，遇到下列觸發話題時載入。
3. 不要更改已驗證的參數，也不要重試 SKILL.md 中列明的失敗路線。
4. 驗證安裝：告訴我安裝位置、以三行總結核心方法，並列出你會回應的觸發語句。
5. 日後當我要求加入呼吸、乳搖，或令靜態角色圖片呈現生命感時，請套用這個 Skill：先製作獨立測試頁，待我在手機上確認後，才整合至主應用。
```

#### 手動安裝（Agent 無法瀏覽時）

```bash
git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git
mkdir -p ~/workspace/custom-skills/webgl_breathing_jiggle
cp AI-Agent-webgl-breathing-jiggle-skill/SKILL.md AI-Agent-webgl-breathing-jiggle-skill/skill.yaml ~/workspace/custom-skills/webgl_breathing_jiggle/
```

沒有 Skills 系統的通用 Agent：將 `SKILL.md` 全文貼入系統指示或項目規則，或在對話開始前附上。

#### 觸發語句

當用戶說出以下內容時，Agent 應套用此 Skill：「加入呼吸與乳搖」、「令靜態圖片呈現生命感」、「乳搖」、「呼吸起伏」、「偽 Live2D」、「WebGL 角色動畫」。

#### 驗證安裝成功

1. Agent 回報安裝路徑，並以三行總結核心方法（單一 WebGL 紋理、RG/B 權重遮罩、雙彈簧）。
2. 要求它以一張角色圖片製作獨立測試頁，並在手機上檢查：衣物邊緣為單線且無殘影、手臂與頭髮及背景保持靜止、點擊觸發乳搖、呼吸不會放大背景。
3. 測試頁在手機上合格後，才整合至主應用。

### 核心方法

只渲染**一張**圖片作為 WebGL1 紋理，在片段著色器中扭曲 UV 座標。權重遮罩分為三個通道：**R = 左胸、G = 右胸、B = 上身呼吸**；手臂、髮邊、翅膀、尾巴與背景的權重為零。硬邊（例如蕾絲邊）的權重保持均勻，邊緣隨胸部一同移動，不會變成雙線。左右胸各有獨立彈簧（剛度 36、阻尼 3.6、點擊衝量 48、呼吸驅動約 6.8px、120Hz 固定步長積分）；呼吸在著色器內完成，圖片中原有的背景不會跟隨縮放。

### 失敗路線（請勿原封不動重試）

- CSS 遮罩覆蓋層疊加於底圖 → 蕾絲邊出現殘影雙線。
- Canvas 2D 橫向條帶變形 → 在 iPhone 上畫面損壞、出現子像素接縫。
- SVG 位移濾鏡 → 輪廓分裂、出現色帶、Safari GPU 支援不穩定。
- 修補底圖加胸部切層 → 切層包覆手臂，導致手臂一同移位。
- 由單張插畫自動生成真 Live2D → 技術上可行，但陪伴感欠佳，且一個模型只能對應一套服裝與一個姿勢。
- 去背切層（isnet／u2net／BEN2 等）→ 翅膀與尾巴被裁走、出現白暈，手機上鋸齒嚴重。

完整細節、參數與品質檢查清單：**[SKILL.md](SKILL.md)**

### 授權

MIT，詳見 [LICENSE](LICENSE)。範例 GIF 作為技術說明文件提供。

---

<a id="简体中文"></a>

## 简体中文

[繁體中文](#繁體中文) | [简体中文](#简体中文) | [English](#english)

> 我知道这是个很蠢的 Skill，但我发现应该会有人用到。

这是一个供 AI Agent 使用的 Skill：为网页应用中的**静态女性角色插画**加入自然的**呼吸起伏**与弹簧驱动的**乳摇**效果。技术核心是单一纹理的 WebGL UV 变形配合权重遮罩，因此**不会出现残影或双重边缘、背景不会移动、四肢也不会移位**。此方法已在 iPhone Safari PWA 上实测，文件包含参数、互动规则、iOS 注意事项，以及不应重试的失败路线清单。

### 示例

以下 GIF 为离线模拟同一变形效果（呼吸加上 0.25 秒时的点击冲量，3 秒循环）。在正式应用中，动作由点击、情绪变化与闲置姿势轮换即时驱动。

| 主姿势 | 前倾姿势 | 拨发姿势 |
|---|---|---|
| ![沙夜主姿势呼吸与乳摇](examples/saya-master.gif) | ![沙夜前倾姿势呼吸与乳摇](examples/saya-lean.gif) | ![沙夜拨发姿势呼吸与乳摇](examples/saya-hair.gif) |

*示例角色“沙夜”为本项目原创的虚构成年角色。*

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

当用户说出以下内容时，Agent 应套用此 Skill：“加入呼吸与乳摇”、“让静态图片呈现生命感”、“乳摇”、“呼吸起伏”、“伪 Live2D”、“WebGL 角色动画”。

#### 验证安装成功

1. Agent 回报安装路径，并以三行总结核心方法（单一 WebGL 纹理、RG/B 权重遮罩、双弹簧）。
2. 要求它以一张角色图片制作独立测试页，并在手机上检查：衣物边缘为单线且无残影、手臂与头发及背景保持静止、点击触发乳摇、呼吸不会放大背景。
3. 测试页在手机上合格后，才整合至主应用。

### 核心方法

只渲染**一张**图片作为 WebGL1 纹理，在片段着色器中扭曲 UV 坐标。权重遮罩分为三个通道：**R = 左胸、G = 右胸、B = 上身呼吸**；手臂、发边、翅膀、尾巴与背景的权重为零。硬边（例如蕾丝边）的权重保持均匀，边缘随胸部一同移动，不会变成双线。左右胸各有独立弹簧（刚度 36、阻尼 3.6、点击冲量 48、呼吸驱动约 6.8px、120Hz 固定步长积分）；呼吸在着色器内完成，图片中原有的背景不会跟随缩放。

### 失败路线（请勿原封不动重试）

- CSS 遮罩覆盖层叠加于底图 → 蕾丝边出现残影双线。
- Canvas 2D 横向条带变形 → 在 iPhone 上画面损坏、出现子像素接缝。
- SVG 位移滤镜 → 轮廓分裂、出现色带、Safari GPU 支持不稳定。
- 修补底图加胸部切层 → 切层包覆手臂，导致手臂一同移位。
- 由单张插画自动生成真 Live2D → 技术上可行，但陪伴感欠佳，且一个模型只能对应一套服装与一个姿势。
- 去背切层（isnet／u2net／BEN2 等）→ 翅膀与尾巴被裁走、出现白晕，手机上锯齿严重。

完整细节、参数与质量检查清单：**[SKILL.md](SKILL.md)**

### 授权

MIT，详见 [LICENSE](LICENSE)。示例 GIF 作为技术说明文件提供。

---

<a id="english"></a>

## English

[繁體中文](#繁體中文) | [简体中文](#简体中文) | [English](#english)

> I know this is a silly skill, but I realised somebody probably has a use for it.

An AI-agent skill for animating a **static female character illustration** in a web app with natural **breathing** and spring-driven **bust jiggle** — using a single-texture WebGL UV warp with weight masks, so there is **no ghosting or double edges, no background movement, and no limb displacement**. Proven on iPhone Safari PWA; includes parameters, interaction rules, iOS pitfalls, and a list of failed routes you should not retry.

### Examples

Offline GIF renders simulating the same warp (breathing plus a tap impulse at 0.25 s, 3 s loop). In a live app the motion is driven in real time by taps, emotion changes and idle pose rotation.

| Master pose | Lean pose | Hair pose |
|---|---|---|
| ![Saya master pose breathing and jiggle](examples/saya-master.gif) | ![Saya lean pose breathing and jiggle](examples/saya-lean.gif) | ![Saya hair pose breathing and jiggle](examples/saya-hair.gif) |

*Example character "Saya" is an original fictional adult character created for this project.*

### Install: just give this link to your AI agent

You do not need to install anything by hand. Copy the prompt below and paste it to your AI agent (Muse, ChatGPT, Claude, Cursor, or any agent that can browse, clone a repo and edit files). It will fetch this repo, install the skill, and confirm it is ready.

```text
Install this skill for yourself: https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill

1. Clone or download the repo and read README.md and SKILL.md in full.
2. Install it as a reusable skill: copy SKILL.md (and skill.yaml if present) into your skills directory (for Muse: ~/workspace/custom-skills/webgl_breathing_jiggle/), keeping the folder name webgl_breathing_jiggle. If you have no skills directory, keep SKILL.md in your project/context and load it whenever the trigger topics below come up.
3. Do not change the proven parameters or retry the failed routes listed in SKILL.md.
4. Verify the installation: tell me where you installed it, summarise the core method in 3 lines, and list the trigger phrases you will respond to.
5. From now on, when I ask for breathing, bust jiggle, or making a static character image feel alive in a web app, apply this skill: build a standalone test page first, get my phone verdict, then integrate.
```

#### Manual install (if your agent cannot browse)

```bash
git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git
mkdir -p ~/workspace/custom-skills/webgl_breathing_jiggle
cp AI-Agent-webgl-breathing-jiggle-skill/SKILL.md AI-Agent-webgl-breathing-jiggle-skill/skill.yaml ~/workspace/custom-skills/webgl_breathing_jiggle/
```

Generic agents without a skills system: paste the full contents of `SKILL.md` into the agent's system instructions or project rules, or attach it to the conversation before asking for the effect.

#### Trigger phrases

Your agent should apply this skill when you say things like: "add breathing and bust jiggle to this image", "make this static character feel alive", "pseudo-Live2D", "WebGL character animation".

#### Verify it worked

1. Agent reports the install path and a 3-line summary of the core method (single WebGL texture, RG/B weight mask, dual springs).
2. Ask it to build a standalone test page with one character image; check on your phone: clothing edges single with no ghosting, arms, hair and background still, tap triggers jiggle, breathing does not scale the background.
3. Only after the test page passes on your phone should it integrate into your main app.

### Core method

Render **one** image as a single WebGL1 texture and warp UV coordinates in the fragment shader. A weight-mask texture drives displacement: **R = left bust, G = right bust, B = upper-body breathing**. Arms, hair edges, wings, tail and background stay at weight zero. Weight is kept nearly uniform across hard clothing edges (for example lace trim) so the edge travels with the chest instead of doubling. Two independent springs (stiffness 36, damping 3.6, tap impulse 48, breathing drive approximately 6.8 px, 120 Hz fixed-step integration) give the bounce; breathing lives in the shader so a baked-in background never scales.

### Failed routes (do not retry unchanged)

- CSS masked overlay copy over the base image → lace-edge ghosting double lines.
- Canvas 2D horizontal strip warp → broke on iPhone, subpixel seams.
- SVG displacement filters → split outlines, banding, unstable Safari GPU support.
- Inpainted base plus bust cutout → captured and displaced the arm.
- True Live2D auto-rigging from one illustration → worked technically, poor presence, one outfit and pose per model.
- Background-removal cutouts (isnet / u2net / BEN2 …) → wings and tail cut off, white halo, severe pixel dog-teeth on phone.

Full details, parameters and QA checklist: **[SKILL.md](SKILL.md)**

### License

MIT — see [LICENSE](LICENSE). Example GIFs are provided as documentation of the technique.
