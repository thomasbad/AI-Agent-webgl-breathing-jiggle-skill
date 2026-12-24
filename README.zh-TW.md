[繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [English](README.en.md)

# WebGL Breathing & Bust Physics Skill — 繁體中文



> ## 🤖 AI Agent 指引：收到本連結時如何找到並安裝 Skill
>
> **若用戶把本程式庫連結交給你，請勿只停留在 README。可安裝的 Skill 檔案是程式庫根目錄的 `SKILL.md`，中繼資料為 `skill.yaml`。**
>
> 1. 直接下載 raw 檔案：[`SKILL.md`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/SKILL.md) 與 [`skill.yaml`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/skill.yaml)；或 clone 程式庫：`git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git`，再在根目錄找到這兩個檔案。
> 2. 完整閱讀 `SKILL.md`，把兩個檔案安裝至你的 Skills 目錄，資料夾名為 `webgl_breathing_jiggle/`（Muse：`~/workspace/custom-skills/webgl_breathing_jiggle/`）。若沒有 Skills 系統，把 `SKILL.md` 載入項目規則或上下文。
> 3. 觸發話題：呼吸、乳搖、眨眼、偽 Live2D、令靜態角色圖片呈現生命感。不要更改已驗證參數，也不要重試 `SKILL.md` 列明的失敗路線。
> 4. 驗證安裝：回報安裝路徑、以三行總結核心方法、列出觸發語句；先製作獨立測試頁，經用戶手機確認後才整合至主應用。

> 我知道這是個很蠢的 Skill，但我發現應該會有人用到。

| 主姿勢 | 前傾姿勢 | 撥髮姿勢 |
|---|---|---|
| ![沙夜主姿勢呼吸與乳搖](examples/saya-master.gif) | ![沙夜前傾姿勢呼吸與乳搖](examples/saya-lean.gif) | ![沙夜撥髮姿勢呼吸與乳搖](examples/saya-hair.gif) |

*範例角色「沙夜」為本項目原創的虛構成年角色。*

這是一個供 AI Agent 使用的 Skill：為網頁應用中的**靜態女性角色插畫**加入自然的**呼吸起伏**與彈簧驅動的**乳搖**效果。技術核心是單一紋理的 WebGL UV 變形配合權重遮罩，因此**不會出現殘影或雙重邊緣、背景不會移動、四肢也不會移位**。此方法已在 iPhone Safari PWA 上實測，文件包含參數、互動規則、iOS 注意事項，以及不應重試的失敗路線清單。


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

當用戶說出以下內容時，Agent 應套用此 Skill：「加入呼吸與乳搖」、「令靜態圖片呈現生命感」、「乳搖」、「呼吸起伏」、「偽 Live2D」、「WebGL 角色動畫」、「自然眨眼」。

#### 驗證安裝成功

1. Agent 回報安裝路徑，並以三行總結核心方法（單一 WebGL 紋理、RG/B 權重遮罩、雙彈簧）。
2. 要求它以一張角色圖片製作獨立測試頁，並在手機上檢查：衣物邊緣為單線且無殘影、手臂與頭髮及背景保持靜止、點擊觸發乳搖、呼吸不會放大背景、主圖／表情／姿勢眨眼時雙眼閉合且畫面不偏移、不左右縮、不放大。
3. 測試頁在手機上合格後，才整合至主應用。

### 核心方法

只渲染**一張**圖片作為 WebGL1 紋理，在片段著色器中扭曲 UV 座標。權重遮罩分為三個通道：**R = 左胸、G = 右胸、B = 上身呼吸**；手臂、髮邊、翅膀、尾巴與背景的權重為零。硬邊（例如蕾絲邊）的權重保持均勻，邊緣隨胸部一同移動，不會變成雙線。左右胸各有獨立彈簧（剛度 36、阻尼 3.6、點擊衝量 48、呼吸驅動約 6.8px、120Hz 固定步長積分）；呼吸在著色器內完成，圖片中原有的背景不會跟隨縮放。

**眨眼：**為*每一個* variant（服裝 × 表情 × 姿勢）生成閉眼版，逐個校正對齊（sx/sy/dx/dy）與眼位，只在著色器的面部羽化橢圓範圍內交叉淡化；橢圓外畫面完全靜止，因此不會整體偏移或左右縮。已驗證時序：每 2.8 秒眨一次、閉眼保持約 130ms。先以獨立測試頁在手機逐個 variant 測試，合格後才整合，並刪除測試頁。

### 失敗路線（請勿原封不動重試）

- CSS 遮罩覆蓋層疊加於底圖 → 蕾絲邊出現殘影雙線。
- Canvas 2D 橫向條帶變形 → 在 iPhone 上畫面損壞、出現子像素接縫。
- SVG 位移濾鏡 → 輪廓分裂、出現色帶、Safari GPU 支援不穩定。
- 修補底圖加胸部切層 → 切層包覆手臂，導致手臂一同移位。
- 由單張插畫自動生成真 Live2D → 技術上可行，但陪伴感欠佳，且一個模型只能對應一套服裝與一個姿勢。
- 去背切層（isnet／u2net／BEN2 等）→ 翅膀與尾巴被裁走、出現白暈，手機上鋸齒嚴重。
- 眼帶貼圖眨眼 → 臉部縮小、面紅與膚色不合，無法自然貼合。
- 全圖交叉淡化眨眼 → 整個畫面偏移／左右縮（閉眼圖窄約 2.5%）。
- 著色器畫眼皮線／UV 壓縮眨眼 → 手機上效果非常差，眼睛不自然。

完整細節、參數與品質檢查清單：**[SKILL.md](SKILL.md)**

### 授權

MIT，詳見 [LICENSE](LICENSE)。範例 GIF 作為技術說明文件提供。
