# Windows System User Audit Tool

[![PowerShell](https://img.shields.io/badge/Language-PowerShell-blue.svg)](https://microsoft.com/powershell)
[![Platform](https://img.shields.io/badge/Platform-Windows-orange.svg)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-green.svg)]()

這是一個基於 PowerShell 開發的高階系統帳號稽核工具，專為 **資安檢測工程師** 與 **系統管理員** 設計。

本工具不僅撈取基本使用者資訊，更透過整合 `secedit` 與系統安全性原則 (Security Policy)，深度分析密碼複雜度與過期策略。掃描完成後，會自動生成標準化的 JSON 格式報告，便於介接 SIEM、Python 自動化腳本或網頁後端。

---

## 🚀 主要功能 (Features)

- **深度策略解析 (Deep Policy Analysis)**: 自動呼叫 `secedit` 導出並解析本機安全性原則 (`secpol.cfg`)，準確判斷全域的「密碼複雜度」與「最大密碼保存期限」設定。
- **智能權限判讀 (Smart Privilege Detection)**: 自動比對使用者 SID 是否隸屬於 Administrators 群組，精確區分管理員與一般使用者。
- **標準化時間格式 (ISO 8601)**: 將所有時間欄位 (登入時間、密碼設定時間) 統一轉換為 `yyyy-MM-ddTHH:mm:ss` 格式，確保跨系統資料交換的相容性。
- **強健的錯誤處理 (Robustness)**: 針對 null 值 (如從未登入過的帳號) 與無限期密碼進行防呆處理，確保 JSON 結構完整不報錯。
- **JSON 格式輸出**: 輸出結構化的 JSON 數據，可直接用於資安合規報告 (Compliance Report) 或進一步的數據分析。

---

## 📋 前置需求 (Prerequisites)

- **Operating System**: Windows 10, Windows 11 或 Windows Server 2016+。
- **PowerShell**: 建議使用 PowerShell 5.1 或 PowerShell Core 7+。
- **權限要求**:
    - ⚠️ 必須以系統管理員身分 (Run as Administrator) 執行。
    - **原因**: 讀取安全性原則與 `LastLogon` 屬性需要高權限。

---

## ⚙️ 執行策略設定 (Configuration)

若您是首次執行 PowerShell 腳本，可能需要調整執行策略：

```powershell
# 允許執行本地腳本
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

## 🚀 使用說明 (Usage)

1. **準備腳本**  
     將程式碼儲存為 `Get-SystemUserAudit.ps1`。

2. **啟動程式**  
     開啟 PowerShell (以系統管理員身分)，並執行：

     ```powershell
     .\Get-SystemUserAudit.ps1
     ```

3. **進階操作 (輸出至檔案)**  
     若需將結果儲存為檔案以供後續分析：

     ```powershell
     .\Get-SystemUserAudit.ps1 | Out-File "Audit_Report.json" -Encoding utf8
     ```

---

## 📂 輸出資料結構 (Output Schema)

程式將輸出如下列格式的 JSON 陣列：

```json
[
        {
                "User_Name": "Administrator",
                "Enabled": true,
                "Source": "Local",
                "Account_Type": "User",
                "Privilege_Level": "Administrator",
                "Last_Logon_Time": "2025-12-18T10:15:30",
                "Last_Password_Set": "2025-01-01T09:00:00",
                "Password_Expires_Time": "2025-02-12T09:00:00",
                "Password_Complexity_On": true,
                "Description": "Built-in account for administering the computer/domain"
        },
        {
                "User_Name": "Guest",
                "Enabled": false,
                "Source": "Local",
                ...
        }
]
```

---

## ⚠️ 免責聲明 (Disclaimer)

本工具僅供安全性測試、系統管理與合規性稽核用途。使用本工具進行掃描前，請確保您擁有該系統的管理權限或明確授權。使用者需自行承擔因使用本工具而產生的所有風險。

---

## 📝 版本紀錄 (Version History)

- **v1.0 (Current)** - 2025-12-19
    - [初始] 釋出核心稽核腳本。
    - [新增] 支援 `secedit` 解析系統密碼策略 (複雜度/過期天數)。
    - [新增] 自動計算密碼到期日邏輯。
    - [新增] ISO 8601 時間格式化與 JSON 輸出支援。

---

## 👥 作者 (Authors)

- **Sapang** - 專案開發與核心邏輯 (Core Developer)
- **Gemini** - AI 協作助手與程式優化 (AI Assistant)
