Do not run in looker or against read replica since you won't see relevant data.

Listing:
```sql
SELECT
  pid,
  now() - pg_stat_activity.query_start AS duration,
  query,
  state
FROM pg_stat_activity
WHERE (now() - pg_stat_activity.query_start) > interval '5 minutes'
order by duration desc;
```

Politely cancelling:
```sql
SELECT pg_cancel_backend(__pid__);
```

Killing, for instance if something is "idle in transaction" for hours
```sql
SELECT pg_terminate_backend(__pid__);
```

Seeing which queries are blocked by which queries
```sql
SELECT pid, pg_blocking_pids(pid) AS blocked_by, query AS blocked_query
FROM pg_stat_activity
WHERE pg_blocking_pids(pid)::text != '{}';
```


***


Replication slot problems https://aws.amazon.com/blogs/database/best-practices-for-amazon-rds-postgresql-replication/

a. Find inactive replications slots:
```sql
SELECT slot_name FROM pg_replication_slots WHERE active='f';
```


b. Drop inactive replication slots:
```sql
SELECT pg_drop_replication_slot('slot_name');
```
