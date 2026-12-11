Observation date: December 11, 2026
Dashboard time range: 8:20 AM - 8:50 AM Pacific Time
Experiment time: approximately 8:48 AM Pacific Time

| Number | Value | Unit |
|---|---|---|
| Request rate | ~0.12 | per second |
| Error rate (4XX + 5XX) | ~0.017 | per second |
| Latency P50 | ~10 | ms |
| Latency P99 | ~39 | ms |

Failures I caused on purpose: 3 out of 20 calls.

- Call 4: Incorrect authentication token (HTTP 401).
- Call 11: Required field omitted (HTTP 400).
- Call 17: Deliberately short timeout (no HTTP status).

All three deliberately broken calls returned `no score now`.

Share of my unbroken calls that failed: 0% (0 out of 17).

Verdict: Yes

Why: All 17 normal requests succeeded, giving an unexpected
failure rate of 0%, below the allowed limit of 15%.
The observed P99 latency was well below 30,000 ms.
The three deliberately broken calls do not count against
the endpoint because they were intentionally introduced
to verify failure handling.
