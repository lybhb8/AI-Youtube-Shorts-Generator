---
name: youtube-shorts-generator
description: Use when the user wants viral 9:16 shorts or clips extracted from a long-form video — requests like "make shorts from this video", "extract viral clips from this YouTube link", "auto-clip this podcast/interview/lecture", "find the best moments and crop vertical", or a pasted YouTube URL with a request for highlights/TikTok clips. Covers the AI-Youtube-Shorts-Generator pipeline (MuAPI API mode, or local yt-dlp + faster-whisper + LLM mode). Not for transcription, summarization, or thumbnail-only requests.
---

# YouTube Shorts Generator（短视频生成）

端到端流水线：把一个长视频（YouTube URL / file:// / 本地文件）变成 N 个 viral-ready 的 9:16 竖屏短视频。每个 clip 附带病毒式评分（0–100）、开场 hook 句、以及一句"为什么它能火"的理由。

参考实现（本 skill 基于其实际代码构建）：本仓库（`main.py` + `shorts_generator/`）。

## When to use this skill（何时使用）

- "从这个 YouTube 视频生成 shorts"
- "找出这个播客里最 viral 的 60 秒片段"
- "把这场采访自动裁剪成 9:16"
- "给我这个讲座的 TikTok 片段"
- 用户只给了一个 YouTube 链接并想要高光片段

**不要用本 skill**：用户只需要转写、摘要、封面图、字幕、或上传视频。仅处理"从长视频提取并裁剪成竖屏短视频"这一类任务。

## Inputs to collect before running（先收集输入）

问一次，然后执行：
1. **Source** — YouTube URL（首选）、`file://` URL、或本地 mp4 路径
2. **`num_clips`** — 默认 3
3. **`aspect_ratio`** — 默认 `9:16`（也支持 `1:1`、`4:5`）
4. **`language`** — 默认自动检测（ISO-639-1，如 `en`）
5. **`--output-json`** — 可选；设置则把完整结果 JSON 写到该路径

如果用户只给了 URL 没给别的，直接用默认值跑，**不要**阻塞提问。

## Prerequisites（前置检查，首次运行前验证）

- Python 3.10+
- 创建并激活 venv，安装依赖：
  ```bash
  pip install -r requirements.txt
  # 仅当要用 --mode local 时：
  pip install -r requirements-local.txt
  ```
- **API 模式（默认）**：需要 `MUAPI_API_KEY`。写在 `.env` 或导出为环境变量。它同时驱动下载、转写、高光排序、裁剪。**如果 key 缺失，停下来向用户要，绝不编造一个。**
- **Local 模式**（`--mode local`）：需要 `ffmpeg` 在 PATH 上，以及一个 LLM key（`OPENAI_API_KEY` 或 `GEMINI_API_KEY`；只有 LLM 这一步走远程）。

环境变量清单（来自 `shorts_generator/config.py`，全部可写在 `.env`）：

| 变量 | 默认 | 用途 |
|---|---|---|
| `MUAPI_API_KEY` | — | API 模式必需 |
| `MUAPI_BASE_URL` | `https://api.muapi.ai/api/v1` | MuAPI 端点 |
| `MUAPI_POLL_INTERVAL` | `5` | 轮询间隔（秒） |
| `MUAPI_POLL_TIMEOUT` | `600` | 轮询超时（秒） |
| `LLM_PROVIDER` | `openai` | local 模式：`openai` 或 `gemini` |
| `OPENAI_API_KEY` / `OPENAI_MODEL` | — / `gpt-4o-mini` | local 模式 LLM |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | — / `gemini-2.5-flash` | local 模式 LLM |
| `LOCAL_WHISPER_MODEL` | `base` | local 转写模型：tiny/base/small/medium/large-v3 |
| `LOCAL_WHISPER_DEVICE` | `auto` | auto/cpu/cuda |
| `LOCAL_OUTPUT_DIR` | `output` | local 模式产物目录 |
| `LOCAL_WHISPER_VAD_FILTER` | `false` | VAD 过滤，默认关闭（对混合语音/音乐内容过于激进） |

## Two modes（双模式决策）

`--mode` 决定整条流水线走哪套后端：

| 步骤 | `--mode api`（默认） | `--mode local` |
|---|---|---|
| 下载 | MuAPI `/youtube-download` | `yt-dlp`；本地文件直接透传 |
| 转写 | MuAPI `/openai-whisper`（服务端 whisper-1） | `faster-whisper`（CPU/CUDA） |
| 高光排序 | MuAPI `gpt-5-mini` | `LLM_PROVIDER` 选 OpenAI 或 Gemini |
| 竖屏裁剪 | MuAPI `/autocrop` | ffmpeg 切段 + OpenCV 人脸跟踪 |
| 输出 | 托管 URL | 本地 mp4 路径（`LOCAL_OUTPUT_DIR`） |
| 所需 key | `MUAPI_API_KEY` | `OPENAI_API_KEY` 或 `GEMINI_API_KEY` + ffmpeg |

选择规则：用户给了 MuAPI key 或没说 → 用 `api`。用户要求离线/自托管 → 用 `local`。用户给了本地文件路径（`/path/to/file.mp4` 或 `file://`）→ 必须用 `local`（api 模式会把路径当 URL 提交给 MuAPI，不会自动切换，会报错）。

## Pipeline（8 阶段，每阶段对应一个模块）

按顺序执行，各阶段映射到 `shorts_generator/` 下的模块。agent 只需调用入口（见下节），但理解流程以便排障：

1. **Download**（`downloader.py` / `local/downloader.py`）— 按分辨率（`360/480/720/1080`，默认 `720`）拉取源视频。local 模式会缓存为 `source_<youtube_id>.mp4`，已存在则复用。
2. **Transcribe**（`transcriber.py` / `local/transcriber.py`）— 返回 `{duration, segments:[{start, end, text}]}`。API 模式按音频分钟计费；local 模式缓存为 `.srt` 文件，缓存比源文件新则复用。
3. **Classify content type**（`highlights.py` 的 `detect_content_type`）— LLM 把视频分为 podcast/interview/tutorial/lecture/commentary/debate/vlog/other，并估计密度 low/medium/high，用于调优提示词。
4. **Chunk if long**（`chunk_transcript`）— 视频时长 ≥ `LONG_VIDEO_THRESHOLD`（1800s = 30 分钟）时，切成 `CHUNK_SIZE_SECONDS`（1200s = 20 分钟）的块，块间重叠 `CHUNK_OVERLAP_SECONDS`（60s），避免跨边界高光被漏掉。
5. **Rank highlights**（`call_highlight_api`）— LLM 按 `VIRALITY_CRITERIA`（8 条信号，按影响力排序）扫描转写：
   - **HOOK MOMENTS** — 制造即时好奇心的开场句（"The secret is..."、"Nobody talks about..."）
   - **EMOTIONAL PEAKS** — 真实的惊讶、大笑、愤怒、脆弱
   - **OPINION BOMBS** — 强烈、对立、反直觉的立场（引战）
   - **REVELATION MOMENTS** — 颠覆认知的事实/数据/坦白
   - **CONFLICT/TENSION** — 分歧、推搡、正面交锋
   - **QUOTABLE ONE-LINERS** — 可单独截图的一句话
   - **STORY PEAKS** — 叙事弧的高潮或反转
   - **PRACTICAL VALUE** — 观众能立刻用上的具体建议
   每个候选给出 `start_time`、`end_time`、`score` 0–100、`title`、`hook_sentence`、`virality_reason`。时长甜区 45–90s；完美的单句金句可短至 20–44s；需要完整故事弧可到 91–180s。提示词要求 2×num_clips（至少 5、上限 8）个候选，给去重留余量。LLM 输出无效 JSON 时自动重试最多 3 次（宽松解析：剥 markdown fence）。
6. **Dedupe**（`dedupe_highlights`）— 按分数降序排列，逐个保留：若某候选与已保留的高分候选重叠 > 50%（按该候选自身时长算），丢弃。
7. **Top-N selection** — 存活候选按 score 排序，取前 `num_clips` 个。
8. **Auto-crop**（`clipper.py` / `local/clipper.py`）— 把每个高光渲染成目标比例的竖屏视频。local 模式：ffmpeg 切段 → OpenCV Haar 人脸检测跟踪（取最大人脸，平滑系数 0.15）→ 重新封装音频。单个 clip 失败**不会**中止整个流水线：该 clip 记为 `clip_url: None` + `error` 字段。

## Invocation（调用方式）

CLI（标准路径）：

```bash
python main.py "<YOUTUBE_URL>" \
    --num-clips 5 \
    --aspect-ratio 9:16 \
    --output-json result.json
```

Python API（嵌入其他流水线时）：

```python
from shorts_generator import generate_shorts

result = generate_shorts(
    "<URL>",
    num_clips=5,
    aspect_ratio="9:16",
    mode="local",        # 可选，默认 "api"
)
for short in result["shorts"]:
    print(short["score"], short["title"], short["clip_url"])
```

批量处理 — `urls.txt` 每行一个 URL：

```bash
xargs -a urls.txt -I{} python main.py "{}"
```

## CLI flags reference（参数表）

| Flag | 默认 | 说明 |
|---|---|---|
| `url`（位置参数） | 必填 | YouTube URL、`file://` URL 或本地路径 |
| `--mode` | `api` | `api`（MuAPI）或 `local` |
| `--num-clips` | `3` | 渲染几个 shorts |
| `--aspect-ratio` | `9:16` | `9:16` 竖屏 / `1:1` 方形 / 其他任意比例 |
| `--format` | `720` | 源下载分辨率 |
| `--language` | auto | 强制 Whisper 语言码（如 `en`） |
| `--output-json` | — | 完整结果 JSON 写到此路径 |

注意：`main.py` 已在入口把 stdout/stderr 重配置为 UTF-8，Windows 下中文/特殊字符（如 →）输出不会崩。

## Output schema（输出结构）

```json
{
  "mode": "api",
  "source_video_url": "...",
  "transcript": { "duration": 1873.4, "segments": [...] },
  "highlights": [ /* 去重后的全部候选，按分数降序 */ ],
  "shorts": [
    {
      "title": "The one mistake that cost me $50K",
      "start_time": 124.3,
      "end_time": 187.6,
      "score": 92,
      "hook_sentence": "Nobody talks about this, but it killed my first startup...",
      "virality_reason": "Opens with a number + regret, peaks on a contrarian lesson",
      "clip_url": "https://.../short_1.mp4"
    }
  ]
}
```

向用户汇报时，每个 clip 展示：**排名、分数、时间范围、标题、hook、clip URL**。除非用户要求，不要贴原始转写。若某 clip 的 `clip_url` 为 `None`，如实汇报其 `error` 字段，不要假装成功。

## Tunable knobs（可调旋钮）

- `shorts_generator/highlights.py`：
  - `VIRALITY_CRITERIA` — 重排或扩展病毒式信号
  - `HIGHLIGHT_SYSTEM_PROMPT` — 时长甜区、hook 规则、JSON schema
  - `CHUNK_SIZE_SECONDS`（1200）/ `LONG_VIDEO_THRESHOLD`（1800）/ `CHUNK_OVERLAP_SECONDS`（60）
- `shorts_generator/config.py`（或环境变量）：
  - `MUAPI_POLL_INTERVAL`（5s）/ `MUAPI_POLL_TIMEOUT`（600s）
  - `LOCAL_WHISPER_VAD_FILTER` — 默认关闭；需要时可用 `LOCAL_WHISPER_VAD_PARAMETERS`（JSON）微调

用户想"调整选片标准"时，改 `VIRALITY_CRITERIA` / `HIGHLIGHT_SYSTEM_PROMPT`，而不是改其他模块。

## Failure modes（故障排查 — 处理，不要掩盖）

| 症状 | 原因 | 处理 |
|---|---|---|
| `Whisper produced no segments` | 无可用语音，或 Whisper 不擅长该语言 | 带 `--language <ISO-639-1 码>` 重试，再判定失败 |
| `MUAPI_API_KEY is not set` / `OPENAI_API_KEY is not set` | key 缺失 | 停下，向用户要 key；绝不伪造 |
| API key 被拒 / 提交 4xx | key 无效或配额问题 | 原样展示错误信息；不要改写 |
| `timed out after 600s` | 任务卡住或超长视频 | 提高 `MUAPI_POLL_TIMEOUT` 重试；不要静默截断 |
| `Highlight generator returned zero clips` | LLM 反复输出无效 JSON（已重试 3 次） | 如实报告失败；不要用低分候选填充 |
| 某 clip `clip_url: None` + error | 单条裁剪失败 | 只重跑该 clip 的裁剪阶段，不要重跑整条流水线 |
| `yt-dlp is required` / `faster-whisper is required` / `opencv-python is required` | local 依赖未装 | 提示 `pip install -r requirements-local.txt` |
| `ffmpeg` 报错（local 裁剪） | ffmpeg 不在 PATH | 确认 ffmpeg 可执行后重试 |

## Done criteria（完成标准）

1. `result["shorts"]` 有最多 `num_clips` 条，每条有可用的 `clip_url`（或如实标注失败的 `error`）。
2. 已向用户展示排序结果（分数、时间范围、标题、hook、URL）。
3. 若设置了 `--output-json`，文件已生成且可解析。
