# 架構與上下文模型

## 整體架構

輸入法邏輯集中於共用 C++20 引擎 `core/engine/`：各平台負責接收按鍵、送出文字與繪製 `PanelContent`。

```mermaid
flowchart TB
  subgraph platforms["各平台：接收按鍵、送出文字、繪製候選視窗"]
    direction LR
    mac["macOS<br>InputMethodKit 輸入法<br>CandidatePanel"]
    subgraph win["Windows"]
      direction LR
      tsf["TSF 文字服務<br>ProjectKey.dll<br>（載入每個 App）"] <-- "named pipe" --> server["引擎伺服器<br>ProjectKeyServer.exe<br>（每位使用者一個）"]
    end
    linux["Linux<br>Fcitx5 附加元件<br>Panel（Cairo、Pango）"]
    ios["iOS<br>鍵盤擴充"]
  end

  subgraph core["core/engine（C++，各平台共用）"]
    direction LR
    controller["Controller<br>按鍵狀態機"] --> composer["Composer<br>注音組字、整句與候選"]
    composer --> ranking["Bigram、CharModel<br>依上下文排序、標出可疑處"]
    composer --> sentence["SentenceModel<br>整句候選重新排序（選用）"]
    composer --> personal["PersonalModel & UserChoices<br>記住選過與送出過的字"]
  end

  subgraph data["資料"]
    direction LR
    mcb["McBopomofo 詞庫"]
    models["上下文模型與補詞詞庫<br>（tools/bigram-trainer）"]
  end

  mac & server & linux & ios -- "按鍵" --> controller
  controller -- "PanelContent" --> platforms
  mcb --> composer
  models --> ranking

  subgraph screens["Linux 候選視窗的顯示方式"]
    direction LR
    x11["X11Screen<br>X11 視窗（含 XWayland）"]
    wayland["WaylandScreen<br>input-method-v2 popup / KWin v1"]
    gnome["GnomeScreen<br>經 D-Bus 交給 GNOME Shell 擴充功能"]
  end
  linux --> screens
```

## 選字與可疑處判斷

- **可疑處判斷**：引擎選出的每個詞，若與同讀音次一候選的分數差距小於 `0.5`（log10），即於整句預覽中標示為可疑；使用者手動選過的詞不再標示。此方法僅偵測同音詞不確定，無法偵測斷詞錯誤（例如「重構成」被斷為「重／構成」）。
- **候選排序**：引擎選定的字詞固定列於候選首位；詞模型（`bigram.bin`）依前兩個詞評分，字模型（`chars.bin`）依前兩個字補足詞模型未收錄的詞對（如「候選」後的 `ㄘˋ` 改選「字」）。
- **記憶體管理**：`bigram.bin`、`chars.bin` 與 `sentence.bin` 皆採唯讀記憶體映射（mmap）並於閒置時釋放分頁，桌面版常駐記憶體約 140–170 MB；macOS 另以 Accelerate 與 Mach purgeable cache 加速整句模型運算並支援 INT8 模型。

## 上下文模型與資料處理流程

`tools/bigram-trainer` 本機腳本以中文維基百科與立法院公報訓練下列模型；發行版所附模型另納入臺灣正體網頁、問答、維基新聞與 Common Voice 等混合語料（詳見 `tools/bigram-trainer/MODELS-NOTICE.txt`）：

- **`bigram.bin`**：詞 bigram 與 trigram，依前兩個詞選字（約 190 MB）。
- **`chars.bin`**：字 trigram，補足詞模型未收錄的詞對（約 126 MB）。
- **`data.txt`**：以新酷音詞庫與訓練文字補充 McBopomofo 未收錄的詞（例如「簽核」「氣象署」）。
- **`sentence.bin`（選用）**：約 1,400 萬參數的字元級 GPT-2（支援 FP16 `PKSM0001` 與 INT8 `PKSM0002`）。組字器依字面去重後取前 10 個整句候選，連同游標前最多 16 個漢字的前文重新排序。iOS 因記憶體上限不納入此模型。

```mermaid
flowchart LR
  subgraph src["來源"]
    direction TB
    wiki["中文維基百科<br>20231101 第一個分片"]
    gazette["立法院公報<br>第 11 屆"]
    chewing["新酷音詞庫<br>libchewing-data"]
    mcb["McBopomofo data.txt"]
  end

  wiki & gazette --> extract["extract.py<br>取出段落"]
  extract --> opencc["OpenCC s2twp<br>轉臺灣正體，布、台、帳改回"]
  opencc --> text[("訓練文字<br>text-N.txt")]

  chewing & mcb & text --> supplement["supplement.py、mine.cpp<br>補詞：新酷音獨有的詞、<br>常相連的詞＋單字"]
  supplement --> lexicon[("data.txt<br>補詞後的詞庫")]

  lexicon & text --> train["train.cpp<br>依詞庫斷詞，數詞對"]
  text --> chars["chars.cpp<br>數單字、字對、三字組"]
  train --> bigram[("bigram.bin<br>詞 bigram、trigram")]
  chars --> charbin[("chars.bin<br>字 trigram")]

  text --> lm["prepare.py、train.py、export.py<br>字元級 GPT-2（需 CUDA）"]
  lm --> sentence[("sentence.bin<br>選用")]

  lexicon & bigram & charbin & sentence --> release["gh release models-YYYY-MM-DD<br>fetch-models.sh 下載並核對 SHA-256"]
  release --> app["建置進輸入法<br>或在設定下載"]
```

### 下載或自行訓練模型

直接下載與發行版相同的模型（放置於 `tools/bigram-trainer/.cache/`，各平台建置腳本會自動納入）：

```bash
tools/bigram-trainer/fetch-models.sh
```

自行訓練詞／字模型：

```bash
platforms/macos/build.sh            # 先建置一次以取得 McBopomofo 詞庫（或執行 Linux/Windows 建置）
tools/bigram-trainer/train.sh       # 下載訓練文字並訓練，約 10 分鐘
platforms/macos/build.sh            # 重新建置並納入模型
```

自行訓練整句模型（需 CUDA，約 20 分鐘）：

```bash
tools/bigram-trainer/train.sh
python3 -I tools/lm-trainer/prepare.py <資料目錄> < tools/bigram-trainer/.cache/text-200000000.txt
python tools/lm-trainer/train.py <資料目錄> <模型目錄> --size small
python tools/lm-trainer/export.py <模型目錄> tools/bigram-trainer/.cache/sentence.bin
```

選字評測工具位於 `tools/corpus-evaluator/`（評測結果紀錄於 `tools/corpus-evaluator/results/`）。以維基百科第一個分片（8,100 萬字）訓練整句模型後，評測語料整句正確數由 224/240 提升至 229/240；2,000 句未見維基百科句子由 1,353 句提升至 1,448 句；Intel Core i7-12700K 上每鍵 P95 約由 1 ms 增至 20 ms。
