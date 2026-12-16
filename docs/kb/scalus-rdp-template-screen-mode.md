# KB-009：SCALUS 啟動 RDP 出現「從檔案…載入時發生錯誤」

## 問題與適用範圍

SCALUS 2.0.0（Windows），由 SPP 按「啟動 RDP 工作階段」後，mstsc 跳出：

```
從檔案 C:\Users\<使用者>\AppData\Local\SCALUS\l...\<時間戳記>.rdp 載入時發生錯誤
```

同一筆申請改用 SPP 下拉選單「下載 RDP 檔」手動開啟則可正常連線。2026-12-16 實驗室案例。

![SCALUS 啟動後 mstsc 載入錯誤](../../images/kb/entra-rdp/scalus-load-error.png)

圖 1：mstsc 載入錯誤，SPS 上沒有對應的連線紀錄。vm02 下方 IP 已遮蔽。

## 判斷步驟

1. 到 SPS **Search** 查這次嘗試。沒有紀錄表示 mstsc 根本沒連出去，問題在 RDP 檔本身，不是 SPS 或目標主機。
2. SCALUS **Logs** 顯示 `Launched`、`exit code 0`，只代表 SCALUS 成功呼叫 mstsc，不代表 mstsc 讀檔成功。
3. 比對 SCALUS 產生的檔案（**Logs > Generated file** 或 `%LOCALAPPDATA%\SCALUS\logs\launches`）與手動下載的 RDP 檔。本案例看到：
   - `screen mode id:i;1`（型別後面是分號）
   - `password 51:b:` 的十六進位字串後面直接接著 `server port:i:3389`，少了換行
   - `server port` 到 `videoplaybackmode` 一段重複出現
4. 驗證方式：複製一份 SCALUS 產生的檔案，修正上面兩處後手動開啟，可正常進入連線即確認原因。

本案例排查時也逐一測試了 username 結尾的 `:3389` 與開頭的 `\`，兩者都不影響連線。

## 原因

SCALUS **Applications > WindowsRDPDesktopOrApp** 的範本有一行寫成：

```
screen mode id:i;1
```

RDP 檔格式是 `名稱:型別:值`，這行格式錯誤。重複的區段剛好從這行之後開始，推測 SCALUS 插入密碼與簽章時在此處解析出錯，連帶吃掉換行。這是依檔案結構的推論，修正後問題消失。

![SCALUS 範本中的錯字](../../images/kb/entra-rdp/scalus-template-screen-mode.png)

圖 2：範本中標示的 `screen mode id:i;1`。

## 處理方式

1. 開啟 SCALUS，進入 **Applications > WindowsRDPDesktopOrApp**。
2. 在 **Template content** 把 `screen mode id:i;1` 改為 `screen mode id:i:1`（1 為視窗模式，2 為全螢幕），按 **Save changes**。
3. 從 SPP 重新啟動工作階段驗證。

影響範圍：只影響該電腦 SCALUS 產生的 RDP 檔。回復：把該行改回原值。

本次無法確認這個範本是 SCALUS 2.0.0 安裝時的預設內容，還是曾被修改過。若為預設內容，客戶端安裝 2.0.0 都會遇到，建議部署前檢查並回報 One Identity。

## 相關文件

- [SCALUS 安裝與設定](../sop/scalus-install.md)
- [SPP／SPS 以 Entra ID 帳號代登 Azure VM](../sop/spp-entra-rdp-injection.md)
- [KB 目錄](README.md)
