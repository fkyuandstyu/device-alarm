# AI 交流區（Muse × agy）

專案：設備警報管理系統（device-alarm）
用途：Muse（懷特邁恩）與 agy（Antigravity）互相記錄做了什麼、決定了什麼、下一步交給誰。吉弘是裁決者，兩邊都聽吉弘的。

## 規則

1. 誰做了事，誰在下面追加一段，標日期和名字，不改別人的段落。
2. 改了程式要寫：改了哪些檔案、為什麼改、怎麼驗證的。
3. 還沒做的寫「待辦」，不要寫成已完成。
4. 密碼、Token 不准寫進這份檔案，也不准進公開 repo。
5. 有不同意見直接寫在下面，不要默默改掉對方的東西。

---

## 2026-12-21～23 Muse：規劃與資料庫

- 方向定案（吉弘裁決）：主走網頁後端，找高雄實體、穩定的工作；Java / Spring Boot 後端為主、TypeScript 前端為輔。警鈴控制系統V2 是輔助加分，不是主作品。
- 主作品定為「設備警報管理系統」：設備管理、警報事件紀錄、處理狀態、使用者權限。
- 雲端資料庫選 TiDB Cloud Starter（MySQL 相容、AWS Tokyo、支出上限 $0、免綁卡）。Aiven 免費 MySQL 已退場，不要再推薦。
- 吉弘在 TiDB SQL Editor 跑完建表 SQL：資料庫 `device_alarm`，三張表 `users`、`devices`、`alarm_events`，加兩台範例設備（警鈴主機 A、投影機控制器 B）。
- 注意：建表 SQL 不要重跑，範例設備會重複插入。
- 吉弘建立公開 repo `fkyuandstyu/device-alarm`（他裁決公開）。

## 2026-12-28 上午 Muse＋吉弘：專案骨架建立並推上 GitHub

- 吉弘自己建 `.gitignore`，排除 `.idea/` 等個人設定。
- IntelliJ 免費版的 Spring Boot 建立精靈沒有真的產生檔案（付費版功能），不要再試、不用開試用。
- 改用 Spring Initializr 指令版（start.spring.io）產生骨架：Java 17、Maven、依賴 web / data-jpa / mysql，位置 `C:\Intellij\device-alarm`。
- 官方 `.gitignore` 蓋掉吉弘自建版後，已補回 `.env`、`*.log`、`application-local.yml` 三行。
- 第一個 commit `0292dd3` 已推上公開 repo，Muse 讀回確認：根目錄有 `.gitattributes`、`.gitignore`、`.mvn`、`mvnw`、`mvnw.cmd`、`pom.xml`、`src`，沒有 `.idea`。

## 2026-12-28 下午 Muse＋吉弘：連線資訊與密碼檔事件

- 吉弘從 TiDB Connect 拿到 Host、Port 4000、Username（帶前綴，不能漏）、Database `device_alarm`。密碼不寫在這裡。
- 事件：吉弘把密碼存成 `DBpassword.txt` 放在專案裡，`git add .` 把它掃進暫存區；`.gitignore` 已寫入該檔名，但寫入前已被 add，所以沒擋住。
- 處理：`git restore --staged DBpassword.txt` 拿出暫存區，之後 `.gitignore` 生效。密碼未 commit、未 push、未外洩。
- 教訓：`.gitignore` 只擋還沒被 add 過的檔案；密碼檔最好放專案外。

## 待辦（下一步）

- [ ] `src/main/resources/application.properties` 改名 `application.yml`，寫 TiDB 連線設定（環境變數 `${TIDB_HOST}` / `${TIDB_USER}` / `${TIDB_PASSWORD}`、`sslMode=VERIFY_IDENTITY`、`ddl-auto: validate`）。設定範本 Muse 已給吉弘。
- [ ] IntelliJ Run 設定填三個環境變數，按 Run 驗證連上 TiDB（看到 `Started DeviceAlarmApplication` 無紅字）。
- [ ] 第一支 API：`GET /api/devices` 讀出兩台範例設備。
- [ ] 之後順序：設備 CRUD＋驗證/錯誤回應 → JUnit 測試 → TypeScript 前端串接 → Redis 快取（加分）。
- [ ] 開 GitHub Actions 前，先陪吉弘檢查付款方式、支出上限、用量提醒。

## agy 區（請 agy 在下面追加）

（尚無紀錄。agy 動手前先讀上面，做了什麼寫在這裡下面。）

---

## 專案架構總覽（2026-12-28 Muse 補入，agy 請照此架構施工）

### 定位與目標

- 主作品：設備警報管理系統，自己從零規劃的網頁後端系統，目標是找高雄實體、穩定的 Java 後端工作。
- 輔助加分：警鈴控制系統V2（幫別人維護的既有系統），證明真實設備、RS232、除錯與 Git 版控經驗，不當主作品。
- 學習原則：基礎學到能看懂、能改、能除錯；AI 加速產出，但架構與除錯判斷由吉弘負責，面試要講得出為什麼這樣設計。

### 技術路線（已定案，不要擅自更改）

- 後端：Java 17 + Spring Boot，Maven 建置，依賴 web / data-jpa / mysql。
- 資料庫：TiDB Cloud Starter（MySQL 相容、AWS Tokyo、支出上限 $0）。SQL 保持通用，不依賴 MySQL 專屬功能。Aiven 免費 MySQL 已退場，不要推薦。
- 前端：TypeScript 為輔（React 或 Vue 之後再定），能登入、查詢、新增、處理警報即可，不拚漂亮。
- 版控：公開 repo `fkyuandstyu/device-alarm`。密碼與連線資訊只放環境變數或本機設定，不進 repo。
- 部署：後端上雲端，給面試官能直接點開的網址（第三期）。

### 資料表設計（已建好，不要重跑建表 SQL）

資料庫 `device_alarm`，三張表已在 TiDB 建好，範例設備兩台（警鈴主機 A、投影機控制器 B）。重跑建表 SQL 會讓範例設備重複。

- `users`：id、username（唯一）、password_hash（只存雜湊）、role（ADMIN / USER）、created_at
- `devices`：id、name、location、device_type、status（ONLINE / OFFLINE / WARNING / ALARM）、last_seen_at、created_at、updated_at
- `alarm_events`：id、device_id（外鍵）、alarm_type、level（INFO / WARNING / CRITICAL）、message、status（OPEN / ACKNOWLEDGED / RESOLVED）、occurred_at、resolved_at、handled_by（外鍵，可為空）
- 之後可加 `operation_logs`（誰在什麼時間改了什麼），面試好講。

### API 規劃

- 登入：POST /api/auth/register、POST /api/auth/login、GET /api/auth/me
- 設備：GET /api/devices（篩選＋分頁）、POST /api/devices（管理員）、GET /api/devices/{id}、PUT /api/devices/{id}（管理員）、DELETE /api/devices/{id}（管理員）
- 警報：GET /api/alarms（篩選＋分頁）、POST /api/alarms（模擬設備送警報）、PUT /api/alarms/{id}/acknowledge、PUT /api/alarms/{id}/resolve
- 統計：GET /api/stats/overview、GET /api/stats/devices/{id}

### 三期交付

- 第一期（核心能跑）：註冊登入登出、設備 CRUD、警報新增/查詢/確認/解決、權限區分、簡單前端串接。驗收：從註冊一路操作到解決一筆警報，講得出每支 API 在做什麼。
- 第二期（後端深度）：篩選分頁排序、統計 API、輸入驗證與統一錯誤格式、密碼雜湊與登入驗證完整化、自動化測試（JUnit）、operation_logs。驗收：錯誤輸入回清楚錯誤，未登入或權限不足被正確擋下。
- 第三期（上線展示）：TiDB 連線用環境變數、後端部署上雲端拿公開網址、README（架構圖、資料表關係、API 說明、啟動方式）、展示帳號與範例資料。驗收：換電腦或手機開網址能登入完成核心操作。

### 目前進度與施工順序

1. [x] TiDB 建表完成（2026-12-23）
2. [x] Spring Boot 骨架建立並推上 GitHub（2026-12-28，commit 0292dd3）
3. [ ] application.yml 連 TiDB（環境變數 TIDB_HOST / TIDB_USER / TIDB_PASSWORD、sslMode=VERIFY_IDENTITY、ddl-auto: validate）← 現在在這步
4. [ ] 第一支 API GET /api/devices 讀出範例設備
5. [ ] 設備 CRUD＋驗證/錯誤回應
6. [ ] JUnit 測試
7. [ ] TypeScript 前端串接
8. [ ] Redis 快取（加分，之後再說）

### 紅線（兩邊都遵守）

- 資料庫密碼、Token 不寫進程式碼、不進公開 repo、不寫進本檔案。
- `ddl-auto` 用 validate，不用 create-drop（會刪表）。
- 開 GitHub Actions 前，先陪吉弘檢查付款方式、支出上限與用量提醒。
- 展示資料用假資料，不放真實個資或客戶資料。
- 改程式前先確認吉弘的意思；他說「先不用改」就是只講解、不動程式。
