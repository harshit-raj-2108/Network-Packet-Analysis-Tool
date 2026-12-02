# Packet Analysis and Visualisation Tool

A full-stack network diagnostic and packet analysis application that combines packet capture inspection, live network investigation, interactive network path visualisation and Bayesian fault diagnosis.

## Features

### Packet Capture Analysis

- Support for `.pcap` and `.pcapng` files.
- Packet decoding and protocol identification.
- Protocol-based filtering and packet searching.
- Detailed packet inspection.
- Network flow reconstruction and analysis.
- Extraction of packet metadata:
  - Timestamp
  - Source and destination IP addresses
  - Protocol
  - Source and destination ports
  - Packet size
  - Packet summary

### Live Network Investigation

- Investigation of domain names, IP addresses and URLs.
- DNS resolution and consistency checking.
- HTTP availability and response-time measurement.
- TCP port connectivity testing.
- TLS handshake testing.
- Traceroute and network path discovery.
- Hop-level anomaly detection.
- Interactive network path visualisation.
- Bayesian inference-based fault diagnosis.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React |
| Network Visualisation | Three.js |
| Backend | FastAPI |
| Packet Processing | Python, dpkt |
| Diagnosis Engine | Bayesian Inference |
| Supported Capture Formats | PCAP, PCAPNG |

## System Architecture

```mermaid
flowchart TD
    A[React Frontend] <--> B[FastAPI Backend]

    B --> C[Packet Analysis Engine]
    B --> D[Network Investigation Engine]

    C --> E[Packet Decoding]
    E --> F[Metadata Extraction]
    F --> G[Flow Reconstruction]

    D --> H[DNS / HTTP / TCP / TLS Probes]
    D --> I[Traceroute and Path Discovery]

    H --> J[Bayesian Diagnosis Engine]
    I --> J

    G --> K[Structured Results]
    J --> K
    K --> A

    A --> L[Three.js Network Visualisation]
```

### Packet Analysis Engine

The packet analysis engine uses Python and `dpkt` to process network capture files.

1. Validates and stores uploaded capture files.
2. Decodes individual packets and extracts protocol headers and metadata.
3. Groups packets into communication flows.
4. Returns structured packet and flow data to the frontend.
5. Displays results through searchable packet tables, protocol filters and detailed inspection panels.

### Network Investigation Engine

The investigation engine performs active network probes against a specified destination.

| Probe | Purpose |
|---|---|
| DNS | Resolution and consistency checking |
| HTTP | Service availability and response-time measurement |
| TCP | Port connectivity verification |
| TLS | Handshake and secure connection testing |
| Traceroute | Network path discovery and hop-level analysis |

The probe results are converted into structured observations and passed to the diagnosis engine for probabilistic fault analysis.

### Bayesian Diagnosis Engine

The diagnosis engine uses Bayesian inference to evaluate potential network failure hypotheses based on observations collected during live network investigations.

The engine maintains a prior probability distribution across possible failure hypotheses, including DNS failures and routing blackholes.

Upon receiving new evidence, the probability of each hypothesis is updated using Bayes' theorem:

Posterior probabilities are updated as additional observations become available, allowing the engine to evaluate potential causes of network anomalies.
