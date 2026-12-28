# Winilln Wang｜Python 後端開發與資料分析

**Django · REST API · PostgreSQL · Pandas · Power BI**

以 Python 開發企業系統，也從資料匯入、品質驗證到視覺化完成分析流程。作品涵蓋 ERP、電子簽核與 IT 工單管理，以及將工業量測讀值轉為合格率、製程管制圖和 Power BI 報表的分析平台。

**作品導覽**　[工業量測與品質分析](#工業量測與品質分析power-bi) · [ERP 營運管理](#erp企業營運管理平台) · [Flowdesk 電子簽核](#flowdesk企業電子簽核平台) · [IT 工單與資產管理](#enterprise-it-service-deskit-工單與資產管理)

---

## 工業量測與品質分析｜Power BI

> [!NOTE]
> **[開啟工業量測與 Power BI 專案 ↗](https://github.com/winillnwang/Industrial-Measurement-BI-Platform)**（私有儲存庫，需存取權限）

**已完成本機展示 · ETL · 統計製程管制（SPC）· Power BI**

使用模擬量測資料，從匯入、清理到報表追查設備與量測項目的品質差異。透過 PostgreSQL 保存讀值、規格快照與匯入紀錄，讓分析結果可以回查原始量測和判定依據。

- **資料品質**　匯入 CSV、Excel 與 HTTPS JSON，檢查設備、單位、欄位與重複紀錄，並保留拒絕原因。
- **統計分析**　以 Pandas、NumPy 和 SciPy 計算分組統計及初步常態性檢查。依設備、產品與量測項目查看 I-MR 管制圖及 Cp、Cpk。
- **BI 報表**　在 Power BI 製作「品質總覽」和「ETL 匯入品質」兩頁。實測內建資料共 **3,363 筆量測，合格率 97.06%**。篩選設備 EQ-001 後顯示 **673 筆**，另以獨立 CSV 驗證重新整理。

**技術**　Python、Pandas、NumPy、SciPy、Django、PostgreSQL、Power BI、DAX

---

## ERP｜企業營運管理平台

> [!NOTE]
> **[開啟 ERP 專案 ↗](https://github.com/winillnwang/erp-inventory)**

**已完成 · 採購與銷售 · 庫存與製造 · 帳款與總帳**

以零售組裝商為案例，串接**採購收貨 → 製令完工 → 銷售出貨 → 帳款與總帳**。使用者可從工作台回查庫存異動及傳票的來源單據。

- **庫存一致性**採用 PostgreSQL 交易與資料列鎖定，讓同時出貨的單據依最新庫存判斷，多品項過帳失敗時一併回滾。
- **製造與成本追溯**在製令保存建單時的 BOM 用量快照，完工時同步過帳領料、成品入庫與標準成本結轉。
- **財務對帳**串接應收、應付、收付款與總帳，可核對存貨及帳款控制科目。

在**展示案例**中，採購請款 530 元並支付 300 元後，應付餘額為 230 元。銷售請款 425 元，折讓 85 元、收款 200 元後，應收餘額為 140 元。兩筆結果都可逐筆核對單據與傳票。

**技術**　Django Templates、Django REST Framework、PostgreSQL、pytest、GitHub Actions

**[10 分鐘面試展示](https://github.com/winillnwang/erp-inventory/blob/main/docs/demo.md)** · [架構與資料模型](https://github.com/winillnwang/erp-inventory/blob/main/docs/architecture.md) · [測試與 CI](https://github.com/winillnwang/erp-inventory/actions)

<details>
<summary>查看 ERP 營運總覽畫面</summary>

![ERP 營運總覽，顯示採購與銷售待辦、製令、庫存警示及應收應付](https://raw.githubusercontent.com/winillnwang/erp-inventory/main/docs/screenshots/dashboard.png)

</details>

---

## Flowdesk｜企業電子簽核平台

> [!NOTE]
> **[開啟 Flowdesk 專案 ↗](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform)**

**第一版已完成 · 動態表單 · 條件式簽核 · 員工與管理前台**

集中處理請假、採購與報銷。員工在前台送件並查詢進度，管理者可調整表單欄位與簽核規則。展示使用同一張採購單比較兩條路徑。金額達到 50,000 時，系統會在送財務前加上部門主管簽核。

- **流程設計**：表單與流程分開管理並保留版本。送件時選定本次路徑；退回重送後仍可查閱先前的任務與簽核意見。
- **資料一致性**：使用 PostgreSQL 交易與資料列鎖定處理簽核，避免同一任務被重複決策。
- **驗證結果**：員工與管理前台已整合，第一版通過 50 項測試與 GitHub Actions CI。現階段可在本機試用，正式環境尚待驗收。

**技術**　Django Templates、原生 JavaScript、Django REST Framework、PostgreSQL、Docker Compose

**[5 分鐘操作展示](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/docs/DEMO.md)** · [簽核引擎](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/apps/bpm/services.py) · [API 文件](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/blob/main/docs/API.md) · [CI 紀錄](https://github.com/winillnwang/Enterprise-BPM-Workflow-Platform/actions/runs/51586444843)

---

## Enterprise IT Service Desk｜IT 工單與資產管理

> [!NOTE]
> **[開啟 IT Service Desk 專案 ↗](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL)**

**核心功能已完成 · 工單生命週期 · 角色權限 · PostgreSQL 遷移**

整合企業 IT 工單、資產、部門與統計報表。四種角色依權限處理工單，系統保留狀態異動以供查閱。

- **業務規則**：由 Service Layer 驗證工單狀態轉換，以資料庫交易同步保存工單狀態與處理歷程。
- **資料庫遷移**：保留 MySQL 版本，並完成 PostgreSQL 版本與功能驗證。

**技術**　Django REST Framework、JWT、PostgreSQL、pytest、GitHub Actions

[系統架構](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/docs/architecture.md) · [工單服務程式](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/blob/main/tickets/services.py) · [自動化測試](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform-PostgreSQL/tree/main/tickets/tests) · [MySQL 版本](https://github.com/winillnwang/Enterprise-IT-Service-Desk-Platform)

---

## 技術能力

| 領域 | 技術與實作重點 |
| --- | --- |
| 後端與 API | 使用 Python、Django REST Framework 與 OpenAPI 定義 API，將核心業務規則放在服務層 |
| 資料庫 | 使用 PostgreSQL、MySQL 及 Django ORM，以交易與資料列鎖定處理庫存異動和同時簽核 |
| 流程與權限 | 設計單據狀態轉換、條件分支、角色權限（RBAC）、JWT 與操作歷程 |
| 測試與交付 | 使用 pytest 驗證權限、併發與跨模組流程，透過 GitHub Actions 執行 CI，以 Docker 提供本機展示環境 |
| 資料分析與 BI | 使用 Pandas、NumPy、SciPy 與 SQL 進行 ETL、資料品質檢查與分組統計，並以 Power BI、DAX 呈現品質指標 |

---

## 後續規劃｜銷售與獲利分析儀表板

**規劃中 · Python／Pandas · SQL／PostgreSQL · Power BI**

以零售交易資料回答兩個營運問題。哪些商品或通路帶動成長？營收上升時，毛利是否也跟著增加？計畫以 SQL 查詢核對 Power BI 指標，讓讀者能從報表數字回查資料來源與計算規則。

| 階段 | 預計實作 |
| --- | --- |
| 資料準備 | 用 Pandas 清理交易資料，檢查缺值、重複訂單與退貨紀錄，再匯入 PostgreSQL |
| 資料建模與分析 | 串接交易、商品與日期資料，定義淨營收、毛利與毛利率，讓 SQL 查詢與報表口徑一致 |
| BI 與成果 | 用 Power BI 製作可依期間、品類與通路篩選的儀表板。交付資料處理程式、SQL、指標說明與分析摘要 |

## 關於我

職訓局 Python 程式設計課程第二名結訓，目前尋找 Python 後端工程師與企業系統開發相關職缺。
