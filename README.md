# P2P File Converter

A fully peer-to-peer file conversion tool with a desktop GUI. Pick your files, choose an output format, and the app automatically offloads the conversion to another peer on your local network — or falls back to converting locally if no peers are available. No central server. No cloud. Just your machines talking directly to each other.

---

## Features

- **Peer-to-peer conversion** — discovers peers via mDNS and UDP broadcast, sends jobs to available ones, falls back to local conversion automatically
- **Wide format support** — documents (DOCX, PPTX, XLSX, ODT, RTF…), images (PNG, JPEG, WebP, TIFF…), audio (MP3, WAV, FLAC, AAC…), video (MP4, MKV, AVI, WebM…)
- **TLS encryption** — peer-to-peer transfers are encrypted by default; self-signed certificates are auto-generated on first run
- **GPU acceleration** — optionally uses NVENC, AMF, or QSV hardware encoders for faster video conversion
- **Smart load balancing** — peers reject jobs if they are too busy (CPU > 90%, RAM > 90%, or 3 concurrent jobs already running), so work flows to available machines
- **Cross-subnet discovery** — combines mDNS (same subnet) with UDP broadcast scanning to find peers across subnets
- **Heartbeat monitoring** — peers that crash or disconnect are automatically evicted from the peer list within ~2 minutes
- **Live metrics** — tracks jobs completed, failure rate, average latency, throughput, and bytes transferred
- **Batch conversion** — add multiple files and convert them all in parallel
- **Desktop GUI** — built with Tkinter; no browser or external framework required

---

## How It Works

```
┌──────────────────────────────────────────────────────────────────┐
│                         Your Machine                             │
│                                                                  │
│   peer.py (GUI)                                                  │
│      │                                                           │
│      ├── core/discovery.py  ── mDNS + UDP broadcast ──▶ Network │
│      ├── core/client.py     ── submits jobs to peers             │
│      ├── core/server.py     ── accepts jobs from peers           │
│      └── core/converter.py  ── does local conversion             │
└──────────────────────────────────────────────────────────────────┘
                              │
              TCP (optionally TLS-encrypted)
                              │
┌──────────────────────────────────────────────────────────────────┐
│                         Peer Machine                             │
│   peer.py  →  core/server.py  →  core/converter.py              │
└──────────────────────────────────────────────────────────────────┘
```

**Conversion flow:**

1. You add files and click **Convert All**
2. `discovery` has already found peers via mDNS / UDP scan in the background
3. `client` connects to the first available peer and sends a `JOB_REQUEST`
4. The peer's `server` checks its CPU, RAM, and job queue — accepts or rejects
5. If accepted: your file is streamed over TCP → converted → result streamed back
6. If all peers reject or none exist: `converter` runs the job locally
7. The output file is saved in the same directory as the original

---

## Project Structure

```
peer.py                  # Entry point — GUI and top-level orchestration
core/
  __init__.py
  converter.py           # Format detection and conversion (LibreOffice, FFmpeg, Pillow)
  server.py              # TCP server — accepts and processes incoming jobs
  client.py              # Connects to peers and submits conversion jobs
  discovery.py           # mDNS + UDP peer discovery and heartbeat monitoring
  protocol.py            # Wire format: length-prefixed JSON + binary file transfer
  metrics.py             # In-memory job/latency/throughput tracker
certs/
  peer.crt               # Auto-generated TLS certificate (created on first run)
  peer.key               # Auto-generated TLS private key (created on first run)
temp/                    # In-flight files (auto-cleaned after each job)
bin/
  ffmpeg.exe             # Optional: bundled FFmpeg for Windows
```

---

## Requirements

### Python

Python 3.10 or later (uses `list[str]` and `X | Y` type hints).

### Python packages

```bash
pip install zeroconf cryptography psutil
```

| Package | Purpose |
|---|---|
| `zeroconf` | mDNS peer discovery |
| `cryptography` | Auto-generate TLS certificates |
| `psutil` | CPU/RAM monitoring for load-based job rejection |

### Conversion tools

Install only what you need based on the formats you want to convert:

| Tool | Formats | How to get it |
|---|---|---|
| **LibreOffice** | DOCX, PPTX, XLSX, ODT, RTF → PDF and cross-format | [libreoffice.org](https://www.libreoffice.org/download/) |
| **FFmpeg** | MP4, MKV, AVI, MP3, WAV, FLAC… | [ffmpeg.org](https://ffmpeg.org/download.html) or place `ffmpeg.exe` in `/bin/` |
| **Pillow** | PNG, JPEG, WebP, BMP, TIFF, GIF | `pip install pillow` |
| `docx2pdf` | DOCX → PDF via Microsoft Word (Windows) | `pip install docx2pdf` |
| `pypdf` | Merge multiple PDFs into one | `pip install pypdf` |
| `python-pptx` + `reportlab` | PPTX → PDF fallback (no LibreOffice needed) | `pip install python-pptx reportlab` |

> **Minimum setup:** Install LibreOffice + Pillow to cover documents and images. Add FFmpeg for audio/video.

---

## Installation

```bash
git clone https://github.com/your-username/p2p-file-converter.git
cd p2p-file-converter

pip install zeroconf cryptography psutil pillow
# Add any additional tools from the table above
```

---

## Usage

```bash
python peer.py
```

Optional arguments:

| Argument | Default | Description |
|---|---|---|
| `--port` | `0` (random) | TCP port for the peer server |
| `--name` | system hostname | Display name shown to other peers |

Example — run two nodes on the same machine for testing:

```bash
python peer.py --port 9001 --name "Desktop"
python peer.py --port 9002 --name "Laptop"
```

---

## GUI Guide

| Section | What it does |
|---|---|
| **Node info bar** | Shows your node name, 8-char peer ID, and the TLS toggle |
| **Connected Peers** | Live list of all discovered peers, their addresses, and TLS status |
| **Convert Files** | Add files, auto-detect input format, pick output format, convert |
| **Log** | Timestamped log of discovery events, job submissions, and results |

### Converting files

1. Click **Add Files** — select one or more files (Shift/Ctrl to multi-select)
2. The **From** label shows the detected input format; use the **To** dropdown to pick an output
3. Click **Convert All** — each file is dispatched to peers in parallel
4. Progress is shown with a live spinner; when done, click **Open folder** to jump to the output location

---

## Supported Formats

### Documents (requires LibreOffice, or docx2pdf / python-pptx for PDF output)

| Input | Can convert to |
|---|---|
| DOCX, DOC, ODT, RTF | Each other + PDF |
| PPTX, PPT, ODP | Each other + PDF |
| XLSX, XLS, ODS, CSV | Each other + PDF |

### Images (requires Pillow)

PNG, JPEG, BMP, GIF, TIFF, WebP — any to any.

### Audio / Video (requires FFmpeg)

| Type | Formats |
|---|---|
| Audio | MP3, WAV, FLAC, OGG, M4A, AAC — any to any |
| Video | MP4, AVI, MKV, MOV, WebM — any to any, plus audio extraction to MP3 |

### PDF combining (requires pypdf)

Multiple PDFs can be merged into one via the `combine_pdfs()` function in `core/converter.py`.

---

## TLS Encryption

TLS is **on by default**. On the first run, the app auto-generates a self-signed certificate and private key at `certs/peer.crt` and `certs/peer.key` using the `cryptography` package.

You can toggle TLS on/off at runtime with the checkbox in the top bar. The server restarts automatically and re-announces itself to peers with the updated status.

> The self-signed cert provides **encryption** (data is private in transit) but not **authentication** (peers don't verify each other's identity). This is appropriate for trusted local networks. For a public or untrusted network, replace the auto-generated cert with a properly signed one.

---

## GPU Acceleration

At startup, the app probes FFmpeg for available hardware video encoders in priority order: NVENC (NVIDIA) → AMF (AMD) → QSV (Intel). If any are found, a **GPU** checkbox appears next to the Convert button.

If GPU encoding fails (e.g. a driver issue), the app automatically retries with the software encoder so no job is lost.

---

## Load Balancing & Peer Selection

A peer rejects an incoming job if any of the following is true:

- Already running **3 or more concurrent jobs**
- **CPU usage is above 90%**
- **RAM usage is above 90%**
- It **lacks the required tool** for the requested conversion format

If a peer rejects the job, `client.py` moves on to the next peer in the discovered list. If all peers reject or are unreachable, the job runs locally. Conversion always completes as long as at least one machine (including your own) has the required tools installed.

---

## Peer Discovery

Discovery uses two parallel mechanisms so peers are found whether they are on the same subnet or not:

**mDNS (zeroconf)** — peers register themselves as `_p2pconvert._tcp.local.` services. This works automatically on the same subnet with no configuration.

**UDP broadcast scan** — on startup, the app scans the local network range (supports `10.x.x.x`, `172.16–31.x.x`, and `192.168.x.x`) with UDP `DISCOVER` packets. Peers that receive a packet reply immediately, so both sides learn about each other. A lightweight re-scan runs every 30 seconds as a keepalive.

**Heartbeat monitoring** — if a peer stops sending UDP keepalives for more than 120 seconds (4× the 30s interval), it is automatically evicted from the peer list. This handles abrupt crashes that don't send a graceful goodbye.

---

## Wire Protocol

All peer communication uses a simple binary protocol defined in `core/protocol.py`.

**Control messages** (JSON, length-prefixed):
```
[4 bytes: uint32 body length][UTF-8 JSON body]
```

**File transfer** (raw bytes, size-prefixed):
```
[8 bytes: uint64 file size][raw file bytes in 64 KB chunks]
```

Message types in order of a typical job: `HELLO → JOB_REQUEST → JOB_OFFER / JOB_REJECT → JOB_DONE / JOB_ERROR → BYE`

TCP keepalive is enabled on all connections (probe after 30s idle, retry every 10s, give up after 3 misses) to detect dead connections without killing live transfers.

---

## Metrics

`core/metrics.py` tracks the following per node (in memory, reset on restart):

| Metric | Description |
|---|---|
| `jobs_done` | Total successfully completed jobs |
| `jobs_failed` | Total failed jobs |
| `avg_latency_ms` | Rolling average over the last 100 jobs |
| `throughput_per_min` | Jobs completed per minute since start |
| `bytes_sent_mb` | Total MB sent to peers |
| `bytes_recv_mb` | Total MB received from peers |
| `cpu_percent` | Current CPU usage (sampled live) |
| `uptime_seconds` | Time since this node started |
| `latency_history` | Last 20 latency samples (for sparkline charts) |

---

## Notes

- Peers are discovered on the **local network** only. Cross-internet use requires a VPN or port forwarding.
- Converted files are saved in the **same directory as the source file**.
- Each node gets a random 8-character peer ID on startup, separate from its display name.
- Temp files (received input + converted output) are automatically deleted after each job completes or fails.
- Each module (`server.py`, `client.py`, `discovery.py`, `protocol.py`, `metrics.py`) has a built-in self-test — run any of them directly with `python core/<module>.py` to verify your setup.
