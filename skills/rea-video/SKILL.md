---
name: rea-video
description: 用 rea-video 拆解参考视频：切镜头、分离音频、判定实拍/AI/动画等制作方式、给分镜表与复刻方案。用户给一条参考视频并问“这条视频怎么做的 / 是不是 AI / 用了什么素材 / 怎么复刻 / 想做一条同款”时使用。
---

# rea-video 复刻拆解

> 来源：上游开源项目 [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)（Apache-2.0）。本文件是其上游 skill（`skills/rea-video/SKILL.md`）的改编版，流程、命令、输出格式、准确率口径一律以上游为准，不编造功能。使用前请先按上游 README 安装 rea-video CLI，并确保 `rea-video` 命令在 PATH 里（或用仓库内 `.venv/bin/rea-video` 的完整路径调用）。
> 触发：用户给一条参考视频，说“这条视频怎么做的 / 是不是 AI / 用了什么素材 / 怎么复刻 / 想做一条同款 / 魔术怎么变的 / 抓高光”，或说“安装 https://github.com/JuneYaooo/rea-video，然后拆解这条视频：/path/to/video.mp4”。在线链接需先下载成本地文件再拆，下载失败要如实说。

## 0. 先说清边界（每次交付都要提）

- rea-video **只拆解、不出成片**。它交付的是拆解报告 + 复刻方案；复刻要另外拍、另外生成或另外写代码（见 §5）。不要把它说成一键生成视频的工具。
- 离线工具模式免费；接视觉模型（VLM）按该服务商计费；自动生成（capsule-cinema）先免费 dry run，用户确认后才调付费模型。**在用户确认之前，不调用任何付费生成。**
- 只学结构、节奏、手法，**绝不直接挪用别人的成片、音乐、角色、肖像、水印**。复刻一律用用户自己的画面、产品、音乐；发布遵守平台 AI 内容标识规则。
- 费用归属每次交付写明：离线拆解免费；VLM 按服务商账单；AI 视频生成走用户指定的视频生成工具与额度，**不要擅自使用用户其他付费服务的额度**，除非他明确说了用。

## 1. 环境与安装

- 前置：Python ≥ 3.10、ffmpeg。
- 首次安装：在 rea-video 仓库目录里运行上游安装脚本（如 `PYTHON_BIN=python3.12 bash scripts/install_skill.sh`，以当前上游 README 为准），再 `rea-video --help` 确认。不要用 `--break-system-packages`；系统 Python 不让装时安装脚本会自动走 pipx 或仓库内 `.venv`。
- 首次拆解会自动下载音频分离模型到 `~/.cache/rea-video/models`（人声/配乐约 67 MB，音效约 149 MB）；可选本地语音识别（`[asr]`）另下约 160 MB。不要把任何密钥写进对话、仓库或报告；VLM 配置走 `--env-file <你的 .env>`，不要打开 .env 看内容。
- VLM（能看图的多模态模型，Gemini / 豆包均可）**建议配、不强制**。没配也照常跑；你的 agent 自己能看图时，agent 就是这次的“VLM”，按 §3 做看图复核。**VLM 是否真的生效，以 `rea-video summary` 的 `VLM:` 一行为准**：`ok` 才算生效，`failed` / `not_configured` 等同没开，报告里如实写。

## 2. 标准流程（按上游 SKILL.md §1）

```bash
rea-video memory                                  # ⓪ 先看记住了什么：用户偏好、常见纠正
rea-video survey ref.mp4 -o out/ref              # ① 先看后拆（没开 VLM 时）：定切点、转场、每镜关键帧；按输出的图看图作答，再跑同一条命令直到 status 是 done
rea-video decompose ref.mp4 -o out/ref --lang zh # ② 拆解（默认中文报告；用户要英文时 --lang en）
rea-video summary out/ref/breakdown.json         # ③ 看紧凑摘要：低置信镜头会被标出；先看 VLM: 那一行
```

- 字幕/花字纯英文加 `--ocr-lang en`，日文 `--ocr-lang ja`，韩文 `--ocr-lang ko`；台词是孟加拉语加 `--asr-lang bn`。
- 产出（在 `out/<名>/` 下）：`VIDEO.md` + `video/`（给 agent 读的拆片包）、`report.html` / `report.md`（给用户看）、`breakdown.json`、`storyboard.jpg`、`audio.png`、`shots/`、`stems/`、`packaging/`（字幕 SRT、样式 ASS、贴纸裁图）、`sfx/`。
- **按拆片包逐层读，省 token**：先读 `out/ref/VIDEO.md`（卡片 + 概览 + 地图，约 2k token），多数问题到此为止；按镜头答时读 `video/timeline.md`（一行一镜，键名带 `~` 的是推断，不带的是画面里看得到的）；核实某一镜再打开 `video/shots/<编号>.md` 和它的截图；节奏、转场、每镜关键帧在 `video/rhythm.md`。不要读 `breakdown.json`（几十万字）或 `report.md`（给人看的）。
- 报告和回复都用用户的语言。判断顺序：用户明确指定 > 用户提问所用的语言 > `rea-video memory` 里的 `lang` 偏好 > 中文。长期偏好用 `rea-video prefs lang en` 记下来。

## 3. 流水线：拆 → 取证 → 判定 → 复刻计划

上游四步，一步不许跳：

1. **Split（切）**：把视频切成镜头；音频分离成人声、配乐、音效三条轨。
2. **Gather evidence（取证）**：测帧率节奏（frame cadence）、传感器噪声、整幅画面是否像一块平板在动、元数据里的 AIGC 标识；看手、文字、物理错误等画面破绽；听 BPM、调性、是唱还是说。**不要只凭画风判断**：卡通 3D 风格既可能是 AI 视频，也可能是 Blender 渲染，要看形变、闪烁和几何稳定性。
3. **Decide（判定）**：硬证据（AIGC 标识、帧率节奏）优先于“看着像”；冲突的标出来，等 agent 看图复核。**每个结论都要有证据，确定不了就如实写“待确认”并说明还缺什么**——宁可写“实拍还是 AI 待确认（倾向 AI 70%）”，也不要编一个确定的答案。元数据缺失不能当成“不是 AI”的证据，平台转码常会清除元数据。
4. **Plan the remake（复刻计划）**：按目标视频模型的真实能力分批（单次时长、多镜头支持、参考图数量），见 §5。

### 每镜 11 类标签（上游 taxonomy，见 `docs/en/what-it-detects.md`）

实拍 / 影视片段 / AI 视频 / 数字人 / 3D 渲染 / 2D 动画 / 定格动画 / 代码模板渲染 / 录屏截图 / 静态图推拉 / 静帧。其中 2D 动画、定格动画、影视片段工具测不出，要看图判断。实拍镜头再看有没有被 AI 加工过（换脸、对口型、风格化、换装、换背景），填 `ai_edits`。

### 每镜之外，还要拆这些

- **叠加层**：逐句字幕（时间轴、颜色、描边、关键词高亮、入场方式，导出 SRT/ASS）、花字、标题、章节牌、跟物走的标签、表情包/GIF/贴纸/画中画、版式模板；音效卡在文字弹出或贴纸出现上的点。**代码渲染画面里的文字就是画面本身，不要算成叠加层。**
- **真实素材**：画面里嵌入的真实像素（实拍、照片、截图、录屏、版式里播放的视频片段），复刻时必须拿到原文件；AI/3D 画面里出现的商品、Logo、人物是复刻要准备的**参考图**，不是嵌入素材。**不要把用户的真实素材写成“可用 AI 生成”。**
- **声音**：人声是真人还是 TTS；BGM 的风格/BPM/调性/段落，AI 生成的还是现成曲库（AI 音乐 MV 大概率是 AI 歌；普通视频配乐大概率是现成曲库，但 AI 工作流的视频 BGM 也常是 Suno 生成，**必须标“待确认”并给确认方法**）；音效的时间点、类型、对应哪个画面事件；切镜是否卡在节拍上。
- **实拍怎么拍**：景别、机位（自拍还是支架）、手持/云台/三脚架、推拉摇移、慢动作/延时；主光方向/软硬/光比/色温、有无补光和轮廓光，12 种布光方案（附器材清单）；调色风格；跳切、推近切、插入素材的节奏。
- **特殊时刻**（魔术、剧情、用户要高光时才做）：`rea-video moments out/ref`，按输出看图作答再跑同一条命令直到出结果；每处给初始状态、手法、变化瞬间、反应 3–6 步讲解，红圈只在确定时画；结果在报告「特殊时刻」一节和 `video/moments.md`。

### 看图复核并入（能看图的 agent 必做，开了 VLM 也要做，独立判断、不照抄 VLM）

```bash
rea-video review out/ref                      # 写出 review_tasks.json 和 review_answers.json（答案模板）
# 逐镜看 images 里的图（priority=high 必看），把 label_probs / evidence / description / narrative / embedded_assets 填进 review_answers.json
rea-video apply-review out/ref --by <你的名字> # 并入：重写 breakdown.json、report.md、report.html，打印改判了哪些镜头
rea-video summary out/ref/breakdown.json      # 用并入后的结果写回复
```

- **没看过画面，不回答“是实拍还是 AI”。**每镜至少看首、中、尾三帧（联系表 `shots/shot_XXX.jpg`），变形、转场、高速动作段逐帧查；**绝不只看第一帧就说通过。**没看过的镜头 `label_probs` 留空 `{}`，会被跳过。
- 角色与场景：核对同一个角色有没有被认成几个（逐镜描述叫法不一致是常见问题），复刻时每个角色固定一张参考图贯穿所有生成单元；不对就在 `review_answers.json` 顶层 `cast` 里改。
- 声音：先听 `stems/vocals.wav`（人声干声）和 `stems/music.wav`（配乐），再看 `summary` 里的“声音来源”一行。信号层面检出的音效只是**低置信候选**，音效清单以 VLM 听到的为准；没开 VLM 时说明“轻音效可能漏检”。
- 贴纸：标了“需要看图确认”的，看 `packaging/sticker_XX.jpg`，在 `review_answers.json` 的 `packaging.stickers` 里填 `is_overlay` 和 `what`；工具漏掉的写进 `packaging.missed`。
- 改完 `review_answers.json` 要**再跑一次** `apply-review`，否则修改进不了报告。你的判断和工具不同时，以你的复核为准，在回复里写明理由。
- 看不了图又没开 VLM 时，跟用户说清楚判断不了、怎么补上，不要替工具选边。

### 交付格式

- 按上游 `references/output-template.md`：先一句话结论，再内容与角色、叙事线（每一步在抓注意、补信息还是给结论；建议用户保留这条线、换成自己的案例和素材重写，不只是换个主角）、复刻方案（按生成单元/拍摄场次组织）、分镜表、剪辑包装、声音、真实素材清单、不确定点，最后给 `report.html` 路径。不要把 `breakdown.json` 贴进对话。
- 用户要 PDF 时运行 `rea-video pdf out/ref`（需要本机 Chrome/Chromium/Edge）。
- **先对齐再执行（铁律）**：分镜表 + 交付规格（总时长、画幅、帧率、有声/无声、水印方案）先给用户确认，确认前不做任何生成/复刻。用户报画面不对时，先做根因分析与整改方案并获确认，再重生成，禁止静默重跑。
- 任何生成的片段，交付前用 ffprobe 核实实际画幅、分辨率、时长、帧率，与获批规格不一致的一律重生成。

## 4. 准确率——只用上游自己的评测口径

以下数字全部出自上游 `eval/RESULTS.md`（作者自己的测试集），**不是对用户这条视频的保证**：

| | 调参集 15 条 | 留出集 16 条 | 微信转码 10 条 |
|---|---|---|---|
| 只用工具（离线、免费） | 98.3% | 99.6% / 98.9% | 88.6% |
| + 视觉模型（Gemini） | — | 99.6% / 99.8% | 99.6% |
| + agent 看图复核 | — | 99.6% / 99.8% | 100% |

- 真实素材检测 97–99%；9 支手工标注片子，镜头边界召回 95%、精确率 94%。
- 原始文件只用工具通常够准；**平台下载的压缩/转码视频会抹掉噪声证据**，离线准确率掉到 88.6%，必须靠视觉模型或 agent 看图复核才能回到 99% 以上。
- 反推提示词只是根据画面推导出的复刻建议，**不代表找回了作者当时输入的原始提示词**；拆解结果也不能当成原片真实制作流程的证明。

## 5. 复刻（需要时才做；拆解和复刻是两部分，不要混）

1. **定模型**：用户这次提到的模型优先，其次是常用模型（`rea-video prefs engine <id>`），都没有就默认 MiniMax H3（上游 2026-11-21 起复刻方案默认官方 MiniMax H3 规格），不用为此停下来问。再确认整条都用模型重做，还是只生成原片里 AI 做的镜头；要换什么、换成什么、有没有参考图。写进 `out/ref/remake/intent.yaml`（`model` / `generate: ai|all` / `swaps` / `adapt`）。
   - **换主体不是照搬动作**：逐镜看原片里人碰到被换主体的动作，问新主体有没有这个部件、当前状态允不允许、重量材质对不对；不成立的写进 `adapt`（首选保留手臂动作、改成新主体能做到的效果）。
2. **核对模型现状**：`rea-video models <id>` 看能力地图里的资料和核实日期，再上网核对最新官方文档（新版本、单次时长、参考视频/图数量、一次多镜头、首尾帧、原生音频、提示词写法有没有变）；不一致的按能力地图格式写进 `~/.rea-video/capabilities/models/<id>.yaml`，写上来源和核实日期。
3. **`rea-video plan out/ref`**：按意图和模型出报告第二部分并做方案检查；工具按模型能吃什么选输入方式，在单次时长和参考数量以内用最少的调用装下所有镜头，原片参考擦掉字幕后放在 `remake/refs/`。只换外观、动作和运镜照原片时，模型支持视频编辑可加 `--strategy edit`。
4. **写最终提示词**：先上网搜这个模型的提示词写法和同类镜头的优质提示词（口碑好的创作者实测优先，官方文档次之；平台教程页只当二手资料），参考结构和写法、不照抄内容；放进 `out/ref/remake/prompts.json`（`{"G1": "..."}`），再跑一次 `plan`，直到方案检查没有 ❌。
5. **把方案给用户看**（调用次数、每次喂什么、检查结果），**用户同意后再生成**。
6. 各类镜头的复刻路线（上游 `docs/en/replicate.md`）：
   - 实拍：按报告的拍摄方案（场次、机位、布光、器材）拍；拍完把素材交给 agent，按分镜表剪、按原时间线拼、输出左右对比，未拍的镜头用原片占位。
   - AI 镜头：手工把单元提示词和参考图贴进即梦/Kling 等，或用 capsule-cinema 自动生成（先 `rea-video remake-run --dry-run`，用户确认后才真正调模型）。
   - 舞蹈/动作镜头：`rea-video drive out/ref` 出驱动视频再生成，`--join` 拼回；边唱边小幅度动的口播不算动作镜头。
   - 代码/UI 动效：按报告的文字、布局、动效时序写 Remotion 工程（或 HyperFrames）；`rea-video code-remake out/ref` 只出快速草稿。
   - 静图推拉：按测出的缩放/平移速度本地重建，不用模型调用。
   - 声音三轨分开做：配音按报告脚本用 TTS 或自己录；配乐按 BPM/调性/风格找曲库或用 Suno 生成；音效按时间表加。
   - `rea-video remake out/ref`：能自动做的镜头先做掉（静图重建；代码渲染默认原片占位，加 `--code` 出快速草稿），其余原片占位，拼回原时间线，`remake/status.md` 逐镜写还要做什么；拿到新镜头写进 `remake/mine.json` 再跑一次。

## 6. 不要做的事

- 不要只凭画风判断；不要把代码渲染画面里的文字算成叠加层；不要把用户的真实素材写成“可用 AI 生成”；不要把元数据缺失当成“不是 AI”的证据。
- 不要在用户确认之前调用付费生成；不要把原片的作者署名水印直接挪用（给用户选项：不加水印干净收尾，或加他自己的品牌水印，并确认文字、位置、透明度）。
- 不要拿拆解报告当成原作者真实制作流程的证明；不要把反推提示词说成是原作者的原始提示词。

## 7. 常用命令速查

```bash
rea-video --help
rea-video decompose ref.mp4 -o out/ref --lang zh
rea-video summary out/ref/breakdown.json
rea-video review out/ref && rea-video apply-review out/ref --by <你的名字>
rea-video pdf out/ref
rea-video models / rea-video models <id>
rea-video plan out/ref
rea-video correct out/ref --shots 3 --label still_motion --note "..."
rea-video prefs lang zh   # 默认中文报告
```
