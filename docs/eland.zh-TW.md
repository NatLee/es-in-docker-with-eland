[English](eland.md) | 繁體中文 · [回到 README](../README.zh-TW.md)

# Eland 怎麼跟 Elasticsearch 溝通

Eland DataFrame 是一份「查詢的做法」，不是資料的副本。建立時只讀取索引的欄位；篩選和 `len()` 會變成 `_count` 請求，分組會變成聚合，所以傳回來的只有答案。只有呼叫 `to_pandas()`（或 `ed.eland_to_pandas(...)`）時，資料列才會進到你的 Python 程序。下圖是 Notebook 裡這些呼叫實際送出的請求：

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/eland-requests-dark.webp">
    <img src="images/eland-requests-light.webp" alt="五個 Eland 呼叫和它們送出的請求：ed.DataFrame 只讀 _mapping 和 _field_caps；篩選後取 len 是 _count 請求，回傳 9,996；groupby 平均是帶 composite 聚合的 _search，回傳 3 列；head(5).to_pandas 開啟 point in time 並取回一整頁，只留 5 列；to_pandas 用 search_after 每頁 5,000 筆取回全部 20,000 列，在 pandas 占 5.3 MiB" width="860">
  </picture>
</p>

| 工具 | 資料位置 | 適合用途 |
| --- | --- | --- |
| Elasticsearch Python client | Elasticsearch | 索引管理、明確的 Query DSL、排序及完整 API 操作 |
| Eland DataFrame | Elasticsearch；支援的操作由伺服器執行 | 用熟悉的 DataFrame 語法篩選與聚合，不必先下載全部文件 |
| pandas DataFrame | 本機 Python 程序 | 取回有限資料後，在本機轉換與繪圖 |

幾個值得知道的地方：

- Eland 只實作 pandas API 的一部分，詳見 [Eland DataFrame 文件](https://eland.readthedocs.io/en/latest/reference/dataframe.html)。
- `head(5).to_pandas()` 最後在 pandas 只留下 5 筆，但 Eland 9.2 仍會先取回一整頁（最多 5,000 筆）再於本機截斷。請先選好欄位：以事件索引為例，只選兩個欄位時，這一頁從約 2.4 MB 降到 0.9 MB。
- **10,000 是預設的搜尋範圍，不是索引上限。** `index.max_result_window` 限制的是一般搜尋的 `from` + `size`。計數與聚合會涵蓋全部文件；`to_pandas()` 用 point in time 和 `search_after` 讀過 10,000 筆，所以本教學從不調高這個設定。`track_total_hits=True` 只讓總筆數精確，不會多回傳文件。自己實作深度分頁時，請參考[官方分頁指南](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results)。
