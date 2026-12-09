# tracing-infrastructure-jaeger

A complete Jaeger distributed tracing infrastructure with collector, query, agent, and Kubernetes integration.

## Features

- Jaeger All-in-One for development
- Production-grade distributed deployment (Collector, Query, Agent)
- OpenTelemetry Collector integration
- Kubernetes deployment with Operator
- Cassandra/Elasticsearch backend support
- Sampling strategies configuration
- TraceQL query support
- Pre-configured dashboards and alerts
- Multi-tenancy support
- Cross-cluster tracing

## Structure

```
.
├── jaeger/                  # Jaeger component configs
│   ├── all-in-one/          # Development deployment
│   ├── collector/           # Collector configuration
│   ├── query/               # Query service configuration
│   ├── agent/               # Agent configuration
│   └── ingester/            # Ingester (for Kafka)
├── opentelemetry/           # OpenTelemetry Collector
│   ├── otelcol-config.yaml  # Collector config
│   ├── processors/          # Custom processors
│   ├── exporters/           # Exporter configs
│   └── receivers/           # Receiver configs
├── storage/                 # Storage backends
│   ├── cassandra/           # Cassandra schema/config
│   ├── elasticsearch/       # Elasticsearch templates/ILM
│   └── badger/              # Badger (embedded) config
├── sampling/                # Sampling strategies
│   ├── probabilistic.yaml
│   ├── rate-limiting.yaml
│   └── adaptive.yaml
├── kubernetes/              # Kubernetes manifests
│   ├── operator/            # Jaeger Operator
│   ├── jaeger/              # Jaeger CR instances
│   ├── servicemonitors/     # Prometheus ServiceMonitors
│   └── rbac/                # RBAC manifests
├── helm/                    # Helm charts
│   ├── jaeger/              # Jaeger chart values
│   └── opentelemetry/       # OpenTelemetry chart values
├── docker-compose/          # Docker Compose for local dev
├── dashboards/              # Grafana dashboards
└── docs/                    # Documentation
```

## Quick Start

### Kubernetes (Jaeger Operator)

```bash
# Install Jaeger Operator
kubectl create namespace observability
kubectl apply -f https://github.com/jaegertracing/jaeger-operator/releases/download/v1.53.0/jaeger-operator.yaml -n observability

# Deploy Jaeger (production)
kubectl apply -k kubernetes/jaeger/production/

# Deploy Jaeger (development)
kubectl apply -k kubernetes/jaeger/development/
```

### Kubernetes (Helm)

```bash
# Add Jaeger repo
helm repo add jaegertracing https://jaegertracing.github.io/helm-charts
helm repo update

# Install Jaeger
helm install jaeger jaegertracing/jaeger -f helm/jaeger/values.yaml -n observability --create-namespace

# Install OpenTelemetry Collector
helm install otelcol jaegertracing/opentelemetry-collector -f helm/opentelemetry/values.yaml -n observability
```

### Docker Compose (Local Development)

```bash
cd docker-compose
docker-compose up -d

# Access:
# Jaeger UI: http://localhost:16686
# Jaeger Collector: http://localhost:14268
# OpenTelemetry Collector: http://localhost:8888 (metrics)
```

### All-in-One (Quick Start)

```bash
docker run -d --name jaeger \
  -p 16686:16686 \
  -p 14268:14268 \
  -p 6831:6831/udp \
  -p 6832:6832/udp \
  jaegertracing/all-in-one:1.53
```

## Components

| Component | Version | Ports | Description |
|-----------|---------|-------|-------------|
| Jaeger Collector | 1.53+ | 14268, 14250, 14269 | Trace ingestion |
| Jaeger Query | 1.53+ | 16686, 16687 | Trace query & UI |
| Jaeger Agent | 1.53+ | 6831, 6832, 5778 | Local trace forwarding |
| Jaeger Ingester | 1.53+ | 14270 | Kafka to storage |
| OpenTelemetry Collector | 0.100+ | 4317, 4318, 8888 | Vendor-neutral collector |
| Cassandra | 4.0+ | 9042 | Storage backend |
| Elasticsearch | 8.11+ | 9200 | Storage backend |

## Sampling Strategies

- **Probabilistic**: Fixed percentage (e.g., 10%)
- **Rate Limiting**: Max traces per second
- **Adaptive**: Dynamic based on throughput
- **Remote**: Centralized via Jaeger Collector

## Default Dashboards

- Jaeger Collector Metrics
- Jaeger Query Performance
- Trace Volume by Service
- Latency Heatmaps
- Error Rate by Operation

## Development

### Prerequisites

- Kubernetes 1.28+
- Helm 3.12+
- kubectl
- Jaeger CLI (jaeger)
- OpenTelemetry CLI (otelcl)

### Validation

```bash
# Validate Jaeger config
jaeger-collector --config.file=jaeger/collector/config.yaml --dry-run

# Validate OpenTelemetry config
otelcol --config=opentelemetry/otelcol-config.yaml --dry-run

# Validate K8s manifests
kustomize build kubernetes/jaeger/production/ | kubectl apply --dry-run=client -f -

# Test TraceQL queries
curl -X POST http://localhost:16686/api/traces -d '{}'
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.