# FormWizard Pro - License & Privacy Policy

This document outlines the Business Source License (BSL 1.1) and the Privacy Policy for the FormWizard browser extension. 

---

## ⚖️ 1. License Agreement (BSL 1.1)

**Copyright (c) 2026 puffertek. All rights reserved.**

This project's source code is public and "source-available" for educational, personal testing, and security auditing purposes. By accessing or using this source code, you agree to the following terms under the **Business Source License 1.1**:

### Allowed Uses:
* You may download, view, compile, and run this extension locally for personal, non-commercial use.
* You are encouraged to review the code to verify its privacy and security compliance.

### Strictly PROHIBITED Actions:
1. **Commercial Reuse:** You may not use this source code, or any modified version of it, for any commercial purpose, including but not limited to selling the software or incorporating it into a paid product/service.
2. **Re-publishing:** You are strictly prohibited from re-publishing, hosting, or sub-licensing this extension (or its derivatives) to the Google Chrome Web Store, Microsoft Edge Add-ons, or any other extension marketplace, whether free or paid.
3. **Bypass Circumvention:** You may not modify, distribute, or publish code modifications that deliberately disable, bypass, or circumvent the product's Gumroad license key verification mechanism.

*Change Date:* Three (3) years from the initial commit of this version, this software will automatically transition to a standard open-source license (GPL-3.0).

---

## 🛡️ 2. Privacy Policy

**Last Updated: June 29, 2026**

FormWizard ("we," "our," or "the extension") is fully committed to user data minimization and strict privacy practices. FormWizard is engineered from the ground up as a **Zero-Cloud application**.

### 1. Information We Process (Strictly Local)
* **Form Profiles & Entries:** All user-inputted data, names, text variables, and configured form profiles are processed and stored **exclusively** inside your browser's isolated local storage (`chrome.storage.local`).
* **No Server Storage:** We do not operate external database servers. The developer cannot see, access, collect, or monetize your form entries. Your data remains 100% under your own local machine control.
* **Dynamic Macros:** Features like `#weekday` or real-time date computing are calculated entirely inside your local browser runtime environment.

### 2. License Verification & Financial Data
* **Gumroad Authentication:** To activate PRO features, the extension communicates directly with Gumroad's official API validation endpoint (`https://api.gumroad.com`).
* **Data Minimization:** When you submit your purchase license key, the extension transmits only the unique `UUID` key and the product identifier (`fwprok`) to verify purchase status.
* **Payment Protection:** We **never** collect, access, or store your credit card details, bank details, billing addresses, or transaction histories. All financial processing is safely handled by Gumroad. Subsequent status checks are secured offline via a local cryptographic hash token.

### 3. Third-Party Data Transfer
We do not sell, trade, rent, or transfer any user data to third parties. 

### 4. Chrome Developer Policy Compliance
FormWizard strictly complies with the Google Chrome Web Store User Data Policy, emphasizing single-purpose utility and absolute client-side security.

---

# FormWizard Pro - 授權條款與隱私權政策（中文對照）

---

## ⚖️ 1. 商業源代碼授權協議 (BSL 1.1)

**版權所有 (c) 2026 puffertek。保留所有權利。**

本專案之原始碼完全公開（Source-Available）僅供教育交流、個人測試及安全性審查之用。訪問或使用本原始碼即代表您同意接受以下 **Business Source License 1.1 (BSL 1.1)** 條款約束：

### 允許之使用範圍：
* 您可以下載、檢視、編譯並於本地端執行本擴充功能，僅限個人且非商業性質之使用。
* 歡迎審查原始碼以驗證其隱私安全合規性。

### 嚴格禁止之行為：
1. **商業重複使用：** 嚴禁將本原始碼（或其修改版本）用於任何商業目的，包括但不限於販售本軟體、或將其整合至其他付費產品與服務中。
2. **重新上架發布：** 嚴禁將本擴充功能（或其衍生版本）重新打包、命名並上架發布至 Google Chrome 線上應用程式商店、Microsoft Edge 外掛程式商店或任何其他瀏覽器擴充功能市場（無論免費或付費）。
3. **繞過驗證機制：** 嚴禁修改、散布或發布任何故意停用、破解或繞過本產品 Gumroad 授權碼驗證邏輯的代碼。

*變更日期：* 自本版本首次 Commit 起算滿三（3）年後，本軟體將自動轉換為標準開源許可證（GPL-3.0）。

---

## 🛡️ 2. 隱私權政策

**最近更新日期：2026年6月29日**

FormWizard（下稱「我們」或「本擴充功能」）堅持資料極小化原則並實踐嚴格的隱私保護。FormWizard 採用 **零雲端（Zero-Cloud）架構** 設計。

### 1. 資料處理方式（嚴格限制於本機環境）
* **表單配置與內容：** 所有由使用者輸入的資料、姓名、文字變數及設定的表單配置檔，皆**完全儲存於**您個人瀏覽器隔離的本地儲存空間（`chrome.storage.local`）中。
* **無伺服器架構：** 零雲端設計意味著我們沒有架設任何外部資料庫伺服器。開發者絕不可能檢視、收集、儲存或變現您的任何表單填寫內容。
* **動態巨集：** 諸如 `#weekday` 等動態日期與時間計算功能，完全於您的本機瀏覽器環境運行時即時處理。

### 2. 授權碼驗證與財務資料
* **Gumroad 官方驗證：** 為了啟用 PRO 專業版功能，本擴充功能會直接與 Gumroad 官方驗證端點（`https://api.gumroad.com`）進行安全通訊。
* **資料極小化：** 當您輸入授權碼時，擴充功能僅會傳輸該金鑰與產品辨識碼（`fwprok`），以向官方確認您的購買狀態。
* **付款資料防護：** 我們**絕不會**收集、存取或儲存您的信用卡卡號、帳單地址或財務隱私。所有交易完全由 Gumroad 付款閘道安全處理。後續的 PRO 狀態驗證將透過本地雜湊加密 Token 於線下完成，無需重複連網。

### 3. 第三方資料轉移
我們絕不向第三方販售、交易、出租或轉移任何使用者資料。

### 4. 符合 Chrome 開發者政策
FormWizard 完全符合 Chrome 線上應用程式商店的使用者資料政策，堅持單一用途原則與絕對的客戶端安全防護。
