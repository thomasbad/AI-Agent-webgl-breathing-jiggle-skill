# WebGL Breathing & Bust Physics Skill

> 我知道這是個很蠢的Skill，但我發現應該會有人用到
>
> I know this is a silly skill, but I realised somebody probably has a use for it.

**English** | [繁體中文](#繁體中文)

An AI-agent skill for animating a **static female character illustration** in a web app with natural **breathing** and spring-driven **bust jiggle** — using a single-texture WebGL UV warp with weight masks, so there is **no ghosting / double edges, no background movement, and no limb displacement**. Proven on iPhone Safari PWA; includes the parameters, interaction rules, iOS pitfalls, and a list of failed routes you should not retry.

## Examples

Offline GIF renders simulating the same warp (breathing + a tap impulse at 0.25 s, 3 s loop). In a live app the motion is driven in real time by taps, emotion changes and idle pose rotation.

| Master pose | Lean pose | Hair pose |
|---|---|---|
| ![Saya master pose breathing and jiggle](examples/saya-master.gif) | ![Saya lean pose breathing and jiggle](examples/saya-lean.gif) | ![Saya hair pose breathing and jiggle](examples/saya-hair.gif) |

*Example character "Saya" is an original fictional adult character created for this project.*

## Install: just give this link to your AI agent

You do not need to install anything by hand. Copy the prompt below and paste it to your AI agent (Muse, ChatGPT, Claude, Cursor, or any agent that can browse / clone a repo and edit files). It will fetch this repo, install the skill, and confirm it is ready.

```text
Install this skill for yourself: https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill

1. Clone or download the repo and read README.md and SKILL.md in full.
2. Install it as a reusable skill: copy SKILL.md (and skill.yaml if present) into your skills directory (for Muse: ~/workspace/custom-skills/webgl_breathing_jiggle/), keeping the folder name webgl_breathing_jiggle. If you have no skills directory, keep SKILL.md in your project/context and load it whenever the trigger topics below come up.
3. Do not change the proven parameters or retry the failed routes listed in SKILL.md.
4. Verify the installation: tell me where you installed it, summarise the core method in 3 lines, and list the trigger phrases you will respond to.
5. From now on, when I ask for breathing / bust jiggle / making a static character image feel alive in a web app, apply this skill: build a standalone test page first, get my phone verdict, then integrate.
```

### Manual install (if your agent cannot browse)

```bash
git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git
mkdir -p ~/workspace/custom-skills/webgl_breathing_jiggle
cp AI-Agent-webgl-breathing-jiggle-skill/SKILL.md AI-Agent-webgl-breathing-jiggle-skill/skill.yaml ~/workspace/custom-skills/webgl_breathing_jiggle/
```

Generic agents without a skills system: paste the full contents of `SKILL.md` into the agent's system instructions / project rules, or attach it to the conversation before asking for the effect.

### Trigger phrases

Your agent should apply this skill when you say things like: "add breathing and bust jiggle to this image", "make this static character feel alive", "乳搖", "呼吸起伏", "令張圖識郁", "pseudo-Live2D", "WebGL character animation".

### Verify it worked

1. Agent reports the install path and a 3-line summary of the core method (single WebGL texture, RG/B weight mask, dual springs).
2. Ask it to build a standalone test page with one character image; check on your phone: lace/clothing edges single with no ghosting, arms/hair/background still, tap triggers jiggle, breathing does not scale the background.
3. Only after the test page passes on your phone should it integrate into your main app.

## Core method in one paragraph

Render **one** image as a single WebGL1 texture on a full-screen quad and warp UV coordinates in the fragment shader. A weight-mask texture drives displacement: **R = left bust, G = right bust, B = upper-body breathing**. Arms, hair edges, wings, tail and background stay at weight zero. Weight is kept nearly uniform across hard clothing edges (e.g. lace trim) so the edge travels with the chest instead of doubling. Two independent springs (stiffness 36, damping 3.6, tap impulse 48, breathing drive ≈6.8 px, 120 Hz fixed-step integration) give the bounce; breathing lives in the shader so a baked-in background never scales.

## Failed routes (do not retry unchanged)

- CSS masked overlay copy over the base image → lace-edge ghosting double lines.
- Canvas 2D horizontal strip warp → broke on iPhone, subpixel seams.
- SVG displacement filters → split outlines, banding, unstable Safari GPU support.
- Inpainted base + bust cutout → captured and displaced the arm.
- True Live2D auto-rigging from one illustration → worked technically, poor presence, one outfit/pose per model.
- Background-removal cutouts (isnet / u2net / BEN2 …) → wings/tail cut off, white halo, severe pixel dog-teeth on phone.

Full details, parameters and QA checklist: **[SKILL.md](SKILL.md)**

## License

MIT — see [LICENSE](LICENSE). Example GIFs are provided as documentation of the technique.

---

## 繁體中文

一個俾 AI agent 用嘅 skill：將**靜態女性角色插畫**喺 web app 入面加上自然**呼吸**同彈簧驅動**乳搖**效果。用單紋理 WebGL UV 變形加權重遮罩，做到**冇殘影／雙線、背景唔郁、手臂唔移位**。已喺 iPhone Safari PWA 實測，包含參數、互動規則、iOS 坑點，同埋唔好重試嘅失敗路線清單。

### 範例

上面三張 GIF 係離線模擬同一變形（呼吸＋0.25 秒襟擊衝量，3 秒循環）：主姿勢、lean 姿勢、hair 姿勢。正式 app 入面動作由襟擊、情緒變化同閒置姿勢輪換即時驅動。範例角色「沙夜」係本項目原創嘅虛構成年角色。

### 安裝：直接俾呢條 link 你嘅 AI Agent

唔使自己手動安裝。複製下面段 prompt，貼俾你嘅 AI agent（Muse、ChatGPT、Claude、Cursor，或任何識瀏覽／clone repo 同改檔案嘅 agent），佢會自己攞 repo、安裝 skill，再確認完成。

```text
幫自己安裝呢個 skill：https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill

1. Clone 或下載 repo，完整讀 README.md 同 SKILL.md。
2. 安裝成可重用 skill：將 SKILL.md（同 skill.yaml，如有）放入你嘅 skills 目錄（Muse 用 ~/workspace/custom-skills/webgl_breathing_jiggle/），資料夾名保持 webgl_breathing_jiggle。冇 skills 目錄就將 SKILL.md 放喺項目／上下文，遇到下面觸發話題就載入。
3. 唔好改已驗證參數，唔好重試 SKILL.md 列明嘅失敗路線。
4. 驗證安裝：話我知裝咗去邊、用 3 行總結核心方法、列出你會回應嘅觸發語句。
5. 之後我叫你加呼吸／乳搖／令靜態角色圖有生命感，你就套用呢個 skill：先做獨立測試頁、等我手機確認、先整合入主 app。
```

#### 手動安裝（agent 唔識瀏覽時）

```bash
git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git
mkdir -p ~/workspace/custom-skills/webgl_breathing_jiggle
cp AI-Agent-webgl-breathing-jiggle-skill/SKILL.md AI-Agent-webgl-breathing-jiggle-skill/skill.yaml ~/workspace/custom-skills/webgl_breathing_jiggle/
```

冇 skills 系統嘅通用 agent：將 `SKILL.md` 全文貼入系統指示／項目規則，或者喺對話開始前附上。

#### 觸發語句

講呢啲說話時 agent 應該套用： 「加呼吸同乳搖」、「令張靜態圖有生命感」、「乳搖」、「呼吸起伏」、「令張圖識郁」、「偽 Live2D」、「WebGL 角色動畫」。

#### 驗證安裝成功

1. Agent 回報安裝路徑，同 3 行核心方法總結（單 WebGL 紋理、RG/B 權重遮罩、雙彈簧）。
2. 叫佢用一張角色圖做獨立測試頁，喺手機檢查：衫邊單線冇殘影、手臂頭髮背景唔郁、襟落去有乳搖、呼吸唔會放大背景。
3. 測試頁喺手機合格，先好整合入主 app。

### 核心方法

只渲染**一張**圖做 WebGL1 紋理，喺 fragment shader 扭曲 UV。權重遮罩三通道：**R＝左胸、G＝右胸、B＝上身呼吸**；手臂、髮邊、翼、尾、背景權重零。硬邊（例如蕾絲邊）權重保持均勻，邊跟胸一齊郁唔會變雙線。左右獨立彈簧（剛度 36、阻尼 3.6、襟擊衝量 48、呼吸驅動約 6.8px、120Hz 固定步長積分）；呼吸喺 shader 入面做，烘焙背景唔會跟住縮放。

### 失敗路線（唔好原封不動重試）

- CSS 遮罩覆蓋層疊底圖 → 蕾絲邊殘影雙線。
- Canvas 2D 橫條帶變形 → iPhone 爛圖、子像素接縫。
- SVG displacement → 輪廓分裂、色帶、Safari GPU 唔穩定。
- 修補底圖＋胸部切層 → 切層包住手臂一齊移位。
- 單圖真 Live2D 自動綁定 → 技術上行得通，但陪伴感差、一個模型一套衫一個姿勢。
- 去背切層（isnet／u2net／BEN2 等）→ 翼尾被裁、白暈、手機嚴重狗牙。

完整細節、參數同 QA 清單：**[SKILL.md](SKILL.md)**

### 授權

MIT，見 [LICENSE](LICENSE)。範例 GIF 作為技術說明文件提供。
