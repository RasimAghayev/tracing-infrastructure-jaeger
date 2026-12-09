# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in the tracing infrastructure, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected component(s)
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated configurations
5. We publicly disclose after users have time to upgrade

## Security Best Practices for Tracing

- Enable TLS for all Jaeger component communications
- Use authentication for Jaeger Query API
- Secure OpenTelemetry Collector receivers
- Encrypt trace data in transit and at rest
- Use network policies to restrict access
- Run components as non-root
- Rotate certificates regularly
- Audit trace access logs
- Limit query API permissions
- Secure storage backend (Cassandra/ES) authentication

## Scope

This security policy applies to all configurations, dashboards, and manifests in this repository.