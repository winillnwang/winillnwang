# Winilln Wang · Python 後端開發

**Django · REST API · PostgreSQL · 企業流程系統**

我用 Python 開發企業應用，把電子簽核、IT 工單與資產管理的業務規則，做成可操作、可測試、可追蹤的系統。我的作品著重 API 設計、角色權限、資料一致性與自動化測試。

職訓局 Python 程式設計課程第二名結訓，目前尋找 Python 後端工程師與企業系統開發相關職缺。

## 精選作品

| 作品 | 解決的問題 | 實作亮點 |
| --- | --- | --- |
| [Flowdesk · 企業電子簽核平台](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform) | 集中處理請假、採購與報銷，讓員工查詢進度、簽核者處理待辦 | 員工與管理前台、動態表單、條件式簽核、稽核紀錄 |
| [Enterprise IT Service Desk · IT 工單與資產管理](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL) | 整合 IT 工單、資產、部門與統計報表 | 工單生命週期、JWT 與角色權限、資料庫交易、MySQL 遷移至 PostgreSQL |

### Flowdesk · Enterprise BPM Workflow Platform

員工可以填寫表單、送出申請及查看簽核進度。管理者可以配置表單欄位、流程步驟及簽核人員。以採購單為例，金額達到 50,000 時，系統會在送財務前加上部門主管簽核。

- **流程設計**：表單與流程分開管理並保留版本。送件時選定本次路徑；退回重送後仍可查閱先前的任務與簽核意見。
- **資料一致性**：使用 PostgreSQL 交易與資料列鎖定處理簽核，避免同一任務被重複決策。
- **驗證結果**：員工與管理前台已整合，第一版通過 50 項測試與 GitHub Actions CI。現階段可在本機試用，正式環境尚待驗收。

[架構與試用步驟](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform#readme) · [簽核服務](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/apps/bpm/services.py) · [API 文件](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/docs/API.md) · [CI 紀錄](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/actions/runs/51586444843)

### Enterprise IT Service Desk Platform

以 Django REST Framework 實作企業 MIS 與 Helpdesk 的工單流程。四種角色依權限處理工單，系統記錄狀態異動以供查閱。

- **業務規則**：由 Service Layer 驗證工單狀態轉換，以資料庫交易同步保存工單狀態與處理歷程。
- **資料庫遷移**：保留 MySQL 版本，並完成 PostgreSQL 版本與功能驗證。

[系統架構](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/docs/architecture.md) · [業務邏輯](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/tickets/services.py) · [自動化測試](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/tree/main/tickets/tests) · [MySQL 版本](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform)

## 技術能力

| 領域 | 專案實作 |
| --- | --- |
| 後端與 API | Python、Django、Django REST Framework、REST API、OpenAPI、Swagger |
| 資料庫 | PostgreSQL、MySQL、SQL、Django ORM、資料庫交易 |
| 流程與權限 | Service Layer、狀態轉換、條件分支、角色權限（RBAC）、JWT |
| 測試與交付 | pytest、Git、GitHub Actions、Docker |
| 資料處理經驗 | Pandas、NumPy、ETL、資料品質檢查 |

## 下一個專案

**ERP 進銷存管理平台（規劃中）**。以採購、驗收入庫、庫存預留及訂單出貨為主線，練習如何在多人同時操作時維持庫存數量與單據狀態的一致性。
