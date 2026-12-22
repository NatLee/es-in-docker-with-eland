English | [繁體中文](maintenance.zh-TW.md) · [Back to the README](../README.md)

# Maintenance

## Versions

Every version is written in exactly one file, and everything else reads it from there:

- **Elastic Stack**: `STACK_VERSION` in [.env.example](../.env.example). Compose uses it for both images,
  CI starts exactly that version, and the badge in the README reads it. Upgrading the tutorial is a
  one-line change to that file; CI then runs the whole tutorial against the new version. Your own `.env`
  keeps the version it was created with, see [Upgrading and migration](UPGRADING.md).
- **Python packages**: [requirements.txt](../requirements.txt). Dependabot proposes updates every week.
- **Supported server major**: taken from the installed Elasticsearch Python client, which only talks to
  servers of its own major version. The scripts and notebooks check this for you and say which side to
  change if the two don't match.

Eland and Elasticsearch are versioned separately. For these DataFrame examples, matching major versions
is enough. Importing NLP/PyTorch models needs matching minor versions and is outside this tutorial. See
[Eland's compatibility notes](https://github.com/elastic/eland#compatibility) and Elastic's
[Docker guide](https://www.elastic.co/docs/deploy-manage/deploy/self-managed/install-elasticsearch-docker-compose).

## Validation and maintenance

Run the offline checks after changing the Python examples:

```bash
python -m pip install -r requirements-dev.txt
python -m unittest discover -s tests -v
```

With a healthy local cluster, run `python scripts/smoke_test.py` for integration coverage, then run both
notebooks from fresh kernels. Unit tests alone don't prove that Docker starts or that the connection
works.

Besides CI, the quick start has been run by hand from a fresh clone on ARM64 Docker (2026-10-23, which
also checked that data survives recreating the containers and that an interrupted certificate setup
recovers) and on Windows 11 with Docker Desktop on x86-64 (2026-11-03, and again on 2026-11-04 after a
stack upgrade).

[GitHub Actions](../.github/workflows/ci.yml) runs on pushes to `main`, on every pull request, on demand
and once a month. Unit tests on Python 3.11 and 3.13 must pass, along with a syntax check of every
shell script and a check that they keep LF line endings in a Windows-style checkout. Then the Python 3.12 integration job starts
Docker, runs the smoke test twice and executes both notebooks. New commits cancel superseded runs,
actions are pinned to commit SHAs, and failure diagnostics are kept for seven days.

[Dependabot](../.github/dependabot.yml) checks pip and Actions updates weekly and groups them per
ecosystem. Major pip upgrades need a separate compatibility review. Dependabot ignores NumPy `>=2.5`
because that series needs Python 3.12 or later and this tutorial still supports 3.11. Revisit this limit
when the tutorial's minimum Python version changes; even minor package updates must pass the full Python
matrix. Dependabot can't read `.env` files, so it won't propose Elastic Stack updates; see
[Upgrading and migration](UPGRADING.md#maintaining-the-tutorial-baseline) for that.

The images in the README and these docs are drawn from HTML sources in [docs/images/src/](images/src/); the
terminal output, the Kibana screen and the numbers in the diagrams come from a real run.

For dependency updates, migrating from 8.x and keeping existing data, see
[Upgrading and migration](UPGRADING.md).
