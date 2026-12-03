# integration-smoke-test: API Health Checks for Python and CI/CD

<!-- overview -->
**A lightweight Python library that checks an external API with one request** and returns a structured result: error category, hint, suggested action and latency. Install with `pip install integration-smoke-test` ([PyPI](https://pypi.org/project/integration-smoke-test/)).

<!-- /overview -->

A lightweight Python library for fast, single-probe health checks on external APIs. Designed for CI/CD pipelines, monitoring dashboards, and fail-fast integration checks.

## Installation
```bash
pip install integration-smoke-test
```

## Quickstart
```python
from integration_smoke import check_integration

result = check_integration(
    url="https://api.example.com/v1/health",
    headers={"Authorization": "Bearer YOUR_TOKEN"},
    timeout=5.0
)

if result["ok"]:
    print("Integration is healthy")
else:
    print(f"Issue detected: {result['category']}")
    print(f"Action: {result['action']}")
```

## Example Output
```json
{
  "ok": true,
  "category": "OK",
  "status_code": 200,
  "message": "Integration healthy",
  "hint": "No action required",
  "action": "NONE",
  "latency_ms": 145,
  "url": "https://api.example.com/v1/health",
  "method": "GET",
  "timestamp": "2026-01-25T10:30:45.123456+00:00"
}
```

## Problem Statement

Modern applications depend on dozens of external APIs. When integrations fail, developers need immediate answers:

- Is the API reachable?
- Are credentials valid?
- Is the endpoint correct?
- What action should be taken?

This library provides a standardized way to probe API health without writing repetitive error-handling code. It returns structured results instead of raising exceptions, making it ideal for automation and monitoring workflows.

## Result Fields

| Field | Type | Description |
|-------|------|-------------|
| `ok` | `bool` | Whether the integration is healthy (2xx response) |
| `category` | `str` | Error category (e.g., `AUTH_ERROR`, `NETWORK_ERROR`) |
| `status_code` | `int` or `None` | HTTP status code if a response was received |
| `message` | `str` | Human-readable description of the result |
| `hint` | `str` | Contextual guidance for troubleshooting |
| `action` | `str` | Suggested next step (e.g., `REFRESH_TOKEN`, `CHECK_NETWORK`) |
| `latency_ms` | `int` | Request latency in milliseconds |
| `url` | `str` | The endpoint that was probed |
| `method` | `str` | HTTP method used (e.g., `GET`, `POST`) |
| `timestamp` | `str` | ISO 8601 timestamp of the probe |

## Categories and Actions

### Authentication Issues
- **Category**: `AUTH_ERROR` (401)
  - **Action**: `REFRESH_TOKEN`
  - **Hint**: Token is invalid or expired
- **Category**: `PERMISSION_ERROR` (403)
  - **Action**: `CHECK_PERMISSIONS`
  - **Hint**: Valid credentials, insufficient permissions

### Endpoint Issues
- **Category**: `ENDPOINT_ERROR` (404)
  - **Action**: `FIX_URL`
  - **Hint**: The endpoint URL may be incorrect

### Rate Limiting
- **Category**: `RATE_LIMITED` (429)
  - **Action**: `RETRY_LATER`
  - **Hint**: API rate limit exceeded

### Server Issues
- **Category**: `SERVER_ERROR` (5xx)
  - **Action**: `RETRY_LATER`
  - **Hint**: The API server is experiencing issues

### Network Issues
- **Category**: `TIMEOUT`
  - **Action**: `RETRY_LATER`
  - **Hint**: The API is slow or unreachable
- **Category**: `NETWORK_ERROR`
  - **Action**: `CHECK_NETWORK`
  - **Hint**: DNS resolution failed or network is down
- **Category**: `SSL_ERROR`
  - **Action**: `CHECK_SSL`
  - **Hint**: SSL certificate validation failed

### Client Errors
- **Category**: `CLIENT_ERROR` (4xx)
  - **Action**: `FIX_REQUEST`
  - **Hint**: The request is malformed or invalid

## API Reference

### `check_integration(url, method="GET", headers=None, timeout=5.0, session=None)`

Performs a lightweight smoke test on an external API endpoint.

**Parameters**:
- `url` (str): API endpoint to probe
- `method` (str): HTTP method (default: `GET`)
- `headers` (dict, optional): HTTP headers (e.g., `{"Authorization": "Bearer ..."}`)
- `timeout` (float): Request timeout in seconds (default: 5.0)
- `session` (requests.Session, optional): Session for connection pooling

**Returns**: A dictionary containing the health check result.

## Design Philosophy

### Single Probe Only
This library performs exactly one HTTP request per invocation. It is not a testing framework and does not support workflows, retries, or multi-step operations.

### Safe by Default
The library defaults to `GET` requests and logs a warning when non-idempotent methods (`POST`, `PUT`, `DELETE`) are used. Smoke tests should never mutate state.

### Structured Output Instead of Exceptions
All errors are captured and returned as structured data. This makes the library predictable and suitable for automation without requiring extensive exception handling.

### Not a Postman Replacement
This library is not a general-purpose HTTP client or API testing tool. For comprehensive API testing, use dedicated frameworks like `pytest` with `requests` or tools like Postman.

## When to Use This Library

**Use this library when you need to**:
- Verify API reachability in CI/CD pipelines
- Monitor integration health in dashboards
- Fail fast during application startup
- Collect structured error data for automation

**Do not use this library when you need to**:
- Build complex API test suites
- Perform multi-step workflows
- Test request payloads extensively
- Mock or stub HTTP responses

## Advanced Usage

### Using a Session for Connection Pooling
```python
import requests
from integration_smoke import check_integration

session = requests.Session()

for endpoint in ["/health", "/status", "/metrics"]:
    result = check_integration(
        url=f"https://api.example.com{endpoint}",
        session=session
    )
    print(f"{endpoint}: {result['category']}")
```

### Custom Headers and Timeouts
```python
result = check_integration(
    url="https://api.example.com/v1/data",
    method="HEAD",
    headers={
        "Authorization": "Bearer YOUR_TOKEN",
        "X-Custom-Header": "value"
    },
    timeout=10.0
)
```

## License

MIT License. See `LICENSE` file for details.

## FAQ

### How do I check whether an API is healthy in Python?

Run `check_integration(url=...)` and read `result["ok"]`.

### Does it raise exceptions on network errors?

Probe errors are returned as structured data.

### Does it retry?

No. It sends exactly one request per call.

## Author

Built by **[Rugved Rajesh Chandekar](https://rugved.me/)** ([@Rugvedrc](https://github.com/Rugvedrc)), AI/ML and backend engineer in Bengaluru, India.

[Website](https://rugved.me/) · [LinkedIn](https://linkedin.com/in/rugvedchandekar) · [Google Scholar](https://scholar.google.co.in/citations?user=ujRXbHoAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0009-4584-0541)
