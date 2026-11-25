# 地主稅費試算

都更換屋後地主負擔的房屋稅、地價稅、契稅、土地增值稅、房地互易稅試算工具（PWA，可加到手機主畫面、離線使用）。

## 上傳到 GitHub Pages
1. 在 GitHub 建一個新的 repository（例如 `landowner-tax`）。
2. 把這個資料夾裡全部的檔案上傳到 repository 根目錄（`icons` 資料夾要一起）。
3. 到 Settings → Pages，Source 選 `Deploy from a branch`，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
4. 約 1 分鐘後，網址會是 `https://你的帳號.github.io/landowner-tax/`。

## 加到手機主畫面
- iPhone：用 Safari 開網址 → 分享 → 加入主畫面。
- Android：用 Chrome 開網址 → 右上選單 → 加到主畫面／安裝應用程式。

## 注意
- 「溫州公園」32 戶內建在檔案裡，任何裝置打開都有。
- 自己新增或修改的資料只存在該支手機的瀏覽器，換手機不會同步；清除瀏覽器資料會不見。
- 改版後上傳新的 `index.html`，並把 `sw.js` 裡的 `VERSION` 改成 `ltc-v2`、`ltc-v3`…，手機才會抓到新版。
- 本工具僅供預估參考，實際稅費依產權移轉當時之稅令規定及主管機關核定為準。
