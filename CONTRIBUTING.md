# Contributing to tracing-infrastructure-jaeger

Thank you for your interest in contributing to tracing-infrastructure-jaeger! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/tracing-infrastructure-jaeger.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/tracing-infrastructure-jaeger.git
cd tracing-infrastructure-jaeger

# Install tools
# Jaeger, OpenTelemetry Collector, Helm, kubectl, kustomize
```

## Code Standards

### Configuration Style Guide

- Use YAML for all configs
- Follow Jaeger/OpenTelemetry best practices
- Use consistent naming for services/operations
- Document all sampling strategies
- Version dashboards with Grafana provisioning

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New component, dashboard, or sampling strategy
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add adaptive sampling strategy`

### Testing

- Validate Jaeger config: `jaeger-collector --dry-run`
- Validate OpenTelemetry config: `otelcol --dry-run`
- Test in Kubernetes: `kubectl apply --dry-run=client`
- Test TraceQL queries
- Load test with tracegen

### Documentation

- Document all sampling strategies with use cases
- Update README.md for new components
- Include dashboard screenshots
- Document storage backend configs

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Validate all configs
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Jaeger/OpenTelemetry versions
- Include relevant config snippets
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.