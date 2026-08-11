# Design: youtube-shorts-generator skill (重建版)

**Date**: 2026-08-11
**Status**: Approved by user (2026-08-11)

## 目标

基于 `AI-Youtube-Shorts-Generator` 项目的**实际源代码**（排除 `.claude/` 与 `.codegraph/`），在项目根目录重建一个完整参考型 skill。现有 `.claude/skills/youtube-shorts-generator/SKILL.md` 被排除，不复制其措辞，内容全部从代码提取。

## 交付物

- 位置：`E:\opencode\skills\AI-Youtube-Shorts-Generator\youtube-shorts-generator\SKILL.md`
- 语言：中英双语（frontmatter description 英文利于 agent 触发；正文中文为主，术语/命令中英对照）
- 名称：`youtube-shorts-generator`

## Skill 定位

**类型**：Reference（完整参考）— 面向"用这个项目把长视频变成 shorts"的 agent。

**何时触发**：用户请求从 YouTube 长视频/本地视频提取 viral 9:16 短视频（"make shorts from this video"、"extract viral clips"、"auto-clip this podcast" 等）。

**何时不触发**：仅需转写、摘要、缩略图、上传。

## 内容结构（全部基于实际代码）

1. **Overview** — 长视频 → N 个 9:16 viral shorts，每 clip 带 score/hook/reason
2. **When to use / When NOT** — 触发场景与反例
3. **双模式决策** — api (MuAPI) vs local (yt-dlp + faster-whisper + LLM + ffmpeg/opencv)，基于 `config.py` 的环境变量需求
4. **输入收集** — 默认值策略（只给 URL 就跑默认，不阻塞提问）
5. **前置检查** — Python 3.10+、venv、`pip install -r requirements.txt`、`.env` key 校验（缺失时停下询问，绝不伪造）
6. **8 阶段流水线** — 每阶段映射到 `shorts_generator/` 模块，含实际参数：
   - 长视频分块：阈值 1800s / 块 1200s / 重叠 60s
   - 提示词要求 2×num_clips（min 5, max 8）给去重留余量
   - 去重规则：与已保留高分候选重叠 >50% 则丢弃
   - LLM 重试 3 次；JSON 宽松解析（剥 markdown fence）
7. **调用方式** — CLI flags 表 + Python API + batch xargs
8. **输出 schema + 汇报格式** — 每 clip 展示 rank/score/时间/title/hook/URL
9. **可调旋钮** — `highlights.py`（VIRALITY_CRITERIA、HIGHLIGHT_SYSTEM_PROMPT、分块参数）；`config.py`（轮询间隔/超时）；VAD 默认关闭说明
10. **Local 模式特有** — `.srt` 转写缓存、`source_<id>.mp4` 下载缓存、CUDA float16 / CPU int8、Haar 人脸跟踪 smoothing 0.15
11. **故障排查** — whisper 无分段、key 缺失/被拒、轮询超时、clip 裁剪失败（`clip_url: None + error`）、Windows UTF-8

## 验证方式

按 writing-skills TDD 流程做 GREEN 阶段验证：派子 agent 加载 skill 执行提取场景（提取 CLI flags、双模式环境变量、输出 schema 字段），确认 skill 无歧义、无缺失、可执行。

## 不在范围内

- 修改项目代码
- 修改 `.claude/` 与 `.codegraph/` 内容
- 上传/发布功能
- 多语言版本除中英双语外
