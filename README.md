# WiSense

**A local-first dashboard for understanding your internet connection.**

WiSense monitors connection health, Wi-Fi signal, nearby networks, devices, and traffic from one dashboard. It supports Wi-Fi, Ethernet, VPN, and other network interfaces, and labels readings by their source instead of filling gaps with invented data.

## Features

- **Live connection overview** — signal strength, network details, link rate, and gateway information where supported by your operating system.
- **Network scanner** — inspect nearby access points and channel congestion.
- **Traffic and apps** — view interface throughput, per-app data usage, and active connections where supported.
- **Device discovery** — inspect the local neighbour table; an optional bounded probe is available.
- **Diagnostics** — check the network link, router, DNS, HTTPS, and latency, with evidence behind findings.
- **History and alerts** — review measurements, roaming, disconnects, and explainable network alerts while the local server is running.
- **Speed test** — measure throughput using Cloudflare's speed test service; data use is capped.
- **Privacy-conscious by design** — monitoring runs locally, and the dashboard server binds to loopback by default.

Measurements are identified as live, estimated, simulated, or unavailable. Opening the dashboard directly in a browser uses clearly labelled demo data; run the local server for OS-backed readings.

## Quick start

Requires Python 3.9 or newer. Installing WiSense also installs `psutil`, used for interface counters and per-app connections.

### Windows PowerShell

```powershell
git clone https://github.com/prasunnayagati/WiSense.git
cd WiSense
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install ".[rich]"
python -m internet_monitor serve
```

Then open **http://127.0.0.1:8765**.

If PowerShell blocks environment activation, either enable it for your user with `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`, or install and run without activating:

```powershell
python -m pip install ".[rich]"
python -m internet_monitor serve
```

### Linux and macOS

```bash
git clone https://github.com/prasunnayagati/WiSense.git
cd WiSense
python3 -m venv .venv
source .venv/bin/activate
python -m pip install ".[rich]"
python -m internet_monitor serve
```

Open **http://127.0.0.1:8765** in your browser.

### Demo mode

To try the dashboard with simulated readings:

```bash
python -m internet_monitor serve --demo
```

Demo measurements are labelled as simulated. For real readings, start the server without `--demo`.

## Command line

The Python package and CLI retain the `internet-monitor` command name:

```console
internet-monitor status
internet-monitor traffic -n 10
internet-monitor apps --window 1h
internet-monitor connections
internet-monitor scan
internet-monitor diagnose
internet-monitor speedtest
internet-monitor channels
internet-monitor devices
internet-monitor security
internet-monitor capabilities
```

Use `internet-monitor --help` for all commands and options. The `wifi-monitor` command remains available as a compatibility alias.

## Platform notes

WiSense supports Windows, Linux, and macOS, but the available measurements depend on operating-system support and hardware. Wi-Fi details and nearby access point scans are platform-specific; traffic and per-app connection reporting may also require optional system tools or permissions. Use:

```console
internet-monitor capabilities
```

to see which measurements are available on your machine. See the [platform capabilities guide](docs/CAPABILITIES.md) for details.

## Privacy

Monitoring data is processed locally. The `serve` command binds to `127.0.0.1` by default; history is held in the running process's memory. AI explanations, multi-machine features, and MQTT integrations are optional and off by default.

Some features make network requests: diagnostics contact public connectivity test endpoints, speed tests transfer data through Cloudflare, and the dashboard loads chart and font assets from public CDNs. Review the [privacy guide](docs/PRIVACY.md) before enabling optional integrations.

## Development

Install development dependencies and run the test suites:

```bash
python -m pip install -e ".[dev]"
npm test
python -m pytest -q
npm run validate
```

The dashboard is plain HTML, CSS, and JavaScript; there is no frontend build step.

## Project layout

```text
internet_monitor/  Python monitoring, providers, CLI, and local API
src/               WiSense dashboard
tests/             JavaScript and Python tests
docs/              Installation, usage, architecture, and platform guides
```

More information:

- [Usage guide](docs/USAGE.md)
- [Installation options](docs/INSTALLATION.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Configuration](docs/CONFIG.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)

## License

WiSense is released under the [MIT License](LICENSE).
