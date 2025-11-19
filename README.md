# ELK Security Platform

Final Year Project: an ELK Stack–based security monitoring platform for centralized collection and analysis of logs from Windows endpoints, network traffic, and malware scan events.

> Centralized security log monitoring using the ELK Stack with Windows endpoint, network, and ClamAV integration.

---

## Features

- **Elasticsearch, Logstash, Kibana (ELK)** for centralized logging and visualization  
- **Winlogbeat / Sysmon logs** for Windows endpoint telemetry  
- **Packetbeat** for network traffic monitoring  
- **ClamAV integration** to ingest malware scan results into ELK  
- **GeoIP enrichment** to add geographic context to IP addresses  
- **Docker-based deployment** for easy setup and teardown

---

## Architecture Overview

- **Elasticsearch**  
  Stores security events and logs, and exposes search/aggregation APIs used by Kibana.

- **Logstash**  
  Central pipeline engine. Receives logs from Beats and other sources, parses and normalizes fields, performs enrichment (e.g., GeoIP), and forwards events into Elasticsearch.

- **Kibana**  
  Web interface for search, visualization, and dashboards. Used for security monitoring, investigations, and reporting.

- **Beats (agents on endpoints / network)**  
  - **Winlogbeat** – ships Windows Event Logs and Sysmon data.  
  - **Packetbeat** – captures network traffic metadata (flows, protocols, etc.).  

- **ClamAV**  
  Antivirus engine. Scan results are shipped into Logstash and indexed in Elasticsearch to correlate malware detections with endpoint and network activity.

---

## Project Structure

```text
.
├── elasticsearch/
│   └── config/
│       ├── elasticsearch.keystore
│       ├── elasticsearch.yml
│       ├── jvm.options
│       ├── log4j2.properties
│       ├── role_mapping.yml
│       ├── roles.yml
│       ├── users
│       └── users_roles
├── kibana-config/
│   └── kibana.yml
├── logstash-config/
│   ├── jvm.options
│   ├── log4j2.properties
│   ├── logstash.yml
│   ├── pipelines.yml
│   └── startup.options
├── logstash-pipelines/
│   ├── logstash.conf
│   └── packetbeat.conf.disabled
├── scripts/
│   ├── start_elk.sh
│   └── stop_elk.sh
├── .gitignore
├── Dockerfile.logstash
├── README.md
├── docker-compose.yml
├── elasticsearch.yml
├── logstash.conf
└── packetbeat_test.json
```
Key files and folders:

docker-compose.yml – Orchestrates Elasticsearch, Logstash, and Kibana containers.

Dockerfile.logstash – Custom Logstash image (plugins, configs).

elasticsearch/config/ – Elasticsearch configuration (security, roles, JVM, logging).

kibana-config/ – Kibana configuration.

logstash-config/ – Core Logstash settings (pipelines, JVM, logging, startup).

logstash-pipelines/ – Logstash pipeline definitions for ingesting and parsing logs.

scripts/ – Helper scripts to start/stop the ELK stack.

packetbeat_test.json – Sample Packetbeat data for testing ingestion.



Log Sources

This platform is designed to ingest and correlate multiple security-relevant data sources:

Windows endpoint logs

Windows Event Logs (via Winlogbeat)

Sysmon telemetry (process creation, network connections, etc.)

Network traffic

Packetbeat flows and protocol metadata (HTTP, DNS, etc.)

Malware scan results

ClamAV scan logs parsed by Logstash and indexed into Elasticsearch.

Enrichment

GeoIP lookup for source/destination IP addresses to provide geographic context.

Prerequisites

Docker and Docker Compose installed on the host machine

Recommended: 4 GB+ RAM dedicated to the ELK stack

Optional but recommended:

A Windows VM or host to run Winlogbeat + Sysmon

A host or container running ClamAV whose logs are forwarded to Logstash

How to Run

From the project root:
```
# Build and start the ELK stack
docker compose up --build
```
If docker compose is not available on your system, try:
```
docker-compose up --build
```
To stop the stack:
```
docker compose down
# or
docker-compose down
```
Or use the helper scripts (if you are on a Unix-like environment):
```
./scripts/start_elk.sh
./scripts/stop_elk.sh
```

Accessing Kibana

Once the containers are up:

Open your browser and navigate to:
```
http://localhost:5601
(or the host/port configured in docker-compose.yml).
```
From there you can:

Explore indices created from Winlogbeat, Packetbeat, and ClamAV logs.

Build visualizations and dashboards for:

Endpoint activity (processes, logon events, Sysmon data)

Network traffic patterns

Malware detections and correlated activity

Development Notes

This repository focuses on infrastructure and log ingestion for a security monitoring platform.

Beats binaries and large databases (e.g., GeoIP, Winlogbeat executables) are not committed to the repo and should be installed separately on endpoints.

Example or test data (like packetbeat_test.json) can be used to validate the pipelines without needing a live network.

Future Work

This ELK Security Platform forms the first phase of a larger project. Planned future enhancements include:

Machine learning–based anomaly detection for spotting suspicious patterns in logs.

Automated alerting based on rules and thresholds (e.g., via Elastalert or Kibana alerting).

Advanced detection content (e.g., Sigma rules mapped to Logstash/Kibana).

Expanded threat intelligence enrichment (IP/domain reputation, abuse feeds).

Acknowledgements

This project was developed as part of a Final Year Project for a security-focused ELK Stack implementation.
Elasticsearch, Logstash, Kibana, and Beats are trademarks of Elastic.
