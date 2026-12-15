# MaLiang MCP (神笔马良)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-cn.wizthink%2Fmaliang-4361ee)](https://registry.modelcontextprotocol.io/v0.1/servers/cn.wizthink%2Fmaliang/versions/latest)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-047857)](https://maliang.wizthink.cn/api/mcp)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-Docs-0f172a)](https://maliang.wizthink.cn/api/docs)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-curzibn-maliang-mcp-a0bc6e91/badge.svg)](https://www.tensorblock.co/mcp/servers/github-curzibn-maliang-mcp-a0bc6e91)

Hosted **Digital Human Video Generation** and **Short-Video Subtitle Extraction** service with a native remote **Streamable HTTP MCP** server and REST API.

Give any AI agent (Claude Code, Cursor, Windsurf, or custom workflows) the ability to generate 1080p lip-synced talking-head digital human videos with face restoration and optional burned-in subtitles — **zero local GPU or installation required**.

- **Website:** https://maliang.wizthink.cn
- **Remote MCP Endpoint (Streamable HTTP):** `https://maliang.wizthink.cn/api/mcp`
- **Official MCP Registry:** [`cn.wizthink/maliang`](https://registry.modelcontextprotocol.io/v0.1/servers/cn.wizthink%2Fmaliang/versions/latest)
- **OpenAPI / Swagger UI:** https://maliang.wizthink.cn/api/docs
- **LLM Documentation (`llms.txt`):** https://maliang.wizthink.cn/llms.txt
- **Real 1080p Sample Output (46s):** https://maliang.wizthink.cn/minio/maliang-media/landing/official-intro.mp4

> [中文使用说明](#中文说明)

---

## Features & MCP Tools

The remote MCP server exposes 4 tools over Streamable HTTP:

| Tool | Description |
| --- | --- |
| `submit_video_job` | Submit an asynchronous 1080p/24fps digital human talking-head video generation job from a driving audio URL plus either a platform `avatar_id` or your own reference `video_url`. Supports face restoration and optional subtitle burning. |
| `check_video_job` | Poll task status (`pending` / `processing` / `done` / `failed`), queue position, estimated wait time (`eta_seconds`), and retrieve the finished video download URL. |
| `extract_subtitles` | Extract transcript and SRT subtitles from a Douyin or WeChat Video (视频号) share link. |
| `get_usage` | Query remaining quota, billing usage, and currently available demo avatars (`demo_avatars`). |

---

## 30-Second Quick Start (No Signup Required)

### 1. Get a free 60-second / 7-day trial API key

No account registration is needed to test the full pipeline. The response includes a built-in licensed demo presenter (**Lin Che / 林澈**) so you can generate a 1080p sample immediately without uploading your own reference video:

```bash
curl -X POST https://maliang.wizthink.cn/api/trial/key \
  -H "Content-Type: application/json" \
  -d '{}'
```

This returns `api_key`, `api_secret`, and `trial.demo_avatars` (with a ready-to-use `avatar_id`).

### 2. Connect to Your MCP Client

#### Claude Code

```bash
claude mcp add --transport http maliang https://maliang.wizthink.cn/api/mcp \
  --header "X-API-Key: YOUR_API_KEY" \
  --header "X-API-Secret: YOUR_API_SECRET"
```

#### Cursor / Windsurf / Standard MCP JSON Config

```json
{
  "mcpServers": {
    "maliang": {
      "type": "streamable-http",
      "url": "https://maliang.wizthink.cn/api/mcp",
      "headers": {
        "X-API-Key": "YOUR_API_KEY",
        "X-API-Secret": "YOUR_API_SECRET"
      }
    }
  }
}
```

### 3. Direct REST API Example

```bash
# Submit a generation job (pass either avatar_id from demo_avatars OR your own video_url)
curl -X POST https://maliang.wizthink.cn/api/gen/easy/submit \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "X-API-Secret: YOUR_API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"audio_url": "https://example.com/speech.mp3", "avatar_id": 66, "subtitle": true}'

# Poll status and download URL
curl "https://maliang.wizthink.cn/api/gen/easy/query?code=TASK_CODE" \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "X-API-Secret: YOUR_API_SECRET"
```

---

## Transparent Pricing & Expectations

- **Processing Time:** Asynchronous GPU pipeline (lip-sync inference + 1080p face restoration). Typical turnaround is a few minutes per clip; `check_video_job` returns real-time queue position and estimated wait seconds.
- **No-Signup Trial:** **60 seconds** of video generation (with trial watermark), key valid for **7 days**, includes built-in demo presenter.
- **Free Console Registration:** Register with email at https://maliang.wizthink.cn/register to receive **300 seconds** of watermark-free video generation + **10 minutes** of subtitle extraction.
- **Pay-as-you-go Monthly Billing:** **¥4 RMB / finished minute** (rounded up to the nearest minute; **failed jobs are never billed**). Formal accounts also include 30 free minutes of single-link console subtitle extraction per billing cycle.

---

## 中文说明

**神笔马良（MaLiang）** 是托管式数字人口播视频生成与短视频字幕提取平台，原生提供 **远程 Streamable HTTP MCP** 与标准 **REST API**，无需本地部署 GPU 即可让 AI Agent 或自动化工作流产出 1080P/24fps 高清口播成片（支持人脸高清修复、可选字幕烧录与配乐）。

- **免注册 30 秒开箱试跑：** 调用 `POST https://maliang.wizthink.cn/api/trial/key`（或在官网「API & MCP」区一键点击）即可免注册领取 **60 秒 / 7 天有效**试用密钥（带试用水印），并内置平台授权演示主讲人「林澈」，无需自带参考视频即可完整试跑。
- **免费注册控制台：** 访问 https://maliang.wizthink.cn/register 邮箱注册，即送 **300 秒无水印正式成片 + 10 分钟字幕提取体验**；控制台另支持音色克隆、语音合成、AI 创作工作台与多平台发布。
- **透明按量月结：** 正式生成 **¥4 / 成片分钟**（按成片分钟向上取整，后付费月结，失败不扣费）。
- **官方入口：**
  - 官网与在线领密钥：https://maliang.wizthink.cn
  - 远程 MCP 端点：`https://maliang.wizthink.cn/api/mcp`（请求头 `X-API-Key` + `X-API-Secret`）
  - 公开接口文档：https://maliang.wizthink.cn/api/docs
  - 大模型接入说明：https://maliang.wizthink.cn/llms.txt
  - 真实渲染 46 秒 1080P 样片：https://maliang.wizthink.cn/minio/maliang-media/landing/official-intro.mp4

## Support & Feedback

- Issues & feature requests: [GitHub Issues](https://github.com/Curzibn/maliang-mcp/issues)
- Contact: zibin@wizthink.cn
