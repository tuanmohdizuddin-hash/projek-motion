# projek-motion

Video motion graphics dibina dengan [HyperFrames](https://github.com/heygen-com/hyperframes): tulis HTML + animasi (GSAP), render jadi MP4.

## Skill Claude yang dipasang (`.claude/skills/`)

| Skill | Guna untuk |
|---|---|
| `hyperframes` | Baca dulu: cara buat, animasi dan render video |
| `hyperframes-cli` | Arahan CLI: init, check, preview, render |
| `hyperframes-registry` | ~450 blok siap: transisi, tajuk kinetik, caption, carta, 3D |
| `media-use` | Muzik, SFX, imej, voiceover, colour grade |
| `reverse-any-video` | Bina semula video sedia ada sebagai projek boleh edit |
| `style-sampling` | Buat episod baru dalam gaya explainer yang terbukti |

## Pasang di PC sendiri

Perlu Node.js >= 22.19 dan FFmpeg.

```bash
npm install -g hyperframes
hyperframes doctor
```

## Mula projek video

```bash
hyperframes init video-saya --example warm-grain --non-interactive
cd video-saya
hyperframes preview                       # studio dalam browser
hyperframes check                         # semak layout & animasi
hyperframes render -o output.mp4          # render MP4
```

Saiz potret TikTok/Reels: tambah `--resolution portrait` (1080x1920) semasa `init`.

Kemas kini CLI + skill: `hyperframes update --yes`
