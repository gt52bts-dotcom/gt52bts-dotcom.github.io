# 王冠婷 Cleo Wang — Personal Portfolio

個人作品集網站 · 圓潤動態風格

---

## 部署到 GitHub Pages 完整步驟（給 gt52bts-dotcom）

### 方式 A：用網頁拖拉(最簡單,不用裝任何東西)

1. 登入 GitHub: https://github.com/gt52bts-dotcom
2. 點右上 `+` → **New repository**
3. Repository name 填:`gt52bts-dotcom.github.io`(這個名字一定要這樣,不能換)
4. 設成 **Public**,不要勾任何 README 選項
5. 點 **Create repository**
6. 在 repo 頁面點 **uploading an existing file** 連結
7. 把這整個 portfolio 資料夾裡的 `index.html` 跟 `images/` 資料夾**整個拖**進去
8. 下面 commit message 隨便寫,點 **Commit changes**
9. 進 repo 的 **Settings** → 左邊選 **Pages**
10. Source 選 `Deploy from a branch`,Branch 選 `main` → `/ (root)` → **Save**
11. 等 1–2 分鐘,你的網站就在: **https://gt52bts-dotcom.github.io**

### 方式 B:用 Git 指令(如果你電腦有裝 Git)

```bash
# 在 portfolio 資料夾裡開啟終端機,然後:
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/gt52bts-dotcom/gt52bts-dotcom.github.io.git
git push -u origin main
```

然後一樣去 Settings → Pages 啟用就好。

---

## 本地預覽

雙擊 `index.html` 用瀏覽器打開就能看,完全不用裝任何東西。

## 檔案結構

```
portfolio/
├── index.html          # 主檔案(全部內容都在這)
├── images/
│   ├── profile.jpg     # 個人照
│   ├── stk.jpg         # AWS / AIS 架構圖
│   ├── solidworks.jpg  # SolidWorks 機構作品
│   ├── ai900.jpg       # Microsoft AI-900 證照
│   └── aws-cp.jpg      # AWS Cloud Practitioner 證照
└── README.md
```

## 想自己改

- **改文字**:直接編輯 `index.html`,所有內容都在 HTML 標籤裡
- **換圖片**:把 `images/` 裡的檔案換掉,檔名保持一致
- **換配色**:在 `<style>` 開頭的 `:root` 區塊改 CSS 變數
  - `--pink: #FF1F8E`
  - `--green: #C8FF1F`
- **改圓角程度**:同一個 `:root` 區塊有 `--r-sm`、`--r-md`、`--r-lg`、`--r-xl`、`--r-pill` 五個變數可調

## 之後可以加的東西

- [ ] 自訂網域(如 `cleowang.dev`,Settings → Pages → Custom domain)
- [ ] AIS 暗船偵測 GitHub repo 連結
- [ ] 作品集 PDF 下載按鈕
