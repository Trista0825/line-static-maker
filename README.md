# LINE 貼圖整理工具

純前端的 LINE 靜態貼圖整理工具：上傳圖片 → 自動去背、裁切、縮放、留邊 → 依 LINE Creators Market 規格命名，打包成 ZIP 下載。所有處理都在瀏覽器內完成，不會上傳圖片。

## 功能

- 多張圖片拖曳或選擇上傳，或把一整張排好的大圖依「列 × 欄」切割
- 自動裁掉透明空白，縮放到最大 370×320（寬高偶數），四周留邊（預設 10 px）
- 可選：從四邊去除白色／純色背景（容許度可調）
- 手動裁切：拖曳／縮放裁切框，可鎖定 370:320、1:1、96:74 等比例，即時預覽輸出尺寸
- 拖曳調整順序，檔名自動為 `01.png`、`02.png`…
- 任選一張產生 `main.png`（240×240）與 `tab.png`（96×74）
- 檢查張數（8／16／24／32／40）、單張 1 MB、ZIP 60 MB 上限

## 部署到 GitHub Pages

1. 把這個資料夾推到 GitHub repo
2. Repo → **Settings → Pages** → Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾 `/ (root)` → Save
3. 約一分鐘後網址為 `https://<帳號>.github.io/<repo 名稱>/`

## 規格來源

[LINE Creators Market 製作指南](https://creator.line.me/zh-hant/guideline/sticker/)。非 LINE 官方工具，提交前請以官方最新規定為準。
