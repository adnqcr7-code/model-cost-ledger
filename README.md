# Model Cost Ledger

A provider-neutral usage ledger for comparing model-routing choices. It records model identity, input and output units, cache hits, latency, and a normalized cost estimate without coupling the application to one vendor.

## Use cases

The ledger supports cost-avoidance dashboards, routing experiments, budget reviews, and post-run analysis. Estimates are explicitly labeled as estimates, while raw usage measurements remain available for audit.

## Data model

Each entry contains a request identifier, model identifier, timestamp, token or unit counts, currency, rate-card version, and outcome. Aggregations should be reproducible from the append-only entries rather than from hand-edited totals.
