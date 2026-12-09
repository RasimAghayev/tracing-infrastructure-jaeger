## Description

Please include a summary of the changes and the related issue. Please also include relevant motivation and context.

Fixes # (issue)

## Type of Change

- [ ] New sampling strategy
- [ ] New OpenTelemetry processor/exporter/receiver
- [ ] New dashboard
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Improvement to existing component
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Kubernetes manifest update
- [ ] Helm values update
- [ ] Storage backend config update
- [ ] Security improvement

## Testing

Please describe the tests you ran to verify your changes:

- [ ] Jaeger: `jaeger-collector --config.file=... --dry-run`
- [ ] OpenTelemetry: `otelcol --config=... --dry-run`
- [ ] Kubernetes: `kubectl apply --dry-run=client` or deployed to test cluster
- [ ] Helm: `helm lint` and `helm template`
- [ ] Dashboards: Imported and tested in Grafana
- [ ] TraceQL: Queries tested
- [ ] Load test: tracegen used to verify throughput

## Checklist

- [ ] My code follows Jaeger/OpenTelemetry best practices
- [ ] I have performed a self-review of my code
- [ ] I have commented complex configurations
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new validation warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing validations pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] Sampling strategies documented with use cases
- [ ] Dashboards have proper titles/descriptions
- [ ] RBAC updated if needed
- [ ] Storage backend configs validated

## Screenshots (if applicable)

## Additional Notes