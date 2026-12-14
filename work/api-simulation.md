# Stateful API mocking and testing platform

At Crest Data, I built a stateful API mocking platform that can mock any API's requests and responses from a sample payload, an OpenAPI 3.0 spec or a Postman collection. It is used across the organization in multiple Crest Data products, including Neuwave, and in client-facing projects.

## What it does

- **AI-powered mock generation through MCP:** give it a response payload or a Postman collection and it mocks the full API set, including natural-language endpoint creation and negative tests for HTTP 404 and 500 errors, malformed JSON and oversized payloads.
- **Proxy mode:** routes real API calls (for example, Google APIs proxied on a VM from their API specs) to the mock server, so teams can test against realistic responses before test environments exist.
- **Realistic behavior:** pagination, rate limiting, caching, shared API state, conditional and weighted responses, negative scenarios and log generation, with JSON and NDJSON output.

It cut the manual work of setting up and maintaining test fixtures.

[Back to profile](../README.md)
