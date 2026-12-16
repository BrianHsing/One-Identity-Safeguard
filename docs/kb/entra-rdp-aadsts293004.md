# KB-007：Entra ID 帳號 RDP 登入出現 AADSTS293004

## 問題與適用範圍

以 Microsoft Entra ID 帳號 RDP 登入已加入 Entra 的 Azure VM 時，登入視窗出現：

```
AADSTS293004: The target-device identifier in the request <名稱> was not found in the tenant <租用戶 ID>.
```

2026-12-15 實驗室案例：mstsc 勾選「Use a web account to sign in to the remote computer」，電腦欄位填 Azure DNS 名稱 `vm01.taiwannorth.cloudapp.azure.com`。同樣原因也會出現在 SPP／SPS 代登：SPP 資產的網路位址就是送給 Entra 比對的裝置名稱。本 KB 沒有截圖，錯誤內容來自當時的對話紀錄。

## 原因

Entra 驗證的 RDP 會拿連線時使用的電腦名稱，去比對 Entra 裝置物件的 hostnames 屬性。VM 在 Entra 上的裝置名稱通常是短名稱（例：`vm01`），填 IP、Azure FQDN 或其他別名都對不上。Microsoft 文件說明，web 帳戶登入不能使用 IP，名稱必須與 Entra 裝置的主機名稱相符，而且要能解析到該裝置。[Microsoft 疑難排解](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows#aadsts293004-the-target-device-identifier-in-the-request-xxx-wasnt-found-in-the-tenant-xxx)

## 判斷步驟

1. 看錯誤訊息裡的名稱。它就是送出的目標名稱，若是 IP 或 FQDN 即為此問題。
2. 到 Entra 系統管理中心「裝置」或在 VM 上執行 `dsregcmd /status`，核對裝置名稱。
3. 直接 mstsc 連線時，確認不是開入口網站下載的 RDP 檔。該檔的 `full address` 寫的是 Azure FQDN，改用乾淨的 RDP 檔或直接開 mstsc 輸入短名稱。

## 處理方式

| 情境 | 做法 |
|---|---|
| 個人電腦直接 mstsc | 用 Entra 裝置名稱連線，並讓用戶端能解析它（DNS A 記錄，或測試時用 hosts 檔） |
| SPP／SPS 代登 | SPP 資產網路位址填 Entra 裝置名稱，並讓 SPP 與 SPS 都能解析，見 [SOP 第五、六階段](../sop/spp-entra-rdp-injection.md) |
| 一定要用 FQDN | 依 Microsoft 文件在 VM 設定主要 DNS 尾碼，讓裝置 hostnames 加入 FQDN；`cloudapp.azure.com` 是 Azure 平台網域，不適合拿來當尾碼 |

實驗室驗證：以 hosts 將 `vm01` 對到 VM IP 後，用下列 RDP 檔可正常登入。

```
full address:s:vm01
enablerdsaadauth:i:1
```

測試用 hosts 記錄與 RDP 檔在驗證後刪除。

## 相關文件

- [SPP／SPS 以 Entra ID 帳號代登 Azure VM](../sop/spp-entra-rdp-injection.md)
- [KB 目錄](README.md)
