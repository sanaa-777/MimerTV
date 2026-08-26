# 📺📻 Famelack TV & Radio Complete Database

**Extracted from:** https://famelack.com/tv  
**Source:** IPTV-org (GitHub) — Open Source  
**Date:** 2026-08-27

---

## 📊 Summary

| Type | Countries | Channels/Stations |
|------|-----------|-------------------|
| 📺 TV | 170 | 6,885 |
| 📻 Radio | 218 | 26,928 |
| **Total** | **388** | **33,813** |

---

## 📁 Files Included

### Excel Files (Ready to use)
| File | Description | Size |
|------|-------------|------|
| `Famelack_TV_Channels.xlsx` | TV channels with stream links | ~486 KB |
| `Famelack_Radio_Stations.xlsx` | Radio stations with stream links | ~1.6 MB |

### JSON Files (For developers)
| File | Description | Size |
|------|-------------|------|
| `famelack_tv_database.json` | Full TV database (structured) | ~2.6 MB |
| `famelack_radio_database.json` | Full Radio database (structured) | ~XX MB |

### Markdown Files (For reading)
| File | Description |
|------|-------------|
| `famelack_tv_full_database.md` | TV channels organized by country |

---

## 📋 Excel Columns

Both Excel files contain:

| Column | Description |
|--------|-------------|
| # | Sequential number |
| Country Code | ISO country code (e.g., SA, AE, EG) |
| Country | Country name in English |
| Channel/Station Name | Name of the channel or station |
| Languages | Language codes (e.g., ara, eng, fra) |
| Stream URL(s) | Direct M3U8/HLS stream URLs |
| YouTube URL(s) | YouTube embed URLs (if available) |
| Geo Blocked | Yes/No — whether the stream is geo-restricted |
| Link | Direct link to Famelack page |

---

## 🎯 How to Use Stream URLs

### HTML5 Audio Player
```html
<audio controls>
  <source src="YOUR_M3U8_URL" type="audio/mpeg">
</audio>
```

### HLS.js Player (for M3U8 streams)
```html
<script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
<audio id="radio"></audio>
<script>
  const audio = document.getElementById('radio');
  const url = 'YOUR_M3U8_URL';
  
  if (Hls.isSupported()) {
    const hls = new Hls();
    hls.loadSource(url);
    hls.attachMedia(audio);
    hls.on(Hls.Events.MANIFEST_PARSED, () => audio.play());
  }
</script>
```

### Video.js Player
```html
<link href="https://vjs.zencdn.net/8.6.1/video-js.css" rel="stylesheet">
<video-js id="tv-player" controls>
  <source src="YOUR_M3U8_URL" type="application/x-mpegURL">
</video-js>
<script src="https://vjs.zencdn.net/8.6.1/video.min.js"></script>
```

---

## 🌍 Top 10 Countries by Channel Count

### TV Channels
| # | Country | Channels |
|---|---------|----------|
| 1 | United States | 1,435 |
| 2 | India | 508 |
| 3 | Russia | 301 |
| 4 | United Kingdom | 215 |
| 5 | Brazil | 192 |
| 6 | Chile | 185 |
| 7 | Italy | 181 |
| 8 | Dominican Republic | 172 |
| 9 | Canada | 167 |
| 10 | Germany | 165 |

### Radio Stations
| # | Country | Stations |
|---|---------|----------|
| 1 | United States | 4,100 |
| 2 | Germany | 3,099 |
| 3 | China | 1,595 |
| 4 | France | 1,448 |
| 5 | United Kingdom | 925 |
| 6 | Greece | 988 |
| 7 | Russia | 981 |
| 8 | Mexico | 911 |
| 9 | UAE | 845 |
| 10 | Brazil | 766 |

---

## ⚠️ Important Notes

1. **CORS Restrictions**: Some streams may not work directly from your website due to CORS policies. Solution: Use a server-side proxy.

2. **Geo-Blocking**: Streams marked with 🔒 (Geo Blocked = Yes) may not be accessible from all regions.

3. **Stream Availability**: Live streams may go offline temporarily. The data is regularly updated from the IPTV-org community.

4. **Legal**: These are publicly available streams. Famelack does not host any content. The data is sourced from the open-source IPTV-org project.

5. **Updates**: For the latest data, visit:
   - TV: https://github.com/famelack/famelack-data/tree/main/tv
   - Radio: https://github.com/famelack/famelack-data/tree/main/radio

---

## 📞 Contact

- **Famelack**: contact@famelack.com
- **IPTV-org**: https://github.com/iptv-org/iptv

---

*Database extracted automatically on 2026-08-27*
