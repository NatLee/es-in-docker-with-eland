<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.webp">
    <img src="docs/images/architecture-light.webp" alt="架構圖：本機的 Python 透過 HTTPS 連到 127.0.0.1:9200 的 Elasticsearch，瀏覽器開啟 127.0.0.1:5601 的 Kibana。Docker Compose 裡，backend-es-setup 產生 TLS 憑證，backend-elasticsearch 存放兩個教學索引（1,000 筆航班、20,000 筆事件），backend-kibana-setup 設定 kibana_system 密碼，backend-kibana 以 kibana_system 連到 Elasticsearch。">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/es-in-docker-with-eland/actions/workflows/ci.yml"><img src="https://github.com/NatLee/es-in-docker-with-eland/actions/workflows/ci.yml/badge.svg" alt="Tutorial checks"></a>
  <a href=".env.example"><img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FNatLee%2Fes-in-docker-with-eland%2Fmain%2F.env.example&search=STACK_VERSION%3D(%5CS%2B)&replace=%241&label=Elastic%20Stack&color=005571&logo=elasticsearch" alt="Elastic Stack 版本，讀自 .env.example 的 STACK_VERSION"></a>
  <a href="requirements.txt"><img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FNatLee%2Fes-in-docker-with-eland%2Fmain%2Frequirements.txt&search=eland%3D%3D(%5CS%2B)&replace=%241&label=Eland&color=00bfb3" alt="Eland 版本，讀自 requirements.txt"></a>
  <img src="https://img.shields.io/badge/Python-3.11%20%7C%203.12%20%7C%203.13-3776ab?logo=python&logoColor=white" alt="Python 3.11 | 3.12 | 3.13">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/NatLee/es-in-docker-with-eland" alt="授權：MIT"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a></p>

# 在 Docker 中使用 Elasticsearch 與 Eland

這是一份在自己電腦上動手做的教學：從 Python 查詢 Elasticsearch。一個 Docker Compose 指令會啟動 Elasticsearch（搜尋與分析資料庫）和 Kibana（它的網頁介面）。接著兩份 Jupyter Notebook 示範如何用 [Eland](https://github.com/elastic/eland) 把索引當成 pandas DataFrame 操作，篩選和聚合都在 Elasticsearch 裡執行。

適合會一點 pandas，但資料多到不想全部拉進來的人。

## 為什麼值得試

- **看懂背後發生什麼事**：什麼時候 Eland 只跟 Elasticsearch 要答案，什麼時候會把資料列複製進 Python。
- **跨過 10,000 筆**：對 20,000 筆文件計數、聚合、匯出，不用調高伺服器的任何上限。
- **每次數字都一樣**：範例資料以固定種子當場產生，不需要下載資料集。
- **安全設定沒有省略**：帳密、HTTPS 和經過驗證的 CA 憑證，都在自己的電腦上。
- **持續驗證**：CI 每個月會啟動整套服務，並執行兩份 Notebook。

## Eland 送了什麼給 Elasticsearch

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/eland-requests-dark.webp">
    <img src="docs/images/eland-requests-light.webp" alt="五個 Eland 呼叫和它們送出的請求：ed.DataFrame 只讀 _mapping 和 _field_caps；篩選後取 len 是 _count 請求，回傳 9,996；groupby 平均是帶 composite 聚合的 _search，回傳 3 列；head(5).to_pandas 開啟 point in time 並取回一整頁，只留 5 列；to_pandas 用 search_after 每頁 5,000 筆取回全部 20,000 列，在 pandas 占 5.3 MiB" width="860">
  </picture>
</p>

[Eland 怎麼跟 Elasticsearch 溝通](docs/eland.zh-TW.md)逐一說明這些呼叫，以及什麼時候該用 Eland、pandas 或原本的 Python client。

## 畫面

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/quick-start-terminal.webp"><img src="docs/images/gallery/quick-start-terminal.webp" alt="終端機畫面：docker compose up --wait 啟動四個容器，Elasticsearch 和 Kibana 健康；dev-cp-cert.sh 複製 ca.crt；check_connection.py 回報憑證驗證成功、健康狀態 green；smoke_test.py 印出 PASS" width="100%"></a>
      <br><b>從 clone 到 PASS</b><br>在終端機跑完快速開始
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/kibana-discover-light.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/gallery/kibana-discover-dark.webp"><img src="docs/images/gallery/kibana-discover-light.webp" alt="Kibana Discover 開啟 eland-tutorial-* data view、時間範圍 2024 年：共 21,000 筆文件，每週直方圖依索引分色，下方是最新的事件" width="100%"></picture></a>
      <br><b>在 Kibana 看同一份資料</b><br>兩個教學索引，共 21,000 筆文件
    </td>
  </tr>
</table>

## 快速開始

需要 Docker（至少分配 4 GB 記憶體）和 Python 3.11–3.13。Windows 建議使用 WSL。

```bash
git clone https://github.com/NatLee/es-in-docker-with-eland.git
cd es-in-docker-with-eland

# 建立 .env，填入隨機密碼
python3 scripts/init_env.py

# 啟動 Elasticsearch 和 Kibana，再取出公開的 CA 憑證
docker compose up -d --wait --wait-timeout 300
bash dev-cp-cert.sh

# Python 套件
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

# 建立範例資料，再打開 Notebook
python scripts/smoke_test.py
python -m jupyterlab
```

Kibana 在 <http://localhost:5601>，用 `elastic` 和 `.env` 裡的 `ELASTIC_PASSWORD` 登入。

Linux 請先檢查 `vm.max_map_count`。[安裝指南](docs/setup.zh-TW.md)有這項設定、每一步的說明，以及出問題時怎麼辦。**如果是從舊版 8.x 教學升級，或已經有 `.env`**，請先閱讀[遷移指南](docs/UPGRADING.zh-TW.md)。

> [!NOTE]
> 這份設定是給本機學習用的：兩個連接埠都只開在 `127.0.0.1`，Kibana 走一般 HTTP。

## Notebook

| Notebook | 資料與教學內容 |
| --- | --- |
| [eland-test.ipynb](notebooks/eland-test.ipynb) | 1,000 筆虛構航班：明確定義 mapping、Eland 篩選與聚合、有限資料的 pandas 繪圖，以及直接寫給 Elasticsearch 的相同聚合 |
| [eland-over-10000-test.ipynb](notebooks/eland-over-10000-test.ipynb) | 20,000 筆事件：超過 10,000 筆的計數、UTC 時間區間、布林與全文查詢、伺服器排序、分組統計及完整 pandas 匯出 |

Notebook 與 smoke test 共用 `eland-tutorial-flights-v1`、`eland-tutorial-events-v1` 兩個索引。寫入前會檢查教學專用的擁有權標記與 mapping，不符合就停止。這兩個索引請只放範例資料：重跑會覆寫相同文件 ID，額外加入的文件會改變預期筆數。

## 文件

| 文件 | 內容 |
| --- | --- |
| [安裝指南](docs/setup.zh-TW.md) | 需求、每個步驟、在 Kibana 看資料、設定、日常操作、常見問題 |
| [Eland 怎麼跟 Elasticsearch 溝通](docs/eland.zh-TW.md) | 哪些事在哪裡執行、哪個工具適合做什麼、10,000 筆為什麼不是上限 |
| [升級與遷移](docs/UPGRADING.zh-TW.md) | 從 8.x 遷移、保留既有資料、換新的 Elastic 版本 |
| [維護](docs/maintenance.zh-TW.md) | 版本寫在哪裡、測試、CI 和 Dependabot |

## 授權

以 [MIT 授權](LICENSE)釋出。
