# FFmpeg 常用命令 — doc2video

## 音视频合并（音频比视频长：冻结最后帧）
```bash
VIDEO_DUR=10.0  # 视频时长
AUDIO_DUR=12.0  # 音频时长
DURATION=12.0   # 取较大值

ffmpeg -y -i video.mp4 -i audio.wav \
  -filter_complex "
    [0:v]tpad=stop_mode=clone:stop_duration=2.0[vout];
    [1:a]apad=whole_dur=12.0[aout]
  " \
  -map "[vout]" -map "[aout]" \
  -c:v libx264 -preset fast -crf 22 \
  -c:a aac -b:a 128k -t 12.0 \
  merged.mp4
```

## 音视频合并（视频比音频长：补静音）
```bash
ffmpeg -y -i video.mp4 -i audio.wav \
  -filter_complex "[1:a]apad=whole_dur=10.0[aout]" \
  -map 0:v -map "[aout]" \
  -c:v libx264 -preset fast -crf 22 \
  -c:a aac -b:a 128k -t 10.0 \
  merged.mp4
```

## 字幕烧录
```bash
ffmpeg -y -i merged.mp4 \
  -vf "subtitles=sub.srt:force_style='FontName=SimHei,FontSize=18,\
PrimaryColour=&H00FFFFFF,OutlineColour=&H00000000,Outline=2,Alignment=2,MarginV=30'" \
  -c:a copy -c:v libx264 -preset fast -crf 22 \
  final.mp4
```

## 拼接多段视频
```bash
# concat_list.txt 内容：
# file '/tmp/output/shot1_final.mp4'
# file '/tmp/output/shot2_final.mp4'
# ...

ffmpeg -y -f concat -safe 0 -i concat_list.txt \
  -c:v libx264 -preset fast -crf 20 \
  -c:a aac -b:a 128k \
  full.mp4
```

## 混入背景音乐（配音100% + BGM 20%）
```bash
DURATION=62.0  # 视频总时长

ffmpeg -y \
  -i full.mp4 \
  -stream_loop -1 -i bgm.mp3 \
  -filter_complex "
    [0:a]volume=1.0[voice];
    [1:a]volume=0.20,atrim=0:${DURATION},asetpts=PTS-STARTPTS[bgm];
    [voice][bgm]amix=inputs=2:duration=first:dropout_transition=2[aout]
  " \
  -map 0:v -map "[aout]" \
  -c:v copy -c:a aac -b:a 192k -t ${DURATION} \
  final_bgm.mp4
```

## 获取视频/音频时长
```bash
ffprobe -v quiet -show_entries format=duration -of csv=p=0 file.mp4
```

## SRT 字幕生成（Python）
```python
def make_srt(text, audio_dur, out_path):
    import re
    sentences = [s.strip() for s in re.split(r'[，。？！——、]', text) if s.strip()]
    total = sum(len(s) for s in sentences)
    def fmt(s):
        h=int(s//3600); m=int((s%3600)//60); sec=s%60
        return f"{h:02d}:{m:02d}:{sec:06.3f}".replace('.',',')
    srt = ""; t = 0.2
    for i, sent in enumerate(sentences):
        end = min(t + (len(sent)/total)*(audio_dur-0.3), audio_dur)
        srt += f"{i+1}\n{fmt(t)} --> {fmt(end)}\n{sent}\n\n"
        t = end
    with open(out_path, "w") as f:
        f.write(srt)
```
