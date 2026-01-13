# Observability Architecture

Below is the architecture diagram for an observability stack (metrics, logs, traces, visualization, and alerting). Render the Mermaid source from `observability-architecture.mmd`.

```mermaid
%% paste or include the contents of observability-architecture.mmd here
flowchart LR
  subgraph Apps[Applications & Services]
    Users[Users / Clients]
    Services[Services / Applications]
    Users --> Services
  end

  subgraph Metrics[Metrics]
    Services --> AppExp[App metric exporters]
    Hosts[Hosts / VMs] --> NodeExp[node-exporter]
    NodeExp --> Prom[Prometheus]
    AppExp --> Prom
    Push[Pushgateway] --> Prom
    Prom --> AM[Alertmanager]
  end

  subgraph Logs[Logs]
    Services --> LogShippers[Promtail / Fluentd / Filebeat]
    LogShippers --> Loki[Loki]
  end

  subgraph Tracing[Tracing]
    Services --> OTEL[OpenTelemetry Collector]
    OTEL --> Tempo[Tempo / Jaeger]
  end

  subgraph Visualization[Visualization & Alerting]
    Grafana[Grafana]
    Grafana --> Prom
    Grafana --> Loki
    Grafana --> Tempo
    AM --> Pager[Notification channels (Slack/Email/PagerDuty)]
  end

  %% cross-links
  Services --> OTEL
  Prom --> Grafana
  Prom --> AM
  Loki --> Grafana
  Tempo --> Grafana

  classDef box fill:#f3f4f6,stroke:#333,stroke-width:1px
  class Prom,AM,Grafana,Loki,Tempo box
```
