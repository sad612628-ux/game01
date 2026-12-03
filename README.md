# 幸運遊戲館

純前端的小型遊戲網站，包含拉霸、擲硬幣和猜大小。遊戲使用虛擬籌碼，不涉及เงินจริง交易。

## 本機開啟

- Windows：雙擊 `start_game.bat`，或直接用瀏覽器開啟 `index.html`。
- Python/Tkinter 舊版：執行 `python game.py`（此版本不會用於網頁部署）。

## 部署到 GitHub Pages

1. 在 GitHub 建立一個 repository，將本資料夾中的專案檔案上傳。
2. 開啟 repository 的 **Settings → Pages**。
3. 在 **Build and deployment** 選擇 **Deploy from a branch**。
4. Branch 選 `main`、資料夾選 `/(root)`，按 **Save**。
5. 等待部署完成後，在同一頁取得網站網址。

網站首頁是根目錄的 `index.html`，不需要安裝套件或啟動伺服器。
