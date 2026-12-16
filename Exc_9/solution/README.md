# Exercise 9 — The dashboard, on demand

Daniel Sander Gassner

## Design

Two real-time tables read the same four Kafka partitions. `logs` keeps each original event for ad hoc queries. In `logs_rollup`, Pinot rounds the event timestamp down to the start of a ten-second interval. The ingestion transform copies the user ID into `crash_user` only if the content contains “crash” (case insensitive) and the severity is High or Critical. All other events get the empty string. This assumes actual user IDs are nonempty.

Pinot increments a LONG metric called `records` for each combination of interval, status and crash user within a segment. A rollup row can stand for many events. Counting those rows with `COUNT(*)` would lose this information.

### Crash report

The expensive part of the original query is finding rare matches in the message text. The transform evaluates the expression once per incoming event. The panel excludes the empty key and sums the partial counts by interval and user across statuses, partitions and segments. The threshold applies **after** this sum. For example, two crashes in one partition and one in another qualify together.

### Error rate

Every event contributes to this panel. Most events share the empty user key, so even thousands of ordinary events with the same status in one interval can become a single counter per segment. The query groups by interval and status and sums the counters, including the empty key. This gives the requested number of events per status.

### Costs and alternative

An inverted index on severity and a text index on content could speed up finding crashes. I rejected this as a solution for both panels because the status query has no filter. It would still count all two million events on every refresh, exceeding the one-million-record budget.

The rollup costs a second Kafka reader, ingestion CPU and extra storage. Its advantage shrinks if most events have distinct grouping keys. The raw table preserves the content, IP address, original timestamp, severity and user ID for new questions. For crashes of any severity, I could query `logs` immediately. To serve that panel frequently, I would build a new rollup from the retained topic with a different crash condition. The current empty key has already lost the user IDs for non-severe crashes.

## Offsets and late data

Pinot records each partition's offset range in the segment metadata. The committed end offset tells Pinot where the next segment starts. This corresponds to Exercise 7 architecture B, “the lake is the truth”. Progress is stored with the persisted data.

A late record is grouped by its event time even if it arrives in a newer segment. The next query sums contributions from both the old and new segments once the record is visible. There is no watermark closing the interval. Unlike the precomputed alerts in Exercise 8, earlier results can change, and every refresh repeats the final aggregation over retained history.

The first sealed segment of partition 0 contains 100,000 documents. Its start offset is 0 and its exclusive end offset is 100,000.

![Sealed segment showing both Kafka offsets](ui-segment.png)

## Measurements

The example failed speed and scale. Both panels reached the checker's 5,000 ms timeout at p95. The other three requirements passed. Each run adds 120,000 live records, so the optimized run started with more data.

| Panel | Original records touched | Rollup records touched | Rollup p95 | Correct rows |
|---|---:|---:|---:|---:|
| Crash report | 2,039,997 | 20,221 | 14 ms | 140/140 |
| Error rate | 2,000,000 | 10,213 | 7 ms | 15/15 |

The optimized run passed all five checks. Its freshness delay was 0.1 s at p95. The raw table held 2,240,000 events at the end, with 444 MB in sealed segments. The rollup held 14,030 rows, all still in consuming segments. Its sealed disk size cannot yet be compared.

### Inside Pinot

I chose the error-rate panel because it had the larger drop in p95. For a comparison over identical data, I ran both queries again after the live feed stopped. The raw query read 2,240,000 rows and the rollup read 14,030, a **99.37% reduction**. Neither scanned filter values. Post-filter entries fell from 4,480,000 to 42,090. Both returned 73 groups. The single-query times in the notebook were 304 ms and 2 ms. These are separate from the loaded p95 measurements above.

![Query Console showing the rollup query and work counters](ui-stats.png)

Reading the plan from the bottom, `FILTER_MATCH_ENTIRE_SEGMENT` takes all rows in the rollup segment. `PROJECT` supplies the three columns, `GROUP_BY` sums records by interval and status, and `COMBINE_GROUP_BY` merges partial groups before broker reduction. The query still scans the whole table. The saving comes from counting events during ingestion so the table it scans is small.

![Query plan for the status counts](ui-plan.png)

## Output of check_all for the optimized design

```text
tables logs, logs_rollup created; Pinot reads the topic `logs` (2,120,000 records) into them
  ...   0 s  records read: logs: 26,274, logs_rollup: starting
  ...  16 s  records read: logs: 557,052, logs_rollup: 1,202,487
  ...  32 s  records read: logs: 1,309,887, logs_rollup: 2,120,000
  ... all of the topic read after 44 s
   48 s  writing 2,000 live records/s into `logs` for 60 s; from 5 s on, 50 screens refresh the dashboard every 5 s (10 refreshes/s, both panels)
   98 s  450 dashboard refreshes done; waiting for the last answers
  108 s  120,000 live records written (6,019 late); waiting until Pinot has read them

THE CHECK: Pinot read the topic (2,120,000 records before the check) into logs, logs_rollup in 44 s;
           then 120,000 live records in 60 s, 6,019 of them late (by up to 30 s),
           while 50 screens refreshed the dashboard every 5 s (10 refreshes/s, both panels).
THE TRUTH: counted over every live record written, late ones included, in 5 complete 10-second intervals:
           140 problems (crash report) and 15 rows (error rate).

FAST: each panel answers in at most 100 ms (p95), at 10 refreshes/s
  crash report: time per answer, 50 screens refreshing      p50 10 ms · p95 14 ms             MET
    time per answer alone (one query, nothing else running) 20 ms
  error rate: time per answer, 50 screens refreshing        p50 5 ms · p95 7 ms               MET
    time per answer alone (one query, nothing else running) 7 ms

SCALES: each panel touches at most 1,000,000 records per query (scanned to find the rows + read),
        so that it stays fast when the log grows
  crash report: records touched per query                   20,221                            MET
    values scanned to find the rows (filter)                10,213
    records read (the rows found)                           10,008
    values read to count them (aggregate)                   30,024
  error rate: records touched per query                     10,213                            MET
    values scanned to find the rows (filter)                0
    records read (the rows found)                           10,213
    values read to count them (aggregate)                   30,639

FRESH: a record counts on the dashboard at most 5 s after it was written (p95)
  delay until a live record counts (error rate)             p50 0.0 s · p95 0.1 s             MET

CORRECT: at least 99 % of the rows of each panel right, late records included
  crash report: rows right                                  140 of 140 (100.0 %)              MET
  error rate: rows right                                    15 of 15 (100.0 %)                MET

NEW QUESTIONS: answered from the table `logs` within 5 s, without changing any table
  what happened to one user? (their last 20 failures)       10 ms                             MET
  which IP addresses caused the most vulnerability alerts?  655 ms                            MET

COST: what the tables store
  logs: rows                                                2,240,000
  logs: size of its sealed segments                         444 MB
  logs_rollup: rows                                         14,030
  logs_rollup: size of its sealed segments                  none sealed yet

RESULT: fast · scales · fresh · correct · new questions answered
```
