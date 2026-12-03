# Linux 桌面整合與進階安裝

Linux 版為 Fcitx5 附加元件（`projectkey.so`），每個輸入欄位各有一個 `Controller`，共用詞庫、模型、選字紀錄與中／英狀態。

## 視窗顯示與各桌面支援

| 引擎功能 | Fcitx5 上的實作 |
|---|---|
| 組字區 | preedit；可疑字以外的段落加底線，選字中的段落反白 |
| 候選字窗、中／英標記 | 由 Project Key 自行繪製（Cairo + Pango，`Sources/Panel.cpp`），支援滑鼠點選候選字與頁碼／箭頭 |
| 前文（Tab 轉注音與上下文排序） | surrounding text；App 未提供時 Tab 照常輸入，選字沿用最近送出文字 |
| 英文拼字檢查（Tab 轉英文） | Enchant 的 `en_US` 字典 |

### 外觀、深淺色與模糊

外觀分為自動（預設）、淺色、深色與模糊四種；深淺色與系統強調色取自 XDG Desktop Portal（`org.freedesktop.appearance`），無 portal 時改讀 GNOME 的 `org.gnome.desktop.interface` `color-scheme`。

| 桌面 / 合成器 | 視窗顯示方式 | 模糊方式 |
|---|---|---|
| **KDE Plasma（X11）** | X11 視窗（`X11Screen.cpp`） | KWin blur behind（`_KDE_NET_WM_BLUR_BEHIND_REGION`，須啟用 KWin 模糊特效） |
| **KDE Plasma（Wayland）** | KWin `input-method-v1` overlay panel（`WaylandScreen.cpp`） | KWin 6.7+：`ext-background-effect-v1`；較舊版本為不透明 |
| **GNOME（Wayland / Xorg）** | GNOME Shell 擴充功能「Project Key」（`GnomeScreen.cpp` + `extension.js`）；未啟用擴充功能時退回 Fcitx5 面板 | 擴充功能中的 `Shell.BlurEffect` |
| **niri 26.04+、Nekoland** | `input-method-v2` popup | `ext-background-effect-v1`（Nekoland 為 Catseye 玻璃） |
| **Hyprland** | `input-method-v2` popup | `decoration:blur:input_methods = true` 時繪製半透明由合成器模糊 |
| **sway、wayfire、COSMIC、其他 X11** | `input-method-v2` popup 或 X11 視窗 | 不透明（COSMIC 內建 App 不支援輸入法協定，支援 text-input-v3 的 App 如 Firefox 正常；系統匣改用單色圖示） |

- **GNOME 擴充功能說明**：因 Mutter 不允許輸入法自行定位視窗，`GnomeScreen` 將繪製好的畫面寫入 `$XDG_RUNTIME_DIR` 並透過 D-Bus 交給擴充功能置於游標處（含分數縮放像素對齊與淡入淡出）。GNOME 42–44（Ubuntu 22.04）於建置時依 GLib 版本（< 2.78）自動轉寫為舊版擴充格式。安裝或更新後須重新登入生效。
- **Fcitx5 主題與切換提示**：安裝包含 Fcitx5 主題 `projectkey`（可於「附加元件 → 經典使用者介面 → 主題」選取）。切換至 Project Key 時以中／英標記顯示模式，離開時顯示 Fcitx5 提示文字。
- **左 Shift 與 Fcitx5**：Project Key 開啟「英文模式」與「單按 Shift 切換中英」時，Shift 由 Project Key 處理；關閉後交回 Fcitx5。按住 Shift 點擊滑鼠時不觸發切換。

## 設定視窗與診斷

- `projectkey-settings` 依 `XDG_CURRENT_DESKTOP`（或 systemd 使用者環境）開啟 KDE 的 Qt 版（`Settings/Qt.cpp`）或 GNOME 等 GTK 桌面的 libadwaita 版（`Settings/Gtk.cpp`，未建置時退回 Qt 版）。
- 透過 Fcitx5 D-Bus 介面讀寫 `~/.config/fcitx5/conf/projectkey.conf`，與 Fcitx5 內建設定頁同步。
- Fcitx5 選單的「檢查 Project Key 安裝」會檢查詞庫、英文字典、字型、設定程式與視窗顯示狀態（GNOME 擴充功能、Fcitx5 主題）。

## 進階與手動安裝方式

### 一行指令安裝的完整流程

`install.sh` 依序完成：
1. 在 Debian 13、Ubuntu 24.04／22.04（含 Pop!_OS、Linux Mint）與 Fedora 43（x86_64）上，加入套件庫並下載驗證帶 GPG `.asc` 簽章的 `fcitx5-projectkey-data` 資料套件（> 100 MB）後安裝；其他版本或架構改以 `package-deb.sh`、`package-rpm.sh` 或 `arch/PKGBUILD` 自最新發行版原始碼建置安裝。
2. 設定 Fcitx5 為輸入法框架（`im-config`、`imsettings-switch` 或 KWin `kwinrc`），並在缺乏 autostart 項目時寫入 `~/.config/autostart/org.fcitx.Fcitx5.desktop`。
3. 將 Project Key 加入 `~/.config/fcitx5/profile` 並經由 D-Bus 重新啟動 Fcitx5。
4. GNOME 上自動將擴充功能加入 `org.gnome.shell enabled-extensions`。
5. 若先前以 Homebrew 安裝，自動清理 `~/.local/share` 中的 `projectkey-link` 連結；最後開啟歡迎視窗試打。

以 `PROJECTKEY_SOURCE=<checkout>` 執行 `install.sh` 可直接從本機 checkout 建置測試。

### 手動加入 apt / dnf 套件庫（x86_64）

```sh
# Debian / Ubuntu（suite：Debian 13 用 trixie，Ubuntu 24.04 用 noble，Ubuntu 22.04 用 jammy）
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://koukeneko.github.io/Project-Key/apt/key.asc | sudo tee /etc/apt/keyrings/projectkey.asc >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/projectkey.asc] https://koukeneko.github.io/Project-Key/apt trixie main" | sudo tee /etc/apt/sources.list.d/projectkey.list
sudo apt update
url=$(curl -fsSL https://api.github.com/repos/KoukeNeko/Project-Key/releases/latest | grep -o 'https://[^"]*projectkey-data[^"]*\.deb"' | tr -d '"')
curl -fsSLO "$url" -O "$url.asc"
export GNUPGHOME=$(mktemp -d) && gpg --import /etc/apt/keyrings/projectkey.asc &&
  gpg --verify fcitx5-projectkey-data_*.deb.asc fcitx5-projectkey-data_*.deb &&
  sudo apt install ./fcitx5-projectkey-data_*.deb fcitx5-projectkey

# Fedora 43
sudo tee /etc/yum.repos.d/projectkey.repo <<'EOF'
[projectkey]
name=Project Key
baseurl=https://koukeneko.github.io/Project-Key/rpm
enabled=1
gpgcheck=0
repo_gpgcheck=1
gpgkey=https://koukeneko.github.io/Project-Key/rpm/key.asc
EOF
url=$(curl -fsSL https://api.github.com/repos/KoukeNeko/Project-Key/releases/latest | grep -o 'https://[^"]*projectkey-data[^"]*\.rpm"' | tr -d '"')
curl -fsSLO "$url" -O "$url.asc"
export GNUPGHOME=$(mktemp -d) && curl -fsSL https://koukeneko.github.io/Project-Key/rpm/key.asc | gpg --import &&
  gpg --verify fcitx5-projectkey-data-*.rpm.asc fcitx5-projectkey-data-*.rpm &&
  sudo dnf install ./fcitx5-projectkey-data-*.rpm fcitx5-projectkey
```

### Homebrew（Linux）

先安裝系統開發相依套件，再執行：

```sh
brew install koukeneko/tap/fcitx5-projectkey
projectkey-link    # 將 Fcitx5 與 GNOME 讀取的檔案連結到 ~/.local/share
```

透過 Homebrew 安裝時，設定視窗的「更新到」會執行 `brew upgrade fcitx5-projectkey` 與 `projectkey-link`（記錄於 `~/.cache/projectkey-update.log`）。

### 自訂 llama.cpp（語音輸入支援）

```sh
tools/fetch-llama.sh /path/to/llama.cpp
PROJECTKEY_LLAMA=/path/to/llama.cpp platforms/linux/build.sh
```
