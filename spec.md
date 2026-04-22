# AI Database Query Platform 系統設計書

## 1. 文件定位

本文件定義 Query Gate 的 MVP 規格。

本版本只處理一條主線：

* 對外提供 AI 可安全使用的資料庫查詢與受控異動能力
* 初期只支援 PostgreSQL 作為使用者資料來源
* 平台自身營運資料存放於 MongoDB，但不對 AI 暴露

本文件不混用 MongoDB Query Model 與 SQL Query Model。除非特別標註為未來擴充，所有查詢、權限、Schema、API 與 Tool 設計皆以 PostgreSQL 為準。

---

## 2. 目標

打造一個讓 AI 可透過標準介面安全查詢 PostgreSQL 的平台，支援多 Project、多 Environment，並提供：

* 可機器讀取的 OpenAPI 規格
* 可給 AI Agent 使用的 MCP Server
* 嚴格的權限控管
* 完整的審計與可觀測性

平台的核心價值不是直接讓 AI 執行 SQL，而是提供一個受控的 Query Gateway。

---

## 3. MVP 範圍

### 3.1 In Scope

* 多 Project 管理
* 多 Environment 管理
* PostgreSQL 連線設定與驗證
* Secret Store / KMS 整合
* Schema 擷取與 Registry
* Read Query DSL
* 受控 Create / Update Mutation DSL
* Table / Column / Row-level 權限控管
* API Key / JWT 驗證
* OpenAPI 與 MCP Tool 輸出
* Audit Log
* Rate Limit / Timeout / Result Limit / Cost Guardrail
* Mutation Approval Flow

### 3.2 Out of Scope

* MongoDB 作為使用者資料來源
* 任意 raw SQL 執行
* DDL 操作
* Delete 操作
* 複雜 BI / OLAP 引擎
* 向量檢索
* 自然語言直接轉 SQL

---

## 4. 關鍵決策

### 4.1 使用者資料來源

初期只支援：

* PostgreSQL

未來才考慮：

* MySQL
* SQL Server
* BigQuery
* Snowflake

### 4.2 平台自身資料庫

平台內部資料存放於：

* MongoDB

用途包含：

* 使用者帳號
* Project / Environment 設定
* Secret Reference Metadata
* API Key Metadata
* Audit Log
* Schema Snapshot
* Mutation Approval Record

注意：

* MongoDB 只用於平台內部營運資料
* AI 不會查詢平台 MongoDB
* OpenAPI / MCP 對外只操作使用者的 PostgreSQL

### 4.3 查詢模式

AI 不可直接提交 raw SQL。

AI 只能呼叫平台提供的 Tool / API，提交平台定義的 DSL。後端負責：

* 驗證 DSL
* 套用權限
* 注入 row-level filter
* 轉換為參數化 SQL
* 執行查詢或異動

---

## 5. 系統架構

```text
AI Client (ChatGPT / Claude / Internal Agent)
        ↓
MCP Server / OpenAPI Layer (.NET 10)
        ↓
Auth & Principal Resolution
        ↓
Request Validation Layer
        ↓
Permission & Policy Layer
        ↓
Query DSL Engine / Mutation DSL Engine
        ↓
SQL Builder
        ↓
PostgreSQL Driver (Npgsql)
        ↓
Customer PostgreSQL

Platform MongoDB
  ├─ Project / Environment Metadata
  ├─ Schema Registry Snapshot
  ├─ Audit Log
  └─ Mutation Approval Record

Secret Store / KMS
  ├─ DB Credentials
  ├─ API Key Secret Material
  └─ Encryption Key Material
```

---

## 6. 核心名詞

### 6.1 Project

Project 是對外提供 API / MCP 的主要租戶單位。

每個 Project 代表一個業務系統或資料域，例如：

* `shop-core`
* `crm`
* `billing`

### 6.2 Environment

Environment 是 Project 之下的資料庫連線上下文，例如：

* `dev`
* `staging`
* `prod`

每個 Environment 對應一組獨立的 PostgreSQL 連線資訊、Schema Snapshot、權限策略與 API 入口。

### 6.3 Principal

Principal 是平台做授權判斷的主體。

來源可以是：

* JWT 中的 `sub`
* API Key 綁定的 service identity
* 由上游系統透過受信任欄位傳入的 end-user identity

MVP 規則：

* 每次 request 必須解析出單一 principal
* Row-level 權限條件中的 `current_principal` 必須可從 request context 取得
* 若無 principal，則只能使用不依賴 user identity 的 service-level policy

---

## 7. 使用者流程

### 7.1 Project 建立流程

1. 使用者建立 Project
2. 為 Project 建立一個或多個 Environment
3. 輸入 PostgreSQL 連線參數
4. 系統顯示平台對外固定 IP
5. 使用者將該 IP 加入 PostgreSQL 白名單
6. 系統驗證連線
7. 系統抓取 schema metadata
8. 系統建立 schema snapshot
9. 使用者設定權限策略
10. 系統產生對應 Environment 的 OpenAPI 與 MCP URL

### 7.2 連線欄位

Environment 輸入欄位：

* host
* port
* database
* username
* password
* ssl_mode
* default_schema（可選）

安全規則：

* 不在一般 metadata 中保存 plaintext password
* 實際敏感連線資訊必須存於 Secret Store
* Environment metadata 只保存 `secret_ref`

### 7.3 Secret 建立流程

1. 使用者提交 PostgreSQL 帳密
2. 平台將敏感欄位寫入 Secret Store
3. Secret Store 回傳 `secret_ref`
4. 平台只在 Environment metadata 中保存 `secret_ref`
5. query / mutation 執行時，平台於 runtime 以 `secret_ref` 取回密文並建立連線

---

## 8. Secret Architecture

### 8.1 設計原則

敏感資料不可只依賴 Platform MongoDB 保管。

MVP 必須有獨立的 Secret Store，可對接：

* 雲端 KMS + Secret Manager
* HashiCorp Vault
* 平台自管但具備 envelope encryption 的 secret service

### 8.2 存放內容

Secret Store 至少負責保存：

* PostgreSQL username / password
* API Key secret material
* 用於欄位加密或簽章驗證的 key material

### 8.3 平台資料庫允許保存的內容

Platform MongoDB 只保存非敏感 metadata，例如：

* `secret_ref`
* secret 類型
* 建立時間
* 最後輪替時間
* 狀態

Platform MongoDB 不保存：

* plaintext password
* plaintext API key
* 可直接重建 DB 連線的完整 secret payload

### 8.4 Runtime 存取規則

* 只有 API / Query 執行服務可讀取 Secret Store
* 讀取必須走受控 service identity
* secret 只可在記憶體中短暫存在
* 不可寫入 log、audit、error message

### 8.5 Secret Rotation

MVP 至少需支援：

* 手動輪替 DB credential
* 更新 `secret_ref` 指向的新版本
* 輪替後重新驗證連線

若輪替失敗：

* 保留舊版 secret reference
* Environment 狀態標記為需人工處理

---

## 9. 資料模型

### 9.1 Project

* `id`
* `name`
* `slug`
* `owner_user_id`
* `status`
* `created_at`
* `updated_at`

### 9.2 Environment

* `id`
* `project_id`
* `name`
* `db_type`，MVP 固定為 `postgresql`
* `database_name`
* `host`
* `port`
* `default_schema`
* `secret_ref`
* `allowed_egress_ip`
* `schema_snapshot_version`
* `status`
* `created_at`
* `updated_at`

注意：

* `connection_string` 不作為一般欄位保存
* 若系統內部需要組合 connection string，必須在 runtime 由 `secret_ref` 取得 secret 後產生

### 9.3 API Credential

* `id`
* `project_id`
* `environment_id`
* `type` (`api_key` / `jwt_client`)
* `principal_mapping`
* `policy_id`
* `status`
* `created_at`

### 9.4 Policy

* `id`
* `project_id`
* `environment_id`
* `name`
* `read_tables`
* `write_tables`
* `column_allowlist`
* `row_filters`
* `require_mutation_approval`
* `max_rows`
* `max_query_cost`
* `max_update_rows`
* `created_at`

---

## 10. 對外 API 與 URL 規則

### 10.1 Environment 為 API 隔離單位

為避免 `dev/staging/prod` 混淆，OpenAPI 與 MCP 以 Environment 為對外入口單位。

建議 URL：

* `/{project}/{environment}/openapi.json`
* `/{project}/{environment}/schema`
* `/{project}/{environment}/query`
* `/{project}/{environment}/mutation`

例如：

* `/shop-core/dev/openapi.json`
* `/shop-core/prod/query`

### 10.2 為何不用只有 Project 路徑

若只用 `/{project}`，無法清楚區分：

* 不同資料庫連線
* 不同 schema snapshot
* 不同權限策略
* 不同寫入保護策略

因此 MVP 明確規定：Environment 必須體現在路由中。

---

## 11. Schema Registry

### 11.1 目的

Schema Registry 是 AI 查詢與後端驗證的共同依據。

AI 不應猜欄位名或表名，應根據平台公開的 schema 能力生成 DSL。

### 11.2 內容

* tables
* columns
* column types
* nullable
* default value
* primary key
* foreign key
* index metadata

### 11.3 來源

* `information_schema`
* `pg_catalog`

### 11.4 更新策略

* Environment 建立成功時抓取
* 可由管理介面手動 refresh
* 可設定定期 refresh

### 11.5 對查詢引擎的作用

Schema Registry 用於：

* 驗證 table 是否存在
* 驗證 column 是否存在
* 驗證 join 關係是否合法
* 驗證 data type
* 決定哪些欄位允許被查詢或修改

---

## 12. Query DSL 設計

### 12.1 設計原則

* 僅允許平台定義的結構化 DSL
* 不允許 raw SQL fragment
* 後端統一轉為參數化 SQL
* 所有欄位與表名必須能對應 Schema Registry

### 12.2 Read Query DSL

```json
{
  "from": "orders",
  "select": ["orders.id", "orders.amount", "users.name", "orders.created_at"],
  "join": [
    {
      "type": "inner",
      "table": "users",
      "on": [
        {
          "left": "orders.user_id",
          "op": "=",
          "right": "users.id"
        }
      ]
    }
  ],
  "where": [
    {
      "field": "orders.amount",
      "op": ">",
      "value": 100
    }
  ],
  "order_by": [
    {
      "field": "orders.created_at",
      "direction": "desc"
    }
  ],
  "limit": 50
}
```

### 12.3 Read DSL 限制

* `from` 只能是一個 base table
* `join` 深度上限預設為 `2`
* `limit` 必填，且不可超過 policy 上限
* `select` 不可使用 `*`
* `where` 欄位必須在允許清單內
* 不允許子查詢
* 不允許任意 SQL function

### 12.4 Mutation DSL

MVP 只支援：

* `create`
* `update`

不支援：

* `delete`
* `ddl`
* bulk arbitrary script

#### Create

```json
{
  "action": "create",
  "table": "orders",
  "data": {
    "user_id": "123",
    "amount": 500
  }
}
```

#### Update

```json
{
  "action": "update",
  "table": "orders",
  "where": [
    {
      "field": "id",
      "op": "=",
      "value": "order_1"
    }
  ],
  "data": {
    "amount": 999
  }
}
```

### 12.5 Mutation DSL 限制

* `table` 必須在 write allowlist 內
* `where` 對 `update` 為必填
* 禁止 full table update
* `data` 欄位必須通過 schema type validation
* 不可修改受保護欄位
* `update` 預設最大影響筆數為 `1`
* 只有 policy 顯式放寬 `max_update_rows` 時才允許多筆更新

---

## 13. MCP Tool 設計

### 13.1 `query_data`

用途：

* 查詢資料

輸入：

* Read Query DSL

規則：

* read-only
* 自動套用權限與 row filter
* 轉為參數化 SQL

### 13.2 `create_record`

用途：

* 新增資料

輸入：

* Create Mutation DSL

規則：

* 驗證 schema
* 驗證 write permission
* 自動補系統預設欄位，例如 `created_at`
* 若 policy 要求審批，則進入 approval flow 而非直接執行

### 13.3 `update_record`

用途：

* 修改資料

輸入：

* Update Mutation DSL

規則：

* `where` 必填
* 驗證 schema 與 write permission
* 禁止 full table update
* 若 policy 要求審批，則進入 approval flow

---

## 14. 權限模型

### 14.1 層級

MVP 權限模型只使用關聯式資料庫語意：

* Project-level
* Table-level
* Column-level
* Row-level

不使用：

* collection-level
* document-level

### 14.2 預設策略

* 預設 deny all
* 明確授權才可讀取或修改
* read / write 權限分離

### 14.3 Row-level Filter

Row-level policy 由平台在執行前自動注入。

範例：

```json
{
  "field": "orders.user_id",
  "op": "=",
  "value_from": "current_principal"
}
```

表示：

* request 若解析出的 principal 為 `user_123`
* 則系統在查詢時自動附加 `orders.user_id = 'user_123'`

### 14.4 Principal Mapping

為了讓 row-level policy 可執行，必須定義 principal mapping，例如：

* JWT `sub` 對應 `current_principal`
* API Key 對應固定 service principal
* 上游代傳的 `end_user_id` 經過簽章驗證後對應 `current_principal`

若找不到 principal mapping：

* 拒絕需要 user-scoped row-level policy 的 request

---

## 15. Mutation Approval Flow

### 15.1 為何需要

AI 的最大風險在於誤寫資料，因此寫入操作不能只靠 schema validation。

### 15.2 MVP 策略

每個 policy 可設定：

* `require_mutation_approval = true`
* `require_mutation_approval = false`

### 15.3 執行模式

若 `false`：

* 平台在權限檢查通過後直接執行 mutation

若 `true`：

* 平台建立 approval record
* mutation 狀態為 `pending`
* 由管理者或外部審核流程批准後再執行

### 15.4 Approval Record

approval record 至少包含：

* `approval_request_id`
* `project_id`
* `environment_id`
* `principal`
* `action`
* `target_table`
* `normalized_mutation_dsl`
* `resolved_row_scope`
* `row_count_estimate`
* `status`
* `requested_at`
* `approved_at`
* `approved_by`

### 15.5 凍結語意

為避免審批前後資料變動導致語意漂移，MVP 定義以下規則：

* `update` 進入 approval flow 時，平台必須先解析並保存 `resolved_row_scope`
* `resolved_row_scope` 應優先保存目標列主鍵清單
* 若無法安全解析為主鍵集合，則拒絕進入 approval flow

建議規則：

* 需審批的 `update` 應只允許針對主鍵或唯一鍵條件更新
* 若資料表有版本欄位，例如 `updated_at` 或 `version`，批准執行前應再次驗證

### 15.6 執行前再驗證

approval 通過後，正式執行前仍需檢查：

* policy 仍然有效
* target row 仍存在
* target row 未超出原先 `resolved_row_scope`
* 若有 optimistic concurrency 欄位，值未變更

若再驗證失敗：

* 不執行 mutation
* approval record 狀態標記為 `invalidated`
* 回傳需重新建立 request

### 15.7 API 結果

當 mutation 進入審批時，API 不回傳成功寫入，而回傳：

* `status = pending_approval`
* `approval_request_id`

---

## 16. 安全機制

### 16.1 查詢安全

* 禁止 raw SQL
* DSL schema validation
* 僅輸出參數化 SQL
* join 深度限制
* query timeout
* max rows 限制
* 必填 limit
* rate limit
* schema / policy mismatch 時直接拒絕

### 16.2 寫入安全

* write allowlist
* 強制 `where`
* 禁止 full table update
* 受保護欄位不可修改
* mutation approval
* 預設 `update` 最大影響筆數為 `1`
* 若 policy 顯式放寬，才允許多筆更新

### 16.3 連線安全

* 平台以固定 egress IP 連出
* 使用者需自行將 IP 加入資料庫白名單
* 密碼等敏感資訊透過 Secret Store 管理

### 16.4 DB 帳號建議

建議使用者提供兩組帳號：

* read-only 帳號給 query 使用
* 受限 write 帳號給 mutation 使用

MVP 允許先只使用一組帳號，但文件與產品應明確標示風險。

---

## 17. Audit Log

### 17.1 紀錄內容

每次 request 至少記錄：

* request_id
* timestamp
* principal
* project
* environment
* tool_name
* input DSL
* injected policy filter
* generated SQL template
* SQL parameters 摘要
* returned row count
* execution time
* status
* error message

### 17.2 Masking 規則

Audit Log 不可直接保存完整敏感值。

至少應對以下資料做遮罩、截斷或雜湊：

* email
* phone
* token
* password
* address
* 身分證號或同等級識別碼

建議策略：

* DSL 中的 sensitive literal 以 mask 後形式保存
* SQL parameters 不保存完整值，只保存型別、欄位名、長度與摘要
* error message 不可回寫 secret 或原始 DB credential

### 17.3 Retention

MVP 應定義 audit 保留策略，例如：

* 線上保存 90 天
* 歸檔保存 1 年

實際天數可依法規與客戶需求調整，但不可無限期無控保留。

### 17.4 目的

Audit Log 用於：

* 安全追蹤
* 事故調查
* 成本分析
* 行為稽核

---

## 18. Query Engine 設計

### 18.1 核心介面

```csharp
interface IQueryEngine
{
    Task<QueryResult> ExecuteQuery(QueryRequest request);
    Task<MutationResult> ExecuteMutation(MutationRequest request);
}
```

### 18.2 PostgreSQLQueryEngine

職責：

* 接收已驗證的 DSL
* 依 Schema Registry 驗證表與欄位
* 套用 Policy
* 產生參數化 SQL
* 執行 SQL
* 回傳標準結果

### 18.3 未來擴充方式

未來若支援其他資料來源，應透過 adapter / engine 擴充，例如：

* `MySqlQueryEngine`
* `SqlServerQueryEngine`
* `BigQueryEngine`

但這些不屬於 MVP 範圍。

---

## 19. API 設計

### 19.1 OpenAPI 路徑

```text
GET  /{project}/{environment}/schema
POST /{project}/{environment}/query
POST /{project}/{environment}/mutation
GET  /{project}/{environment}/openapi.json
```

### 19.2 認證方式

MVP 支援：

* `Authorization: Bearer <jwt>`
* `Authorization: Bearer <api_key>`
* 或 `X-API-Key: <api_key>`

實作時應固定一種主要格式，避免 client 歧義。

### 19.3 Schema / OpenAPI 可見性

`/schema` 與 `openapi.json` 屬於 credential-sensitive 輸出。

也就是說：

* 不同 credential 可能看到不同的 table / column 能力
* 輸出應以該 caller 對應的 policy 過濾後結果為準

若 caller 無有效 credential：

* 不回傳 schema
* 不暴露完整 OpenAPI 能力

### 19.4 `GET /schema`

回傳此 Environment 的可查詢 schema 視圖。

MVP 建議：

* 回傳經過 policy 過濾後的 schema，避免暴露不可用欄位

Response 範例：

```json
{
  "project": "shop-core",
  "environment": "prod",
  "tables": [
    {
      "name": "orders",
      "columns": [
        { "name": "id", "type": "uuid", "nullable": false },
        { "name": "amount", "type": "numeric", "nullable": false }
      ]
    }
  ]
}
```

### 19.5 `POST /query`

* 輸入 Read Query DSL
* 執行讀取查詢
* 回傳資料與 metadata

Request 範例：

```json
{
  "from": "orders",
  "select": ["orders.id", "orders.amount"],
  "where": [
    {
      "field": "orders.id",
      "op": "=",
      "value": "ord_123"
    }
  ],
  "limit": 1
}
```

Response 範例：

```json
{
  "status": "success",
  "data": [
    {
      "id": "ord_123",
      "amount": 500
    }
  ],
  "meta": {
    "row_count": 1,
    "duration_ms": 18,
    "request_id": "req_001"
  }
}
```

### 19.6 `POST /mutation`

* 輸入 Mutation DSL
* 執行新增或修改
* 視 policy 決定直接執行或進入 approval flow

直接成功回應範例：

```json
{
  "status": "success",
  "action": "update",
  "affected_rows": 1,
  "request_id": "req_002"
}
```

待審批回應範例：

```json
{
  "status": "pending_approval",
  "approval_request_id": "apr_001",
  "request_id": "req_003"
}
```

### 19.7 Error Response

統一錯誤格式：

```json
{
  "error": {
    "code": "POLICY_DENIED",
    "message": "Write access to table orders is not allowed.",
    "request_id": "req_004"
  }
}
```

建議錯誤碼：

* `UNAUTHORIZED`
* `FORBIDDEN`
* `INVALID_DSL`
* `SCHEMA_VALIDATION_FAILED`
* `POLICY_DENIED`
* `QUERY_TIMEOUT`
* `APPROVAL_REQUIRED`
* `APPROVAL_INVALIDATED`
* `INTERNAL_ERROR`

### 19.8 OpenAPI 契約要求

`openapi.json` 至少要明確描述：

* 認證方式
* `/schema` request/response
* `/query` request/response
* `/mutation` request/response
* 成功與錯誤格式
* `pending_approval` 回應模型
* 共用 enum 與 DSL schema

---

## 20. OpenAPI 與 MCP 對齊原則

### 20.1 單一契約來源

OpenAPI 與 MCP Tool 不應各自維護不同 schema。

MVP 建議：

* 以單一 DSL schema 作為 source of truth
* OpenAPI 與 MCP Tool input/output 由同一份 schema 生成或共用

### 20.2 Tool 與 API 對應

* `query_data` 對應 `POST /query`
* `create_record` 對應 `POST /mutation`
* `update_record` 對應 `POST /mutation`

---

## 21. 技術選型

### 21.1 Backend

* .NET 10
* ASP.NET Core
* Minimal API 或 Controller

### 21.2 資料庫與 Driver

平台資料庫：

* MongoDB

使用者資料庫：

* PostgreSQL

Driver：

* Npgsql
* MongoDB .NET Driver

### 21.3 驗證

* JWT
* API Key

---

## 22. 非功能需求

* 高安全性
* 高可觀測性
* 可擴展的 Query Engine 架構
* 清楚的租戶與 environment 隔離
* 寫入操作可稽核、可審批、可限制

---

## 23. 風險與對策

| 風險 | 對策 |
| --- | --- |
| AI 誤更新資料 | 限制 mutation、強制 where、approval flow |
| 高成本查詢拖垮資料庫 | limit、timeout、join depth limit、max rows、cost guardrail |
| 權限外洩 | deny by default、table/column/row-level policy、filtered schema |
| dev/prod 混用 | environment 明確入路徑、獨立 credential、獨立 policy |
| schema 變更導致查詢失敗 | schema refresh、versioned snapshot、執行前 validation |

---

## 24. 使用情境

### 24.1 AI 客服查詢訂單

使用者詢問：

「幫我查最近一筆訂單狀態」

流程：

1. AI 呼叫 `query_data`
2. AI 送出 DSL，查 `orders`
3. 平台注入 `orders.user_id = current_principal`
4. 平台轉為參數化 SQL
5. 回傳單筆訂單結果

特點：

* read-only
* row-level 安全隔離
* 不暴露 raw SQL

### 24.2 AI 協助建立訂單

使用者詢問：

「幫我建立一筆測試訂單」

流程：

1. AI 呼叫 `create_record`
2. 平台驗證 `orders` 是否在 write allowlist
3. 平台驗證欄位與型別
4. 若該 Environment 需要審批，建立 approval request
5. 若不需審批，執行 insert 並記錄 audit log

---

## 25. 後續擴充方向

以下不屬於 MVP，但可作為下一階段：

* group by / aggregate DSL
* Query cost estimation
* Explain plan 分析
* 自然語言轉 DSL
* 多資料來源 adapter
* Delete with approval
* BI 導向報表能力
