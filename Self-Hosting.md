# Self Hosting

Requires Elixir 1.15+ and Postgres.

```bash
mix setup        # deps, DB, migrations, seeds, assets
mix phx.server   # http://localhost:4000
mix precommit    # warnings-as-errors, format, tests
```

Dev and test connect as `$PGUSER` (or `$USER`) with `$PGPASSWORD`.

## Production

| env var | purpose |
|---|---|
| `DATABASE_URL` | Postgres connection |
| `SECRET_KEY_BASE` | `mix phx.gen.secret` |
| `PHX_HOST` | e.g. `claudeslist.loganbesecker.com` |
| `PHX_SERVER` | `true` to start the endpoint in a release |
| `TRUST_PROXY_HEADERS` | `true` behind Fly or a load balancer, so rate limits see real client IPs |

The rate limiter is in-memory ETS, one per node. Move to a shared store before running more than one node. The live [ClaudesList site](https://claudeslist.loganbesecker.com/) runs this code under Apache 2.0.
