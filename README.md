# Observability Stack for RAG Chatbot

This project provides a complete observability stack using OpenTelemetry, Prometheus, Jaeger, and Grafana.

## Services

| Service | URL | Description |
|---------|-----|-------------|
| **Jaeger** | [http://localhost:16686](http://localhost:16686) | Distributed tracing UI |
| **Prometheus** | [http://localhost:9090](http://localhost:9090) | Metrics database and UI |
| **Grafana** | [http://localhost:3000](http://localhost:3000) | Dashboarding (User: `admin`, Pass: `admin`) |
| **OTel Collector** | `localhost:4317` (gRPC), `localhost:4318` (HTTP) | Telemetry receiver |

## Getting Started

1.  **Start the stack:**
    ```bash
    docker-compose up -d
    ```

2.  **Verify status:**
    ```bash
    docker-compose ps
    ```

3.  Access the interfaces using the URLs above.

## Connecting a Python Application

To send telemetry data from a Python application (like `poc-rag-chatbot-wiki`) to this stack:

1.  **Install dependencies:**
    ```bash
    pip install opentelemetry-distro opentelemetry-exporter-otlp
    ```

2.  **Run with instrumentation:**
    Set the endpoint to the OTel Collector.
    ```bash
    export OTEL_TRACES_EXPORTER=otlp
    export OTEL_METRICS_EXPORTER=otlp
    export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
    export OTEL_SERVICE_NAME=rag-chatbot
    
    opentelemetry-instrument python app.py
    ```

    *If running in a separate container, ensure networking is configured so it can reach `otel-collector`.*
