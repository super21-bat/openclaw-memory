# 蚁小二配置

## 账号信息
- 用户名：13603093089
- 密码：a794613852
- Token：iQ6HZHaJ8p0xV9iI5N6wB
- 登录时间：2026-03-19

## API 地址
- 正式环境：https://www.yixiaoer.cn/api

## 注意事项
- Token 默认有效期 7 天
- 需要重新登录时请提供用户名密码

---

### 微信公众号发布配置
- Server: http://8.130.210.228:3000
- API Key: wenyan_8f3c1a9b_2026_publish_key

---

### Video Generation (文生视频)

**API 配置:**
```bash
--base-url "https://lnapi.com/v1/videos"
--api-key "sk-MHTKAfP4RiHQhGXvrx9tgt0BhZQPp7IUCpZyP5myFBh714Lb"
```

**快速使用:**
```bash
# 文生视频（16:9 横版）
python3 ~/.openclaw/workspace/skills/video-generation/scripts/video_gen.py \
  --base-url "https://lnapi.com/v1/videos" \
  --api-key "sk-MHTKAfP4RiHQhGXvrx9tgt0BhZQPp7IUCpZyP5myFBh714Lb" \
  --prompt "一只可爱的小狗在花园里玩耍"

# 竖版 9:16（抖音/小红书）
python3 ~/.openclaw/workspace/skills/video-generation/scripts/video_gen.py \
  --base-url "https://lnapi.com/v1/videos" \
  --api-key "sk-MHTKAfP4RiHQhGXvrx9tgt0BhZQPp7IUCpZyP5myFBh714Lb" \
  --prompt "一个女孩在跳舞" \
  --aspect-ratio "9:16"
```

**首帧生视频（本地图片）:**
```bash
python3 ~/.openclaw/workspace/skills/video-generation/scripts/video_gen.py \
  --base-url "https://lnapi.com/v1/videos" \
  --api-key "sk-MHTKAfP4RiHQhGXvrx9tgt0BhZQPp7IUCpZyP5myFBh714Lb" \
  --prompt "女人在介绍产品" \
  --image-file "~/Desktop/first_frame.jpg"
```

---

### MiniMax Image Generation (图片生成)

**API 配置:**
```bash
--api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU"
```

**快速使用:**
```bash
# 文生图（1:1 正方形）
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_image_gen.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --prompt "一只可爱的黄色蜜蜂在花丛中飞舞" \
  --aspect-ratio "1:1"

# 16:9 横版
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_image_gen.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --prompt "风景照片" \
  --aspect-ratio "16:9"

# 9:16 竖版（小红书/抖音）
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_image_gen.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --prompt "时尚女孩街拍" \
  --aspect-ratio "9:16"

# 生成 4 张图
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_image_gen.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --prompt "可爱猫咪" \
  --n 4

# 开启 prompt 自动优化
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_image_gen.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --prompt "beautiful landscape" \
  --prompt-optimizer
```

**支持的比例:** `1:1` `16:9` `4:3` `3:2` `2:3` `3:4` `9:16` `21:9`
**支持模型:** `image-01` `image-01-live`

---

### MiniMax TTS HD (语音合成)

**API 配置:**
```bash
--api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU"
```

**快速使用:**
```bash
# 基础用法（默认女声 happy）
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_tts.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --text "你好，欢迎使用 MiniMax 语音合成！" \
  --output /tmp/tts.mp3

# 调整语速和情绪
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_tts.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --text "今天天气真不错！" \
  --voice-id "male-qn-qingse" \
  --speed 1.2 \
  --emotion "happy" \
  --output /tmp/tts_male.mp3
```

**可用音色:** `female-tianmei`(甜美女声) `male-qn-qingse`(清涩男声) `male-badao`(霸道男声) `female-yujie`(御姐女声)
**可用情绪:** `happy` `sad` `neutral`
**支持模型:** `speech-2.8-hd` `speech-2.5` `speech-01`

---

### MiniMax Music Generation (音乐生成)

**API 配置:**
```bash
--api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU"
```

**快速使用:**
```bash
# 音乐生成（需提供歌词）
python3 ~/.openclaw/workspace/skills/video-generation/scripts/minimax_music.py \
  --api-key "sk-cp-jItCujjzcAmXgG2-EK7HfI8r2FpVhX7zZWcy-JXzGY3tZuai2luFQuodDLzbD3d_cQpXMWFwjnovu4aX7WicKJV_MSmvR2qQ4A4u9s4gbIafHn-KtuGssYU" \
  --prompt "欢快的流行音乐，吉他伴奏，轻快节奏" \
  --model "music-2.5" \
  --vocal \
  --lyrics "阳光照进窗户\n新的一天开始\n我们一起唱歌\n快乐每一天" \
  --output-dir /tmp
```

**注意:** `music-2.5` 模型需要提供歌词（--lyrics）
**支持模型:** `music-2.5`（需要歌词）
