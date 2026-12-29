Recall Q&A
Why is keyset pagination faster than offset on a big table? It jumps to the last seen position through an index instead of reading and discarding earlier rows.
Why whitelist sort columns? It prevents injection through ORDER BY and stops sorting on unindexed columns.
How does an idempotency key work? The server stores key, body hash, and response, and returns the stored response on a retry.
What happens with the same key and a different body? The server rejects it (409 or 422), since it's likely a client bug.
Optimistic vs pessimistic concurrency? Optimistic detects conflicts at write time using a version. Pessimistic locks the row up front. Optimistic suits rare conflicts.
What does response_model protect against? Leaking fields that exist on the database row but shouldn't be returned.
Why can't ILIKE '%x%' use a normal index? The leading wildcard means the database can't narrow by prefix. Use pg_trgm with GIN.
When does a GIN index on JSONB help? Only when the query uses an operator it supports, such as @>. Other expressions need their own index.
How do you fix N+1 for counts per parent? One grouped query with IN, or selectinload if a relationship exists.
Why is committing per row slow? Each commit forces a disk flush. Batch writes in one transaction when partial progress isn't required.
Why must a SQLAlchemy session never be shared across requests? It isn't thread-safe and holds transaction state.
In backtracking, why copy path before pushing it? Otherwise every result points to the same mutable array.
What is pruning? Abandoning a branch early when it can't produce a valid answer.
Scenario: a client times out on POST /orders and retries, creating two orders. What's missing? An idempotency key.
Scenario: a list endpoint is fast at page 1 and slow at page 5000. Cause and fix? Offset scanning. Switch to keyset pagination.