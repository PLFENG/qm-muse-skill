# qm-muse-skill
帮我安装并配置 https://github.com/hiwise/qm-muse-skill 里的 rea-video 和 ai-video-replica，按先拆解后复刻串好流程。
一组面向 AI agent 的视频复刻 skill：从拆解一条参考视频，到逐镜复刻生成、配音、拼装验货的完整工作流。每个 skill 是一个目录，内含标准格式的 `SKILL.md`（YAML frontmatter + 操作手册），可被支持 Agent Skills 格式的工具直接加载。

## Skill 清单

| Skill | 用途 | 触发方式（示例） |
|---|---|---|
| [rea-video](skills/rea-video/SKILL.md) | 拆解参考视频：切镜头、分离音频、判定实拍/AI/动画等制作方式、输出分镜表与复刻方案 | 「这条视频怎么做的 / 是不是 AI / 怎么复刻」 |
| [ai-video-replica](skills/ai-video-replica/SKILL.md) | 参考视频复刻全流程：确认规格 → 定妆锁形象 → 逐镜生成 → 拼装 → 抽帧验货 → 如实报告偏差 | 「复刻这个视频 / 做一条同款 / 换个主体重做」 |
| [volcengine-doubao](skills/volcengine-doubao/SKILL.md) | 调用火山引擎豆包语音生成旁白+音效+背景音乐混合音频，支持固定音色、参考音频复刻、字幕时间戳 | 「用豆包配音 / 给这条视频加旁白」 |

三个 skill 可以串起来用：先用 rea-video 把原片拆清楚，再用 ai-video-replica 按规格复刻，有台词时用 volcengine-doubao 做配音；也可以单独使用。

## 安装

```bash
git clone https://github.com/hiwise/qm-muse-skill.git
```

然后把需要的 skill 目录复制到你的 agent 的 skills 目录下，例如：

```bash
# 以 ~/.claude/skills/ 为例，其他工具换成其对应的 skills 目录
cp -r qm-muse-skill/skills/rea-video ~/.claude/skills/
cp -r qm-muse-skill/skills/ai-video-replica ~/.claude/skills/
cp -r qm-muse-skill/skills/volcengine-doubao ~/.claude/skills/
```

复制后重启或重新加载你的 agent，skill 会按 `SKILL.md` 里 description 描述的场景自动触发；也可以在对话里直接点名使用。

## 依赖

- **rea-video**：需要先安装上游开源工具 [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)（按其 README 安装），以及 Python ≥ 3.10、ffmpeg。离线拆解免费；可选接视觉模型（VLM）做看图复核，按该服务商计费。
- **ai-video-replica**：需要你自己的视频生成工具（任意支持参考图/文生视频的模型或平台均可，skill 里是流程与验货规范，不绑定具体厂商），以及 ffmpeg/ffprobe 做拼装与规格核实。
- **volcengine-doubao**：需要火山引擎账号并开通豆包语音服务，创建 API Key 后设置环境变量：

  ```bash
  export VOLCENGINE_API_KEY="<你的 API Key>"
  ```

  脚本 `skills/volcengine-doubao/scripts/doubao-audio` 仅依赖 Python 3 标准库。音频生成按时长计费，具体价格与免费额度以火山引擎官网为准。

## 使用边界

- 复刻只学结构、节奏、手法，**不要直接挪用他人的成片、音乐、角色、肖像和水印**；复刻请用自己的画面、产品和音乐，发布时遵守平台的 AI 内容标识规则。
- 任何付费生成（视频模型、VLM、语音合成）都应在确认规格与费用后再调用。
- API Key 只通过环境变量传入，不要写进代码、仓库或对话记录。

## 维护

本仓库不定期更新：skill 内容来自实际复刻项目中踩过的坑与验货规则的沉淀，后续会随实践继续修订。欢迎提 issue 反馈问题，或发 PR 补充你的复刻经验。

## 许可证

- 本仓库原创内容采用 [MIT License](LICENSE)。
- `skills/rea-video/SKILL.md` 是上游项目 [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video)（Apache-2.0）中 skill 文档的改编版，改编部分遵循上游的 Apache-2.0 许可证，使用时请同时保留上游的版权与许可证声明。
