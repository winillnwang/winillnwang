# Python Developer Portfolio

**Python Backend Development · Data Analytics & Business Intelligence**

職訓局 Python 程式設計課程第二名結訓，專注於 Python 後端開發、企業應用系統、資料工程與資料分析。以 PostgreSQL 為主要開發資料庫，重視業務邏輯、資料一致性、程式碼品質與自動化測試。

目前積極尋找 Python 工程師、後端工程師及企業系統開發相關職缺。

## Technical Skills｜技術能力

| 領域 | 專案實作技術 |
|---|---|
| 後端開發 | Python · Django · Django REST Framework · REST API |
| 資料庫 | PostgreSQL · MySQL · SQL · Django ORM · Database Transaction |
| 資料分析 | Pandas · NumPy · ETL · Data Quality |
| 系統設計 | Service Layer · Workflow · JWT · RBAC |
| 軟體品質 | Pytest · Logging · Exception Handling |
| 工程工具 | Git · GitHub Actions CI · Docker |
| API 文件 | OpenAPI · Swagger |

## Projects｜精選作品

### 01｜Python 後端與企業應用系統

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

### 02｜Python 資料分析與 BI

#### [US Stock Intelligence & BI Platform](https://github.com/winillnwang/us-stock-intelligence-platform)

美股投資分析與商業智慧平台｜**開發中**

目前的資料分析與 BI 主力作品，目標是整合金融資料擷取、ETL、PostgreSQL、分析引擎、REST API 與互動式儀表板。

**現有基礎：** Django 模組化專案、股票與歷史行情資料模型、資料庫 Migration、Admin 管理與資料初始化指令。

**後續開發方向：**

- 金融資料 API 串接、ETL 與資料品質驗證。
- Pandas／NumPy 金融指標、投資績效與風險分析。
- REST API、Apache ECharts 與互動式 BI Dashboard。
- JWT、自動化測試、Docker 與 GitHub Actions CI。

**技術導覽：** [資料模型](https://github.com/winillnwang/us-stock-intelligence-platform/blob/main/apps/stocks/models.py) · [開發路線圖與專案說明](https://github.com/winillnwang/us-stock-intelligence-platform/blob/main/README.md)

## Currently Learning｜持續精進

- Python 核心語法、物件導向與工程實務
- Django / DRF 後端架構、API 設計與測試
- PostgreSQL、SQL 查詢及資料庫設計
- ETL、Pandas、資料視覺化與 BI

## Career Focus｜職涯方向

Python 後端工程師｜企業應用系統開發｜資料分析與 BI

開發環境：VS Code · Windows · CMD · PostgreSQL
