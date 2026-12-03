# 旗幟示意圖（應用示意）素材

`make-mockups.py` 部署時用這個資料夾畫旗幟內頁的三張示意圖（隨風飄揚、室內懸掛、垂直懸掛）。

| 檔案 | 內容 |
|---|---|
| `render.js` | 畫圖的程式（three.js，從 CDN 載入）。取景、背景、材質的數值都在檔案開頭。 |
| `render.html` | 給 `make-mockups.py` 用的空頁，只載入 `render.js`。 |
| `index.html` | 獨立網站：上傳旗幟圖，在瀏覽器裡產生三張示意圖並下載（浮水印可關）。整個資料夾就是網站，用任何靜態伺服器開即可。 |
| `tsubaki-white.png` | 網站的浮水印與 favicon。 |
| `shapes/*.json` | 三種懸掛的布料形狀與鏡頭方向，是在微調工具裡模擬後定格存下的，這裡只重畫不再模擬。 |
| `look.json` | 光線與材質設定（主光方位、環境光、曝光等）。室內懸掛沿用隨風飄揚的設定。 |
| `bg/`、`fabric/` | 背景照片與布料掃描，出處見下表。 |

## 出處與授權

| 檔案 | 來源 | 授權 |
|---|---|---|
| `bg/sky-wave.jpg` | Poly Haven HDRI「Kloofendal 48d Partly Cloudy (Pure Sky)」裁切 — https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky | CC0 |
| `bg/curtain-indoor.jpg` | Pexels — https://www.pexels.com/photo/13005087/ | Pexels License（可免費使用，不可原樣轉售） |
| `bg/sky-banner.jpg` | WordPress Photos — https://wordpress.org/photos/photo/78468eea26/ | CC0 |
| `fabric/bi_stretch_*.jpg` | Poly Haven 材質「Bi-Stretch」— https://polyhaven.com/a/bi_stretch | CC0 |

照片都縮小到 1400px、布料縮到 1024px 再放進來。換照片時記得更新這張表。
