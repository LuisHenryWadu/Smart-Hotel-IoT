# Smart Hotel IoT & Monitoring System

> Housekeeping automation and energy management using edge sensing and a distributed server infrastructure.

[![Platform](https://img.shields.io/badge/Platform-ESP32%20%7C%20Ubuntu%20Server-orange)](https://espressif.com/)
[![Orchestration](https://img.shields.io/badge/Orchestrator-K3s%20Kubernetes-blue)](https://k3s.io/)
[![Database](https://img.shields.io/badge/Database-InfluxDB%20Time--Series-informational)](https://www.influxdata.com/)
[![Analytics](https://img.shields.io/badge/Analytics-Apache%20Spark-red)](https://spark.apache.org/)
[![VPN](https://img.shields.io/badge/Network-Tailscale%20WireGuard-purple)](https://tailscale.com/)

## Project Overview

The **Smart Hotel IoT & Monitoring System** explores two common hotel operations challenges: unnecessary electricity consumption and inefficient housekeeping workflows caused by **False Make Up Room (False MUR)** events.

The prototype uses an **ESP32** with local sensing and a **finite state machine (FSM)** to estimate room occupancy. Its relay can respond locally without waiting for a server-side decision. The broader system architecture uses MQTT telemetry and a K3s-based backend for time-series collection, housekeeping notifications through Telegram, monitoring in Grafana, and batch analysis using Apache Spark.

**Demonstration:** [Smart Hotel IoT Practical Demo on YouTube](https://youtu.be/qs51M9IOZFo)

## Data Pipeline Architecture

The project is organized into four logical layers:

1. **Edge layer:** An ESP32 reads a DHT11 temperature/humidity sensor, PIR motion sensor, and magnetic door switch, then controls a relay using occupancy logic.
2. **Network layer:** MQTT telemetry is sent toward the server environment; Tailscale/WireGuard is part of the documented private-network architecture.
3. **Server layer:** Mosquitto receives telemetry, a Python consumer processes incoming messages into periodic InfluxDB snapshots and triggers Telegram notifications, and Apache Spark supports batch analytics.
4. **Presentation layer:** Grafana visualizes measurements. The architecture also depicts a web portal/reverse proxy and housekeeping notification endpoint.

```mermaid
flowchart TD
    subgraph Edge["1. Edge Layer — ESP32 Sensing"]
        DHT["DHT11 Temperature & Humidity"] --> ESP["ESP32"]
        PIR["HC-SR501 PIR Motion Sensor"] --> ESP
        Reed["Magnetic Door Switch"] --> ESP
        ESP -->|"Local FSM Decision"| Relay["5V Relay / Lamp Load"]
    end

    subgraph Network["2. Network Layer"]
        ESP -->|"MQTT Telemetry"| VPN["Private Network / Tailscale"]
    end

    subgraph Server["3. Server Layer — K3s and Processing"]
        VPN --> MQTT["Mosquitto MQTT Broker"]
        MQTT --> Consumer["Python Telemetry Consumer"]
        Consumer -->|"5-second Snapshots"| Influx[("InfluxDB")]
        Consumer -->|"Occupancy Change"| Bot["Telegram Notification Bot"]
        Influx --> Spark["Apache Spark Analytics"]
    end

    subgraph Presentation["4. Presentation Layer"]
        Influx --> Grafana["Grafana Dashboard"]
        Nginx["Nginx Web Portal / Reverse Proxy"] --> Grafana
        Bot --> Staff["Housekeeping Staff"]
    end
```

> **Architecture note:** The diagram shows the project's overall design. The code and Kubernetes manifests in this repository cover specific components; not every diagrammed service is defined as a Kubernetes deployment here.

## Repository Contents

| Path | Purpose |
|---|---|
| `firmware/esp32_smart_hotel.ino` | ESP32 sensor readings, occupancy-state logic, relay control, and MQTT publishing |
| `k8s/hotel-k8s.yaml` | K3s manifests for Mosquitto, InfluxDB, Grafana, and Grafana storage |
| `services/hotel_consumer.py` | MQTT consumer, five-second InfluxDB snapshots, and Telegram housekeeping alerts |
| `simulator/simulator.py` | Simulated room telemetry for testing without physical hardware |
| `simulator/mqtt_to_influx.py` | Alternative MQTT-to-InfluxDB ingestion script |
| `spark/spark_analytics.py` | Batch analytics over room telemetry |
| `.env.example` | Example environment variable names and placeholders |
| `docs/` | Original academic project reports (PDF, in Indonesian) |

## Telemetry and Occupancy Logic

The ESP32 publishes JSON messages to the MQTT topic `hotel/kamar1`. The payload contains temperature, humidity, motion, door state, and room occupancy. Example:

```json
{
  "suhu": 26.0,
  "kelembapan": 60.0,
  "gerak": 1,
  "pintu": 0,
  "status_kamar": 1
}
```

The firmware evaluates the door and motion signals locally. When the occupancy state changes from occupied to vacant, the Python consumer is designed to send a Telegram housekeeping notification. The consumer also writes periodic telemetry snapshots to InfluxDB.

## Testing and Local Configuration

The repository contains a software simulator for generating sample room telemetry independently of the ESP32. Configure the MQTT broker address in environment variables before running the simulator or consumer. The example environment variable names are listed in `.env.example`.

The Kubernetes manifests define a basic Mosquitto, InfluxDB, and Grafana environment. Review storage persistence, service exposure, resource limits, access controls, and credentials before using them outside a controlled lab.

**Security note:** The included Mosquitto example enables anonymous MQTT access for demonstration purposes. Do not deploy that configuration on an untrusted or publicly exposed network.

## Project Scope and Limitations

This repository documents a practical IoT prototype and its supporting data-processing components. It is not a production-ready hotel management system. Some infrastructure elements shown in the architecture diagram are conceptual or configured outside the committed manifests. See the source files and original project reports for implementation details.

## Original Project Documentation

The original academic reports are preserved in the [`docs/`](docs/) directory in Indonesian. This README is provided in English to make the project easier to understand as a technical portfolio.
