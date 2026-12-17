# Final project: Listing check v2.2 (integrated)

Connect your listing check app to a partner API and make it deployable: a partner client that survives failures, signed webhooks, an OpenAPI file, a Dockerfile and host config, a ready check and 22 green tests. 8 of 8 integration-ready checks = Level 7 Integrator.

## Rubric
- app/partner.js: timeout, retries, 429, idempotency, cache
- POST /hooks/partner: signed, each event once
- openapi.json
- Dockerfile + render.yaml + /ready
- 22 of 22 tests + CHANGELOG v2.2
- Integration-ready 8 of 8
