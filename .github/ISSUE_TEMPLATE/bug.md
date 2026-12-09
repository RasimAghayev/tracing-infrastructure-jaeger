---
name: Bug Report
about: Create a report to help us improve
title: '[BUG] '
labels: bug
assignees: ''
---

## Bug Description

A clear and concise description of what the bug is.

## Affected Component

Which component is affected?
- [ ] Jaeger Collector
- [ ] Jaeger Query
- [ ] Jaeger Agent
- [ ] Jaeger Ingester
- [ ] OpenTelemetry Collector
- [ ] Sampling Strategies
- [ ] Storage (Cassandra/Elasticsearch/Badger)
- [ ] Kubernetes Manifests
- [ ] Helm Values
- [ ] Dashboards

## Steps to Reproduce

1. Deploy the stack
2. Send traces
3. Observe the issue

## Expected Behavior

A clear and concise description of what you expected to happen.

## Actual Behavior

A clear and concise description of what actually happened.

## Environment

- **Jaeger Version**: [e.g., 1.53.0]
- **OpenTelemetry Collector Version**: [e.g., 0.100.0]
- **Kubernetes Version**: [e.g., 1.28.3] (if applicable)
- **Storage Backend**: [Cassandra/Elasticsearch/Badger]
- **Deployment Method**: [Operator/Helm/Manifests/Docker Compose]

## Logs/Output

```bash
# Paste relevant logs here
```

## Additional Context

Add any other context about the problem here.

## Possible Solution

If you have suggestions for a fix, please describe them here.