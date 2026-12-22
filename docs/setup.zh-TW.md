[English](setup.md) | 繁體中文 · [回到 README](../README.zh-TW.md)

# 安裝指南

## 開始之前

| 需要 | 版本 |
| --- | --- |
| Docker | Docker Engine 或 Docker Desktop，以及支援 `up --wait` 的 `docker compose` 外掛 |
| 記憶體 | 至少分配 4 GB 給 Docker，並為 Jupyter 保留一些空間 |
| Python | 3.11–3.13；CI 用 3.12 跑完整教學 |
| Elasticsearch 與 Kibana | 9.x，兩者共用一個確切版本：[.env.example](../.env.example) 的 `STACK_VERSION`（README 的徽章會顯示） |
| Eland 與 Python client | 版本固定在 [requirements.txt](../requirements.txt) |

Linux 請先檢查 `sysctl vm.max_map_count`。若低於 `1048576`，執行 `sudo sysctl -w vm.max_map_count=1048576`，並依發行版設定為永久生效。Docker Desktop／WSL 的設定對象是 Docker 使用的 Linux 虛擬機；請參考 Elastic 的[各平台設定方式](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-prod#set-vm-max-map-count)，不要在 macOS 主機上執行 Linux 核心設定指令。

以下指令請在專案根目錄用 bash 或 zsh 執行。Windows 建議使用 WSL；搭配 Docker Desktop 的 Git Bash 也能執行 Docker 相關步驟。**如果是從舊版 8.x 教學升級，或已經有 `.env`**，請先閱讀[遷移指南](UPGRADING.zh-TW.md)。

## 快速開始

1. **建立本機設定。**

   ```bash
   python3 scripts/init_env.py
   ```

   程式會把 [.env.example](../.env.example) 複製成限制權限、由 Git 忽略的 `.env`，並填入隨機密碼與固定的 Kibana 加密金鑰；檔案已存在時會拒絕覆寫。請打開 `.env` 檢查連接埠：如果 `9200` 或 `5601` 已被占用，就修改 `ES_PORT`／`KIBANA_PORT`。`ELASTIC_PASSWORD` 是 `elastic` 的登入密碼；`KIBANA_PASSWORD` 屬於內部的 `kibana_system` 帳號。

2. **啟動 Elasticsearch 與 Kibana。**

   ```bash
   docker compose config --quiet
   docker compose up -d --wait --wait-timeout 300
   docker compose ps -a
   ```

   第一次執行要下載映像檔，可能花幾分鐘。四個容器會依 [README 架構圖](../README.zh-TW.md)的順序啟動，等 Elasticsearch 和 Kibana 都健康後 `--wait` 才會結束。兩個 setup 容器顯示 `Exited (0)` 是正常的。資料與憑證存在 Docker named volumes，不需要建立資料夾或修改權限。

3. **把公開 CA 憑證複製出容器。**

   ```bash
   bash dev-cp-cert.sh
   ```

   憑證會寫到專案根目錄的 `ca.crt`（不含私鑰）。切換叢集或重新產生憑證後，請再執行一次。

4. **建立 Python 環境。**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   python -m pip check
   ```

   請確認 `python3` 是支援的版本，必要時改用 `python3.12`。也可以建立 Python 3.12 的 Conda 環境，再執行相同的 pip 指令。

5. **檢查連線並執行 smoke test。**

   ```bash
   python scripts/check_connection.py
   python scripts/smoke_test.py
   ```

   連線檢查只讀取資訊，叢集健康狀態是 red 時會失敗（單節點出現 yellow 是正常的）。Smoke test 會建立兩個教學索引，檢查 mapping、篩選、聚合和超過 10,000 筆的讀取，並保留資料讓你觀察。重跑會覆寫相同的文件 ID，不會重複新增。成功時看起來像這樣：

   <p align="center">
     <img src="images/quick-start-terminal.webp" alt="終端機畫面：docker compose up --wait 啟動四個容器；docker compose ps 顯示 Elasticsearch 和 Kibana 健康，兩個 setup 容器以代碼 0 結束；dev-cp-cert.sh 複製 ca.crt；check_connection.py 回報 Elasticsearch 版本、憑證驗證成功、健康狀態 green；smoke_test.py 印出 PASS" width="860">
   </p>

6. **開啟 Notebook。**

   ```bash
   python -m jupyterlab
   ```

   選用剛建立的環境作為 kernel，每份 Notebook 由上而下執行。

## 在 Kibana 看資料

開啟 [http://localhost:5601](http://localhost:5601)（或你設定的 `KIBANA_PORT`），用 `elastic` 和 `.env` 裡的 `ELASTIC_PASSWORD` 登入。`kibana_system` 是內部帳號，不能登入網頁介面。要瀏覽兩個教學索引，請先建立 data view：在 **Discover → Data view → Create a data view** 輸入 index pattern `eland-tutorial-*`、時間欄位選 `timestamp`；或用一個請求建立（curl 會詢問密碼，密碼不會留在 shell 歷史紀錄裡）：

```bash
curl -u elastic -H 'kbn-xsrf: true' -H 'Content-Type: application/json' \
  -X POST http://localhost:5601/api/data_views/data_view \
  -d '{"data_view":{"id":"eland-tutorial","name":"Eland tutorial","title":"eland-tutorial-*","timeFieldName":"timestamp"}}'
```

範例資料的日期在 2024 年，請把時間範圍設成那一年，或直接開啟[已設定好時間範圍的 Discover](http://localhost:5601/app/discover#/?_g=(time:(from:'2024-01-01T00:00:00.000Z',to:'2025-01-01T00:00:00.000Z'))&_a=(dataSource:(dataViewId:eland-tutorial,type:dataView),breakdownField:_index))。畫面上應該有 21,000 筆文件：航班集中在 1 月到 2 月初，事件分布在整年。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/kibana-discover-dark.webp">
    <img src="images/kibana-discover-light.webp" alt="Kibana Discover 開啟 eland-tutorial-* data view、時間範圍 2024 年：共 21,000 筆文件，每週直方圖依索引分色（航班在 1、2 月，事件分布整年），下方是最新的事件" width="860">
  </picture>
</p>

Elasticsearch API 在 `https://localhost:9200`。它的憑證由 `ca.crt` 這個私人 CA 簽發，所以請用 Python 連線檢查來確認，不要用瀏覽器直接開。

## 設定與日常操作

| 設定 | 用途 |
| --- | --- |
| `STACK_VERSION` | 統一固定 Elasticsearch 與 Kibana 版本 |
| `COMPOSE_PROJECT_NAME` | 預設 `eland-tutorial-v9`，決定使用的 named volumes |
| `ES_PORT`、`KIBANA_PORT` | 主機連接埠，預設 `9200`、`5601` |
| `ES_MEM_LIMIT`、`KIBANA_MEM_LIMIT` | 容器記憶體上限，預設 `2g`、`1g` |
| `KIBANA_SECURITY_KEY`、`KIBANA_SAVED_OBJECTS_KEY`、`KIBANA_REPORTING_KEY` | 自動產生的加密金鑰；繼續使用同一環境時請保留 |
| `ELASTIC_CA_CERT` | Python 使用的 CA，預設 `ca.crt`；相對於專案根目錄 |
| `ELASTICSEARCH_URL` | 可選的 Python 端點；未設定時使用 localhost、HTTPS 與 `ES_PORT` |
| `ELASTIC_ENV_FILE` | 可選的 Python 設定檔，如 `.env.v9`；搭配 Compose 的 `--env-file` |

Shell 中已匯出的環境變數優先於 `.env`，殘留的 `export` 可能讓你連到錯的設定。修改 `.env` 裡的 `ELASTIC_PASSWORD`，不會改變既有資料卷中已儲存的密碼。

```bash
# 查看啟動問題。
docker compose logs --tail=100

# 暫停及恢復既有環境。
docker compose stop
docker compose start

# 套用設定變更並等待服務就緒。
docker compose up -d --wait --wait-timeout 300

# 移除容器與網路，保留 named volumes。
docker compose down

# 進入 Elasticsearch 容器。
bash dev-es-bash.sh
```

保留相同專案名稱才能繼續使用原本資料。`docker compose down --volumes`，或在 Docker Desktop 刪除專案資料卷，會移除資料與憑證；日常重啟不需要這些操作。

## 常見問題

| 問題 | 檢查方式 |
| --- | --- |
| 啟動逾時／服務 unhealthy | 查看 `docker compose ps -a` 與日誌，確認 Docker 記憶體和 `vm.max_map_count`；首次下載映像檔可能較久。 |
| `backend-es-setup` 日誌出現 `set: pipefail: invalid option name` | 腳本被以 Windows 換行（CRLF）取出。請先更新到最新版（已固定為 LF），再重新取出腳本：`git rm -q --cached -- '*.sh' && git checkout HEAD -- '*.sh'`。只更新不會改寫已經取出的檔案。 |
| `401`／帳密驗證失敗 | 使用 `elastic` 與這個資料卷建立時的密碼，檢查 shell 覆寫值及所選設定檔；事後修改 `.env` 不會重設既有帳號。 |
| 找不到 CA／憑證驗證失敗 | 對同一專案執行 `bash dev-cp-cert.sh`，確認 `ELASTIC_CA_CERT`，使用 `localhost` 或 `127.0.0.1`，並保持憑證驗證開啟。 |
| Kibana 無法開啟 | 使用 `http://localhost:5601`（或你的 `KIBANA_PORT`），確認 Kibana setup 以代碼 0 結束。 |
| 連接埠被占用 | 停止占用的服務，或修改 `ES_PORT`／`KIBANA_PORT` 並使用新網址。 |
| 索引唯讀／disk watermark | 釋放 Docker 磁碟空間並檢查日誌，保留磁碟保護設定。 |
| ARM JVM 出現 SVE 相關 illegal instruction | 更新 Docker 並查看 JVM crash log；僅在確認是此原因時，設定 `ES_JAVA_OPTS=-XX:UseSVE=0` 後重建服務。 |
| Notebook 匯入失敗／套件仍是舊版 | 選用 `.venv` kernel，更新套件後重啟 kernel，並執行 `python -m pip check`。 |
| 教學索引 mapping 不相容 | 用新的 `COMPOSE_PROJECT_NAME` 建立獨立環境；手動刪除前先確認既有資料的用途。 |
