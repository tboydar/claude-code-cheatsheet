# Claude Code 速查表

一個以繁體中文製作的 Claude Code 單頁速查表，整理最佳實踐、常見踩坑對照、常用 Slash Commands，以及 Token 費用提示。網站以 Astro 建置為靜態頁面，適合部署到 Zeabur 或其他靜態網站平台。

## 功能亮點

- **繁體中文內容**：以繁體中文說明 Claude Code 的使用習慣與注意事項。
- **單頁速查設計**：將最佳實踐、錯誤對照、指令表與費用提示集中在同一頁。
- **靜態網站架構**：使用 Astro 產生靜態 HTML，不需要後端服務或資料庫。
- **響應式版面**：內建小螢幕樣式，桌上型與行動裝置都能瀏覽。
- **Zeabur 部署設定**：附 `zbpack.json`，可用既有設定建置並輸出靜態網站。

## 技術棧

- [Astro](https://astro.build/) 5
- TypeScript（使用 Astro 的 strict tsconfig）
- Bun（依 `bun.lock` 鎖定相依版本）
- Zeabur / zbpack（靜態網站部署設定）

## 快速開始

### 需求

- Bun 1.x

### 安裝相依套件

```bash
git clone https://github.com/tboydar/claude-code-cheatsheet.git
cd claude-code-cheatsheet
bun install
```

### 啟動開發伺服器

```bash
bun run dev
```

Astro 預設會在本機開啟開發伺服器（通常是 `http://localhost:4321`），實際網址以終端機輸出為準。

### 建置正式版本

```bash
bun run build
```

建置結果會輸出到 `dist/`。

### 預覽建置結果

```bash
bun run preview
```

## 專案結構

```text
.
├── public/
│   └── favicon.svg          # 網站圖示
├── src/
│   ├── layouts/
│   │   └── Layout.astro     # 全站 HTML shell、metadata 與全域樣式
│   └── pages/
│       └── index.astro      # 速查表內容、頁面結構與區塊樣式
├── astro.config.mjs         # Astro 設定
├── package.json             # scripts 與 Astro 相依套件
├── tsconfig.json            # TypeScript 設定
├── zbpack.json              # Zeabur/zbpack 靜態部署設定
└── bun.lock                 # Bun lockfile
```

## 內容與設定說明

- **速查表內容**：最佳實踐、踩坑對照與 Slash Commands 分別定義在 `src/pages/index.astro` 開頭的 `tips`、`donts`、`commands` 陣列。
- **網站標題與描述**：HTML `<title>` 由頁面傳入 `Layout.astro`；meta description 定義在 `src/layouts/Layout.astro`。
- **Astro 設定**：`astro.config.mjs` 目前使用預設設定，沒有額外 integrations。
- **部署設定**：`zbpack.json` 指定 `bun run build` 作為建置指令，並將 `dist/` 作為靜態輸出目錄。

## 部署

此專案會建置成純靜態網站。部署時只需要：

1. 執行 `bun install` 安裝相依套件。
2. 執行 `bun run build` 產生 `dist/`。
3. 將 `dist/` 作為靜態網站輸出。

若部署到 Zeabur，可直接使用 repo 內的 `zbpack.json` 設定。

## 常見問題

### 如何新增或修改速查表內容？

編輯 `src/pages/index.astro` 上方的資料陣列：

- `tips`：最佳實踐卡片
- `donts`：踩坑做法與高效做法對照
- `commands`：Slash Commands 與分類

### 這個網站需要後端或資料庫嗎？

不需要。目前內容直接寫在 `src/pages/index.astro`，Astro 建置後會輸出靜態檔案。

### 可以用 npm 或 pnpm 嗎？

repo 內提供的是 `bun.lock`，且 `zbpack.json` 的建置指令使用 `bun run build`；為了和既有部署設定一致，建議使用 Bun。

### 指令內容一定是最新的嗎？

Claude Code 的功能與指令可能更新。調整內容前，建議對照 [Claude Code 官方文件](https://docs.anthropic.com/en/docs/claude-code)確認。
