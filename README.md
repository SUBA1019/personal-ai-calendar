# 個人 AI 行事曆

**Windows x64 · V1.1.0 個人部署版**　｜　2026 年 12 月 29 日

[下載 Windows 安裝包（13.7 MB）](https://github.com/SUBA1019/personal-ai-calendar/releases/download/v1.1.0/ADLINKCalendar_V1.1.0_Windows_x64.zip)　·　[核對 SHA-256](https://github.com/SUBA1019/personal-ai-calendar/releases/download/v1.1.0/SHA256SUMS.txt)

貼上工作紀錄或匯入文字檔，讓 AI 整理成待審草稿。你可以逐筆修改日期、負責人和內容，只把勾選的項目加入自己的行事曆。未設定 AI 時，也能手動新增。

## 第一次使用

1. 按上方的「下載 Windows 安裝包」，或到 [Releases](https://github.com/SUBA1019/personal-ai-calendar/releases/tag/v1.1.0) 的 **Assets** 選 `ADLINKCalendar_V1.1.0_Windows_x64.zip`。GitHub 另外提供的 Source code 壓縮檔只含本頁說明。
2. 在檔案總管按右鍵選「解壓縮全部」，保留同一層的 `app` 和 `runtime` 資料夾。
3. 開啟 `Install.cmd`。選「是」安裝至目前的 Windows 帳號，選「否」僅啟動本次。安裝包已內含執行環境，免另裝 Python。
4. 瀏覽器開啟後，先按「手動新增」，輸入「明天下午三點確認測試報告」，自行填妥日期和時間，在草稿中確認放行。切到週檢視即可核對。
5. 之後請從桌面捷徑或系統匣重新開啟。完整說明見安裝包中的 `Readme.txt`。

若公司政策限制執行未簽章的指令檔，請由 IT 審核。更新前請先備份並從系統匣結束行事曆。

## 設定自己的 AI 與通知

| 想使用的功能 | 設定方式 |
| --- | --- |
| 手動管理 | 無須金鑰。支援年、月、週檢視、關鍵字搜尋與到期警示。 |
| 內網模型 | 分享版未預填內網網址。向 IT 取得服務網址（含 `/v1`）與模型 ID，將 `VLLM_BASE_URL`、`VLLM_MODEL` 設為 Windows 使用者環境變數。結束行事曆再啟動，連上公司內網後測試。 |
| 雲端 API | 在「AI 模型」選「雲端 API」，選 OpenAI 或 Google Gemini 和模型，填入自己的金鑰，按「測試連線」再「儲存並套用」。測試和整理可能計費。只有在公司允許時，才將工作原文傳給選定的雲端服務。 |
| Teams | 在「Teams 通知」點「Teams 背景連線」旁的驚嘆號，依七步圖解建立個人流程。確認收件人是自己，儲存 Webhook，傳送測試卡片並確認收到，再設定摘要時間。 |

每位使用者各自儲存行程和連線設定，沒有共用行事曆或自動同步。Teams 摘要預設關閉，排程需要電腦開機、登入且背景程式運作。請勿分享工作資料夾、個人備份、API 金鑰或 Webhook。

## 核對下載內容

可在下載資料夾開啟 PowerShell，執行下列指令，將輸出的 SHA-256 與 `SHA256SUMS.txt` 比對。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ADLINKCalendar_V1.1.0_Windows_x64.zip
```
