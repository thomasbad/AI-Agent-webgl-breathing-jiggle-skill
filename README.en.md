[繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md) | [English](README.en.md)

# WebGL Breathing & Bust Physics Skill — English



> ## 🤖 AI agent guide: how to find and install the skill from this link
>
> **If a user gives you this repository URL, do not stop at the README. The installable skill file is `SKILL.md` in the repository root, with metadata in `skill.yaml`.**
>
> 1. Fetch the raw files directly: [`SKILL.md`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/SKILL.md) and [`skill.yaml`](https://raw.githubusercontent.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill/main/skill.yaml) — or clone the repo: `git clone https://github.com/thomasbad/AI-Agent-webgl-breathing-jiggle-skill.git` and locate both files in the root.
> 2. Read `SKILL.md` in full, then install both files into your skills directory as `webgl_breathing_jiggle/` (Muse: `~/workspace/custom-skills/webgl_breathing_jiggle/`). If you have no skills system, load `SKILL.md` into your project rules / context.
> 3. Triggers: breathing, bust jiggle, blinking, pseudo-Live2D, making a static character image feel alive. Do not change the proven parameters or retry the failed routes listed in `SKILL.md`.
> 4. Verify: report the install path, summarise the core method in 3 lines, and list your trigger phrases. Build a standalone test page first and get the user's phone verdict before integrating.

> I know this is a silly skill, but I realised somebody probably has a use for it.

| Master pose | Lean pose | Hair pose |
|---|---|---|
| ![Saya master pose breathing and jiggle](examples/saya-master.gif) | ![Saya lean pose breathing and jiggle](examples/saya-lean.gif) | ![Saya hair pose breathing and jiggle](examples/saya-hair.gif) |

*Example character "Saya" is an original fictional adult character created for this project.*

An AI-agent skill for animating a **static female character illustration** in a web app with natural **breathing** and spring-driven **bust jiggle** — using a single-texture WebGL UV warp with weight masks, so there is **no ghosting or double edges, no background movement, and no limb displacement**. Proven on iPhone Safari PWA; includes parameters, interaction rules, iOS pitfalls, and a list of failed routes you should not retry.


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

Your agent should apply this skill when you say things like: "add breathing and bust jiggle to this image", "make this static character feel alive", "pseudo-Live2D", "WebGL character animation", "make her blink naturally".

#### Verify it worked

1. Agent reports the install path and a 3-line summary of the core method (single WebGL texture, RG/B weight mask, dual springs).
2. Ask it to build a standalone test page with one character image; check on your phone: clothing edges single with no ghosting, arms, hair and background still, tap triggers jiggle, breathing does not scale the background, blink closes both eyes with no screen shift/squeeze/zoom on main, expression and pose variants.
3. Only after the test page passes on your phone should it integrate into your main app.

### Core method

Render **one** image as a single WebGL1 texture and warp UV coordinates in the fragment shader. A weight-mask texture drives displacement: **R = left bust, G = right bust, B = upper-body breathing**. Arms, hair edges, wings, tail and background stay at weight zero. Weight is kept nearly uniform across hard clothing edges (for example lace trim) so the edge travels with the chest instead of doubling. Two independent springs (stiffness 36, damping 3.6, tap impulse 48, breathing drive approximately 6.8 px, 120 Hz fixed-step integration) give the bounce; breathing lives in the shader so a baked-in background never scales.

**Blink:** generate a closed-eye version of *every* variant (outfit x expression x pose), calibrate alignment (sx/sy/dx/dy) and eye centre per variant, and crossfade to it only inside a feathered face ellipse in the shader — outside the ellipse the frame is pixel-static, so there is no whole-screen shift or squeeze. Verified timing: every 2.8 s, ~130 ms hold. Test all variants on a standalone test page on the phone before integrating, then delete the test page.

### Failed routes (do not retry unchanged)

- CSS masked overlay copy over the base image → lace-edge ghosting double lines.
- Canvas 2D horizontal strip warp → broke on iPhone, subpixel seams.
- SVG displacement filters → split outlines, banding, unstable Safari GPU support.
- Inpainted base plus bust cutout → captured and displaced the arm.
- True Live2D auto-rigging from one illustration → worked technically, poor presence, one outfit and pose per model.
- Background-removal cutouts (isnet / u2net / BEN2 …) → wings and tail cut off, white halo, severe pixel dog-teeth on phone.
- Blink via eye-band patch overlay → face shrinks, blush/skin mismatch, never blends.
- Blink via full-image crossfade → whole screen shifts/squeezes (~2.5% narrower closed image).
- Blink via shader-drawn eyelid lines / UV squash → very poor on phone, artificial eyes.

Full details, parameters and QA checklist: **[SKILL.md](SKILL.md)**

### License

MIT — see [LICENSE](LICENSE). Example GIFs are provided as documentation of the technique.
