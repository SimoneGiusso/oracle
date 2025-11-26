# Single-table deadlock demo

This repository contains a minimal Oracle example that reproduces a deadlock on a single table (`MY_TABLE`) created in `init.sql`.

Start the environment
```bash
docker compose up -d
```

Reproduce the single-table deadlock (two consoles)

Open two SQL sessions connected to the same PDB (service: FREE) using your preferred SQL client (DBeaver, SQL*Plus, JDBC, etc.).

Follow this exact ordering across the two sessions (do NOT commit between steps unless noted):

Session A (step 1):
```sql
INSERT INTO MY_TABLE VALUES (1, 'S1');
-- keep transaction open
```

Session B (step 2):
```sql
INSERT INTO MY_TABLE VALUES (2, 'S1');
-- keep transaction open
```

Session A (step 3):
```sql
INSERT INTO MY_TABLE VALUES (2, 'S1');
-- this will now wait (blocked by Session B)
```

Session B (step 4):
```sql
INSERT INTO MY_TABLE VALUES (1, 'S1');
-- this creates a circular wait -> Oracle detects the deadlock and raises ORA-00060
```

Use these diagnostic queries to inspect what's happening:

Current session / process info (your session id):
```sql
SELECT 'My Session : ' || s.sid       AS my_session,
       s.serial#                      AS serial,
       p.pid                          AS pid,
       p.spid                         AS spid
FROM   v$session s
JOIN   v$process p
       ON s.paddr = p.addr
WHERE  s.sid = (SELECT DISTINCT sid FROM v$mystat);
```

Sessions currently blocked (show their blocker):
```sql
SELECT
  w.sid AS waiter_sid,
  w.serial# AS waiter_serial,
  w.username AS waiter_user,
  w.event AS waiter_event,
  b.sid AS blocker_sid,
  b.serial# AS blocker_serial,
  b.username AS blocker_user,
  b.program AS blocker_program
FROM v$session w
LEFT JOIN v$session b ON w.blocking_session = b.sid
WHERE w.blocking_session IS NOT NULL
ORDER BY w.seconds_in_wait DESC;
```

Locked object mapping (session -> object):
```sql
SELECT
  lo.session_id AS sid,
  s.username,
  o.owner,
  o.object_name,
  lo.locked_mode -- (lock modes https://docs.oracle.com/en/database/oracle/oracle-database/26/refrn/V-LOCKED_OBJECT.html)
FROM v$locked_object lo
JOIN dba_objects o ON lo.object_id = o.object_id
JOIN v$session s ON lo.session_id = s.sid
ORDER BY lo.session_id;
```

Where to find the deadlock trace
- Oracle writes a trace file (and logs ORA-00060) — search the alert log and trace directory inside the container:
```bash
docker exec -it oracle-deadlock bash -lc "grep -i ORA-00060 /opt/oracle/diag/rdbms/*/*/trace/alert*.log || true"
docker exec -it oracle-deadlock bash -lc "ls -ltr /opt/oracle/diag/rdbms/*/*/trace | tail -n 20"
```

## Explanation

The deadlock arises because two transactions each hold uncommitted locks on different index entries and then attempt to insert the key held by the other transaction in the same table. Oracle represents each uncommitted change as a transaction (TX) lock. When both transactions wait on the other, a cycle occurs and Oracle aborts one side with ORA-00060.