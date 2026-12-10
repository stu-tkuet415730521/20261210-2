# 🏝️ 島嶼小鎮漫遊：GitHub Pages 靜態前端

這是可直接部署到 GitHub Pages 的靜態前端版本。保留低多邊形島嶼小鎮、名字輸入、衣服與帽子選擇、玩家頭頂名字、6 位無名字散步 NPC、右鍵視角、移動碰撞、30 秒東至西太陽、動態陰影、4 個打卡點、每站 4 題、集章 HUD，以及四站完成後太陽移到正上方並爆炸。

## 根目錄結構

```text
index.html
main.js
ui.js
README.md
mp.js（需要老師提供；原 ZIP 沒有，因此本 ZIP 不含此檔）
```

本 ZIP 不含 `server.js`、`package.json`、`public/`、Socket.IO client，也不需要 Node.js 或 Express。所有路徑都是相對路徑，適合 GitHub Pages 子路徑。

## GitHub Pages 部署

1. 將 ZIP 解壓縮，把上述根目錄內容上傳到 GitHub repository 的根目錄。
2. 請把老師提供的 **原始 `mp.js`** 放在與 `index.html`、`main.js`、`ui.js` 同一層。`mp.js` 必須由老師提供且不可修改；本次檢查發現原 ZIP 沒有 `mp.js`，所以沒有自行猜測或新增假的檔案。
3. 在 GitHub repository 開啟 **Settings → Pages**。
4. Source 選 **Deploy from a branch**，選擇要部署的 branch 與 `/ (root)`，按 Save。
5. 等待 GitHub Pages 完成部署，用 HTTPS 網址開啟頁面。

若老師的 `mp.js` 實際公開 API 或參數格式與指定格式不同，請以老師提供的 `mp.js` 公開 API／README 為準；不要修改 `mp.js`，只在前端呼叫其既有介面。

## 固定多人伺服器

`main.js` 使用以下固定設定：

```js
const SERVER_URL = 'https://cfchen58.synology.me:3443';
```

GitHub Pages 前端不能執行 Node.js、Express 或 `server.js`；它只負責提供靜態檔案。多人主機必須由老師維護的上述主機提供。

## MP API 整合

開始遊戲後，前端只透過老師提供且未修改的 `mp.js` 使用多人 API，不自行建立通訊層：

- `MP.connect(SERVER_URL, nickname, roleId)`：開始遊戲後連線。
- `MP.on('players', callback)`：接收其他玩家的位置、面向、暱稱與角色編號，建立遠端角色。遠端角色不建立 NPC 名字標籤。
- `MP.move(x, z, facing)`：玩家移動時約每 100 ms 節流傳送。
- `MP.chat(message)`：聊天輸入框送出訊息。
- `MP.progress(completedPoints, firstCorrectPoints)`：完成每個打卡點後更新進度；兩個欄位都是 0～4，完成單位為 4 個打卡點，每站仍有 4 題。
- `MP.send(type, payload)`：送出可選的 `appearance` 自訂訊息，提供暱稱與角色編號。
- `MP.onMessage(callback)`：接收聊天或老師廣播的自訂訊息；前端相容單一訊息物件或 `(type, payload)` 回呼格式。

`main.js` 對 `MP`、`MP.on`、`MP.onMessage`、各 API 都有防呆。若老師的 `mp.js` 尚未放入或尚未載入，HUD 會顯示「多人模組未載入」；連線期間會顯示「連線中」，遊戲仍可進行單機探索。

## 聊天與進度欄位

- 右下角聊天輸入框最多 120 字；送出時呼叫 `MP.chat(message)`。
- 本機 HUD 顯示四站集章數 `0 / 4`。
- 每完成一站的 4 題，呼叫 `MP.progress(completedPoints, firstCorrectPoints)`。
- `completedPoints` 是已完成打卡點數；`firstCorrectPoints` 是第一次就完成該站 4 題的打卡點數。
- 題目仍依地點分類：橘子公園（植物／土壤）、彩虹市集（買賣數學）、海島學校（中文）、海風碼頭（大氣），每站 4 題。

## HTTPS、憑證與 CORS 注意事項

- GitHub Pages 通常以 HTTPS 開啟，因此多人伺服器也必須提供有效、受瀏覽器信任的 HTTPS 憑證；自簽憑證或憑證網域不符時，瀏覽器可能阻擋連線。
- 老師主機的 HTTPS 憑證必須涵蓋 `cfchen58.synology.me`，且完整鏈結要被瀏覽器信任。
- 老師伺服器必須允許 GitHub Pages 的來源與其跨網域／跨來源連線政策；請確認 CORS、反向代理、WebSocket 或其替代傳輸的設定。
- 若瀏覽器主控台顯示 CORS、TLS、憑證或混合內容錯誤，這是主機或憑證設定問題，不要在前端新增 Socket.IO、WebSocket 或 `fetch` 連線程式。

## 操作

- 開始前必須輸入 1～16 個字元名字；可選衣服與帽子。
- WASD／方向鍵移動，左鍵點地自動前往，右鍵拖曳改變視角，滾輪縮放。
- 走入打卡點後回答 4 題；完成四站後太陽前往正上方並爆炸。

## 重要限制

不要把 `server.js` 放進 GitHub repository 或部署 ZIP。不要修改老師提供的 `mp.js`。`main.js` 與 `ui.js` 不含 Socket.IO client、自行建立的 WebSocket、`fetch` 或其他伺服器通訊程式；多人通訊只經由上述 MP API。
