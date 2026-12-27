# South Star Xelerator

靜態稿。ssxelerator.com 目前仍由 Gamma 提供，這個 repo 不切網域。

標誌取自 2015-08-20 的 CI 板 `ssx_vi_0820` 上半部的字標。色票 #F26721。板子下半的舊網頁、名片、基金說明和團隊欄沒有放進來。

## 多語頁面與分享卡片

根目錄的 `*.html` 是繁中原稿；`zh-hans/`、`en/`、`ja/` 由產生器輸出，不要手改。
改過任何 `*.html`、`site.js` 的文案或 `tools/share-meta.json`（頁面標題、描述、分享圖）後執行：

    node tools/build-i18n.js
    node tools/build-i18n.js --check   # 確認產出是最新的

分享圖在 `assets/share/`（1200x630）。canonical 與 OG 網址指向 GitHub Pages 預覽站；
換網域時改 `tools/build-i18n.js` 的 `BASE` 後重跑。
