[English](maintenance.md) | 繁體中文 · [回到 README](../README.zh-TW.md)

# 維護

## 版本說明

每個版本號都只寫在一個檔案，其他地方都從那裡讀：

- **Elastic Stack**：[.env.example](../.env.example) 的 `STACK_VERSION`。Compose 用它決定兩個映像檔的版本，CI 啟動的就是這個版本，README 的徽章也是讀它。升級教學只要改這一行，CI 會用新版本把整套教學跑一遍。你自己的 `.env` 會保留建立時的版本，請見[升級與遷移指南](UPGRADING.zh-TW.md)。
- **Python 套件**：[requirements.txt](../requirements.txt)，Dependabot 每週提出更新。
- **支援的伺服器主版本**：由已安裝的 Elasticsearch Python client 決定，因為 client 只能連同一個主版本的伺服器。腳本和 Notebook 會自動檢查，不相符時會說明該改哪一邊。

Eland 與 Elasticsearch 各自發布版本。這些 DataFrame 範例只需主版本相同；匯入 NLP／PyTorch 模型則要求次版本一致，不在本教學範圍。詳見 [Eland 相容性說明](https://github.com/elastic/eland#compatibility)與 Elastic 的 [Docker 文件](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-compose)。

## 驗證與維護

修改 Python 範例後，可執行不需連線叢集的檢查：

```bash
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
```

本機叢集健康時，再執行 `python scripts/smoke_test.py` 驗證整合，並以重新啟動的 kernel 執行兩份 Notebook。單元測試本身無法證明 Docker 能啟動或連線正常。

除了 CI，快速開始也實際從全新 clone 手動跑過：ARM64 Docker（2026-10-23，並確認重建容器後資料仍在、憑證初始化中斷後能恢復），以及 x86-64 的 Windows 11 加 Docker Desktop（2026-11-03，2026-11-04 升級 Elastic Stack 後又跑一次）。

[GitHub Actions](../.github/workflows/ci.yml) 會在 push 到 `main`、所有 pull request、手動執行及每月排程時檢查。Python 3.11／3.13 單元測試、所有 shell 腳本的語法檢查，以及「在 Windows 式取出時 shell 腳本仍是 LF 換行」的檢查都通過後，才以 Python 3.12 啟動 Docker、重跑兩次 smoke test 並執行兩份 Notebook。新提交會取消同一分支或 PR 過時的執行；Actions 固定於 commit SHA，整合測試失敗的診斷檔保留七天。

[Dependabot](../.github/dependabot.yml) 每週檢查 pip 與 Actions 更新，並按套件來源分組；pip 套件主版本升級需另外檢查相容性。Dependabot 排除 NumPy `>=2.5`，因為該系列要求 Python 3.12 以上，而本教學仍支援 3.11。調整教學的最低 Python 版本時，請一併檢視此限制；即使只是套件次版本更新，也必須通過完整 Python 測試矩陣。Dependabot 讀不懂 `.env` 檔，不會提出 Elastic Stack 的更新，做法請見[升級與遷移指南](UPGRADING.zh-TW.md#持續維護教學版本)。

README 和這些文件的圖片由 [docs/images/src/](images/src/) 的 HTML 原始檔產生；終端機輸出、Kibana 畫面和圖中的數字都來自實際執行。

後續套件更新、從 8.x 遷移與保留既有資料的方法，請閱讀[升級與遷移指南](UPGRADING.zh-TW.md)。
