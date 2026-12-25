# Dependency direction and failure propagation

Read `src → dst` as “src depends on dst.” Following outgoing edges answers
“What does this service need?” To find who depends on a failed service,
the engine follows **incoming** edges instead.

In [simple.yaml](examples/simple.yaml), `api → auth → db`. A database outage
can reach both callers. An API outage has no path back to the database
in the direction of failure propagation.

## Which dependencies carry a failure?

The [propagation rules](../constellation_engine/sim/propagate.py) apply at
each step. The failure type stays the same along the path.

| Failure | Follow an incoming edge when | Services affected starting at `db` |
| --- | --- | --- |
| `down` | Always, even for soft and optional dependencies | `db`, `auth`, `api` |
| `degraded` | The dependency is hard | `db` |
| `latency_up` | The call is synchronous | `db` |

The `auth → db` dependency is soft and asynchronous, so only `down` crosses
it. Try moving the starting point to `auth`. Its caller, `api`, has a
hard, synchronous dependency, so all three failures reach it.

```sh
constellation-engine blast-radius docs/examples/simple.yaml --service db --failure degraded
constellation-engine blast-radius docs/examples/simple.yaml --service auth --failure degraded
```

## What the result means

Each run starts with the failed service and counts each reached service
once, even if paths converge or form a cycle. A service's **criticality**
is that count for a given failure type. For `db` above, the score is 3 for
an outage and 1 for degradation.

Service and dependency records are frozen to prevent accidental field
reassignment. Propagation keeps its results separate from the graph, so
one scenario leaves no failure state behind for the next. The graph and
nested metadata can still be edited by the caller.

The same graph, starting service and failure type give the same affected
set. This makes scenarios easy to compare, but the score says nothing
about outage probability, duration or traffic volume. The engine uses the
declared dependencies. It does not observe live services or send alerts.
