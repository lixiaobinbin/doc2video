# TTS API 参考 — doc2video

## 推荐方案：qwen 声音复刻（效果最好）

### 模型说明

- enrollment 模型：`qwen-voice-enrollment`（固定，不要改）
- 合成模型：`qwen3-tts-vc-realtime-2026-01-15`（推荐，WebSocket 实时）
- 备用合成：`qwen3-tts-vc-2026-01-22`（非实时，需 WebSocket，不支持 REST/异步）
- 注意：enrollment 时的 target_model 必须和合成时的 model 一致

### 音频要求

- 格式：WAV(16bit)、MP3、M4A 均支持
- 时长：推荐 10-20 秒，最短 ~2-3 秒也可用（效果稍差）
- 大小：< 10MB
- 采样率：≥ 24kHz
- 内容：清晰朗读，无背景音乐，无噪音

### enrollment 完整流程

```python
# 第1步：压缩音频（降低 base64 大小，避免代理截断）
# ffmpeg -y -i input.m4a -ar 24000 -ac 1 -b:a 32k /tmp/files/voice_24k.mp3

# 第2步：生成 enrollment JSON
import base64, json

with open("/tmp/files/voice_24k.mp3", "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

payload = {
    "model": "qwen-voice-enrollment",
    "input": {
        "action": "create",
        "target_model": "qwen3-tts-vc-realtime-2026-01-15",
        "preferred_name": "proj01",   # 只能英文字母+数字
        "audio": {"data": f"data:audio/mpeg;base64,{b64}"}
    }
}
with open("/tmp/enrollment.json", "w") as f:
    json.dump(payload, f)
```

```bash
# 第3步：提交（用 curl，比 requests 更稳定，可重试）
for i in 1 2 3; do
  RESULT=$(curl -sL --max-time 60 \
    -x "http://YOUR_PROXY_HOST:YOUR_PROXY_PORT" \
    -H "Authorization: Bearer $DASHSCOPE_API_KEY" \
    -H "Content-Type: application/json" \
    -d @/tmp/enrollment.json \
    "https://dashscope.aliyuncs.com/api/v1/services/audio/tts/customization" \
    -w "\nHTTP:%{http_code}" 2>&1)
  echo "$RESULT" | grep -q '"voice"' && break
  sleep 5
done

# 提取 voice_id
python3 -c "import json; d=json.load(open('/tmp/files/enrollment_resp.json')); print(d['output']['voice'])"
# 返回格式: qwen-tts-vc-proj01-voice-20260315xxxxxx-xxxx
```

### TTS 合成（QwenTtsRealtime）

```python
import os, base64, threading, time, wave
import dashscope
from dashscope.audio.qwen_tts_realtime import QwenTtsRealtime, QwenTtsRealtimeCallback, AudioFormat

dashscope.api_key = os.environ["DASHSCOPE_API_KEY"]

# 关键：用环境变量设置代理（比 WebSocket 参数更可靠）
os.environ["HTTPS_PROXY"] = "http://YOUR_PROXY_HOST:YOUR_PROXY_PORT"
os.environ["https_proxy"] = "http://YOUR_PROXY_HOST:YOUR_PROXY_PORT"

VOICE_ID = "qwen-tts-vc-proj01-voice-20260315xxxxxx-xxxx"  # 替换为实际 voice_id
MODEL = "qwen3-tts-vc-realtime-2026-01-15"

def synth_one(text, out_path):
    audio_buf = bytearray()
    done = threading.Event()
    err = [None]

    class CB(QwenTtsRealtimeCallback):
        def on_open(self): pass
        def on_close(self, c, m): done.set()
        def on_event(self, r):
            t = r.get("type", "")
            if t == "response.audio.delta":
                audio_buf.extend(base64.b64decode(r["delta"]))
            elif t == "session.finished":
                done.set()
            elif "error" in t:
                err[0] = r.get("error", {}).get("message", "")
                done.set()

    cb = CB()
    client = QwenTtsRealtime(model=MODEL, callback=cb,
        url="wss://dashscope.aliyuncs.com/api-ws/v1/realtime")
    client.connect()
    time.sleep(0.5)
    client.update_session(voice=VOICE_ID,
        response_format=AudioFormat.PCM_24000HZ_MONO_16BIT, mode="server_commit")
    client.append_text(text)
    client.finish()
    done.wait(timeout=30)

    if err[0]:
        print(f"❌ {err[0]}"); return False
    if audio_buf:
        # PCM → WAV
        with wave.open(out_path, "wb") as wf:
            wf.setnchannels(1); wf.setsampwidth(2); wf.setframerate(24000)
            wf.writeframes(bytes(audio_buf))
        return True
    return False

# 带重试
for attempt in range(5):
    try:
        if synth_one("要合成的文本", "/tmp/files/shot1.wav"):
            break
    except Exception as e:
        print(f"attempt{attempt+1}: {e}")
    time.sleep(3)
```

---

## 备用方案：cosyvoice-v3.5-plus 文字描述创建音色

### 说明

- 无需音频文件，用文字描述想要的音色
- model：`voice-enrollment`（注意与 qwen 不同）
- 返回 `voice_id`（格式：cosyvoice-v3.5-plus-vd-xxxx-xxxx）

### enrollment 请求体

```json
{
  "model": "voice-enrollment",
  "input": {
    "action": "create_voice",
    "target_model": "cosyvoice-v3.5-plus",
    "voice_prompt": "音色描述（越具体越好）",
    "preview_text": "预览文本（会返回试听音频）",
    "prefix": "proj01"
  },
  "parameters": {"sample_rate": 24000, "response_format": "wav"}
}
```

### voice_prompt 示例

| 场景 | prompt |
|------|--------|
| 古风女声 | 温柔婉约的女性配音员，声音轻柔细腻，带有淡淡的历史沧桑感，适合古风纪录片 |
| 纪录片男声 | 沉稳中年男性播音员，音色低沉浑厚，富有磁性，适合纪录片解说 |
| 科技感男声 | 理性清晰的男性解说，声音干净明亮，专业感强，适合科技产品宣传片 |

### cosyvoice 合成

```python
from dashscope.audio.tts_v2 import SpeechSynthesizer, AudioFormat
import websocket, threading, time

def patched_connect(self, timeout_seconds=5):
    self.ws = websocket.WebSocketApp(
        self.url,
        header=self.request.getWebsocketHeaders(headers=self.headers, workspace=self.workspace),
        on_message=self.on_message, on_error=self.on_error, on_close=self.on_close,
    )
    self.thread = threading.Thread(target=self.ws.run_forever, kwargs={
        "http_proxy_host": "YOUR_PROXY_HOST",
        "http_proxy_port": 443, "http_proxy_auth": ("YOUR_PROXY_USER", "YOUR_PROXY_PASS"),
        "proxy_type": "http"
    })
    self.thread.daemon = True; self.thread.start()
    deadline = time.time() + 15
    while time.time() < deadline:
        time.sleep(0.2)
        if self.ws.sock and self.ws.sock.connected: return
    raise TimeoutError("15s timeout")

SpeechSynthesizer._SpeechSynthesizer__connect = patched_connect

syn = SpeechSynthesizer(
    model="cosyvoice-v3.5-plus",
    voice="cosyvoice-v3.5-plus-vd-proj01-xxxx",  # enrollment 返回的 voice_id
    format=AudioFormat.WAV_22050HZ_MONO_16BIT,
)
audio = syn.call("要合成的文本")
```
