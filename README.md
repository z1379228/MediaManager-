# MediaManager 1.0

MediaManager 是免費、無廣告、在你自己電腦上運作的 Windows 媒體工具：搜尋與下載
YouTube、YouTube Music、Bilibili、Facebook、MEGA 與一般網址的影音，整理成本機
媒體庫，並用 FFmpeg 轉檔。網站功能都做成可個別開關的 MOD，不用的可以關掉。

MediaManager 只處理你有權存取的內容，不繞過 DRM、付費、地區或網站存取限制。

## 下載

**[到最新版下載頁 →](https://github.com/z1379228/MediaManager-/releases/latest)**

- 目前版本：**MediaManager 1.0.123**（2026-12-08）。
- 下載 `MediaManager.exe` 一個檔案就能用，不需要安裝 Python。
- 這是未簽署版本（維持安全模式），Windows 可能跳出警告，處理方式見
  [安裝說明](INSTALL.md)。
- 版本號規則：`1.0` 是大版本範圍，沒有重大更新就一直是 `1.0.x`，最後一個數字
  每次更新加一。

## 三步開始用

1. 從[下載頁](https://github.com/z1379228/MediaManager-/releases/latest)下載
   `MediaManager.exe`，放進一個新資料夾後雙擊。
2. 第一次使用：主畫面開「執行環境」，按「一鍵安裝缺少的工具」補齊 FFmpeg 與
   Deno（或執行 `安裝必備軟體.bat`）。
3. 貼上網址或搜尋關鍵字，加入下載佇列。

詳細步驟、資料位置、更新與移除方式請看 **[INSTALL.md](INSTALL.md)**。

## 主要功能

**下載**
- YouTube／YouTube Music 搜尋、批次下載、相似音樂推薦，字幕、縮圖與中繼資料
  可嵌入檔案。
- Bilibili、Facebook（Cookie 可從瀏覽器自動讀取）、MEGA、一般 HTTPS 檔案網址。
- 下載收件匣：貼上多個網址或匯入 TXT／CSV，先檢查再加入；支援拖放。
- 佇列可暫停、重試、自動重試、去除重複；限速、只在夜間下載、下載時防止睡眠。
- 頻道訂閱：定期檢查頻道，只抓新影片。

**搜尋與媒體庫**
- 多來源搜尋，部分來源失敗時保留已找到的結果。
- PeerTube 公開實例搜尋、Podcast／RSS 本機匯入。
- 本機媒體庫：背景掃描、搜尋、找重複檔案、MusicBrainz 查歌曲資訊。

**轉檔（格式工廠）**
- 影片、音訊、影像、字幕的轉檔、切割、合併、壓縮與浮水印。
- NVIDIA／Intel／AMD 硬體加速、指定檔案大小轉檔、音量標準化、轉檔前試轉預覽。

**其他**
- 關閉時可選擇完全關閉或縮到系統匣，可設定開機自動啟動。
- 程式內更新 yt-dlp；一鍵安裝缺少的外部工具。
- 選用：語音轉文字、Automation 排程、Gopeed 下載器橋接。
- 按 `Ctrl+I` 打開「功能簡介」查看所有功能說明。
- 第三方 MOD：需簽章驗證、新安裝預設停用、權限最小化。

## 從原始碼執行（開發者）

- 目前來源版本為開發版 39.0（核心相容版本 39.0.96）。
- 對使用者顯示的版本是 `1.0.N`；上面的 39.0.x 是 MOD 相容性用的內部版本。

```powershell
git clone https://github.com/z1379228/MediaManager-.git
Set-Location .\MediaManager-
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[ui,dev]"
.\.venv\Scripts\python.exe .\main.py
```

更多選項見 [INSTALL.md](INSTALL.md#開發者從原始碼執行)。

## 安全與資料界線

- 不繞過 DRM、登入、Cookie、Cloudflare、廣告、付費、地區或網站存取限制。
- Cookie、Token、私鑰、production 憑證及個人資料不得寫入 Repository 或 Log。
- URL、檔案、MOD manifest、IPC 與外部程序輸出一律視為不可信。
- 新安裝或更新的第三方 MOD 預設停用；信任發布者與啟用 MOD 是兩個獨立決定。
- 宣告式 MOD UI 不執行外部 HTML、Qt 物件或任意腳本。
- Development、Testing 與 Stable 的身分、雜湊、簽章及發布 Gate 不可互相冒用。

第三方 MOD 作者請從 [MOD-DEVELOPMENT.md](MOD-DEVELOPMENT.md) 開始，並參考
[第三方 MOD 開發指南](docs/mod-developer-guide.md)、
[MOD 套件契約](docs/mod-package-v1.md)與
[簽章流程](docs/release-signing.md)。

## Repository 結構

- `core/`：安全、下載、設定、儲存、媒體庫與 MOD 生命週期。
- `trusted_ui/`：PySide6 可信 UI。
- `contracts/`：核心與 MOD 共用的版本化資料契約。
- `mod/builtin/`：可個別啟用或停用的內建 MOD。
- `plugin_host/`：外部可執行 MOD 的受控程序入口。
- `tests/`、`tools/`：回歸測試、品質、版本與發行工具。
- `docs/`：目前有效的規格、狀態與維護文件。
- `Version/`：不可覆寫的 Development／Testing／Stable 產物。

## 驗證

```powershell
.\.venv\Scripts\python.exe -m tools.quality_audit
.\.venv\Scripts\python.exe -m tools.run_tests
.\.venv\Scripts\python.exe -m tools.audit_mod_groups --root .
.\.venv\Scripts\python.exe -m tools.site_quality_audit --root .
.\.venv\Scripts\python.exe -m tools.audit_versions --root Version
.\.venv\Scripts\python.exe -m tools.audit_version_docs
.\.venv\Scripts\python.exe -B .\main.py --verify-only
git diff --check
```

Repository 測試應使用 `tools.run_tests` 的 Repository 外隔離暫存目錄；不得讓
raw pytest 回退到 Repository 根目錄。

## 文件

- [文件索引](docs/README.md)
- [安裝與啟動](INSTALL.md)
- [目前專案狀態](docs/project-status.md)
- [Development 39.0–40.0 更新紀錄](docs/release-39.0-40.0.md)
- [下載工作契約](docs/downloads-v1.md)
- [第三方 MOD 開發指南](docs/mod-developer-guide.md)
- [版本與發布政策](docs/version-layout.md)

舊 roadmap、過期候選與逐版重複日誌不保留在目前文件索引；需要稽核時，應由
Git 歷史及 GitHub Releases 的不可變附件追查。已公開的 EXE、checksum、release
metadata 與 tag 不得覆寫。

## License

[MIT](LICENSE)
