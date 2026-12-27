# Handy168 靜態網站

## 本機預覽
直接用瀏覽器開啟 `index.html`。正式部署時會由 GitHub Pages 提供網站。

## 上載到 GitHub Pages
1. 登入 GitHub，建立一個新的 **Public** repository（例如 `handy168-website`）。
2. 將本資料夾內所有檔案及圖片上載到 repository 根目錄（不要只上載 ZIP）。
3. 在 repository 進入 **Settings → Pages**。
4. 在 **Build and deployment** 選 **Deploy from a branch**；Branch 選 `main`，資料夾選 `/(root)`，按 Save。
5. 等待部署完成，GitHub Pages 會顯示網站網址。一般格式為 `https://你的GitHub帳號.github.io/handy168-website/`。

## 連接自己的域名
1. 先在域名註冊商的 DNS 管理頁面新增記錄。
2. 根域名（例如 `example.com`）新增以下四個 A records，Host/Name 填 `@`：
   - `185.199.108.153`
   - `185.199.109.153`
   - `185.199.110.153`
   - `185.199.111.153`
3. `www` 新增 CNAME，Target/Value 填 `你的GitHub帳號.github.io`（不要加 repository 名稱）。
4. 回到 GitHub repository 的 **Settings → Pages → Custom domain**，輸入你的域名（例如 `www.example.com` 或 `example.com`）並 Save。
5. DNS 生效後，勾選 **Enforce HTTPS**。DNS 更新可能需要一段時間。
6. 建議同時設定根域名及 `www`，並以 GitHub Pages 設定的主要域名作為正式網址。

## 發佈前必須修改
- 在 `index.html` 搜尋 `YOUR-EMAIL@example.com`，換成公司電郵。
- 將電話／WhatsApp 文字換成實際聯絡方式；如要 WhatsApp 按鈕，使用 `https://wa.me/國際電話號碼`（不含 +、空格或符號）。
- 核對服務項目、服務地區、營業時間及所有服務承諾是否符合公司實際情況。
- 可按需要更換 `logo-handy168.jpeg` 及 `handy168-banner.jpeg`。
