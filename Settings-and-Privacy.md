# 設定、隱私與本機資料

## 側欄式設定（macOS、Windows、Linux）

桌面版設定視窗以側欄分為八頁，大多數設定於下一次組字時生效（Linux 立即寫入 Fcitx5 設定）：

1. **輸入方式**：選擇輸入方式（注音、拼音、雙拼）與鍵盤排列或方案；「簡體中文」群組可啟用簡體輸出、另選簡體專用鍵盤排列與繁簡切換鍵。
2. **中英與全形**：英文模式開關（關閉時無法切至英文）、`Caps Lock` 切換中英（預設關閉）、單按 `Shift` 切換中英、`Shift+Space` 切換全形、各 App 分開記住中英與全形（預設關閉）。
3. **打字**：省略聲調（預設關閉）、簡拼（預設關閉）、近似音（預設關閉）、聯想詞（預設關閉）、`Tab` 英文轉注音與注音轉英文（預設開啟）。
4. **語音輸入**（以 llama.cpp 建置時顯示）：語音輸入開關、語音模型（Qwen3-ASR 0.6B，約 1 GB）下載／移除，Linux 另可設定語音輸入鍵。
5. **候選視窗**：
   - 外觀：自動（預設，跟隨系統深淺色）、淺色、深色，以及各平台原生材質（macOS 26+ Liquid Glass、Windows 11 Acrylic／Mica／Mica Alt、Linux 合成器模糊）。
   - 主題色：青綠（預設）、藍、紫、粉、橘、綠、石墨、跟隨系統強調色、自訂顏色（過亮時自動調暗以確保白字對比清晰）。
   - 輸入時與選字時的整句預覽：永遠／有可疑字時（預設）／關閉。
6. **選字**：選字位置（游標後或游標前）、每列欄數（6 至 9，預設 6）、選完跳到下一個可疑處（預設開啟）、數字鍵盤選字（預設開啟）。
7. **詞庫**：開啟自訂詞（`phrases.txt`）、排除詞（`exclude-phrases.txt`）與資料夾；記住選過的字開關與清除紀錄；恢復原廠設定。
8. **關於**：版本、自動檢查更新與一鍵更新（macOS／Windows／Linux Homebrew；其餘 Linux 複製更新指令）、選字模型日期與線上更新（核對 SHA-256 後無須重裝即生效，更新後自動清理舊版 `advanced` 資料夾）、授權與來源。

## 語音輸入（選用）

- 開啟「語音輸入」並下載語音模型（Qwen3-ASR 0.6B，約 1 GB）後生效；模型僅於語音輸入開啟時載入記憶體，關閉時即釋放。
- **操作**：按住語音鍵（預設右 `Alt`／右 `⌥`）說話、放開即辨識輸入；連按兩下進入免持模式持續錄音，再按一次結束並輸入；錄音達 60 秒上限前顯示倒數；按 `Esc` 取消（免持錄音超過 30 秒須按兩次 `Esc` 確認）。
- **處理細節**：辨識完全在本機 CPU 執行，錄音不離開電腦。辨識前自動裁切前後靜音、去除句首與分句處的「嗯、呃、欸」，英文語音保留原文，並將自訂詞與近期自動學得的新詞提供給模型作為提示詞。

## 本機資料與檔案位置

| 平台 | 設定位置 | 資料夾位置 |
|---|---|---|
| **macOS** | `NSUserDefaults`（`org.projectkey.inputmethod.ProjectKey`） | `~/Library/Application Support/ProjectKey/` |
| **Windows** | `HKCU\Software\ProjectKey` | `%LOCALAPPDATA%\Project Key\`（可用 `PROJECTKEY_DATA_DIR` 覆寫） |
| **Linux** | `~/.config/fcitx5/conf/projectkey.conf` | `$XDG_DATA_HOME/projectkey/`（預設 `~/.local/share/projectkey/`） |
| **iOS** | App Group `NSUserDefaults` | 鍵盤擴充容器的 `Library/Application Support/` |

資料夾內包含下列檔案（皆可由「恢復原廠設定」保留，僅於選擇「一併刪除資料」時刪除；下載的選字模型於兩種重設中皆保留）：

- **`phrases.txt`（自訂詞）**：每行一個詞。可只寫詞（如 `林曉楓`），由詞庫自動補上讀音；破音字或要指定讀音時，在詞後空一格加注音或拼音，音節以 `-` 連接（如 `小鍵 ㄒㄧㄠˇ-ㄐㄧㄢˋ`、`小鍵 xiao3-jian4`）。注音一聲不標、輕聲寫 `˙`；拼音依目前選用的方案，聲調寫成音節後的 `1`–`5`，不寫則不限聲調。查不到讀音的詞會提示所在行號，需手動附上讀音。`#` 開頭為註解。優先於內建詞庫，存檔後於下一次組字讀入。
- **`exclude-phrases.txt`（排除詞）**：格式同自訂詞，可只寫詞或附讀音（如 `我 ㄨㄛˇ`），內建詞庫與自訂詞中同讀音的該詞皆不再列出。
- **`choices.txt`（永久選字紀錄；macOS、Windows、iOS）**：記錄使用者選過的詞與上下文（14 天半衰期衰減，單字需有上下文才套用以免汙染其他語境），以及連續單字選字自動學得的 2–4 字新詞；選字時按 `Alt+Backspace`（macOS `⌥⌫`）可忘記單筆紀錄。Linux 目前選字記憶僅存於記憶體（沿用 McBopomofo `UserOverrideModel`，半衰期 1.5 小時）。
- **`personal.txt`（個人化用語統計；所有平台）**：僅儲存送出文字的漢字三元組次數（不存原始句子），每學習十萬個三元組將次數減半使舊習慣逐漸淡出；POSIX 系統以 `0600` 權限原子寫入。

## 隱私保護與 App 用語設定

- **隱私閘門（macOS、Windows）**：在安全輸入狀態（macOS Secure Input）、密碼管理器（1Password、Bitwarden、KeePassXC、KeePass、Apple 密碼、鑰匙圈存取、LastPass、Dashlane、Enpass）、Windows 認證視窗（`credentialuibroker.exe`），以及 Windows Store App／沙盒／低完整性程序中，暫停讀取與寫入個人化模型與選字紀錄，避免沙盒 App 透過候選順序推知使用者在其他 App 打過的字，亦防止密碼被寫入本機學習檔。
- **App 用語設定（macOS、Windows）**：偵測到 Discord、LINE、Slack、Telegram、WhatsApp、Signal、Messenger 等聊天 App 時，自動切換為口語權重排序（`Composer::Profile::kChat`）。
