Recall Q&A
Why can a closed load model understate latency? Slow responses reduce the number of new requests, which hides queueing. An open model keeps the arrival rate fixed.
What goes into your before and after table, and where do the numbers come from? p50, p95, p99, throughput, errors, DB queries per request, and memory, from saved k6 output files and pg_stat_statements.
Why scale the seed data before testing an index? On small tables the planner prefers a sequential scan, so no benefit appears.
What does "Rows Removed by Filter" tell you? The database read many rows and discarded most of them, so an index or better predicate may help.
How do you prove an N+1 fix? Count statements per request. The number stops growing with the result size.
What are characterization tests, and why use them for performance work? They record current behavior so an optimization can't silently change results.
Why prefer a real Postgres to mocked sessions in integration tests? Mocks can't catch constraint, transaction, or SQL errors.
How does the rollback-per-test pattern work? Each test runs inside a transaction (with savepoints) that is rolled back at the end.
Why copy requirements.txt before the rest of the code in a Dockerfile? The dependency layer stays cached when only code changes.
Why --host 0.0.0.0 inside a container? Otherwise the server only listens on the container's own loopback and is unreachable from outside.
Why run migrations as a separate step? Several app instances starting together would race to migrate, and a failed migration shouldn't crash the app.
Why must CI never need a real Gemini key? Secrets don't belong in test runs, and tests would become slow, flaky, and costly. Mock the calls.
In the median problem, why binary-search the shorter array? It keeps j inside [0, n] and gives O(log min(m, n)).
What do the infinity sentinels do? They make the comparisons work when a cut takes nobody from one side of an array.
Scenario: after your change, /scholarships is 3x faster but returns results in a different order. What do you do? Check whether order is part of the contract. If it is, restore it (add a stable sort with an id tiebreaker). If not, document the change and update the tests.