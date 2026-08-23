# Advanced Embedded Linux Watchdog Dashboard

Embedded Linux Watchdog Dashboard tool developed for C-DAC Hackathon 2026 - Problem Statement 4 (Track 2: Trusted Computing and Embedded Security).

This watchdog includes **AI-powered Isolation Forest anomaly detection**, **eBPF-based syscall monitoring**, **MemScope memory leak analytics**, **futex lock contention tracking**, **OpenTelemetry distributed traces**, **XDP zero-trust packet enforcement**, **post-quantum key exchanges (ML-KEM-768)**, and **EU AI Act compliance reporting with hash-chained JSONL logs**.

## Features

1. **AI-Powered Syscall Sequence Anomaly Detection**: Unsupervised VAE (Variational Autoencoder) + Isolation Forest ensemble checking system call flows.
2. **Memory Leak Detection (MemScope)**: Uprobes on malloc/free monitoring heap growth rate and predicting Out-of-Memory (OOM) failures.
3. **Lock Contention**: eBPF futex tracepoints detecting holding locks and predicting deadlock risk loops.
4. **Distributed Tracing**: OpenTelemetry integrated transactions tracing request lifecycles.
5. **Latency Segmentation**: State transitions tracing network TCP RTT, model inference, and cloud delays.
6. **Zero-Trust Network Security**: XDP packet filter dropping connections from low trust scoring IPs alongside ML-KEM-768 key exchanges.
7. **Compliance Export**: Tamper-proof hash-chained JSONL audits complying with EU AI Act Article 12.
8. **elos Integration**: Event-logging publisher-subscriber matching predictive maintenance thresholds.

## Installation & Setup

1. Clone or copy this directory:
   ```bash
   cd ps4-watchdog-dashboard
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Initialize baseline AI Models:
   ```bash
   python src/train_model.py
   ```

## Starting the Dashboard & Daemons

1. **Launch Metrics Collection Daemon**:
   ```bash
   python src/collector.py
   ```

2. **Launch Real-time Syscall & Latency Monitors**:
   ```bash
   python src/ebpf_syscall.py
   ```

3. **Start Web GUI**:
   ```bash
   streamlit run src/dashboard.py
   ```

## Testing CLI Status
```bash
python src/cli.py --status
python src/cli.py --leak
python src/cli.py --compliance
```

## Simulated Attack Testing (Demonstration)
Use the web GUI's sidebar triggers to inject simulated attacks and verify:
- **CVE-2025-34033**: Command Injection payload validation
- **CVE-2025-62526**: Heap Overflow allocation patterns
- **CVE-2025-21775**: CAN Driver NULL Pointer Dereference panics
- Memory leak patterns & OOM prediction
- Futex Deadlock lock contention
