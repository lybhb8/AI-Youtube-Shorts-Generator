# AI YouTube Shorts Generator（AI 短视频生成器）

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0tMSAxNHYtNGgtMnYtMmg0djZoLTJ6bTAtOFY2aDJ2MmgtMnoiLz48L3N2Zz4=)](https://muapi.ai?utm_source=github&utm_medium=badge&utm_campaign=ai-youtube-shorts-generator)

[**English**](README.md) | [**中文**](README.zh-CN.md)

**Opus Clip、Vidyo.ai、Klap、SubMagic、2short.ai 等 AI 剪辑工具的开源替代品。** 输入任意长视频，得到排序好的、可直接发布的 9:16 短视频 —— 免费、无按条计费、无水印，高光算法完全可控。

面向创作者、机构和开发者：不想每月花 $20–$300 订阅费、也不愿受分钟数限制的人。使用 GPT 级 LLM 高光检测和 Whisper 转写，提取最具爆款潜力的片段，并自动竖屏裁剪，适配 TikTok、Reels 和 Shorts。

<p align="center"><a href="https://www.youtube.com/watch?v=aJT-kRASzfE"><img src="assets/video-demo-thumb.png" width="720"></a></p>
<p align="center"><a href="https://www.youtube.com/watch?v=aJT-kRASzfE"><b>▶ 观看：免费开源的 Opus Clip 替代品（10 分钟搭建）</b></a></p>

> **想自己搭一个 Opus Clip 式 SaaS？** 跳过基础设施，直接用支撑本仓库的同一套 API：
> - [AI Clipping API](https://muapi.ai/playground/ai-clipping?utm_source=github&utm_medium=readme&utm_campaign=ai-youtube-shorts-generator) — 端到端选片 + 渲染
> - [Auto-Crop API](https://muapi.ai/playground/autocrop?utm_source=github&utm_medium=readme&utm_campaign=ai-youtube-shorts-generator) — 仅竖屏重构图

![longshorts](https://github.com/user-attachments/assets/3f5d1abf-bf3b-475f-8abf-5e253003453a)

<p align="center">
  <a href="https://github.com/Anil-matcha/awesome-generative-ai-apps">
    <img src="https://img.shields.io/badge/Part%20of-Awesome%20Generative%20AI%20Apps-FFD700?style=for-the-badge&logo=github&logoColor=black" alt="Awesome Generative AI Apps">
  </a>
</p>

> 🎨 **[浏览更多 50+ 开源 AI 应用 →](https://github.com/Anil-matcha/awesome-generative-ai-apps)**

## 为什么用它而不是 Opus Clip / Vidyo.ai / Klap？

| | 本仓库 | Opus Clip / Vidyo.ai / Klap / SubMagic |
|---|---|---|
| **价格** | 免费 + 开源（只需支付 API 用量） | $20–$300/月 订阅 |
| **按条计费** | 无 —— 无限视频 | 每月分钟数上限、超额费用 |
| **水印** | 永不 | 免费套餐有 |
| **高光算法** | 病毒式框架完全可编辑 | 黑盒 |
| **输出格式** | 任意宽高比、任意分辨率 | 固定预设 |
| **批量处理** | `xargs` 一个 URL 列表 | 手动逐个上传 |
| **JSON / API 输出** | 内置（`--output-json`） | 受限或仅付费版 |
| **可自托管** | 可以 —— 跑在你的机器或服务器上 | 仅 SaaS，你的视频存在他们的服务器 |
| **白标 / 可嵌入** | 可以 —— MIT 协议，可作 Python 库导入 | 否 |

## 功能特性

- **🎬 YouTube 进，竖屏出**：给任意 YouTube URL，返回 N 个可发布的 9:16 mp4
- **🔀 双模式 —— API（快）或本地（离线）**：默认 `--mode api` 用 MuAPI 完成下载/转写/裁剪；`--mode local` 完全在本机运行（`yt-dlp`、`faster-whisper`、`ffmpeg`/`opencv`），高光排序可选 OpenAI 或 Gemini
- **🤖 病毒式感知的高光选择**：按钩子、情绪峰值、观点炸弹、反转时刻、冲突、金句、故事高潮、实用价值排序 —— 不是笼统的"有趣"
- **📈 每个片段都带分数 + 钩子 + 理由**：每个高光附带病毒式评分、开场钩子句、以及一句"为什么它能火"的解释
- **🎤 Whisper 转写，任你选**：云端（MuAPI 的 `/openai-whisper`）或本地（`faster-whisper`，CPU 或 CUDA）—— 下游输出结构一致
- **🧩 长视频感知**：超过 30 分钟的视频自动分段（带重叠），不漏任何内容
- **♻️ 智能去重**：重叠高光按分数合并，不会得到两个近似重复的片段
- **🎯 智能竖屏裁剪**：API 模式用 MuAPI 自动裁剪；本地模式用 OpenCV 人脸跟踪 + 运动平滑
- **📱 任意宽高比**：TikTok/Reels/Shorts 用 9:16、方形用 1:1，其他比例随意指定
- **🧰 CLI + Python 库**：可在 shell 中使用，也可在自己的流水线里 `import generate_shorts(...)`
- **📦 JSON 输出**：`--output-json` 导出完整结果（转写 + 全部候选高光 + 最终片段 URL/路径），便于下游自动化

## 快速开始（零搭建）

不想自托管？[AI Clipping API](https://muapi.ai/playground/ai-clipping?utm_source=github&utm_medium=readme&utm_campaign=ai-youtube-shorts-generator) 用一次 HTTP 调用提供与 Opus Clip 相同的完整流水线 —— 无需 Python、无依赖，按条付费而不是按月订阅。

---

## 安装（自托管）

### 前置条件

- Python 3.10+
- **API 模式（默认）**：一个 MuAPI key —— 下载、转写、高光排序、裁剪一个依赖全搞定
- **本地模式**（`--mode local`）：`ffmpeg` 在 PATH 中 + 一个 LLM API key（`OPENAI_API_KEY` 或 `GEMINI_API_KEY`；只有 LLM 这一步走远程）

### 步骤

1. **克隆仓库：**
   ```bash
   git clone https://github.com/lybhb8/AI-Youtube-Shorts-Generator.git
   cd AI-Youtube-Shorts-Generator
   ```

2. **创建并激活虚拟环境：**
   ```bash
   python3.10 -m venv venv
   source venv/bin/activate
   ```

3. **安装 Python 依赖：**
   ```bash
   pip install -r requirements.txt
   # 仅当你要用 --mode local 时：
   pip install -r requirements-local.txt
   ```

4. **配置环境变量：**

   在项目根目录创建 `.env` 文件：
   ```bash
   # API 模式（默认）
   MUAPI_API_KEY=your_muapi_key_here

   # 本地模式 (--mode local)
   LLM_PROVIDER=openai         # openai 或 gemini
   OPENAI_API_KEY=your_openai_key_here
   OPENAI_MODEL=gpt-4o-mini          # 可选，默认 gpt-4o-mini
   GEMINI_API_KEY=your_gemini_key_here
   GEMINI_MODEL=gemini-2.5-flash      # 可选，默认 gemini-2.5-flash
   LOCAL_WHISPER_MODEL=base          # tiny / base / small / medium / large-v3
   LOCAL_WHISPER_DEVICE=auto         # auto / cpu / cuda
   LOCAL_OUTPUT_DIR=output           # 本地 mp4 输出目录
   ```

## 使用方法

### 单个视频（API 模式 —— 默认）

```bash
python main.py "https://www.youtube.com/watch?v=VIDEO_ID"
```

### 单个视频（本地模式 —— 除 LLM 调用外全部离线）

```bash
python main.py "https://www.youtube.com/watch?v=VIDEO_ID" --mode local
```

本地模式把渲染好的 shorts 写入 `./output/short_01.mp4`、`short_02.mp4`、……（可用 `LOCAL_OUTPUT_DIR` 覆盖）。

### 带参数

```bash
python main.py "https://www.youtube.com/watch?v=VIDEO_ID" \
    --mode api \
    --num-clips 5 \
    --aspect-ratio 9:16 \
    --output-json result.json
```

### 本地文件或路径

在 `--mode local` 下，可以传 `file://` URL 或直接的文件系统路径，完全跳过 YouTube：

```bash
python main.py "/Users/you/Videos/input.mp4" --mode local
python main.py "file:///Users/you/Videos/input.mp4" --mode local
```

Python API 用法相同：

```python
from shorts_generator import generate_shorts

result = generate_shorts(
    "/Users/you/Videos/input.mp4",
    num_clips=5,
    aspect_ratio="9:16",
    mode="local",
)
for short in result["shorts"]:
    print(short["score"], short["title"], short["clip_url"])
```

本地转写以 `.srt` 文件缓存在 `LOCAL_OUTPUT_DIR`，按视频基名命名。如果缓存已存在且比源文件新，应用会直接复用，不再跑 Whisper。

本地下载同样缓存在 `LOCAL_OUTPUT_DIR`，输入是 YouTube URL 时保存为 `source_<youtube_id>.mp4`。文件已存在则跳过 `yt-dlp` 直接复用。

### 批量处理

创建 `urls.txt`，每行一个 URL，然后：

```bash
xargs -a urls.txt -I{} python main.py "{}"
```

### CLI 参数

| Flag | 默认 | 说明 |
|------|---------|-------|
| `--mode` | `api` | `api`（MuAPI，快，零配置）或 `local`（远程 URL、`file://` 或本地路径 + faster-whisper + LLM 提供商 + ffmpeg） |
| `--num-clips` | `3` | 渲染多少个 shorts |
| `--aspect-ratio` | `9:16` | 任意比例；TikTok/Reels 用 `9:16`，方形用 `1:1` |
| `--format` | `720` | 源下载分辨率：`360` / `480` / `720` / `1080` |
| `--language` | auto | 强制 Whisper 语言码（如 `en`） |
| `--output-json` | — | 完整结果（转写 + 全部候选）导出到文件 |

### API 模式 vs 本地模式

| 步骤 | API 模式（`--mode api`） | 本地模式（`--mode local`） |
|---|---|---|
| 下载 | MuAPI `/youtube-download` | `yt-dlp`（远程 URL）；本地输入直接走文件路径 |
| 转写 | MuAPI `/openai-whisper` | `faster-whisper`（CPU 或 CUDA） |
| 高光 LLM | MuAPI `gpt-5-mini` | `LLM_PROVIDER=openai` 用 OpenAI（默认 `gpt-4o-mini`），`LLM_PROVIDER=gemini` 用 Gemini（默认 `gemini-2.5-flash`） |
| 竖屏裁剪 | MuAPI `/autocrop` | `ffmpeg` + OpenCV 人脸跟踪 |
| 输出 | 托管 URL | 本地 mp4 路径 |
| 所需 key | `MUAPI_API_KEY` | `OPENAI_API_KEY` 或 `GEMINI_API_KEY`（+ PATH 中的 `ffmpeg`） |

## 工作原理

1. **下载**：从 YouTube 获取源视频
2. **转写**：MuAPI `/openai-whisper` 生成带时间戳的转写（verbose_json segments）
3. **检测内容类型**：LLM 判断视频类型（播客、访谈、教程、vlog 等）和密度，从而按内容风格调优提示词
4. **长视频分块**：超过 30 分钟的视频拆成 20 分钟的重叠块
5. **高光排序**：LLM 通过病毒式框架扫描转写 —— 钩子时刻、情绪峰值、观点炸弹、反转、冲突、金句、故事高潮、实用价值 —— 输出分数 0–100 的排序候选
6. **去重**：重叠候选按分数合并（重叠 >50% → 保留高分）
7. **Top-N 选择**：选取排名前 `--num-clips` 的候选
8. **自动裁剪**：每个高光按目标宽高比渲染成竖屏短视频

**输出**：mp4 URL 列表，每个片段带标题、病毒式分数、钩子句、以及一句"为什么它能火"的解释。

## 输出示例

控制台输出类似：

```
========================================================================
Highlights:    7 candidates → kept top 3
========================================================================

#1  score=92  124.3s → 187.6s
     title:  The one mistake that cost me $50K
     hook:   "Nobody talks about this, but it killed my first startup..."
     clip:   https://.../short_1.mp4

#2  score=88  ...
```

`--output-json result.json` 产生：

```json
{
  "source_video_url": "...",
  "transcript": { "duration": 1873.4, "segments": [...] },
  "highlights": [ {...}, {...}, ... ],
  "shorts": [
    {
      "title": "...",
      "start_time": 124.3,
      "end_time": 187.6,
      "score": 92,
      "hook_sentence": "...",
      "virality_reason": "...",
      "clip_url": "https://.../short_1.mp4"
    }
  ]
}
```

## 配置

### 高光选择标准
编辑 `shorts_generator/highlights.py`：
- **病毒式框架**：`VIRALITY_CRITERIA` —— LLM 优化所依据的信号排序列表
- **系统提示词**：`HIGHLIGHT_SYSTEM_PROMPT` —— 时长甜区、钩子规则、JSON schema
- **分块大小**：`CHUNK_SIZE_SECONDS`（默认 1200）—— 长视频的分块长度
- **长视频阈值**：`LONG_VIDEO_THRESHOLD`（默认 1800）—— 超过此时长才分块
- **分块重叠**：`CHUNK_OVERLAP_SECONDS`（默认 60）—— 块间重叠，避免跨边界片段被漏掉

### 轮询 / 超时
编辑 `shorts_generator/config.py`（或设置环境变量）：
- `MUAPI_POLL_INTERVAL`（默认 5s）—— 任务状态轮询间隔
- `MUAPI_POLL_TIMEOUT`（默认 600s）—— 超过此时间放弃

### Whisper 转写
音频由 MuAPI 的 `/openai-whisper` 端点转写（服务端 `whisper-1`）。传 `--language <code>` 可锁定识别语言；否则自动检测。

## 项目结构

```
AI-Youtube-Shorts-Generator/
├── main.py                       CLI 入口
├── requirements.txt              核心依赖（api 模式）
├── requirements-local.txt        --mode local 可选依赖
├── .env.example
├── youtube-shorts-generator/     agent skill（SKILL.md），供 AI 编程工具使用
└── shorts_generator/
    ├── config.py                 环境变量 / 设置（MuAPI + 本地 LLM + Whisper）
    ├── muapi.py                  通用提交 + 轮询封装
    ├── downloader.py             API 模式：经 MuAPI 下载 YouTube
    ├── transcriber.py            API 模式：MuAPI /openai-whisper 客户端
    ├── highlights.py             共享 LLM 病毒式排序（可插拔后端）
    ├── clipper.py                API 模式：MuAPI /autocrop
    ├── pipeline.py               模式分发（api ↔ local）
    └── local/                    --mode local 后端（离线）
        ├── downloader.py         yt-dlp 下载
        ├── transcriber.py        faster-whisper 转写
        ├── llm.py                OpenAI 或 Gemini 客户端选择
        └── clipper.py            ffmpeg 切段 + OpenCV 竖屏裁剪
```

## Agent Skill（AI 技能）

本仓库附带一个 [agent skill](youtube-shorts-generator/SKILL.md)，让 AI 编程工具（Claude Code、OpenCode 等）能为你直接驱动这条流水线。它覆盖两种模式、全部 CLI 参数、输出结构、可调参数和故障处理。对你的 agent 说"make shorts from this video"，它会用这个 skill 端到端完成。

## 故障排查

### Whisper 没有产出分段
视频可能没有可检测的语音，或语言是 Whisper 不擅长的。尝试传 `--language en`（或正确的 ISO-639-1 码）跳过自动检测。

### 想要更好的效果？
[AI Clipping API](https://muapi.ai/playground/ai-clipping?utm_source=github&utm_medium=readme&utm_campaign=ai-youtube-shorts-generator) 使用改进后的算法，高光检测效果更好、产出的片段质量更高。

## 贡献

欢迎贡献！请 fork 仓库并提交 pull request。

## 许可证

本项目采用 MIT 许可证。

## 相关项目

- [AI Influencer Generator](https://github.com/SamurAIGPT/AI-Influencer-Generator)
- [Text to Video AI](https://github.com/SamurAIGPT/Text-To-Video-AI)
- [Faceless Video Generator](https://github.com/SamurAIGPT/Faceless-Video-Generator)
- [AI B-roll Generator](https://github.com/Anil-matcha/AI-B-roll)
- [No-code YouTube Shorts Generator](https://www.vadoo.tv/clip-youtube-video)
- [ai-creator-academy](https://github.com/Anil-matcha/ai-creator-academy) — 教创作者如何将 AI 生成的 shorts 和视频内容变现的免费课程
