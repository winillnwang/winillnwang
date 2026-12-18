# Python Developer Portfolio

**Python Backend Development · ERP · BPM · Enterprise Application Systems**

職訓局 Python 程式設計課程第二名結訓，專注於 Python 後端開發、REST API、關聯式資料庫及企業應用系統，未來以 ERP 進銷存與 BPM 電子簽核為主要實作方向。以 PostgreSQL 為主要開發資料庫，重視業務邏輯、資料一致性、程式碼品質與自動化測試。

目前積極尋找 Python 工程師、後端工程師及企業系統開發相關職缺。

## Technical Skills｜技術能力

| 領域 | 專案實作技術 |
|---|---|
| 後端開發 | Python · Django · Django REST Framework · REST API |
| 資料庫 | PostgreSQL · MySQL · SQL · Django ORM · Database Transaction |
| 系統設計 | Service Layer · Workflow · JWT · RBAC |
| 軟體品質 | Pytest · Logging · Exception Handling |
| 工程工具 | Git · GitHub Actions CI · Docker |
| API 文件 | OpenAPI · Swagger |

補充技能：Pandas · NumPy · ETL · Data Quality（過往實作經驗）

## Projects｜精選作品

### 01｜IT Service Desk — IT 維運與工單管理

#### [Enterprise IT Service Desk Platform](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL)

企業 IT 維運暨工單管理平台｜**核心功能已完成**

以 Django REST Framework 模擬企業 MIS／Helpdesk 維運流程，整合工單、資產、使用者、部門管理與統計報表。

- 四種使用者角色與 JWT／RBAC 權限控管。
- 五階段工單生命週期、Service Layer 業務規則驗證與異動紀錄。
- 透過資料庫交易確保工單更新與歷程紀錄一致。
- 完成 MySQL 至 PostgreSQL 的資料庫後端轉換與功能驗證。
- README 記錄 52 個 Pytest 自動化測試通過，並建立 GitHub Actions CI。

**技術導覽：** [系統架構](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/docs/architecture.md) · [業務邏輯](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/tickets/services.py) · [權限控制](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/tickets/permissions.py) · [自動化測試](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/tree/main/tickets/tests) · [CI](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/actions)

**其他版本：** [MySQL / Docker 版本](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform)

## Project Roadmap｜後續專案規劃

### 02｜ERP — 進銷存管理

#### Enterprise ERP Management Platform

企業 ERP 進銷存管理平台｜**規劃中・下一個主力專案**

模擬企業從採購、驗收入庫、庫存管理到訂單出貨的營運流程。

**規劃功能：** 商品、供應商、客戶、採購單、銷售單、倉庫、庫存預留、出入庫、退貨、盤點與營運報表。

**預計展現的工程能力：** 交易一致性、庫存併發控制、業務規則驗證、單據狀態流程、冪等性與自動化測試。

預計 Repository：`enterprise-erp-management-platform`

### 03｜BPM — 電子簽核與流程管理

#### Enterprise BPM Workflow Platform

企業電子簽核管理平台｜**規劃中・ERP 完成後開始**

規劃可重複使用的電子表單與簽核流程，支援請假、加班、費用報支與採購申請等企業情境。

**規劃功能：** 組織架構、表單管理、簽核節點、階層簽核、條件式簽核、待辦工作台、核准／駁回／退回及簽核歷程。

**預計展現的工程能力：** Workflow Engine、狀態轉換、RBAC、條件規則、稽核紀錄與跨系統 API 整合。

預計 Repository：`enterprise-bpm-workflow-platform`

兩個規劃專案統一使用 Python、Django、Django REST Framework、PostgreSQL、Pytest、Docker 與 GitHub Actions。功能及技術成果將於實際完成並驗證後更新。

## Currently Learning｜持續精進

- Python 核心語法、物件導向與工程實務
- Django / DRF 後端架構、API 設計與測試
- PostgreSQL、SQL 查詢及資料庫設計
- 後端業務邏輯、資料庫交易與自動化測試
- ERP 進銷存業務流程與 BPM 簽核流程設計

## Career Focus｜職涯方向

Python 後端工程師｜Python 工程師｜ERP / BPM 企業應用系統開發

開發環境：VS Code · Windows · CMD · PostgreSQL
