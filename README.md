# Surge

Surge is an interactive Python tool for measuring how an authorized web service responds to test traffic. It reports request volume, response status, latency, errors, and received data. The project uses Python's standard library and does not require third-party packages.

> **Use responsibly**
>
> Run Surge only against systems you own or have explicit permission to test. Do not use it to disrupt, overload, or probe third-party services. Load tests can affect availability and incur infrastructure costs. Start with a low load in a controlled environment, coordinate with the system owner, and stop the test if service health degrades.

## Features

- Interactive terminal menu
- HTTP and HTTPS request testing
- Slow-connection and WebSocket testing modes
- Configurable virtual users and test duration in Custom mode
- Constant and ramp load patterns
- Live progress and a summary report
- Optional per-attempt CSV output and JSON summary
- TLS certificate verification by default
- Cross-platform support for Linux, macOS, and Windows

## Requirements

- Python 3.9 or later
- A terminal with standard input and output
- Network access to an authorized test environment

Surge uses only Python's standard library. No dependency installation is required.

## Getting Started

Clone the repository and enter its directory:

```bash
git clone https://github.com/jemtod/DDOS.git
cd DDOS
```

Check that Python 3.9 or later is available:

```bash
python3 --version
```

On Windows, use:

```powershell
py --version
```

Start the interactive program:

```bash
python3 surge.py
```

On Windows:

```powershell
py surge.py
```

The program asks whether to save CSV and JSON results, then presents its test-mode menu. Enter a URL for a system you are authorized to test. Custom mode lets you set the test parameters. Press `Ctrl+C` to stop the current test.

For initial checks, use a local or staging environment and the lowest practical load. Avoid running high-load presets against production systems unless the owner has approved the test plan and monitoring is in place.

## Test Modes

The menu includes HTTP load profiles, a slow-connection test, a WebSocket test, an HTTP POST profile, and a Custom mode. Preset modes use fixed settings. Custom mode lets you choose the engine, number of virtual users, duration, load pattern, HTTP method, request body, or slow-header delay, depending on the selected engine.

The script offers `constant`, `ramp`, `burst`, and `spike` as Custom pattern choices. In the current implementation, only `ramp` has a distinct ramp-up behavior; the other choices follow the non-ramp worker path. Review the implementation before relying on a particular load shape.

## Results

Result files are optional and are created in the current working directory when enabled at startup.

### CSV

The default filename is `surge_results.csv`. It contains one row per recorded attempt:

| Column | Description |
|---|---|
| `waktu` | Local time when the result was recorded |
| `worker` | Worker identifier |
| `status` | HTTP response status, if received |
| `latency_ms` | Measured latency in milliseconds, when available |
| `bytes` | Response body bytes received |
| `error` | Error type, if the attempt failed |

### JSON

The default filename is `surge_summary.json`. It contains the overall duration, request count, average requests per second, successes, errors, success rate, latency percentiles, response status counts, error types, and received data volume.

## Interpreting the Report

- **Requests per second** is the average request count divided by elapsed test time.
- **Success rate** counts HTTP statuses from 200 through 399 as successful.
- **Latency percentiles** show how response times are distributed. Compare p50 and p95/p99 to identify slow outliers.
- **Status codes and error types** help distinguish application responses from connection or timeout errors.
- **Received data** reports response body size, not total network traffic.

Use the results alongside server-side metrics such as CPU, memory, connection pools, application logs, and database health. A single run does not establish production capacity or service readiness.

## Implementation Notes

- Surge is launched through its interactive menu. The script does not currently expose a command-line argument interface.
- HTTP/HTTPS requests use an asynchronous TCP/TLS client implemented with `asyncio`.
- TLS certificate verification is enabled by default.
- CSV and JSON output use the fixed filenames shown above.

## Project Files

```text
DDOS/
├── surge.py
├── surge_results.csv   # Existing example output
├── surge_summary.json  # Existing example output
├── README.md
└── LICENSE
```

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.
