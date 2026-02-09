# Vector Log Translation Service for Aptible

A containerized Vector deployment that ingests logs from Aptible's HTTPS log drains, parses nested JSON from Docker json-file log envelopes, and forwards structured events to Datadog.

## Overview

This solution addresses a common issue where application logs using structured JSON logging arrive wrapped in Docker's json-file log format. The inner JSON objects are encoded as strings in the `log` field, preventing Datadog from automatically parsing them into searchable facets. Vector intelligently detects and parses these nested JSON objects, promoting them to top-level attributes for better observability in Datadog.

### Features

- **HTTPS Log Ingestion**: Receives logs from Aptible's HTTPS log drains
- **Nested JSON Parsing**: Automatically detects and parses JSON strings nested in Docker log envelopes
- **Datadog Integration**: Forwards processed logs to Datadog with structured metadata as real fields
- **Environment-based Configuration**: All sensitive values configured via environment variables

## Architecture

```
Aptible HTTPS Log Drain → Vector HTTP Server → JSON Parse Transform → Datadog Logs
```

## Quick Start

### Prerequisites

- Docker
- Aptible CLI installed and configured
- Aptible account with HTTPS log drain configured
- Datadog account with API key

### Deployment Steps

1. **Clone or download this repository**

2. **Create an Aptible app**:
   ```bash
   aptible apps:create your-app-name
   ```
   Note the Git Remote URL provided (referred to as `$GIT_URL` below). You can also find this URL in the app header in the [Aptible Dashboard](https://www.aptible.com/docs/how-to-guides/app-guides/deploy-from-git) under "Git Remote".

3. **Set required environment variables**:
   ```bash
   aptible config:set DD_API_KEY=your-datadog-api-key --app your-app-name
   ```

4. **Add Git remote and deploy**:
   ```bash
   git add Dockerfile
   git commit -m "Add Dockerfile"
   git remote add aptible "$GIT_URL"
   git push aptible master
   ```

5. **Create internal HTTPS endpoint**:
   ```bash
   aptible endpoints:https:create \
     --app your-app-name \
     --internal \
     --default-domain \
     cmd
   ```
   Note: For apps using an implicit service, the service name is `cmd`. See the [Aptible documentation](https://www.aptible.com/docs/reference/aptible-cli/cli-commands/cli-endpoints-https-create) for more details. Use the resulting endpoint URL in the following step.

6. **Configure HTTPS log drain**:
   ```bash
   aptible log_drain:create:https \
     --app your-app-name \
     --url https://your-vector-app.on-aptible.com
   ```

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DD_API_KEY` | Yes | - | Datadog API key for log ingestion |
| `DD_SITE` | No | `datadoghq.com` | Datadog site (e.g., `us3.datadoghq.com`, `eu.datadoghq.com`) |
| `VECTOR_PORT` | No | `8080` | HTTP port for Vector to listen on |

### Example Configuration

```bash
aptible config:set \
  DD_API_KEY=your-api-key \
  DD_SITE=us3.datadoghq.com \
  VECTOR_PORT=8080 \
  --app your-app-name
```

## How It Works

### Log Processing Pipeline

1. **Ingestion**: Vector receives Docker json-file format logs via HTTP POST from Aptible
   - Format: `{"log":"<string>\n","stream":"stdout|stderr","time":"<rfc3339>"}`
2. **Detection**: Checks if the `log` field contains a JSON string (starts with `{` after trimming)
3. **Parsing**: If detected, parses the JSON string and merges fields to the event top-level
4. **Normalization**: 
   - Sets `.message` to parsed `message` field if present, else uses original log content
   - Promotes parsed `timestamp` to event timestamp if present
   - Promotes `dd.service`, `dd.env`, `dd.version` to top-level `service`, `env`, `version` fields
   - Maps `hostname` to `host` for Datadog compatibility
   - Removes original `.log` field to avoid duplication
   - Preserves `.stream` and `.time` from Docker envelope
5. **Fallback**: If not JSON or parse fails, treats as plain text log
6. **Forwarding**: Sends processed logs to Datadog with structured fields as real attributes (not escaped strings)

### Log Format Examples

**Input (plain text)**:
```json
{"log":"Puma starting in single mode...\n","stream":"stdout","time":"2026-02-06T08:10:27Z"}
```

**Output (plain text)**:
```json
{
  "message": "Puma starting in single mode...",
  "stream": "stdout",
  "time": "2026-02-06T08:10:27Z"
}
```

**Input (nested JSON)**:
```json
{"log":"{\"timestamp\":\"2026-02-06T08:10:27.557-06:00\",\"level\":\"INFO\",\"message\":\"Authenticated user\",\"dd\":{\"trace_id\":\"abc123\",\"service\":\"rails-core\",\"env\":\"production\"}}\n","stream":"stdout","time":"2026-02-06T08:10:27Z"}
```

**Output (parsed JSON)**:
```json
{
  "timestamp": "2026-02-06T08:10:27.557-06:00",
  "level": "INFO",
  "message": "Authenticated user",
  "service": "rails-core",
  "env": "production",
  "dd": {
    "trace_id": "abc123",
    "service": "rails-core",
    "env": "production"
  },
  "stream": "stdout",
  "time": "2026-02-06T08:10:27Z"
}
```

In Datadog, fields like `level`, `service`, `env`, `dd.trace_id`, and `timestamp` are now searchable facets, not escaped JSON strings.

## Testing

### Local Testing

**Simplest method (using .env file):**

1. **Create a `.env` file** (copy from example):
   ```bash
   cp .env.example .env
   # Edit .env and add your actual DD_API_KEY
   ```

2. **Run the helper script**:
   ```bash
   ./run-local.sh
   ```

   This will:
   - Build the Docker image
   - Start the container with environment variables from `.env`
   - Wait for Vector to start
   - Show you how to test and view logs

3. **Test with the test script**:
   ```bash
   ./test_logs.sh http://localhost:8080
   ```

4. **View logs**:
   ```bash
   docker logs -f vector-test
   ```

**Alternative method (manual Docker commands):**

1. **Build and run locally**:
   ```bash
   docker build -t vector-test:local .
   docker run -d --name vector-test \
     -p 8080:8080 \
     -e DD_API_KEY=test-key-12345 \
     vector-test:local
   ```

2. **Test with sample logs**:
   ```bash
   # Plain text log
   curl -X POST http://localhost:8080 \
     -H "Content-Type: application/json" \
     -d '{"log":"Puma starting...\n","stream":"stdout","time":"2026-02-06T08:10:27Z"}'
   
   # JSON-in-string log
   curl -X POST http://localhost:8080 \
     -H "Content-Type: application/json" \
     -d '{"log":"{\"timestamp\":\"2026-02-06T08:10:27.557-06:00\",\"level\":\"INFO\",\"message\":\"Authenticated user\",\"dd\":{\"trace_id\":\"abc123\"}}\n","stream":"stdout","time":"2026-02-06T08:10:27Z"}'
   ```

3. **View logs**:
   ```bash
   docker logs vector-test
   ```

## Troubleshooting

### Health Check Failures

If you see `MethodNotAllowed` errors, ensure the Vector configuration doesn't restrict HTTP methods. The current configuration accepts both GET (health checks) and POST (logs).

### Logs Not Appearing in Datadog

1. **Verify API key**: Check that `DD_API_KEY` is set correctly
2. **Check Datadog site**: Ensure `DD_SITE` matches your Datadog region
3. **Review Vector logs**: Check container logs for Datadog connection errors
4. **Verify log drain**: Confirm Aptible log drain is configured and sending logs

### JSON Not Being Parsed

- Ensure the `log` field value starts with `{` after trimming (simple detection)
- Prefixed JSON (e.g., `"CORE - {...}"`) is not parsed in v1 - only pure JSON strings
- Check Vector logs for parse errors
- Verify the JSON string is valid JSON (no trailing commas, proper escaping, etc.)

### Fields Not Appearing in Datadog

- Check that parsed fields are at top-level (not nested under a namespace)
- Verify Datadog is receiving the events (check ingestion status in Datadog UI)
- Ensure `service`, `env`, `host` fields are present for proper Datadog indexing

## Performance Considerations

- **Single Container**: This solution is designed for single-container deployment. Vector's remap transform is stateless and efficient.
- **Throughput**: A single Vector instance can handle 10,000+ events/second easily
- **Memory**: Monitor container memory usage if processing very high volumes
- **Batch Settings**: Adjust `batch.max_events` and `batch.timeout_secs` in `vector.yaml` if needed

## File Structure

```
.
├── Dockerfile              # Container definition
├── vector.yaml            # Vector configuration
├── .dockerignore          # Docker build exclusions
├── README.md             # This file
└── LICENSE.md            # License file
```

## Support

For issues related to:
- **Vector configuration**: See [Vector Documentation](https://vector.dev/docs/)
- **Aptible deployment**: See [Aptible Documentation](https://www.aptible.com/docs)
- **Datadog integration**: See [Datadog Logs Documentation](https://docs.datadoghq.com/logs/)

## License

See [LICENSE.md](LICENSE.md) for license information.
