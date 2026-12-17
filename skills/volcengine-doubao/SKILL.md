---
name: volcengine-doubao
description: 调用火山引擎豆包语音 seed-audio-1.0 生成旁白+音效+背景音乐混合音频，支持固定音色、参考音频声音复刻与字幕时间戳。用户要求用豆包/火山引擎做配音、旁白或音频生成时使用。
---

# Volcengine Doubao 音频生成

## 用途

调用火山引擎豆包语音的音频生成接口（模型 `seed-audio-1.0`，非流式 HTTP），一次生成「旁白 + 音效 + 背景音乐」混合音频，适合视频配音、解说、影视配音等场景。单次最长生成 120 秒。

官方文档：https://docs.volcengine.com/docs/doubao-voice/audio-generation-http?lang=zh

## 配置

在火山引擎控制台开通豆包语音服务并创建 API Key，然后通过环境变量传入（不要把 key 写进代码、仓库或对话）：

```bash
export VOLCENGINE_API_KEY="<你的 API Key>"
```

鉴权方式（按官方文档）：请求头 `X-Api-Key: <API Key>` 单头鉴权（新版控制台）；旧版控制台使用 `X-Api-App-Id` + `X-Api-Access-Key` 双头鉴权，官方提示旧版后续会下线，建议使用新版控制台的 API Key。脚本另外会带 `X-Api-Request-Id`（UUID）作为请求追踪 ID。

## 工具

`scripts/doubao-audio`：Python 3 脚本，仅用标准库，无第三方依赖。

```bash
python3 scripts/doubao-audio --prompt "自然语言音频描述" --output out.mp3 \
  [--subtitle-out sub.json] [--format mp3] [--sample-rate 48000] \
  [--speech-rate 0] [--pitch-rate 0] [--loudness-rate 0] [--speaker 音色ID]
```

- `--prompt`：用自然语言描述旁白文本、音色要求、音效、背景音乐和时间轴（≤3000 字符，单次 ≤120 秒）。可通过自然语言控制音频总时长及人声说话的具体时间段。
- `--subtitle-out`：开启后回传字/句级时间戳 JSON（对齐字幕用）。
- `--speaker`：传豆包音色 ID 可固定音色；不传则按 prompt 描述选音色。
- `--ref-audio`：传参考音频（wav/mp3/pcm/ogg_opus，≤30 秒、≤10MB）做声音复刻；prompt 里必须用 `@音频1` 指代其音色，如「用 @音频1 的音色说：……」。注意：只复刻你有权使用的声音。
- `--format`：`mp3` / `wav` / `pcm` / `ogg_opus`（ogg_opus 仅支持 48000 采样率）。
- 输出 stdout JSON：`{ok, output, duration, original_duration, subtitle_file}`。

## 计费

按生成音频时长计费（以响应中的 `original_duration` 为准）。具体单价、免费额度与计费规则以火山引擎官网/控制台的最新说明为准，调用前请自行确认，避免意外扣费。

## 规则

1. 只向 `openspeech.bytedance.com` 发送带 key 的请求。
2. 不打印、不记录、不持久化 API Key；key 只从环境变量读取。
3. 401/403 先检查：环境变量是否设置、key 是否对应已开通的服务、鉴权方式是否与控制台版本匹配（新版单头 / 旧版双头）；确认无误后仍被拒，再去控制台核对 key 状态，不要反复重试。
4. 生成音频如用于公开发布，遵守平台的 AI 内容标识规则。
