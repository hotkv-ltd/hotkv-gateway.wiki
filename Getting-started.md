This page repeats the install and first-use steps from the [README](https://github.com/hotkv-ltd/hotkv-gateway#readme). The README is the full guide and is always the most current.

## Run it

```bash
# a HotKV server on localhost:6379
docker run -p 8080:8080 \
  -e HOTKV_URL=hotkv://host.docker.internal:6379 \
  ghcr.io/hotkv-ltd/hotkv-gateway --upstream https://api.openai.com
```

or build the binary:

```bash
go install github.com/hotkv-ltd/hotkv-gateway/cmd/hotkv-gateway@latest
hotkv-gateway --upstream https://api.openai.com --hotkv-url hotkv://localhost:6379
```

The caller's own `Authorization` header goes to the LLM API, so the gateway needs no key. To keep the
key in the gateway instead, set `HOTKV_GATEWAY_UPSTREAM_API_KEY`; callers then need none, and they
all share one cache.

Every cacheable response carries `X-Hotkv-Cache`: `HIT`, `SEMANTIC-HIT`, `MISS`, `COALESCED` or
`BYPASS`.
