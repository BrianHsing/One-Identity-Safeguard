# KB-008：SPP 無法下載 RDP 檔「無法判定系統的 IP 位址 (56)。(90012)」

## 問題與適用範圍

SPP 9.0，資產網路位址填短名稱（本例為 Entra 裝置名稱 `vm02`）。使用者在「我的要求」按啟動 RDP 工作階段或下載 RDP 檔時，出現：

```
無法下載 RDP 檔
無法判定系統 'vm02' 的 IP 位址 (56)。(90012)
```

![SPP 無法判定 IP 位址](../../images/kb/entra-rdp/spp-rdp-ip-90012.png)

圖 1：2026-12-16 實驗室畫面。

## 原因

SPP 產生 RDP 連線資訊時，會先把資產的網路位址解析成 IP。SPP 設備的 DNS 尾碼沒有包含該主機所在的網域，短名稱就解析不到。只在 AD DNS 加 A 記錄、只設定 SPS 搜尋網域都不夠，SPP 本身也要能解析。

## 處理方式

1. 確認 AD DNS 已有該主機的 A 記錄，例如在 DC 執行 `Resolve-DnsName vm02.<網域>`。
2. 在 SPP「裝置管理 > 裝置 > 網路」編輯網路介面：
   - DNS 伺服器：AD DNS（一行一個，建議兩台 DC 都填）
   - DNS 尾碼：AD 網域，例 `brian.local`
3. 儲存前先記錄原本的 DNS 伺服器與尾碼。改 DNS 伺服器會影響 SPP 所有名稱解析；只新增尾碼則只影響短名稱的解析。
4. 回到「我的要求」重新啟動工作階段。成功時下載的 RDP 檔使用者名稱連線字串會以 `%vm02` 結尾。

![SPP 網路介面 DNS 尾碼](../../images/sop/entra-rdp/spp-network-dns-suffix.png)

圖 2：DNS 尾碼填入 brian.local。

若 SPP 成功產生 RDP 檔但 SPS 連不到目標，再檢查 SPS **Basic Settings > Network > Naming** 的 DNS search domain，以及 **Troubleshooting > Connection** 對 `vm02:3389` 的測試結果。

## 相關文件

- [SPP／SPS 以 Entra ID 帳號代登 Azure VM：第六階段](../sop/spp-entra-rdp-injection.md)
- [KB 目錄](README.md)
