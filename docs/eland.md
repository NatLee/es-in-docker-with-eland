English | [繁體中文](eland.zh-TW.md) · [Back to the README](../README.md)

# How Eland talks to Elasticsearch

An Eland DataFrame is a recipe, not a copy. Creating one reads the index's columns, filters and
`len()` become a `_count` request, and group-bys become aggregations, so only the answer travels back.
Rows reach your Python process only when you call `to_pandas()` (or `ed.eland_to_pandas(...)`). Here is
what the notebooks' calls actually send:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/eland-requests-dark.webp">
    <img src="images/eland-requests-light.webp" alt="Five Eland calls and the requests they send: ed.DataFrame reads _mapping and _field_caps only; len of a filter is a _count request that returns 9,996; a groupby mean is a _search with a composite aggregation that returns three rows; head(5).to_pandas opens a point in time and fetches one full page of hits to keep 5 rows; to_pandas fetches all 20,000 rows in pages of 5,000 with search_after, 5.3 MiB in pandas" width="860">
  </picture>
</p>

| Tool | Where the data is | Use it for |
| --- | --- | --- |
| Elasticsearch Python client | Elasticsearch | Index management, explicit Query DSL, sorting and the full API |
| Eland DataFrame | Elasticsearch; supported operations run on the server | Familiar DataFrame filters and aggregations without downloading every document first |
| pandas DataFrame | Your Python process | Local transformations and plots on a bounded result |

A few things worth knowing:

- Eland implements part of the pandas API, not all of it. See the
  [Eland DataFrame reference](https://eland.readthedocs.io/en/latest/reference/dataframe.html).
- `head(5).to_pandas()` leaves 5 rows in pandas, but Eland 9.2 still fetches one full page of up to
  5,000 hits and trims it on the client. Select columns first: in the events index that page shrinks
  from about 2.4 MB to 0.9 MB with two columns.
- **10,000 is a default search window, not an index limit.** `index.max_result_window` caps `from` +
  `size` for plain searches. Counts and aggregations cover every document, and `to_pandas()` pages past
  10,000 with a point in time and `search_after`, so the tutorial never raises that setting.
  `track_total_hits=True` makes the total count exact; it doesn't return more hits. For your own deep
  pagination, follow [Elastic's pagination guide](https://www.elastic.co/docs/reference/elasticsearch/rest-apis/paginate-search-results).
