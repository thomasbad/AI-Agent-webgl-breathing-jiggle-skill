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

## How AI agents use this skill

1. Copy `SKILL.md` (and optionally `skill.yaml`) into your agent's skills directory, or paste `SKILL.md` into the agent's context / system instructions.
2. Ask the agent to add breathing / bust physics to a still character image in a web app. The skill tells it exactly what to build, which parameters to start from, and which approaches to avoid.
3. Require a standalone test page and a real-phone check before integrating into a production app.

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

### AI agent 點用

1. 將 `SKILL.md`（可連 `skill.yaml`）放入 agent 嘅 skills 目錄，或者貼入 agent 上下文／系統指示。
2. 叫 agent 為靜態角色圖加呼吸／乳搖；skill 會話佢知點整、起始參數同要避開嘅做法。
3. 整合入正式 app 前，先做獨立測試頁並喺真手機驗證。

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
