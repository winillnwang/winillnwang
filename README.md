# Winilln Wang · Python 後端開發

**Django · REST API · PostgreSQL · 企業流程系統**

以 Python 開發企業應用，重視 API 設計、資料一致性與自動化測試。

---

## ERP｜企業營運管理平台

> [!NOTE]
> **[開啟 ERP 專案 ↗](https://github.com/winillnwang/erp-inventory)**

**已完成 · 採購與銷售 · 庫存與製造 · 帳款與總帳**

以零售組裝商為案例，從原料採購與收貨一路走到製令完工、成品出貨和財務入帳。庫存異動與傳票都能回查來源單據。

- **庫存一致性**採用 PostgreSQL 交易與資料列鎖定，讓同時出貨的單據依最新庫存判斷，多品項過帳失敗時一併回滾。
- **製造與成本追溯**在製令保存建單時的 BOM 用量快照，完工時同步過帳領料、成品入庫與標準成本結轉。
- **財務對帳**串接應收、應付、收付款與總帳，可核對存貨及帳款控制科目。

**[10 分鐘面試展示](https://github.com/winillnwang/erp-inventory/blob/main/docs/demo.md)** · [架構與資料模型](https://github.com/winillnwang/erp-inventory/blob/main/docs/architecture.md) · [測試與 CI](https://github.com/winillnwang/erp-inventory/actions)

---

## Flowdesk｜企業電子簽核平台

> [!NOTE]
> **[開啟 Flowdesk 專案 ↗](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform)**

**動態表單 · 條件式簽核 · 員工與管理前台**

集中處理請假、採購與報銷。以採購單為例，金額達到 50,000 時，系統會在送財務前加上部門主管簽核。

- **流程設計**：表單與流程分開管理並保留版本。送件時選定本次路徑；退回重送後仍可查閱先前的任務與簽核意見。
- **資料一致性**：使用 PostgreSQL 交易與資料列鎖定處理簽核，避免同一任務被重複決策。
- **驗證結果**：員工與管理前台已整合，第一版通過 50 項測試與 GitHub Actions CI。現階段可在本機試用，正式環境尚待驗收。

**[5 分鐘操作展示](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/docs/DEMO.md)** · [簽核引擎](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/apps/bpm/services.py) · [API 文件](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/docs/API.md) · [CI 紀錄](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/actions/runs/51586444843)

---

## Enterprise IT Service Desk｜IT 工單與資產管理

> [!NOTE]
> **[開啟 IT Service Desk 專案 ↗](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL)**

**工單生命週期 · 角色權限 · PostgreSQL 遷移**

整合企業 IT 工單、資產、部門與統計報表。四種角色依權限處理工單，系統保留狀態異動以供查閱。

- **業務規則**：由 Service Layer 驗證工單狀態轉換，以資料庫交易同步保存工單狀態與處理歷程。
- **資料庫遷移**：保留 MySQL 版本，並完成 PostgreSQL 版本與功能驗證。

[系統架構](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/docs/architecture.md) · [自動化測試](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/tree/main/tickets/tests) · [MySQL 版本](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform)

---

## 技術能力

| 領域 | 專案實作 |
| --- | --- |
| 後端與 API | Python、Django、Django REST Framework、REST API、OpenAPI、Swagger |
| 資料庫 | PostgreSQL、MySQL、SQL、Django ORM、資料庫交易 |
| 流程與權限 | Service Layer、狀態轉換、條件分支、角色權限（RBAC）、JWT |
| 測試與交付 | pytest、Git、GitHub Actions、Docker |
| 資料處理經驗 | Pandas、NumPy、ETL、資料品質檢查 |

---

## 下一個專案｜資料分析＋BI

### 銷售與獲利分析儀表板

**規劃中 · Python／Pandas · SQL／PostgreSQL · Power BI**

以零售交易資料分析營收與毛利，回答兩個營運問題：哪些商品或通路帶動成長？營收上升時，是否也帶來更多毛利？

| 階段 | 預計實作 |
| --- | --- |
| 資料準備 | 用 Pandas 清理交易資料，檢查缺值、重複訂單與退貨紀錄，再匯入 PostgreSQL |
| 資料建模與分析 | 串接交易、商品與日期資料，定義淨營收、毛利與毛利率，讓 SQL 查詢與報表口徑一致 |
| BI 與成果 | 用 Power BI 製作可依期間、品類與通路篩選的儀表板。交付資料處理程式、SQL、指標說明與分析摘要 |

## 關於我

職訓局 Python 程式設計課程第二名結訓，目前尋找 Python 後端工程師與企業系統開發相關職缺。
