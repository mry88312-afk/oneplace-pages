# oneplace-pages

一方 OnePlace 靜態網頁存放庫，透過 GitHub Pages 對外發布。

## 設定紀錄

- **GitHub Repo**：https://github.com/mry88312-afk/oneplace-pages
- **GitHub Pages URL**：https://mry88312-afk.github.io/oneplace-pages/
- **Branch**：main（根目錄 `/`）
- **建立日期**：2026-05-30

## 已發布頁面

| 檔案 | 說明 | URL |
|------|------|-----|
| `renewal_online_sop.html` | 續約線上簽約流程說明書 v0.2 | https://mry88312-afk.github.io/oneplace-pages/renewal_online_sop.html |

## 如何新增頁面

1. 將 HTML 檔案複製到 `C:\Users\mry88\oneplace-pages\`
2. 執行以下指令：

```powershell
cd C:\Users\mry88\oneplace-pages
git add .
git commit -m "add 新頁面名稱"
git push
```

3. 約 1-2 分鐘後，頁面會自動上線，網址為：
   `https://mry88312-afk.github.io/oneplace-pages/檔案名稱.html`

## 建立過程摘要

1. 安裝 GitHub CLI（`winget install GitHub.cli`）
2. 透過 `gh auth login --web` 登入 GitHub 帳號 `mry88312-afk`
3. 建立 public repo `oneplace-pages`
4. 初始化本機 git repo 於 `C:\Users\mry88\oneplace-pages\`
5. 複製 `renewal_online_sop.html` 並 push 到 main branch
6. 透過 GitHub API 啟用 GitHub Pages（source: main `/`）
