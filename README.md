# DNSLatencyBenchmark

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-blue.svg)](https://www.python.org/)
[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/EriusCalrissian/DNSLatencyBenchmark)](https://github.com/EriusCalrissian/DNSLatencyBenchmark/commits/main)

Measures DNS resolver latency over **UDP**, **DoT**, **DoH**, **DoQ** and **DoH3** from your own network, and can optionally write the fastest servers into [AdGuard Home](https://github.com/AdguardTeam/AdGuardHome).
Resolvers differ a lot by protocol and location, and testing them by hand is slow. This tool gives you real numbers from your own connection instead of the numbers providers advertise.

## Quick start

With [uv](https://docs.astral.sh/uv/) installed:

```bash
git clone https://github.com/EriusCalrissian/DNSLatencyBenchmark
cd DNSLatencyBenchmark
uv run python dnslatencybenchmark.py
```

uv creates the environment from `uv.lock` and opens the menu. Without uv:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python dnslatencybenchmark.py
```

On Windows, use `.venv\Scripts\` instead of `.venv/bin/`.

## Usage

The menu offers:

1. Run once (save only)
2. Run once (show results)
3. Run multiple tests (count, pause, show results afterwards?)
4. Show results
5. Export CSV
6. Export to AdGuard Home (optional)

The same without the menu:

```bash
python dnslatencybenchmark.py --run                # run once, show results
python dnslatencybenchmark.py --show-only          # show stored results
python dnslatencybenchmark.py --show-only --top 15 --proto dot doq
python dnslatencybenchmark.py --export-csv
python dnslatencybenchmark.py --export-adguard
```

| Flag | Meaning |
| --- | --- |
| `--timeout MS` | Per-query timeout (default `500`) |
| `--top N` | Show only the N best (`0` = all) |
| `--proto …` | Filter: `udp` `dot` `doh` `doq` `doh3` |
| `--servers-dir` `--domains` `--results` `--csv` | Paths |
| `--privacy` | AdGuard: `no-logging` / `anonymized` / `logging` |
| `--providers` `--per-provider` | AdGuard selection counts (asked if omitted) |
| `--adguard-file` `--adguard-config` `--adguard-service` `--no-restart` | AdGuard apply |

### Results

For each endpoint you get the median, mean, p95, success rate and the number of runs it appears in. Below the main table:

- **Best per protocol:** fastest endpoint of each protocol.
- **Best per provider:** fastest encrypted endpoint, plus the fastest UDP endpoint if that is faster.

Rows are sorted by median, and endpoints below 95% success rank last. Endpoints without a single successful query never appear in the "best" tables. Colours mark the fastest, middle and slowest third; set `NO_COLOR=1` to disable them.

Every run is saved as `results/run_XXXX_YY-MM-DD_HH-MM.json`. **Totals always include every stored run**: in the results view, the CSV and the AdGuard export. After a run or batch, that run's table is shown first, then the totals. To start fresh, move or delete old `run_*.json` files. To keep separate sets (for example home vs. VPN), use `--results DIR`.

CSV columns: `median_ms,avg_ms,p95_ms,category,provider,endpoint,proto,ok,fail,runs`

### Export to AdGuard Home (optional)

Menu 6 or `--export-adguard` ranks providers from all stored runs and asks for:

1. privacy level: `no-logging` only, or also `anonymized`, or also `logging`
2. number of providers
3. endpoints per provider
4. path to `AdGuardHome.yaml` (optional; DietPi: `/mnt/dietpi_userdata/adguardhome/AdGuardHome.yaml`)

| Key | Gets |
| --- | --- |
| `upstream_dns` | Fastest N providers × M encrypted endpoints (never plain DNS) |
| `fallback_dns` | Fastest encrypted endpoint of the next 2 providers |
| `bootstrap_dns` | Plain IPs of the chosen providers (at least 2) |

The snippet is always written to `adguardhome-dns.yaml`. If you give a config path, run with `sudo` on the AdGuard host. The tool then stops the service, backs up the config to `AdGuardHome.yaml.bak-YYYYMMDD-HHMMSS`, replaces only those three keys (keeping `[/lan/]…` rules and clearing `upstream_dns_file`), and starts the service again. Use `--no-restart` if you manage the service yourself. `--proto` only narrows upstream and fallback; bootstrap always uses plain DNS.

```bash
sudo uv run python dnslatencybenchmark.py --export-adguard --privacy no-logging \
  --providers 2 --per-provider 1 \
  --adguard-config /mnt/dietpi_userdata/adguardhome/AdGuardHome.yaml
```

## How it works

- One session per endpoint is opened and reused, like a long-lived DNS client. Handshakes are not timed.
- Each session first resolves untimed warm-up names (`example.com`, `cloudflare.com`, `google.com`), then times every name in `domains.txt`.
- Hostnames of encrypted endpoints are resolved once, and queries go to that pinned IP.
- Endpoints are probed in random order, so none is always first or last.
- A query succeeds if it returns `NOERROR` with an answer within the timeout.
- A broken session is reopened (untimed). After 3 failures in a row, the endpoint's remaining queries are skipped and counted as failures.

## Customize

```text
domains.txt                 # names to time
servers/no-logging.txt      # resolvers, one file per privacy category
servers/anonymized.txt
servers/logging.txt
```

**`domains.txt`:** one domain per line. Blank lines and `#` comments are ignored. More domains give steadier stats but longer runs.

**`servers/*.txt`:** the file name sets the privacy category, and missing files are skipped. `# Name` starts a provider, and every endpoint until the next `# Name` belongs to it. `##` lines are comments, and duplicate endpoints are skipped.

```text
## comment
# Provider Name
1.2.3.4                          # UDP :53
tls://dns.example                # DoT :853
https://dns.example/dns-query    # DoH :443
quic://dns.example               # DoQ :853
h3://dns.example/dns-query       # DoH3 :443
tls://dns.example:8853           # custom port
```

Generated and git-ignored: `results/`, `results.csv`, `adguardhome-dns.yaml`.

**Dependencies:** `requirements.txt` is generated from `uv.lock`, so don't edit it by hand. Change `pyproject.toml`, run `uv lock`, then `sh scripts/export-requirements.sh`. To let the pre-commit hook do the export automatically, run `git config core.hooksPath .githooks` once per clone.

## License and disclaimer

[GPL-3.0](LICENSE). Copyright (c) 2026 EriusCalrissian.

Provided **as is**, without warranty. Measurements and generated configs may be wrong for your network, so keep backups and review changes before applying them.

Written with [Cursor](https://cursor.com) against author-defined requirements, then reviewed and tested by a human. AI output can still be wrong, so verify before production use.
