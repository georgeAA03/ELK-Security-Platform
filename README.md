# ELK Security Platform

Final Year Project: an ELK Stack–based security monitoring platform for centralized collection and analysis of logs from Windows endpoints, network traffic, and malware scan events.

## Features

- **Elasticsearch, Logstash, Kibana (ELK)** for centralized logging and visualization  
- **Winlogbeat / Sysmon logs** for Windows endpoint telemetry  
- **Packetbeat** for network traffic monitoring  
- **ClamAV integration** to ingest malware scan results into ELK  
- **GeoIP enrichment** to add geographic context to IP addresses  
- Docker-based deployment for easy setup and teardown

## Architecture Overview

- **Elasticsearch**: stores security events and logs  
- **Logstash**: parses and enriches logs (including ClamAV and Beats input)  
- **Kibana**: dashboards and visualizations for security monitoring  
- **Beats**:  
  - Winlogbeat for Windows Event Logs / Sysmon  
  - Packetbeat for network traffic  
- **ClamAV**: antivirus engine whose scan results are shipped into Logstash

## Prerequisites

- Docker & Docker Compose installed  
- Sufficient memory/CPU for ELK Stack (recommended: 4 GB+ RAM)

## How to Run

```bash
# From the project root
docker compose up --build
