# 廖彥婷 作品集 Portfolio

線上翻頁式作品集（A4 直式，18 頁）。純靜態網站，不需要任何伺服器程式。

## 檔案結構

```
index.html        主程式（版面、互動、動畫）
content.js        內容預設值（備援用）
content.json      實際顯示的內容 ← 要改文字改這個
images/           所有圖片與影片
fonts/            字體檔
lib/              翻頁函式庫
.nojekyll         讓 GitHub Pages 原樣輸出靜態檔
```

## 發布到 GitHub Pages

1. 在 GitHub 建立一個新的 repository（Public）。
2. 把這個資料夾裡**所有檔案**上傳到 repository 根目錄
   （`index.html` 必須在最外層，不要多包一層資料夾）。
3. 進入 repository 的 **Settings → Pages**。
4. Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
5. 等 1–2 分鐘，網址會是：
   `https://<你的帳號>.github.io/<repository 名稱>/`

## 修改內容

網頁上按「編輯內容」可以直接改文字，改完按「匯出 content.json」下載檔案，
再把下載到的 `content.json` 上傳覆蓋 repository 裡的同名檔案即可。

## 注意

- `images/` 裡的影片約 17MB，上傳會比較久，屬正常。
- 影片的段落跳播需要伺服器支援 Range 請求，GitHub Pages 支援，可正常使用。
