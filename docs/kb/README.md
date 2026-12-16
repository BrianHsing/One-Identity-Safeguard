# Safeguard 知識庫（KB）

本區收錄既有操作文件與問題處理指引；SOP 放在 [操作程序目錄](../sop/environment-evidence.md)，KB 則依問題或使用情境查找。

| 編號 | 主題 | 版本與證據 |
|---|---|---|
| KB-001 | [SPP 外部 Federation 登入出現 AADSTS75011](spp-federation-aadsts75011.md) | 原文件為 SPP 9.0／API v4；官方 KB 引用 v3，本次原廠頁面 403 |
| KB-002 | [RDP 工作階段重新導向本機磁碟](safeguard-rdp-drive-redirection.md) | 原文件未載 SPP／SPS 版本；保留歷史操作圖 |
| KB-003 | [客製化應用程式代登腳本參考](custom-app-login-selenium.md) | 18 支代登腳本、套件與排錯案例；MSSQL.ps1、SPS.ps1、PGADMIN.ps1 改良版已於 2026-11-19 實測，其餘為來源範例 |
| KB-004 | [Player 回放與簽章、時間戳記驗證](sps-player-signature-timestamp.md) | SPS 9.0 案例紀錄；Player 版本未記錄，未獨立重現 |
| KB-005 | [SPP 固定密碼重設與簽回後觸發](spp-fixed-password-windows.md) | 使用者 AIX／SPP 9.0 Windows lab 案例；公開版僅靜態與合成測試，03:00 自然觸發待確認 |
| KB-006 | [SPP 資產、帳號與密碼 CSV 匯入](spp-csv-import.md) | 使用者確認資產、帳號與密碼測試成功；版本未記錄，公開範例僅靜態驗證 |
| KB-007 | [Entra ID 帳號 RDP 登入出現 AADSTS293004](entra-rdp-aadsts293004.md) | 2026-12-15 Azure VM 實驗室案例；依錯誤訊息與對話紀錄整理，無截圖 |
| KB-008 | [SPP 無法下載 RDP 檔：無法判定系統的 IP 位址 (90012)](spp-rdp-hostname-resolution-90012.md) | SPP 9.0 實驗室錄影，2026-12-16 修正 DNS 尾碼後通過 |
| KB-009 | [SCALUS 啟動 RDP 出現載入錯誤（範本 screen mode 錯字）](scalus-rdp-template-screen-mode.md) | SCALUS 2.0.0 實驗室錄影，2026-12-16 修正範本後通過；未確認是否為預設範本 |

## 來源與保存

2026-09-30 由使用者提供兩份 Word 文件，原始檔逐位元複製至本機 `docs/kb/source-documents-local/`，不改動來源 Word。該資料夾由 `.gitignore` 排除，不會隨 clone 取得；[sources.json](sources.json) 記錄檔名、大小及 SHA-256，可核對本機原檔。

最初兩份 Word 的匯入批次包含兩篇可閱讀的 Markdown KB 與 13 張原文件圖片。磁碟文件第 4 張包含完整連線字串，未提交；其他圖片保留原樣，不以生成圖替代實際畫面。原始檔及舊圖仍包含環境識別資料，對外提供前須去識別。

本文是來源整理，沒有執行文件中的設備變更。已將現場案例、官方依據與尚未驗收事項分開說明。

[返回專案首頁](../../README.md)
