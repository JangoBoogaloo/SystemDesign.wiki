## Time-based
System `uptime`, the percentage of time the system has been working and available.

99% => 3.65 days per year

## Count-based
Success ratio of requests

99% => 1 request out of 100 fails

## Solution

### Redundancy 

* eliminate single points of failure. Regions, zones, fallback, data replication

### Switch without Losing data

* Load balancing, reverse proxy, API gateway

### Protect atypical client behavior

* Load shedding
* rate limiting
* shuffle sharding
* cell-based architecture

### Protect system from failures and performance degradation of its dependencies
* timeouts
* circuit breakers
* bulkhead
* retries
* idempotency

### Detect failures
* monitoring

## Service Level Objective - `SLO`
e.g. "a monthly uptime percentage of 99.99%"

### Service Level Agreement - `SLA`