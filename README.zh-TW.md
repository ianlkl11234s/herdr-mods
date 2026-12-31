# herdr-mods

**把你的 AI agent 變成海龜來看，重開機後再把它們接回來。**

給 [Herdr](https://herdr.dev) 桌面版的兩個 mod（附加功能），在 macOS 的 Herdr 0.1.16 上開發和測試。

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/herdr-mods/issues)

| Mod | 能做什麼 |
|---|---|
| [**aquarium（水族館）**](aquarium/) | 終端機下方的像素海底。每個 agent 是一隻海龜：工作時游泳、完成時浮上水面、閒置時睡在沙上；卡住等你處理時，會有鯊魚游過來。你可以餵海龜，偶爾有魚群和遠方的鯊魚經過。 |
| [**agent-restore（重開機接回）**](agent-restore/) | 重開機後把 Claude Code agent 接回來。它記下每個 agent 的啟動參數、設定資料夾和 session 編號，重開機後在右側面板列出被中斷的 agent，一鍵在原本的終端機用原本的參數和帳號接回。 |

<p>
  <img src="aquarium/preview.png" alt="水族館畫面" width="720"><br>
  <img src="agent-restore/preview.png" alt="重開機接回的清單畫面" width="360">
</p>

## 安裝

每個資料夾都照 herdr.dev 作品庫的格式放：`mods/<名稱>/`、`RECIPE.md`（讓 agent 能照著重做的說明）和 `preview.png`。

- **請你的 Herdr agent 幫忙：** 跟它說「Add the mod at https://github.com/ianlkl11234s/herdr-mods/tree/main/aquarium」（另一個是 `agent-restore`）。
- **自己動手：** 把 `<資料夾>/mods/<名稱>/` 複製到 `~/.config/herdr-app/mods/`，把該 mod 的 `README.md` 列出的 block 加進版面，再執行 `herdr-app check ~/.config/herdr-app/mods/<名稱>`。

安裝前請先讀各 mod 的 README。**agent-restore 會執行 `hc` 和系統指令、讀取 Claude Code 的 session 檔和對話紀錄，並在你的終端機輸入 `claude --resume …`。** 它的 README 寫明做了什麼、為什麼。

介面預設是英文。在 block 的 props 加 `"lang": "zh-TW"` 會顯示繁體中文。

## 怎麼做到的

- **游泳交給 app：** 每一格都重畫太浪費。[`sea.js`](aquarium/mods/aquarium/sea.js) 只決定每隻海龜要去哪、花多久，移動的動畫由 Herdr 播放。有東西在變化時，計時器每 2 秒看一次，否則每 10 秒一次。
- **鯊魚的距離代表你讓它等多久：** 過了 1、3、6、10 分鐘會越靠越近。[`main.js`](aquarium/mods/aquarium/main.js) 會存下每個狀態開始的時間，重新載入也不會從頭算。
- **分辨重開機和 `/exit`：** 兩種情況終端機裡都沒有 Claude Code 了。[`bar.js`](agent-restore/mods/agent-restore/bar.js) 比對終端機 shell 的程序編號，換了代表終端機被復原過。這個判斷規則沿用 [VladTemp27/herdr-mods](https://github.com/VladTemp27/herdr-mods)。
- **重組啟動指令：** [`core.js`](agent-restore/mods/agent-restore/core.js) 保留你原本的啟動參數，拿掉會指向別的 session 的參數和第一句提示，再加上 `--resume`，舊任務就不會重送一次。
- **打字前先檢查：** 同一個 session 不能在別處執行中。[`core.js`](agent-restore/mods/agent-restore/core.js) 除了看程序編號，還比對程序啟動時間。終端機也必須是閒置的 shell（這項檢查改寫自 VladTemp27/herdr-mods）。

## 安裝前請先知道

- **agent-restore 只支援 macOS。**
- **它還沒經過真的重開機。** 目前的測試方式是強制結束某個終端機的 shell，Herdr 對這種情況的處理和程式遺失相同。測過和沒測過的項目列在它的 README。
- **它會在你的電腦上存幾段對話文字**，讓你在清單上認得出是哪個 agent。

## 致謝與授權

[MIT 授權](LICENSE)。agent-restore 有部分內容改寫自 [VladTemp27/herdr-mods](https://github.com/VladTemp27/herdr-mods)，另有寫法沿用 [Herdr Desktop 內建 mod](https://github.com/herdrdev/herdr-app)，兩者都是 [Apache License 2.0](LICENSES/Apache-2.0.txt)。aquarium 的靈感來自 adamentwistle 的 Woolhill mod。細節見 [NOTICE](NOTICE)。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
