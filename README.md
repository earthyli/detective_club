
# 探偵俱樂部 Web Demo（可直接部署 GitHub Pages）

這個資料夾包含：
- `index.html`：遊戲引擎（純前端，無框架依賴）
- `story.json`：劇情（可自行擴充分支）
- `assets/`：圖片資源（目前為佔位圖，請替換為你用 Google AI Studio 生成的圖片）

## 使用方法
1. 把整個資料夾上載到你的 GitHub repo（例如 `detective-club`）。
2. 進入 repo：**Settings → Pages → Branch 選擇 `main`，資料夾選擇 `/root` → Save**。
3. 等待 1 分鐘左右，網站將會出現在：`https://<你的帳號>.github.io/detective-club/`

## 更換圖片
將你生成的圖檔放入 `assets/`，並用以下檔名覆蓋（或修改 `story.json` 對應檔名）：
- 背景：`bg_japan.jpg`, `bg_room.jpg`, `bg_police.jpg`, `bg_dark.jpg`
- 角色：`detective.png`, `butler.png`, `maid.png`（建議 PNG 透明背景）
- UI：`dialogue_box.png`, `choice_button.png`, `choice_button_hover.png`（可選）

## 擴展劇情
- 打開 `story.json`，新增節點：
  ```json
  "new_scene": {
    "text": "這是新場景。",
    "background": "bg_room.jpg",
    "character": "detective.png",
    "choices": [
      { "text": "回到開始", "next": "start" }
    ]
  }
  ```
- 然後在其他節點的 `choices` 中指向 `"next": "new_scene"` 即可。

## 常見問題
- **圖片顯示不出來**：請確保 `story.json` 的檔名與 `assets/` 實際檔名完全一致（大小寫也要一致）。
- **story.json 沒載入**：GitHub Pages 啟動前端快取，可在網址加上 `?_=` 參數避免快取，例如 `story.json?_=123`（已在程式碼自動加上）。
