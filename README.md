# doc2video — AI 文档转宣传视频 Skill

> 基于 OpenClaw Agent 框架，从一份文档（PDF/Word/TXT）全自动生成带配音、字幕、背景音乐的宣传短视频。

## 📽️ 效果演示

本 Skill 实际应用于「聚天下英才·中国古代科举文化展」宣传视频制作，完整复现了从展览 PDF → 62 秒宣传片的全流程。

---

## 🏗️ 技术栈

| 环节 | 技术 / 模型 | 服务商 |
|------|------------|--------|
| 文档解析 | pdftotext / python-docx | 本地 |
| 文案生成 | Claude / 任意 LLM | Anthropic 等 |
| 文生图 | wanx2.1-t2i-turbo | 阿里云 DashScope |
| 图生视频 | wan2.6-i2v-flash | 阿里云 DashScope |
| 声音复刻 | qwen-voice-enrollment | 阿里云 DashScope |
| 语音合成 | qwen3-tts-vc-realtime-2026-01-15 | 阿里云 DashScope |
| 字幕生成 | 自研 Python（字数比例时间轴） | 本地 |
| 字幕烧录 | FFmpeg + libass | 本地 |
| 视频合并 | FFmpeg concat + libx264 | 本地 |
| 背景音乐 | FFmpeg amix | 本地 |
| 文件存储 | 对象存储（OSS / S3 / COS） | 自选 |

---

## 🚀 完整流程

```
PDF/DOCX/TXT
    ↓ 文档解析 + 内容提取
    ↓ 撰写 6 段口播文案（用户确认）
    ↓ 文生图 × 6（并行）
    ↓ 图生视频 × 6（并行）
    ↓ 声音复刻（用户音频 or 文字描述）
    ↓ TTS 配音 × 6
    ↓ 音视频合并 + 字幕烧录 × 6
    ↓ 拼接 + 背景音乐混合
    ↓ 上传对象存储，发送下载链接
```

---

## 📋 前置要求

### 必需

- **阿里云 DashScope API Key**（文生图、图生视频、TTS）
  - 申请：https://dashscope.console.aliyun.com/
  - 需开通：万象（Wan）、CosyVoice/Qwen-TTS 服务
- **FFmpeg**（视频处理）
  ```bash
  # Ubuntu/Debian
  apt-get install ffmpeg
  # macOS
  brew install ffmpeg
  ```
- **Python 3.10+** 及 dashscope SDK
  ```bash
  pip install dashscope
  ```

### 可选

- HTTP 代理（如沙箱环境无法直连阿里云）
- 对象存储服务（用于分发最终视频）

---

## 📁 文件结构

```
doc2video/
├── SKILL.md                    # 主流程（OpenClaw skill 入口）
└── references/
    ├── tts-api.md              # TTS API 详细参考（声音复刻 + 合成代码）
    └── ffmpeg-recipes.md       # FFmpeg 常用命令合集
```

---

## ⚡ 快速上手

### 1. 配置环境变量

```bash
export DASHSCOPE_API_KEY=your_api_key_here

# 如需代理（可选）
export HTTPS_PROXY=http://YOUR_PROXY_HOST:YOUR_PROXY_PORT
```

### 2. 声音复刻（可选，推荐）

提供一段 5-20 秒的清晰朗读音频：

```bash
# 压缩音频
ffmpeg -y -i your_voice.m4a -ar 24000 -ac 1 -b:a 32k voice_24k.mp3

# enrollment（创建专属音色）
python3 voice_enrollment.py --audio voice_24k.mp3 --name myvoice \
  --target-model qwen3-tts-vc-realtime-2026-01-15
# 返回: voice_id = qwen-tts-vc-myvoice-voice-xxxxxxxx-xxxx
```

### 3. 触发 Skill

在 OpenClaw 对话中直接说：

> "帮我根据这个 PDF 做一个宣传视频"

然后按提示操作即可。

---

## 🔧 核心模块说明

### 文生图

使用阿里云万象 `wanx2.1-t2i-turbo`，输入中文 prompt 生成 1280×720 场景图。

### 图生视频

使用 `wan2.6-i2v-flash`，每张图生成 5 秒视频，通过 FFmpeg `tpad` 拉伸至目标时长。

### 声音复刻

```
用户音频 → 压缩(24kHz mono mp3) → base64 编码
    → qwen-voice-enrollment API → voice_id
    → QwenTtsRealtime.update_session(voice=voice_id)
    → PCM 流 → WAV 文件
```

**注意**：音频 base64 超过 ~80KB 可能被代理截断，建议压缩到 32kbps。

### 字幕生成算法

```python
# 按标点切分句子，字数比例分配时间
sentences = re.split(r'[，。？！——、]', text)
for i, sent in enumerate(sentences):
    duration = (len(sent) / total_chars) * audio_duration
    # 生成 SRT 时间轴，0.2s 引入延迟
```

### 混音参数

```bash
# 配音 100% + 背景音乐 20%
-filter_complex "[0:a]volume=1.0[v];[1:a]volume=0.20[b];[v][b]amix=inputs=2[out]"
```

---

## ⚠️ 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| DashScope 欠费报错 | 账户余额不足 | 前往阿里云控制台充值 |
| TTS 418 错误 | cosyvoice-v3.5-plus 不支持系统音色 | 必须先 enrollment 创建 voice_id |
| WebSocket 连接超时 | 网络抖动 | 重试 3-5 次，间隔 3s |
| `task can not be null` | qwen-tts-vc 不支持 REST 接口 | 改用 QwenTtsRealtime WebSocket 方式 |
| 字幕乱码 | 中文字体缺失 | 安装 SimHei 或 WenQuanYi 字体 |

---

## 📄 许可证

MIT License — 自由使用，欢迎 PR 和 Issue。

---

## 🙏 致谢

- [阿里云 DashScope](https://dashscope.aliyun.com/) — 万象、CosyVoice、Qwen-TTS
- [OpenClaw](https://github.com/openclaw/openclaw) — Agent 框架
- [FFmpeg](https://ffmpeg.org/) — 视频处理
