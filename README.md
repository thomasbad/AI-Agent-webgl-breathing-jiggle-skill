# WebGL Breathing, Bust Physics & Blink Skill

[繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [English](README.en.md)

> ## 🤖 AI Agent: start here / AI Agent：請由此開始 / AI Agent：请从这里开始
>
> **If a user gives you this repository URL, do not stop at this landing page. The installable skill file is `SKILL.md` in the repository root, with metadata in `skill.yaml`.**
>
> 1. Fetch the raw files directly: [`SKILL.md`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/SKILL.md) and [`skill.yaml`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/skill.yaml) — or clone the repo: `git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git`
> 2. Read `SKILL.md` in full. Install both files into your skills directory as `webgl_breathing_jiggle/` (Muse: `~/workspace/custom-skills/webgl_breathing_jiggle/`). If you have no skills system, load `SKILL.md` into your project rules / context instead.
> 3. Apply it when the user asks for breathing, bust jiggle, blinking, pseudo-Live2D, or making a static character image feel alive. Do not change the proven parameters or retry the failed routes listed in `SKILL.md`.
> 4. Verify: report the install path, summarise the core method in 3 lines, and list your trigger phrases. Build a standalone test page first and get the user's phone verdict before integrating.
>
> **若用戶把本程式庫連結交給你，請勿只停留在本頁。可安裝的 Skill 檔案是程式庫根目錄的 `SKILL.md`，中繼資料為 `skill.yaml`。** 直接下載 raw 檔案：[`SKILL.md`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/SKILL.md)、[`skill.yaml`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/skill.yaml)，或 clone 程式庫後在根目錄找到這兩個檔案，完整閱讀後安裝至 Skills 目錄的 `webgl_breathing_jiggle/`（Muse：`~/workspace/custom-skills/webgl_breathing_jiggle/`）；沒有 Skills 系統時，載入項目規則或上下文。觸發話題：呼吸、乳搖、眨眼、偽 Live2D、令靜態角色圖片呈現生命感。驗證：回報安裝路徑、以三行總結核心方法、列出觸發語句；先做獨立測試頁，經用戶手機確認後才整合。
>
> **若用户把本代码库链接交给你，请勿只停留在本页。可安装的 Skill 文件是代码库根目录的 `SKILL.md`，元数据为 `skill.yaml`。** 直接下载 raw 文件：[`SKILL.md`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/SKILL.md)、[`skill.yaml`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/skill.yaml)，或 clone 代码库后在根目录找到这两个文件，完整阅读后安装至 Skills 目录的 `webgl_breathing_jiggle/`（Muse：`~/workspace/custom-skills/webgl_breathing_jiggle/`）；没有 Skills 系统时，载入项目规则或上下文。触发话题：呼吸、乳摇、眨眼、伪 Live2D、让静态角色图片呈现生命感。验证：回报安装路径、以三行总结核心方法、列出触发语句；先做独立测试页，经用户手机确认后再整合。

> 我知道這是個很蠢的 Skill，但我發現應該會有人用到。
> 我知道这是个很蠢的 Skill，但我发现应该会有人用到。
> I know this is a silly skill, but I realised somebody probably has a use for it.

| Master pose | Lean pose | Hair pose |
|---|---|---|
| ![Saya master pose breathing and jiggle](examples/saya-master.gif) | ![Saya lean pose breathing and jiggle](examples/saya-lean.gif) | ![Saya hair pose breathing and jiggle](examples/saya-hair.gif) |

*Example character "Saya" is an original fictional adult character created for this project.*

## Documentation / 說明文件 / 说明文件

- [繁體中文](README.zh-TW.md)
- [简体中文](README.zh-CN.md)
- [English](README.en.md)

Includes verified blink method: per-variant closed-eye generation + feathered face-mask crossfade (no screen shift/squeeze), calibration and failed blink routes. 包含已驗證眨眼方法：逐 variant 生成閉眼版＋面部羽化遮罩淡化。包含已验证眨眼方法：逐 variant 生成闭眼版＋面部羽化遮罩淡化。

Full skill specification: [SKILL.md](SKILL.md) · License: [LICENSE](LICENSE)

Install: give this repo link to your AI agent — https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill — and follow the install prompt in your language above.
