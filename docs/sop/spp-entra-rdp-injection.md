# SPP／SPS 以 Microsoft Entra ID 帳號代登 Azure VM（RDP）

## 目的

讓使用者透過 SPP 申請工作階段後，由 SPS 以 Microsoft Entra ID 帳號（含 TOTP 第二因素）代登已加入 Entra ID 的 Azure Windows VM，並保留 SPS 錄影與稽核。本文記錄 2026-12-16 實驗室實際走通的設定順序、每一步的用途，以及過程中遇到的錯誤。

## 適用範圍

本文依 2026-12-16 實驗室錄影整理，環境如下：

| 項目 | 本次環境 |
|---|---|
| SPP／SPS | 9.0（介面標示 9.0.0），SPP 與 SPS 已連結 |
| SCALUS | 2.0.0 |
| 目標主機 | Azure VM `vm02`，Windows Server 2025 Datacenter Azure Edition，已啟用 Entra ID 登入 |
| Entra 租用戶 | 實驗室網域 `yhisec.com` |
| 名稱解析 | 地端 AD DNS（`brian.local`，DC 10.16.10.105／10.16.10.106） |

官方依據有兩份：SPP 9.0 管理指南第 541 頁說明 Entra ID 目錄帳號用於 RDP 的前置條件（使用者提供的頁面截圖，本文未取得公開網址）；Microsoft Learn 說明 Azure VM 以 Entra ID 登入的條件與疑難排解。[Microsoft 官方說明](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows)

**未經原廠文件確認的部分**：SPP 9.0 管理指南未說明如何在 SPP 建立 Entra ID 目錄。本次以 **Other Directory** 平台建立目錄資產並驗證可用，屬實驗室做法，正式導入前建議向 One Identity 取得書面確認。

圖中深色區塊為已遮蔽的訂用帳戶 ID、物件 ID、個人姓名與公用 IP。截圖來源與遮蔽位置見 `images/sop/entra-rdp/evidence.json`。

## 前置條件

- Azure VM 已啟用系統指派受控識別，並安裝 **AADLoginForWindows** 擴充功能；在 VM 上執行 `dsregcmd /status` 應顯示 `AzureAdJoined : YES`。
- 代登用的 Entra 帳號必須是同租用戶的一般成員帳號，不能是來賓（B2B）帳號，且已完成首次登入並變更暫時密碼。
- SPP／SPS 與目標 VM 之間有可用的 RDP 路徑。建議走 VPN 或 ExpressRoute 連私人 IP；若使用公用 IP，NSG 只允許 SPS 的對外 IP 連 TCP 3389。
- 具備 Entra「驗證原則管理員」、Azure「角色型存取控制管理員」或同等權限，以及 SPP、SPS、AD DNS 的管理權限。

### 施工欄位表

| 項目 | 填寫內容與核對方式 |
|---|---|
| Entra 裝置名稱 | `<CUSTOMER_VM_DEVICE_NAME>`，到 Entra 系統管理中心「裝置」核對，本次為 `vm02` |
| VM 連線 IP | `<CUSTOMER_VM_IP>`，優先使用私人 IP |
| 代登帳號 | `<CUSTOMER_PAM_ACCOUNT>@<CUSTOMER_ENTRA_DOMAIN>`，建議專用帳號，不用個人帳號 |
| SPP 目錄資產名稱 | 例：`Entra ID - <CUSTOMER_ENTRA_DOMAIN>` |
| DNS 區域與搜尋網域 | `<CUSTOMER_AD_DOMAIN>`，SPP 與 SPS 都要能用短名稱解析 VM |
| SPS RDP Settings | 建議專用名稱，例：`EntraID_Only` |
| SPS 連線原則 | 專用原則，例：`EntraID_rdp`；To 填 SPS 自己的 IP `<CUSTOMER_SPS_IP>/32`，專用連接埠例 `3390` |

## 操作步驟

### 第一階段 Azure：指派 VM 登入角色

在 Azure 入口網站開啟目標 VM，進入「存取控制 (IAM) > 新增角色指派」，角色選 **虛擬機器系統管理員登入**（Virtual Machine Administrator Login），成員選代登帳號，完成指派。只有 Owner 或 Contributor 不能登入，一定要指派這個角色或「虛擬機器使用者登入」。

![Azure 新增角色指派檢閱頁](../../images/sop/entra-rdp/azure-vm-role-assignment.png)

圖 1：角色為「虛擬機器系統管理員登入」，範圍是 vm02。訂用帳戶 ID、成員姓名與物件 ID 已遮蔽。

### 第二階段 Entra：啟用第三方軟體 OATH 權杖

SPP 文件要求 Entra 帳號的 MFA 使用 Software OATH tokens（TOTP），不能用 Microsoft Authenticator 推播，因為 SPP 要能自己產生驗證碼。

到 Microsoft Entra 系統管理中心「Entra ID > 驗證方法 > 原則」，開啟「軟體 OATH 權杖」（第三方軟體 OATH 權杖），確認「啟用」已開啟並設定目標。本次實驗室目標為「所有使用者」；正式環境建議指定代登帳號所在的群組。[Microsoft 設定位置](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-manage-oath-tokens)

![軟體 OATH 權杖設定](../../images/sop/entra-rdp/entra-software-oath-enable.png)

圖 2：「軟體 OATH 權杖 設定」已啟用，目標為所有使用者。

### 第三階段 SPP：建立 Entra 目錄資產與代登帳號

先在 SPP 建好帳號，第四階段註冊 TOTP 時才有地方保管金鑰。

1. 到「資產管理 > 資產 > 新增」，**平台**選 `Other Directory`。在平台清單搜尋 `Entra` 或 `Azure` 都找不到專用平台。
2. 「網域名稱」填 Entra 網域（本次 `yhisec.com`），名稱可取 `Entra ID - yhisec.com`，驗證類型維持「無」，儲存。

   ![SPP 新增 Other Directory 資產](../../images/sop/entra-rdp/spp-other-directory-asset.png)

   圖 3：平台為 Other Directory，網域名稱填 yhisec.com。

3. 在這個資產底下新增帳號，**名稱只填帳號前段**（本次 `brian.hsing`），不要填完整 UPN。SPP 會自動補上 `@` 與資產網域；若填完整 UPN，送到 SPS 的帳號會變成 `brian.hsing@yhisec.com@yhisec.com`，代登一定失敗。
4. 在帳號「密碼」分頁的 **密碼** 卡片按 **設定**，手動輸入代登帳號目前的 Entra 密碼。

**不要對這個帳號按「檢查」或「變更」**。官方說明 Other Directory 等通用平台在 SPP 變更密碼時不會寫回實際目錄，SPP 與 Entra 的密碼會不同步。[One Identity 通用平台說明](https://support.oneidentity.com/technical-documents/one-identity-safeguard-for-privileged-passwords/7.2/administration-guide/56) Entra 端改密碼後，要同步到 SPP 手動「設定」。

### 第四階段 註冊 TOTP：Entra 產生 QR 代碼，交給 SPP 保管

這個階段在兩個視窗之間來回：Entra 的「安全性資訊」產生 QR 代碼，SPP 讀取 QR 代碼後產生驗證碼，再回 Entra 輸入驗證碼完成註冊。兩個視窗都先開好，中途不要關閉安全性資訊的對話框。

| 步驟 | 在哪裡操作 | 動作 |
|---|---|---|
| 1 | 安全性資訊 | 新增登入方法，選其他驗證器應用程式，顯示 QR 代碼 |
| 2 | 本機 | 把 QR 代碼截圖存成圖檔 |
| 3 | SPP | 帳號的 TOTP 驗證器 > 設定，上傳 QR 圖檔 |
| 4 | SPP | 記下畫面上的設定確認代碼 |
| 5 | 安全性資訊 | 按下一步，輸入確認代碼，完成 |

1. 以代登帳號用無痕視窗登入 `https://aka.ms/mysecurityinfo`，按「新增登入方法 > Microsoft Authenticator」。在「安裝 Microsoft Authenticator」畫面選 **我想要使用其他驗證器應用程式**，再按「下一步」。

   ![安全性資訊：在應用程式中設定您的帳戶](../../images/sop/entra-rdp/security-info-other-app.png)

   圖 4：選擇其他驗證器應用程式後的畫面，按「下一步」會顯示 QR 代碼。

2. 畫面出現「掃描 QR 代碼」。用截圖工具只框選 QR 代碼並存成圖檔（PNG）。對話框保持開啟，先不要按「下一步」。

   ![安全性資訊：掃描 QR 代碼](../../images/sop/entra-rdp/security-info-qr-code.png)

   圖 5：QR 代碼對話框。圖中為測試用 QR 代碼，測試後已重新註冊，不再有效。若要改用文字金鑰，按「Can't scan the QR code?」可顯示祕密金鑰。

3. 回到 SPP，開啟第三階段建立的帳號，在「密碼」分頁的 **TOTP 驗證器** 卡片按 **設定**。維持預設的 **QR 碼影像**，按「瀏覽您的電腦」選取剛才的圖檔（或把圖檔拖曳進去）。若手上是祕密金鑰，改選 **URI 或機密字串** 貼上。

   ![SPP 設定 TOTP 驗證器](../../images/sop/entra-rdp/spp-totp-authenticator-upload.png)

   圖 6：SPP「設定 TOTP 驗證器」，可上傳 QR 碼影像或輸入 URI／機密字串。

4. 上傳成功後 SPP 顯示「已為帳戶…新增驗證器」與 **設定確認代碼**（6 位數，旁邊有倒數秒數）。先不要按「完成」離開，記下代碼。

   ![SPP 產生設定確認代碼](../../images/sop/entra-rdp/spp-totp-code-generated.png)

   圖 7：SPP 新增驗證器成功並顯示設定確認代碼。代碼每 30 秒更新，圖中數字已失效。

5. 回到安全性資訊，按「下一步」，輸入 SPP 目前顯示的代碼。看到「已新增 Authenticator 應用程式」後按「完成」，再回 SPP 按「完成」。

   ![安全性資訊：已新增 Authenticator 應用程式](../../images/sop/entra-rdp/security-info-added.png)

   圖 8：安全性資訊確認新增成功。

6. 確認 SPP 帳號的密碼與 TOTP 驗證器兩張卡片都已打勾。

   ![SPP 帳號密碼與 TOTP 驗證器](../../images/sop/entra-rdp/spp-entra-account-password-totp.png)

   圖 9：密碼與 TOTP 驗證器都已設定。「已檢查／已變更」的警告表示 SPP 沒有檢查或輪換過密碼，對 Other Directory 屬預期狀態。

注意事項：

- 代碼過期就輸入 SPP 畫面上更新後的新代碼。SPP 畫面提示，若在 Entra 確認之前就離開或用完代碼，必須移除驗證器重新設定。
- **QR 代碼與祕密金鑰等同第二因素本身**。完成後刪除 QR 圖檔，不要放進工單、截圖或文件。
- 之後若在 SPP 重建這個帳號，要重新上傳同一張 QR 圖檔；圖檔已刪除時，到安全性資訊刪掉舊的驗證器再重新註冊。
- 建議代登帳號只註冊這一組 TOTP，不同時註冊 Microsoft Authenticator，避免系統偏好的 MFA 改送推播、SPP 無法回應（此點為依機制推論）。

### 第五階段 SPP：目標資產的網路位址填 Entra 裝置名稱

開啟目標 VM 資產（平台 Windows Server），「連線」分頁的 **網路位址** 填 Entra 裝置名稱 `vm02`，驗證類型「無」，RDP 工作階段連接埠 3389。

![SPP vm02 資產連線設定](../../images/sop/entra-rdp/spp-vm02-network-address.png)

圖 10：網路位址為 vm02。

這是 SPP 9.0 文件明列的條件：網路位址必須與 Entra 裝置名稱完全一致。Microsoft 也說明 Entra 驗證的 RDP 不能使用 IP，名稱必須與 Entra 裝置的主機名稱相符且可解析。[Microsoft 名稱要求](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows) 不要填 IP，也不要填 `vm02.taiwannorth.cloudapp.azure.com` 之類的 Azure DNS 名稱。

### 第六階段 名稱解析：SPP 與 SPS 都要能解析短名稱

網路位址改成 `vm02` 之後，SPP 產生 RDP 檔與 SPS 連線目標時都要解析這個短名稱。

1. **AD DNS**：在 `brian.local` 區域新增主機 (A) 記錄 `vm02`，指向 VM 的 IP。本次指向公用 IP；正式環境應指向經 VPN 可達的私人 IP。

   ![AD DNS 新增 vm02 A 記錄](../../images/sop/entra-rdp/dns-a-record-vm02.png)

   圖 11：brian.local 區域中的 vm02 主機 (A) 記錄，IP 已遮蔽。

   ```powershell
   Add-DnsServerResourceRecordA -ZoneName "<CUSTOMER_AD_DOMAIN>" -Name "vm02" -IPv4Address "<CUSTOMER_VM_IP>"
   Resolve-DnsName vm02.<CUSTOMER_AD_DOMAIN>
   ```

   影響範圍為該區域新增一筆記錄；回復時執行 `Remove-DnsServerResourceRecord -ZoneName "<CUSTOMER_AD_DOMAIN>" -RRType A -Name "vm02" -Force`。

2. **SPS**：到 **Basic Settings > Network > Naming**，DNS search domain 填 `brian.local`，Primary／Secondary DNS server 為 AD DNS，按 **Commit**。本次原值為 `yjcloud.org`，變更前請先記錄原值。

   ![SPS Naming 搜尋網域](../../images/sop/entra-rdp/sps-naming-search-domain.png)

   圖 12：DNS search domain 改為 brian.local。

3. **SPP**：到「裝置管理 > 裝置 > 網路」，編輯網路介面，**DNS 尾碼** 填 `brian.local`，儲存並在確認視窗按「儲存網路變更」。只需設定一次；漏設時的錯誤訊息見 [KB-008](../kb/spp-rdp-hostname-resolution-90012.md)。

   ![SPP 網路介面 DNS 尾碼](../../images/sop/entra-rdp/spp-network-dns-suffix.png)

   圖 13：SPP 網路介面加入 DNS 尾碼 brian.local。

### 第七階段 SPS：專用 RDP Settings 與專用連線原則（與 NTLM 並存）

SPS 的一組 RDP Settings 不能同時勾 NTLM 和 Entra ID 給同一批主機用：Entra 加入的 VM 要走 Entra ID 驗證，AD 主機要走 NTLM。做法是保留原本的 `safeguard_rdp`（3389、NTLM）不動，另建一條只給 Entra 主機用的連線原則，用不同的連接埠區分。

| 連線原則 | To | Port | RDP settings | 用途 |
|---|---|---|---|---|
| `safeguard_rdp`（既有） | `0.0.0.0/0` | 3389 | 原本的 NTLM 設定 | AD 與本機帳號主機 |
| `EntraID_rdp`（新增） | SPS 的 IP，本次 `10.16.10.121/32` | 3390 | `EntraID_Only` | Entra 加入的 VM |

1. 到 **Traffic Controls > RDP > Settings**，按 **+** 新增一組設定，命名 `EntraID_Only`。新增時預設勾選的是 NTLM。

   ![SPS 新增 RDP Settings](../../images/sop/entra-rdp/sps-rdp-settings-new.png)

   圖 14：新增 EntraID_Only，預設驗證模式仍是 NTLM。

2. 在 **Authentication mode** 取消 **Enable NTLM Authentication**，勾選 **Enable Entra ID Authentication**，保留 Server logon screen，按 **Commit**。

   ![SPS Authentication mode](../../images/sop/entra-rdp/sps-rdp-settings-auth-mode.png)

   圖 15：NTLM 已取消、Entra ID 已勾選。

3. 到 **Traffic Controls > RDP > Connections**，按 **+** 新增連線原則 `EntraID_rdp`：
   - **From**：`0.0.0.0/0`
   - **To**：SPS 自己的 IP 加 `/32`（本次 `10.16.10.121/32`）。這一欄是「用戶端連進 SPS 的位址」，**不是目標主機的 IP**。
   - **Port**：`3390`，不可與 `safeguard_rdp` 的 3389 相同。
   - **Target**：Inband destination selection，Targets 為 `*`、3389（目標主機本身的 RDP 埠）。

   ![SPS 新增 EntraID_rdp 連線原則](../../images/sop/entra-rdp/sps-connection-entraid-rdp.png)

   圖 16：EntraID_rdp 的 To 為 SPS 的 IP、Port 為 3390，Target 採 Inband destination selection。

4. 同一條原則往下，**RDP settings** 選 `EntraID_Only`。其餘欄位（Channel policy、Usermapping policy、Audit policy、Backup policy、Credential Store）以及最下方 **Functions shared with SPP** 的勾選，都比照 `safeguard_rdp`。按 **Commit**。

   ![EntraID_rdp 套用 EntraID_Only](../../images/sop/entra-rdp/sps-connection-rdp-settings.png)

   圖 17：EntraID_rdp 的 RDP settings 為 EntraID_Only，其餘原則與 safeguard_rdp 相同。

5. 確認用戶端到 SPS 的新連接埠可達：`Test-NetConnection <CUSTOMER_SPS_IP> -Port 3390`。

為什麼不能兩條都用 3389：SPS 由上往下比對連線原則，`safeguard_rdp` 的 `0.0.0.0/0`、3389 會先攔下所有連線，Entra 主機就會被 NTLM 處理而失敗。原廠社群對多條連線原則的建議也是以連接埠區分。[One Identity 社群說明](https://www.oneidentity.com/community/safeguard/f/forum/36357/spp-entitlements-connect-to-sps-profile) 實驗室曾把 To 誤填成目標 VM 的 IP，結果 SPP 產生的 RDP 檔直接連向 VM、沒有經過 SPS。

### 第八階段 SPP：存取要求原則改用目錄帳戶

在權利新增存取要求原則（本次 `Entra ID_RDP`），要求類型選「工作階段 > RDP」：

1. **安全性** 分頁的 **SPS 連線原則** 選第七階段建立的 `EntraID_rdp`。
2. **以資產為基礎的工作階段存取** 選 **目錄帳戶**，按 **瀏覽** 選第三階段的帳號。帳號必須掛在目錄類型資產下才會出現在清單中。
3. 不勾選「在簽入後變更密碼」。Other Directory 帳號的密碼變更不會寫回 Entra，勾選只會讓 SPP 記錄與實際密碼不一致。
4. **範圍** 加入目標 VM 資產。

![存取要求原則安全性分頁](../../images/sop/entra-rdp/spp-policy-directory-account.png)

圖 18：SPS 連線原則為 EntraID_rdp，以資產為基礎的工作階段存取選目錄帳戶 brian.hsing。

**SPS 連線原則的 To 或 Port 改過之後，要回 SPP 重新指定一次。** SPP 依連線原則的 To 位址與連接埠產生 RDP 連線資訊，[原廠說明可用明確的 To 位址指定 SPS 介面](https://support.oneidentity.com/technical-documents/one-identity-safeguard-for-privileged-passwords/7.1/administration-guide/140)。實驗室在 SPS 修改並 Commit 之後，SPP 下載的 RDP 檔仍帶舊位址；到這個存取要求原則把 SPS 連線原則改選別的、儲存，再選回 `EntraID_rdp`、儲存，重新申請後才帶出 `10.16.10.121:3390`。這個處理方式與[原廠人員在社群的建議](https://www.oneidentity.com/community/safeguard/f/forum/39640/customize-session-port/92104)一致。

### 第九階段 申請與驗收

1. 以申請人登入 SPP，「新增要求」選目標 VM 與代登帳號，送出後按 **啟動 RDP 工作階段**（由 SCALUS 開啟 mstsc），或用下拉選單下載 RDP 檔手動開啟。要求面板可看到使用者名稱連線字串與「MFA 代碼 (OTP)」，兩者都由 SPP 提供。

   ![SPP 要求與 OTP 欄位](../../images/sop/entra-rdp/spp-request-password-otp.png)

   圖 19：要求面板包含連線字串與 MFA 代碼 (OTP)，內容預設遮蔽。

2. mstsc 出現遠端桌面連線提示時，核對連線對象為 SPS 後允許。登入後應直接進入目標 VM 桌面，不需手動輸入 Entra 密碼或驗證碼。

   ![已代登進入 vm02](../../images/sop/entra-rdp/vm02-session-logged-in.png)

   圖 20：經 SPS 連入 vm02，電腦名稱 vm02、工作群組 WORKGROUP（只加入 Entra ID，未加入 AD 網域，屬正常）。

3. 到 SPP「報告 > 活動中心」或 SPS Search 開啟此工作階段錄影，確認可播放。

   ![SPP 活動中心錄影播放](../../images/sop/entra-rdp/spp-audit-player.png)

   圖 21：在 SPP 活動中心以 One Identity Session Audit Player 回放這次工作階段，可看到 vm02 的 Server Manager 畫面。

使用 SCALUS 啟動時，確認 SCALUS **Applications > WindowsRDPDesktopOrApp** 範本的連接埠沒有寫死。若範本有 `server port:i:3389`，SCALUS 產生的檔案會連到 3389、落入 `safeguard_rdp`，Entra 主機登入失敗；改成 `server port:i:%Port%` 後，連接埠會跟著 SPP 給的值。

| 測試項目 | 通過條件 | 本次結果 |
|---|---|---|
| 下載 RDP 檔 | `full address` 為 SPS 位址加專用連接埠；連線字串結尾為 `帳號@網域%裝置名稱` | 通過：`10.16.10.121:3390`、`brian.hsing@yhisec.com%vm02` |
| 手動開啟 RDP 檔代登 | 直接進入目標桌面 | 通過 |
| SCALUS 啟動代登 | 直接進入目標桌面 | 通過（範本連接埠改為 `%Port%` 後） |
| NTLM 主機並存 | AD 主機經 `safeguard_rdp`、3389 仍可代登 | 通過 |
| 錄影回放 | SPP／SPS 可播放 | 通過 |
| 登入身分 | `whoami` 顯示 `azuread\` 帳號 | 未記錄，驗收時補做 |
| 負向測試 | 移除 VM 登入角色後應被拒 | 未測 |

## 注意事項

### 常見錯誤

| 現象 | 原因 | 參考 |
|---|---|---|
| AADSTS293004：target-device identifier 找不到 | 連線使用的名稱與 Entra 裝置名稱不符（IP 或 Azure FQDN） | [KB-007](../kb/entra-rdp-aadsts293004.md) |
| 無法判定系統 'vm02' 的 IP 位址 (56)。(90012) | SPP 無法解析資產網路位址 | [KB-008](../kb/spp-rdp-hostname-resolution-90012.md) |
| 連線字串出現 `帳號@網域@網域` | SPP 帳號名稱填了完整 UPN | 第三階段步驟 3 |
| Your account is configured to prevent you from using this device | 代登帳號沒有 VM 登入角色 | 第一階段 |
| mstsc 錯誤碼 0x904；SPS 日誌為 `connection='safeguard_rdp'`、NTSTATUS `C000006D` | Entra 主機的連線走到 3389 的 NTLM 原則：RDP 檔或 SCALUS 範本的連接埠不是專用埠 | 第七、九階段 |
| RDP 檔的 `full address` 是目標 VM 的 IP 或舊位址 | 連線原則 To 填錯，或修改後 SPP 尚未重新指定連線原則 | 第七、八階段 |
| The sign-in method you're trying to use isn't allowed | 條件式存取要求的驗證方法 TOTP 無法滿足 | 第二、四階段 |

### 安全與維運

- 條件式存取若套用在 **Microsoft Azure Windows Virtual Machine Sign-in**，授與控制使用一般「需要多重要素驗證」時 TOTP 可滿足；若要求抗網路釣魚驗證強度則無法代登。[Microsoft 條件式存取說明](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows)
- 經 SPS 的連線由 SPP 核准流程與 SPS 錄影控管；Entra 的 RBAC 仍然有效（帳號沒角色就登不進去），但「誰可以申請」改由 SPP 權利決定，需寫入設計文件。
- 代登帳號密碼由 Entra 端維護，SPP 無法自動輪換。訂出密碼到期與更新的負責窗口。
- 錄影、SCALUS 日誌（`%LOCALAPPDATA%\SCALUS\logs\launches`）與下載的 RDP 檔都含申請權杖；測試後簽入申請並清除本機暫存檔。
- 本次測試修改了 SPS 的 DNS 搜尋網域，並新增 3390 監聽。防火牆只需對用戶端網段開放 SPS 的 3390，`safeguard_rdp` 維持原設定。

## 相關文件

- [Microsoft：以 Entra ID 登入 Azure Windows VM](https://learn.microsoft.com/en-us/entra/identity/devices/howto-vm-sign-in-azure-ad-windows)
- [Microsoft：管理 OATH 權杖](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mfa-manage-oath-tokens)
- [SPP 整合 Microsoft Entra ID（SAML 登入 SPP）](spp-entra-id.md)
- [SCALUS 安裝與設定](scalus-install.md)
- [KB-007 AADSTS293004](../kb/entra-rdp-aadsts293004.md)｜[KB-008 SPP 無法判定 IP](../kb/spp-rdp-hostname-resolution-90012.md)
