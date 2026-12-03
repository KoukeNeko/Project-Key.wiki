# macOS 與 Windows 平台細節

## macOS

### 設定 App 與通知機制

- `~/Applications/Project Key 設定.app`（bundle ID：`org.projectkey.Settings`）獨立於輸入法執行，即使輸入法未加入或未執行亦可開啟修改設定，直接寫入輸入法的 `NSUserDefaults`（`org.projectkey.inputmethod.ProjectKey`）。
- 清除選字紀錄時，設定 App 先刪除 `personal.txt` 與 `choices.txt`，再透過 distributed notification 通知輸入法清空記憶體中的紀錄；下載新模型後亦透過通知請輸入法重新載入。
- 「更新到」會下載最新 zip、核對 SHA-256、取代 `~/Library/Input Methods/ProjectKey.app` 並重新開啟輸入法（設定 App 本身不隨之更新）。

### 建置選項與開發工具

- 語音輸入：以 `PROJECTKEY_LLAMA=<llama.cpp 路徑> platforms/macos/build.sh` 建置可納入語音模型支援（發行版以 `LLAMA_RELEASE` 建置）。
- 預覽工具：`ProjectKey --preview <資料夾>` 將候選視窗的多個狀態繪製為 PNG 供設計檢查。
- 自我測試：`ProjectKey --selftest` 檢查模型載入與基本組字。
- 目前本機建置為單一架構（ad-hoc 簽章）；發行版以 Developer ID 簽章並經公證。

---

## Windows

### 架構與 Windows 11 外觀

- **雙程序架構**：TSF 文字服務（`ProjectKey.dll`）載入於每個 App 中，透過具名管道（named pipe）連線至每位使用者一個的引擎伺服器（`ProjectKeyServer.exe`），讓所有 App 共用語言模型、選字紀錄與中英狀態，並讓沙盒 App 也能由伺服器啟動設定視窗。
- **Windows 11 外觀與材質**：DWM 圓角 8px、1px 外框、選取膠囊圓角 4px、微軟正黑體 19px；支援 Acrylic、Mica 與 Mica Alt 三種系統材質。視窗在備妥材質前先隱形（cloak），並於使用之間保持隱形以避開材質閃爍；開啟與收起以分層視窗淡入淡出。深淺色跟隨系統 App 模式（`AppsUseLightTheme`），系統強調色讀取 `AccentColorMenu`。
- **TSF 與傳統 App 差異**：
  - 組字中輸入非注音亦非標點的字元時，送出組字並由輸入法直接輸入該字元（因 TSF 不會再送回已判定交由 App 的按鍵）。
  - 透過 IMM32 相容層運作的傳統 Win32 文字框不向 TSF 提供文件內容，因此無法提供游標前文字與英文轉注音預覽。
  - 候選字同時以 `ITfCandidateListUIElement` 提供給自行繪製介面的 App（如全螢幕遊戲）與觸控鍵盤。
- **自我測試**：`ProjectKeyServer.exe --selftest` 檢查安裝的模型能否載入並打出「今天」，成功時結束代碼為 0。

### 測試腳本

`platforms\windows\build.ps1` 會執行 `ComposerTest`、`ControllerTest` 與 `ProtocolTest`。安裝後於已解鎖桌面可另行執行：

- `platforms\windows\Tests\ServerTest.ps1`：直接透過 pipe 對伺服器輸入整句、選字並送出。
- `platforms\windows\Tests\TypingTest.ps1`：開啟 WPF（或 `-Kind winforms`）文字框模擬輸入並截圖至 `build\shots`（`-Flip` 測試底部翻轉）。
- `platforms\windows\Tests\BrowserTest.ps1`：於 Edge 測試 Chromium 略過 TSF 測試階段直接呼叫 `OnKeyDown`/`OnKeyUp` 的路徑。
- `platforms\windows\Tests\RestoreKeyboard.ps1`：將目前工作階段鍵盤切回英文（美國）。
