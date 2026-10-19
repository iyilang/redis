# Changelog

## 0.1.0

- **First release: a Redis client written in iyi, after jgaskins/redis.**
  RESP2 (RESP3 replies read as RESP2 shapes) over TCP, TLS (`rediss://`)
  or a Unix socket; URLs with `AUTH`, `SELECT`, `CLIENT SETNAME`, timeouts
  and pool settings; typed commands for keys, strings, lists, hashes, sets,
  sorted sets, HyperLogLog, Pub/Sub, scripting and streams; pipelines;
  `MULTI`/`EXEC` transactions with `WATCH`; subscriptions; and `Client`, a
  pool shared by tasks that sends a command again when an idle connection
  turns out closed. Held by `iyi test redis` against a server.
