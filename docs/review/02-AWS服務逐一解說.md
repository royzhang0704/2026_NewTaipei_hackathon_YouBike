# 02｜AWS 服務逐一白話解說

> 每個服務都用同一個格式講：**是什麼（比喻）→ 在這個專案做什麼 → 為什麼選它 → 你該知道的設定 → 程式在哪**
>
> 圖例：✅ 從程式/文件確定　🔍 推論，請去 console 確認

---

## 總表：先看全貌

| # | 服務 | 比喻 | 在本專案的角色 | 名稱 |
|---|---|---|---|---|
| 1 | **CloudFront** | 大樓的「總機櫃台」 | 唯一對外入口，分流靜態網頁與 API | （網址 `d1p5vz2q9c26xn.cloudfront.net`） |
| 2 | **S3** | 倉庫 | 放前端網頁檔、模型檔、AI 知識庫文件 | `youbike-web`、`imsoft-ubike-agentcore-kb` |
| 3 | **VPC / Subnet** | 有圍牆的園區 + 分棟 | 把後端和資料庫關在私有網路 | public / private subnet |
| 4 | **ALB** | 園區大門的警衛 + 分流員 | 把 `/api` 請求平均分給後端容器 | — |
| 5 | **ECS** | 自動管理的「貨櫃碼頭」 | 跑兩個後端服務（容器） | `youbike-api`、`youbike-demo-loop` |
| 6 | **RDS PostgreSQL** | 有人幫你保養的檔案室 | 存所有資料：水位、預測、風險、調度單 | `youbike-db` |
| 7 | **SageMaker** | 租來的「AI 預測專家」 | 跑 DeepAR 預測模型 | endpoint `youbike-deepar-*` |
| 8 | **Bedrock AgentCore** | 租來的「AI 發言人」+ 參考書架 | 調度助理聊天 | harness `imsoft_ubike_agentcore_harness` |
| + | IAM | 門禁卡系統 | 誰能呼叫哪個服務 | — |
| + | ECR / CloudWatch 🔍 | 貨櫃映像倉庫 / 監視器 | 放 Docker image / 收 log | — |

---

## 1. CloudFront —— 總機櫃台

### 是什麼
CDN（內容傳遞網路）。AWS 在全球有幾百個「邊緣節點」，CloudFront 把你的網頁複製一份放在離使用者最近的節點，使用者就不必每次都連回 AWS 東京/美西機房。

**比喻**：一棟大樓的總機櫃台。訪客（瀏覽器）只會走到櫃台，櫃台看你要什麼：
- 要拿「宣傳手冊」（HTML/JS/CSS）→ 從旁邊的架子（S3）直接給你，而且常拿的會先放櫃台上（快取）
- 要「找某個部門辦事」（`/api/...`）→ 幫你轉接到裡面（ALB）

### 在本專案做什麼 ✅
- 使用者打開 `https://d1p5vz2q9c26xn.cloudfront.net/` → CloudFront 從 S3 拿 `index.html` 和 JS
- 網頁裡的 JS 呼叫 `/api/v1/stations` → **同一個網域**，CloudFront 依路徑規則（behavior）轉給 ALB

### 為什麼選它
1. **同源（same-origin）**：網頁和 API 在同一個網域下，前端用相對路徑 `/api/...` 就好（見 `frontend/src/api/client.ts` 的 `getApiBase()` 回傳 `''`），不用處理跨網域（CORS）問題
2. **HTTPS 免費**：CloudFront 預設網域自帶 TLS 憑證
3. **唯一入口**：對外只開一個門，好管理

### 你該知道的設定 🔍
- 至少兩個 **behavior**（路由規則）：
  - `/api/*` → origin = ALB，**不快取**（API 資料每秒在變）
  - `default (*)` → origin = S3，快取
- S3 origin 用 **OAC（Origin Access Control）**：S3 bucket 不公開，只允許這個 CloudFront 讀（架構圖有寫 `youbike-web · OAC`）
- SPA 的錯誤頁設定：React Router 的 `/login` 這種路徑在 S3 不存在，通常會設「403/404 → 回 `/index.html`」
- ⚠️ `vite.config.ts` 註解提到：這個 404→index.html 規則曾讓地圖 worker 檔遺失時偽裝成 MIME 錯誤，很難查

---

## 2. S3 —— 倉庫

### 是什麼
物件儲存。你可以把它想成「無限大的雲端硬碟」，每個檔案是一個 object，放在 bucket（桶子）裡。按容量收費，極便宜。

### 在本專案有三種用途

| Bucket | 放什麼 | 誰讀 | 確定度 |
|---|---|---|---|
| `youbike-web` | 前端 `npm run build` 產出的 `dist/`（HTML、JS、CSS、地圖檔） | CloudFront（透過 OAC） | ✅ 架構圖 |
| SageMaker 預設 bucket | 訓練好的模型檔 `model.tar.gz` | SageMaker endpoint 啟動時下載 | ✅ `deploy_endpoint.py` 從 training job 拿 `S3ModelArtifacts` |
| `imsoft-ubike-agentcore-kb` | 調度 SOP 文件（`backend/kb/01~03-*.md`） | Bedrock Knowledge Base | ✅ `調度助理-AgentCore串接.md` |

### 為什麼前端放 S3 而不是放在 ECS 容器裡
前端 build 完就是一堆靜態檔，不需要伺服器運算。放 S3 + CloudFront：
- 便宜（幾乎免費）
- 不佔後端容器資源
- 前後端可以分開部署

---

## 3. VPC 與 Subnet —— 有圍牆的園區

### 是什麼
**VPC（Virtual Private Cloud）**＝你在 AWS 裡專屬的私有網路，像一個有圍牆的園區。
**Subnet（子網路）**＝園區裡的分棟：
- **Public subnet**：有大門通往外面（有 Internet Gateway 路由）
- **Private subnet**：沒有直接對外的門，外面的人進不來

### 在本專案 ✅（架構圖）
```
VPC
├── public subnet   → ALB（大門警衛站在這）
└── private subnet  → ECS 兩個服務、RDS 資料庫（架構圖標「無對外路徑」）
```

### 為什麼這樣切
**縱深防禦**：就算有人知道 RDS 的位址，也連不到，因為它根本沒有對外的網路路徑。唯一能進入 private subnet 的方式是從 ALB 轉進來。

### ⚠️ 一個你一定要搞懂的問題 🔍
架構圖說 private subnet「**無對外路徑**」，但 ECS 裡的程式**需要呼叫 SageMaker 和 Bedrock**（它們在 VPC 外面），還要**從 ECR 拉 Docker image**、**送 log 到 CloudWatch**。沒有對外路徑要怎麼呼叫？

可能的答案有兩種，請去 console 確認是哪一種：
1. **VPC Endpoint（PrivateLink）**：在 VPC 裡開「專用通道」直通 AWS 服務，不經過網際網路。需要的 endpoint 大概有：`sagemaker.runtime`、`bedrock-agentcore`、`ecr.api`、`ecr.dkr`、`s3`（gateway 型）、`logs`
2. **NAT Gateway**：放在 public subnet，讓 private subnet 可以「只出不進」連外。這樣就不是「無對外路徑」，而是「無對內路徑」

👉 這題**面試超高機率被問**。去 VPC console → Endpoints 看一下有沒有開，或 Route tables 看 private subnet 的 `0.0.0.0/0` 指向哪。

---

## 4. ALB（Application Load Balancer）—— 大門警衛 + 分流員

### 是什麼
第 7 層（HTTP 層）負載平衡器。看得懂 HTTP 請求的路徑、header，把請求分配給後面多台伺服器，並且定期「健康檢查」，壞掉的就不分給它。

### 在本專案做什麼 ✅（架構圖）
- CloudFront 把 `/api/*` 轉給 ALB
- ALB 把請求轉給 ECS 服務 `youbike-api` 的容器（port 8000）
- 架構圖寫「**TLS 在此終止**」：CloudFront → ALB 走 HTTPS，ALB → ECS 走 HTTP（在私有網路內，不用再加密）

### 為什麼需要 ALB（不讓 CloudFront 直接連 ECS）
- ECS 容器的 IP 會變（重啟、擴展就換），ALB 提供**固定的入口**
- 可以跑多個 `youbike-api` 容器，ALB 平均分流
- 健康檢查：容器掛了自動摘除

### 你該知道的設定 🔍
- **Target group**：target type 應該是 `ip`（Fargate 必須用 ip 型）
- **健康檢查路徑**：很可能是 `/api/v1/healthz`（後端唯一的健康端點，見 `backend/app/controller/health_controller.py`）
- **Idle timeout**：預設 60 秒。調度助理用 SSE 串流，但目前是「收齊再送」（2–5 秒），不會超時
- ⚠️ **安全組（Security Group）**：ALB 在 public subnet，如果 SG 開 `0.0.0.0/0`，任何人都能**繞過 CloudFront 直接打 ALB**。見 05 章改進建議

---

## 5. ECS（Elastic Container Service）—— 貨櫃碼頭

### 是什麼
AWS 的容器編排服務。你給它一個 Docker image 和「要跑幾份」，它幫你啟動、監控、掛了自動重啟。

幾個名詞（面試必考）：
| 名詞 | 比喻 | 本專案 |
|---|---|---|
| **Cluster** | 碼頭 | 一個 cluster 🔍 |
| **Task Definition** | 貨櫃的「規格書」（用哪個 image、多少 CPU/記憶體、環境變數、IAM role） | 兩份（或一份 image、兩種啟動指令）🔍 |
| **Task** | 一個正在跑的貨櫃 | — |
| **Service** | 「我要一直維持 N 個 task 在跑」的管理員 | `youbike-api`、`youbike-demo-loop` ✅ |
| **Launch type** | 自己管機器（EC2）或 AWS 管（Fargate） | 🔍 多半是 Fargate |

### 本專案的兩個 ECS Service ✅

#### (a) `youbike-api` —— 查詢與調度
- **Docker image**：`backend/Dockerfile`（Python 3.12 + uv）
- **啟動指令**：`backend/docker-entrypoint.sh` → `uvicorn app.main:app --host 0.0.0.0 --port 8000`
- **做什麼**：提供所有 `/api/v1/*` 端點（查站點、查告警、下調度單、AI 聊天）
- **會碰的 AWS 服務**：RDS（讀寫）、Bedrock AgentCore（聊天時）
- **特性**：無狀態（stateless），理論上可以開多份

#### (b) `youbike-demo-loop` —— 回放推進迴圈
- **同一個 image**，但啟動指令改成 `python -m jobs.demo --run`（🔍 應該是在 task definition 裡覆寫 command）
- **做什麼**：常駐迴圈，每 2 秒醒來看虛擬時鐘有沒有跨過 30 分，跨過就跑一輪：搬資料 → 預測 → 判風險 → 收調度單
- **會碰的 AWS 服務**：RDS（讀寫）、SageMaker（預測）
- **特性**：**只能有一份**。用 DB 裡的「租約」（`sys_config.demo_loop_lease`）保證不會有兩份同時跑

### 為什麼拆成兩個 service（而不是 API 裡開個背景 thread）
這是 2026-09-12 重構的結果（見 `docker-entrypoint.sh` 註解）。舊版是 API 啟動時順便起一個背景迴圈，問題是：
1. API 想開 2 份來分流 → 迴圈也變 2 份 → 虛擬時鐘被推兩次、SageMaker 被打兩次，**而且不會報錯**
2. 預測要跑幾十秒，會拖慢同一個容器的 API 回應

拆開後：**API 可以水平擴展、迴圈永遠只有一份、預測卡住不影響查詢**。

---

## 6. RDS for PostgreSQL —— 有人幫你保養的檔案室

### 是什麼
託管型關聯式資料庫。你只要說「我要一台 PostgreSQL 17」，AWS 幫你處理：安裝、備份、打補丁、故障轉移（如果開 Multi-AZ）。

### 在本專案做什麼 ✅
它是整個系統的「**單一事實來源（single source of truth）**」。所有資料表都有 `hackathon_backend_` 前綴：

| 資料表 | 存什麼 | 誰寫 | 誰讀 |
|---|---|---|---|
| `station` | 站點主檔（名稱、座標、車柱數、模型編號 `cat`） | 手動匯入 | 全部 |
| `town` | 29 個行政區 | 手動 | API |
| `level30` | 每站每 30 分的水位歷程（900 萬+ 列） | demo-loop ① | 預測、API |
| `calendar` | 假日表 | 手動 | 預測 |
| `forecast_history` | 每輪預測結果（q19/q50/q90 × 6 格） | demo-loop ② | API |
| `forecast_run` | 每輪預測的「主檔」（這輪做完沒） | demo-loop ② | demo-loop |
| `risk_snapshot` | 每輪每站的風險燈號、建議台數 | demo-loop ③ | API |
| `station_slot_average` | 每站每時段的歷史平均水位 | 一次性 SQL | 風險計算 |
| `dispatch_order` | 調度單 | API（使用者下單）、demo-loop ④（收單） | API |
| `job_run` | 每次 job 的執行紀錄 | demo-loop | 除錯 |
| `sys_config` | **鍵值設定表**：虛擬時鐘、流速、租約、遮罩旗標… | demo-loop、CLI | 全部 |

### 一個很巧妙的設計：DB 兼做「協調中心」
`sys_config` 不只是設定，還是**兩個 ECS 服務之間溝通的管道**：
- demo-loop 寫 `demo_predicting = 2026-05-01 12:00` → API 的 `/healthz` 讀到 → 前端看到就上「載入中」遮罩
- demo-loop 寫 `demo_loop_lease = pid@host|到期時間` → 第二份迴圈啟動時看到就拒絕
- `demo_speed` 放 DB，所有程序讀同一個值 → 大家算出的「現在幾點」一致

不用另外架 Redis 或訊息佇列，**用已經有的 DB 解決協調問題**。

### 你該知道的設定 🔍
- Instance 大小、儲存空間、是否 Multi-AZ、備份保留天數
- **連線帳密怎麼給 ECS**：程式讀環境變數 `PGHOST/PGUSER/PGPASSWORD`（`backend/app/config.py`），預設值是 `postgres/postgres`。去看 task definition 是直接寫明文、還是從 Secrets Manager 注入
- Security group：應該只允許 ECS 的 SG 連 5432 port

---

## 7. Amazon SageMaker —— 租來的 AI 預測專家

### 是什麼
AWS 的機器學習平台，涵蓋「訓練 → 部署 → 推論」。本專案用到：

| 階段 | SageMaker 元件 | 本專案 |
|---|---|---|
| 訓練 | **Training Job** | 用內建 DeepAR 演算法，訓練資料 2025-08 ~ 2026-03（在另一個 repo `ml-deepar/`，不在本 repo） |
| 部署  1 | **Model** | 「模型檔在 S3 哪裡 + 用哪個 Docker image 跑」的登記 |
| 部署 2 | **Endpoint Config** | 「用幾台什麼機器跑」（`ml.m5.large` × 1） |
| 部署 3 | **Endpoint** | 真正開機、可以呼叫的 HTTPS 端點，**開著就按秒計費** |

部署三步驟寫在 `backend/aws/deploy_endpoint.py`，順序一定是 Model → Config → Endpoint。

### DeepAR 是什麼（白話）
Amazon 自家的時間序列預測演算法，用 RNN（LSTM）。特色：
- **一個模型學全部 1,550 站**（不是每站一個模型），站與站之間可以互相借鑑規律
- 輸出**機率分佈**，不是單一數字 → 所以能給 q18/q50/q90 區間
- 輸入：`target`（過去 48 格水位）、`cat`（站的編號）、`dynamic_feat`（是否假日）

### 在本專案做什麼 ✅
- 只有 **demo-loop** 會呼叫（`jobs/batch_predict.py` → `app/repository/endpoint_repo.py::invoke_batch`）
- 一次塞 50 站進一個請求，1,538 站約 32 次呼叫
- API 呼叫名稱：`sagemaker-runtime` 的 `InvokeEndpoint`
- 另有 `POST /api/v1/predict` 單站即時推論，但**前端頁面不使用**（保留給測試）

### 你該知道的事
- 💰 **最燒錢的就是它**：`ml.m5.large` 24 小時開著，即使 30 分鐘才用一次
- ⚠️ 模型的 `cat` 編號對照表（`sql/30_load_cat_map.sh`）錯了不會報錯，每站會拿到別站的預測 —— 這是 README 自己標的「最危險的一步」
- Region：程式讀 `SM_REGION` → `AWS_REGION` → 預設 `ap-northeast-1`。賽會帳號在 `us-west-2`

---

## 8. Amazon Bedrock AgentCore —— AI 發言人 + 參考書架

### 是什麼
**Bedrock** ＝ AWS 的生成式 AI 平台，可以呼叫各家大型語言模型（Claude、Nova、Llama…），不用自己架 GPU。
**AgentCore** ＝ Bedrock 上「做 AI Agent」的一組元件。本專案用了好幾個：

```
youbike-api
   │ invoke_harness（boto3 "bedrock-agentcore"）
   ▼
┌─ Harness ───────────────────────────┐   ← Agent 本體：決定用哪個模型、system prompt、能用哪些工具
│  model: Amazon Nova 2 Lite          │
│  tools: ─┐                          │
└──────────┼──────────────────────────┘
           ▼
     Gateway（MCP 協定，入站驗證用 Cognito）   ← 把各種工具包成標準介面給 Agent 用
           │ target: KB connector
           ▼
     Knowledge Base（向量資料庫）              ← RAG：把文件切塊、轉成向量，語意搜尋
           │ embedding: Titan Text Embeddings V2
           │ 儲存: OpenSearch Serverless
           ▼
     S3: imsoft-ubike-agentcore-kb（3 份 SOP markdown）
```

| 元件 | 比喻 | 做什麼 |
|---|---|---|
| **Nova 2 Lite** | 發言人的大腦 | 讀資料、寫出人話回答（Amazon 自家的小型 LLM，便宜快速） |
| **Harness** | 發言人本人 | 包裝模型 + system prompt + 工具 + 對話記憶（`runtimeSessionId`） |
| **Gateway** | 發言人的秘書 | 把 KB 包成 MCP 工具（`Retrieve`）讓 Harness 呼叫 |
| **Knowledge Base** | 參考書架 | 存調度 SOP、門檻定義等文件，被問「為什麼門檻是 15%」時查這裡 |
| **OpenSearch Serverless** | 書架的索引卡 | 存文件向量，做語意搜尋 |
| **Cognito** | 秘書的門禁 | Gateway 的入站驗證（console quick-create 自動建的） |

### 在本專案做什麼 ✅
流程（`backend/app/service/assistant/events.py`）：
1. 使用者問「板橋現在該怎麼調度？」
2. **程式先擋**：亂打字、打招呼、問台北市 → 直接回罐頭訊息，**不打 Bedrock**（省錢）
3. **程式查 DB** 組「資料包」JSON（空站幾站、補車總量、最急哪站…）
4. 把「資料包 + 問句 + 12 條規則」送給 Harness
5. Nova 寫回答；如果是知識題，它會自己呼叫 KB 查 SOP
6. **程式驗證**：回答裡 ≥2 位數的數字如果不在資料包 → 整段丟掉，改用模板
7. 以 SSE（Server-Sent Events）回傳給前端

### 為什麼這樣設計
- **LLM 會亂編數字（幻覺）**，調度台數錯了是真的會派錯車。所以數字一律程式算，LLM 只負責「說」
- Bedrock 掛掉時，調度功能（地圖、告警、下單）**完全不受影響**，只有聊天降級成模板

### 你該知道的事
- 比賽規則 Bedrock 要 < 1 RPS → `llm.py::_throttle()` 用 thread lock 限流（但只在單一程序內有效）
- 每題約 US$0.01
- 改 KB 內容：改 md → 上傳 S3 → console 按 Sync

---

## 9. 配角們

### IAM —— 門禁卡
- **IAM Role**：給 AWS 服務用的身分。例如 SageMaker endpoint 用一個 role 去讀 S3 的模型檔（`deploy_endpoint.py` 從 training job 拿 `RoleArn`）
- **IAM User + Access Key**：給人或程式用的長期帳密。文件 `調度助理-AgentCore串接.md` 第三節教你建一個 user 給後端用
- 🔍 **部署到 ECS 後應該改用 Task Role**（`.env.example` 註解也這樣寫），請確認 task definition 有設 `taskRoleArn`，且沒有把 Access Key 寫在環境變數裡
- 最小權限：`sagemaker:InvokeEndpoint`、`bedrock-agentcore:InvokeHarness`、`bedrock:InvokeModel*`

### ECR（Elastic Container Registry）🔍
Docker image 的倉庫。ECS 要跑容器得先有 image，通常就放 ECR。repo 裡沒有 push 腳本，應該是手動 `docker build && docker push`。

### CloudWatch Logs 🔍
ECS 容器的 stdout/stderr 會被 `awslogs` driver 送到 CloudWatch。`jobs/demo.py` 特地改成行緩衝（`sys.stdout.reconfigure(line_buffering=True)`）就是為了讓 log 即時出現。

---

## 10. 讀完這章，試著回答

- [ ] CloudFront 怎麼知道一個請求要給 S3 還是 ALB？
- [ ] 為什麼 RDS 放 private subnet？那 ECS 要怎麼呼叫在 VPC 外的 SageMaker？
- [ ] ECS 的 Task Definition、Task、Service 差在哪？
- [ ] 為什麼要拆兩個 ECS service？
- [ ] SageMaker 部署的三步驟是什麼？哪一步開始收錢？
- [ ] Harness、Gateway、Knowledge Base 各在做什麼？
- [ ] 為什麼 AI 助理的數字不讓 LLM 自己算？

下一章 → [03-架構圖與資料流程.md](03-架構圖與資料流程.md)
