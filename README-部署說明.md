# 東京旅遊 Wiki（Quartz 公開版）

Obsidian LLM Wiki 的公開網站版，只含 Wiki 87 頁 + 首頁，不含 Clippings 原文與內部文件（AGENTS/log）。
站名「東京旅遊 Wiki」、介面 zh-TW、搜尋/反向連結/關係圖已開啟。
`quartz.config.yaml` 的 `baseUrl` 目前是 placeholder（tokyo-wiki.pages.dev），部署後改成實際網域再重新部署一次。

## 本機預覽
```bash
npm install
npx quartz build --serve   # http://localhost:8080
```
需求：Node 22+、npm 10.9.2+。

## 部署到 Cloudflare Pages（免費）
1. 把這個專案推到一個新的公開 GitHub repo（例如 `tokyo-wiki`；不要用私人 obsidian-vault）。
2. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git，選該 repo 並授權。
3. Build 設定：Build command `npx quartz build`，Build output directory `public`，Node 版本 22（環境變數 `NODE_VERSION=22`）。
4. Deploy 後得到 `https://<專案名>.pages.dev`；把 quartz.config.yaml 的 baseUrl 改成該網域，push 後自動重建。
5. 之後每次 push 到該 repo，Cloudflare Pages 自動重新建站。

## 之後自動更新
- Wiki 本體仍在私人 repo klchenhs/obsidian-vault 維護（clip → Muse 更新 wiki）。
- 每次 wiki 更新後，由 Muse 把最新 Wiki 頁面同步到公開 repo 的 `content/`（排除 AGENTS/log、sources 死連結轉純文字），push 後 Cloudflare 自動重建，網站即更新。
- 不要把 Clippings/ 原文放進公開 repo（版權）。

## 內容更新原則
- `content/index.md` 是首頁（分類索引）；7 個分類資料夾：地區/景點/美食/購物/交通/主題/行程。
- 價格、營業時間、活動日期依來源文章，出發前請再確認（頁面內已註明）。
