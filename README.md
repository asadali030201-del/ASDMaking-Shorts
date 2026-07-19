# 🎬 Shorts Creator PWA v2.0

**100% offline** app jo long videos ko TikTok-style 9:16 vertical shorts mein convert karti hai. Mobile mein install ho jati hai bilkul APK ki tarah!

---

## 🆕 What's New in v2.0

- ✅ **Download Fixed** — Multiple fallback methods (anchor, window.open, iframe) for reliable download on all devices
- ✅ **Fast Processing** — 3 speed modes: Standard, Fast, Ultra Fast
- ✅ **iOS Audio Fixed** — AudioContext created inside user gesture for proper iOS Safari support
- ✅ **Failure Isolation** — Agar ek short fail ho jaye to baqi continue karte hain
- ✅ **Thumbnail Previews** — Har short ka first-frame thumbnail dikhta hai
- ✅ **Smaller Chunks** — 20-45 second shorts (instead of 60), faster processing
- ✅ **Better Error Messages** — Clear feedback on what went wrong
- ✅ **Toast Notifications** — Download confirmations

---

## 📱 Features

- ✅ **100% Offline** — No internet, no server, no upload
- ✅ **Auto Split** — Video auto-split into shorts
- ✅ **9:16 Vertical** — Perfect TikTok/Reels/YouTube Shorts size
- ✅ **3 Speed Modes** — Quality vs Speed balance
- ✅ **Auto Effects** — Fade in/out, brightness/contrast/saturation boost
- ✅ **Audio Included** — Original audio preserved with fade
- ✅ **Reliable Download** — Multiple download fallbacks for all browsers
- ✅ **Thumbnail Previews** — See first frame of each short
- ✅ **Failure Resilience** — One bad chunk won't stop the rest
- ✅ **Auto Cleanup** — "Clear All" button deletes all temp data
- ✅ **Install as App** — Add to Home Screen, works like native app

---

## ⚡ Speed Modes

| Mode | Chunk Size | Resolution | Bitrate | Best For |
|------|-----------|------------|---------|----------|
| **Standard** | 45 sec | 540×960 | 2.8 Mbps | Best quality |
| **Fast** | 30 sec | 480×854 | 1.8 Mbps | Good balance |
| **Ultra Fast** | 20 sec | 360×640 | 1.2 Mbps | Quick previews |

---

## 🚀 How to Use (Mobile)

### Method 1 — Direct File Open (Simple)

1. **`shorts-creator-pwa.zip`** file apne mobile mein transfer karein
2. Zip extract karein
3. `index.html` ko **Chrome browser** mein open karein
4. Video select karein → Speed choose karein → Convert → Download!

⚠️ **Note:** Direct file open karne se PWA install nahi hoti — sirf browser mein chalti hai.

### Method 2 — Install as PWA (Recommended) ⭐

1. **Free hosting** par upload karein:
   - **[Netlify Drop](https://app.netlify.com/drop)** — Zip drag-and-drop, instant URL
   - **[GitHub Pages](https://pages.github.com/)** — Free forever
   - **[Vercel](https://vercel.com/)** — Free forever

2. Upload ke baad aap ko ek URL milega

3. Mobile mein URL kholein Chrome ya Safari mein

4. Browser aap ko **"Install App"** ya **"Add to Home Screen"** offer karega

5. Install karein → App home screen par aa jaye gi!

---

## 🎯 Quickest Way — Netlify Drop (2 minutes)

1. Browser mein kholein: **https://app.netlify.com/drop**
2. `shorts-creator-pwa` folder drag karke drop karein
3. Instant URL milega
4. Mobile mein URL kholein → Install karein
5. App ready! Offline chalegi!

---

## 📂 File Structure

```
shorts-creator-pwa/
├── index.html          # Complete app (UI + video processing + all logic)
├── manifest.json       # PWA metadata
├── sw.js               # Service worker v2 (offline support)
├── icon-192.png        # App icon (small)
├── icon-512.png        # App icon (large)
└── README.md           # This file
```

**Total size: ~320 KB** — Super lightweight!

---

## 🎬 How Video Processing Works

```
Input: Any video file (mp4, mov, webm, etc.)
         ↓
Read video duration
         ↓
Split into chunks (20-45 sec depending on speed mode)
         ↓
For each chunk (in sequence):
  ├── Seek to start time
  ├── Center crop to 9:16 aspect ratio
  ├── Scale to target resolution
  ├── Brightness +4%, Contrast +6%, Saturation +10%
  ├── Fade in/out effect (0.3s)
  ├── Preserve original audio
  └── Encode as WebM (VP9/VP8 + Opus)
         ↓
Generate first-frame thumbnail
         ↓
User taps Download → saves to phone
```

---

## 🐛 Download Troubleshooting

**Q: Download button kaam nahi kar raha?**
- App automatic 3 tarikon se download try karegi:
  1. Direct anchor download (most browsers)
  2. New window open (iOS Safari)
  3. Iframe fallback (last resort)
- Agar phir bhi na ho to: Chrome use karein, ya "Request Desktop Site" enable karein

**Q: iOS par download nahi ho raha?**
- iOS Safari mein "Downloads" button top-right corner mein check karein
- Ya Files app mein ja ke "Downloads" folder check karein
- WebM files iOS mein support hain lekin Photos app mein nahi dikhti — Files app mein jaen

**Q: Processing bohot slow hai?**
- **Ultra Fast** mode select karein — 3x faster
- Choti video try karein (1-2 minute)
- Background apps band karein

**Q: Audio nahi aa raha?**
- Kuch videos ka audio codec supported nahi hota
- mp4 videos best kaam karti hain
- iOS par pehli baar allow audio prompt a sakta hai

---

## 🔧 Customization

`index.html` mein ye change kar sakte hain:

- **SPEED_PRESETS** (~line 390): chunk durations, resolutions, bitrates customize karein
- **Effects** (~line 680): `filter = 'brightness(1.04) contrast(1.06) saturate(1.1)'` — color settings
- **Max shorts**: `Math.min(15, ...)` — change 15 to any number

---

## ✅ Compatibility

| Platform | Support |
|----------|---------|
| Android Chrome | ✅ Full — installs as PWA |
| Android Firefox | ✅ Full |
| iOS Safari | ✅ Full (with download caveats) |
| Desktop Chrome/Edge | ✅ Full — for testing |

---

**100% Offline • No Server • No Upload • Free**
