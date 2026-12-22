<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/architecture-dark.webp">
    <img src="docs/images/architecture-light.webp" alt="Architecture: Python on your machine talks HTTPS to Elasticsearch on 127.0.0.1:9200 and the browser opens Kibana on 127.0.0.1:5601. Inside Docker Compose, backend-es-setup makes the TLS certificates, backend-elasticsearch holds the two tutorial indices (1,000 flights and 20,000 events), backend-kibana-setup sets the kibana_system password and backend-kibana connects to Elasticsearch as kibana_system.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/es-in-docker-with-eland/actions/workflows/ci.yml"><img src="https://github.com/NatLee/es-in-docker-with-eland/actions/workflows/ci.yml/badge.svg" alt="Tutorial checks"></a>
  <a href=".env.example"><img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FNatLee%2Fes-in-docker-with-eland%2Fmain%2F.env.example&search=STACK_VERSION%3D(%5CS%2B)&replace=%241&label=Elastic%20Stack&color=005571&logo=elasticsearch" alt="Elastic Stack version, read from STACK_VERSION in .env.example"></a>
  <a href="requirements.txt"><img src="https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2FNatLee%2Fes-in-docker-with-eland%2Fmain%2Frequirements.txt&search=eland%3D%3D(%5CS%2B)&replace=%241&label=Eland&color=00bfb3" alt="Eland version, read from requirements.txt"></a>
  <img src="https://img.shields.io/badge/Python-3.11%20%7C%203.12%20%7C%203.13-3776ab?logo=python&logoColor=white" alt="Python 3.11 | 3.12 | 3.13">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/NatLee/es-in-docker-with-eland" alt="License: MIT"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-TW.md">繁體中文</a></p>

# Elasticsearch in Docker with Eland

A local, hands-on tutorial for querying Elasticsearch from Python. One Docker Compose command starts Elasticsearch (the search and analytics database) and Kibana (its web UI). Two Jupyter notebooks then show how [Eland](https://github.com/elastic/eland) lets you treat an index like a pandas DataFrame while the filtering and aggregating happen inside Elasticsearch.

It's for people who know a bit of pandas and have more data than they want to pull into it.

## Why try it

- **See what really happens.** The notebooks show when Eland asks Elasticsearch for just the answer, and when it copies rows into Python.
- **Past the 10,000 mark.** Count, aggregate and export 20,000 documents without touching any server limits.
- **Same numbers every time.** The sample data is generated on the spot with a fixed seed, so nothing is downloaded.
- **Realistic security.** Login, HTTPS and a verified CA certificate, on your own machine.
- **Kept working.** CI starts the whole stack and runs both notebooks every month.

## What Eland sends to Elasticsearch

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/eland-requests-dark.webp">
    <img src="docs/images/eland-requests-light.webp" alt="Five Eland calls and the requests they send: ed.DataFrame reads _mapping and _field_caps only; len of a filter is a _count request that returns 9,996; a groupby mean is a _search with a composite aggregation that returns three rows; head(5).to_pandas opens a point in time and fetches one full page of hits to keep 5 rows; to_pandas fetches all 20,000 rows in pages of 5,000 with search_after, 5.3 MiB in pandas" width="860">
  </picture>
</p>

[How Eland talks to Elasticsearch](docs/eland.md) explains each of these, and when to use Eland, pandas or the plain Python client.

## Screenshots

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="docs/images/quick-start-terminal.webp"><img src="docs/images/gallery/quick-start-terminal.webp" alt="Terminal: docker compose up --wait brings all four containers up, Elasticsearch and Kibana are healthy, dev-cp-cert.sh copies ca.crt, check_connection.py reports a verified certificate and green health, and smoke_test.py prints PASS" width="100%"></a>
      <br><b>From clone to PASS</b><br>The quick start in a terminal
    </td>
    <td width="50%" valign="top">
      <a href="docs/images/kibana-discover-light.webp"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/gallery/kibana-discover-dark.webp"><img src="docs/images/gallery/kibana-discover-light.webp" alt="Kibana Discover on the eland-tutorial-* data view for 2024: 21,000 documents, a weekly histogram broken down by index and a table of the newest events" width="100%"></picture></a>
      <br><b>The same data in Kibana</b><br>21,000 documents from both tutorial indices
    </td>
  </tr>
</table>

## Quick start

You need Docker with at least 4 GB of memory and Python 3.11–3.13. On Windows, WSL is the smoothest option.

```bash
git clone https://github.com/NatLee/es-in-docker-with-eland.git
cd es-in-docker-with-eland

# private .env with random passwords
python3 scripts/init_env.py

# Elasticsearch and Kibana, then their public CA certificate
docker compose up -d --wait --wait-timeout 300
bash dev-cp-cert.sh

# Python packages
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

# create the sample data, then open the notebooks
python scripts/smoke_test.py
python -m jupyterlab
```

Kibana is at <http://localhost:5601>; sign in as `elastic` with the `ELASTIC_PASSWORD` from `.env`.

On Linux, check `vm.max_map_count` first. The [setup guide](docs/setup.md) covers that, each step in detail and what to do when something fails. **Coming from the old 8.x version, or already have an `.env`?** Read the [migration guide](docs/UPGRADING.md) first.

> [!NOTE]
> This setup is meant for your own machine. Both ports listen on `127.0.0.1` only, and Kibana is served over plain HTTP.

## The notebooks

| Notebook | Data and concepts |
| --- | --- |
| [eland-test.ipynb](notebooks/eland-test.ipynb) | 1,000 fictional flights: explicit mappings, Eland filters and aggregations, a bounded pandas plot, and the same aggregation written directly for Elasticsearch |
| [eland-over-10000-test.ipynb](notebooks/eland-over-10000-test.ipynb) | 20,000 events: counts beyond 10,000, UTC time ranges, boolean and full-text queries, server-side sorting, grouped statistics, and a full pandas export |

The notebooks and the smoke test share the indices `eland-tutorial-flights-v1` and
`eland-tutorial-events-v1`. Before writing, they check the tutorial's ownership metadata and the
expected mapping, and stop if either differs. Keep these indices for sample data only: reruns overwrite
the sample document IDs, and extra documents change the expected counts.

## Documentation

| Document | What's in it |
| --- | --- |
| [Setup guide](docs/setup.md) | Requirements, every step, looking at the data in Kibana, settings, everyday commands, troubleshooting |
| [How Eland talks to Elasticsearch](docs/eland.md) | What runs where, which tool to use for what, and the 10,000 limit that isn't one |
| [Upgrading and migration](docs/UPGRADING.md) | Moving from 8.x, keeping your data, new Elastic versions |
| [Maintenance](docs/maintenance.md) | Where versions are pinned, tests, CI and Dependabot |

## License

Released under the [MIT License](LICENSE).
