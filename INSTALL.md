# 安裝與啟動

一般使用者只需要下載一個 `MediaManager.exe`，不需要安裝 Python。

## 1. 下載

1. 打開 [最新版下載頁](https://github.com/z1379228/MediaManager-/releases/latest)。
2. 下載 `MediaManager.exe` 與 `SHA256SUMS.txt`，放在同一個資料夾
   （建議新建一個專用資料夾）。
3. （建議）用 PowerShell 核對檔案沒有被竄改，兩個數字要一樣：

   ```powershell
   Get-FileHash -Algorithm SHA256 .\MediaManager.exe
   Get-Content .\SHA256SUMS.txt
   ```

## 2. 第一次啟動

1. 雙擊 `MediaManager.exe`。第一次開啟會解壓內部檔案，可能要等 10～20 秒。
2. 這是未簽署版本，Windows 可能跳出「Windows 已保護您的電腦」。確認檔案是從
   上面的 GitHub 下載頁取得、雜湊相同後，按「其他資訊」→「仍要執行」。
   不要為了執行而關閉 Windows 安全功能。
3. 標題列顯示 `MediaManager 1.0.x` 就代表啟動成功。

## 3. 補齊外部工具（第一次使用下載前做一次）

YouTube 等網站下載與格式轉換需要 FFmpeg 與 Deno。兩種方式擇一：

- **程式內一鍵安裝（建議）**：主畫面按工具狀態按鈕開啟「執行環境」，按
  「一鍵安裝缺少的工具」。透過 Windows 內建的 winget 安裝，過程中可能跳出授權
  或系統管理員確認。
- **手動**：在原始碼資料夾執行 `安裝必備軟體.bat`，效果相同。

裝完後在「執行環境」按「重新檢查」。yt-dlp 可在同一視窗直接更新。

選用工具（不裝也能啟動）：

- MEGA 下載需要官方 MEGAcmd，請自行到 MEGA 官網安裝。
- 語音轉文字需要 whisper-cli 與本機模型。

## 4. 常用設定

- **Facebook 影片**：需要 Cookie。可在 Facebook 設定選擇「從瀏覽器自動讀取」
  （建議 Firefox；Chrome／Edge 常因加密限制讀不到），或匯入 `cookies.txt`。
  程式內有「怎麼取得 Cookie？」說明。Cookie 只存在你的電腦。
- **關閉視窗**：預設每次詢問「完全關閉」或「縮小到系統匣」，可在視窗底部的
  「關閉」選項改成固定行為。縮到系統匣時下載、轉檔與排程會繼續。
- **開機自動啟動**：「設定」選單勾選「Windows 登入後自動啟動（背景待機）」，
  預設關閉。
- **夜間下載／限速**：在下載設定中開啟，只在指定時段下載或限制速度；下載時
  會防止電腦進入睡眠。
- **頻道訂閱**：在 Automation 用「只抓新影片」預案，定期檢查頻道新片。

## 5. 資料放在哪裡

| 內容 | 位置 |
| --- | --- |
| 設定、佇列、媒體庫資料 | `%APPDATA%\MediaManager` |
| 快取與程式內更新的 yt-dlp | `%LOCALAPPDATA%\MediaManager` |
| 下載的檔案（預設） | `下載\MediaManager` |

## 6. 更新與移除

- **更新**：從下載頁下載新的 `MediaManager.exe` 覆蓋舊檔即可，設定與媒體庫
  會保留。
- **移除**：刪除 `MediaManager.exe`。若也要清掉設定，再刪除上表的兩個資料夾
  （下載的檔案不會自動刪除）。如果有勾選開機自動啟動，請先在程式內取消。

## 7. 常見問題

- **啟動很慢或沒反應**：單檔 EXE 每次啟動都要解壓，第一次較久；若超過一分鐘，
  請確認防毒軟體沒有攔截。
- **YouTube 下載失敗**：先到「執行環境」更新 yt-dlp，並確認 FFmpeg、Deno 都是
  「可用」。
- **Windows 擋下執行**：見上面「第一次啟動」第 2 步。

---

## 開發者：從原始碼執行

必要條件：Windows 10／11 x64、Python 3.14 以上、Git。

```powershell
git clone https://github.com/z1379228/MediaManager-.git
Set-Location .\MediaManager-
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[ui,dev]"
.\.venv\Scripts\python.exe -B .\main.py --verify-only
.\.venv\Scripts\python.exe .\main.py
```

其他啟動選項：

```powershell
.\.venv\Scripts\python.exe .\main.py --portable            # 資料放在程式旁的 UserData\
.\.venv\Scripts\python.exe .\main.py --start-minimized     # 直接縮到系統匣
.\.venv\Scripts\python.exe .\main.py --browser-handoff "https://www.youtube.com/watch?v=example"
```

`--browser-handoff` 與 `mediamanager://add?url=<HTTPS URL>` 只會開啟對應工作區並
帶入網址，不會自動下載；程式不會自行修改 Registry。

跑測試：

```powershell
.\.venv\Scripts\python.exe -m tools.run_tests
```

`Version/` 是保留的歷史產物，不是執行或暫存目錄。
