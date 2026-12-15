# Hi, I'm Gustavo 👋

**L2 Production Support Engineer** based in Guadalajara, Mexico · bilingual (English / Spanish).

I support business-critical applications in production: incident triage, root-cause analysis, batch monitoring
and release/pipeline coordination with teams in the US and India.

To go deeper than day-to-day tickets, I build **hands-on labs that reproduce real production incidents**,
break them on purpose, and document how I diagnosed and fixed each one: the evidence, the root cause,
the fix and how to prevent it.

**Tools:** Linux · Bash · Java 21 · SQL / PostgreSQL · AWS (S3, SQS, DynamoDB, CloudWatch) · systemd · nginx · OpenSSL · Git · Kafka

## How I approach an incident

- **Evidence before action:** logs, exit codes, thread dumps, query plans, record counts.
- **Restore service safely:** back up first, change inside a transaction, verify counts before committing.
- **Know what already happened:** check what a failed job wrote before any rerun, so nothing is duplicated.
- **Fix the cause, not only the symptom:** every lab ends with a root cause and a prevention step.

## Production support labs

Each lab has a `RUNBOOK.md` with the commands, the real evidence and the fix for every incident.

| Lab | What it practices | Level |
|---|---|---|
| [linux-java-log-analyzer](https://github.com/gustavo-guevara/linux-java-log-analyzer) | Log analysis with grep, awk and sort, plus a small Java log analyzer | Easy |
| [linux-sysreport](https://github.com/gustavo-guevara/linux-sysreport) | Bash system health report: CPU, memory, disk, services | Easy |
| [disk-full-l2-lab](https://github.com/gustavo-guevara/disk-full-l2-lab) | Deleted-but-open files (`df` vs `du`, `lsof`) and inode exhaustion | Easy |
| [linux-troubleshooting-l2-lab](https://github.com/gustavo-guevara/linux-troubleshooting-l2-lab) | Two servers: SSH, permissions, name resolution, failed services | Moderate |
| [member-api-l2-lab](https://github.com/gustavo-guevara/member-api-l2-lab) | Java REST API on systemd with PostgreSQL: outages, config and DB issues | Moderate |
| [java-batch-l2-lab](https://github.com/gustavo-guevara/java-batch-l2-lab) | Nightly Java batch job (Maven): failures, bad input, reruns | Moderate |
| [cloudwatch-monitoring-l2-lab](https://github.com/gustavo-guevara/cloudwatch-monitoring-l2-lab) | Metrics, alarms and a monitoring agent on an AWS emulator | Moderate |
| [sql-support-l2-lab](https://github.com/gustavo-guevara/sql-support-l2-lab) | Reports that don't reconcile, safe bulk data fixes, EXPLAIN ANALYZE, duplicates, deadlocks, audit trail | Moderate |
| [batch-jobs-l2-lab](https://github.com/gustavo-guevara/batch-jobs-l2-lab) | Job chain on systemd timers: late input files, idempotent reruns, silent success, stale locks | Moderate |
| [tls-certificates-l2-lab](https://github.com/gustavo-guevara/tls-certificates-l2-lab) | Expired certificates, SAN mismatch, incomplete chains, Java truststores | Moderate |
| [aws-emulator-l2-lab](https://github.com/gustavo-guevara/aws-emulator-l2-lab) | Event pipeline S3 → SQS → DLQ → DynamoDB: stuck, failed and lost messages | Advanced |
| [sqs-consumer-l2-lab](https://github.com/gustavo-guevara/sqs-consumer-l2-lab) | Java SQS consumer: visibility timeout, poison messages, duplicates and message loss | Advanced |
| [jvm-troubleshooting-l2-lab](https://github.com/gustavo-guevara/jvm-troubleshooting-l2-lab) | Inside the JVM: high CPU, Java deadlocks, memory leaks / OOM, thread pool exhaustion | Advanced |
| [kafka-lag-l2-lab](https://github.com/gustavo-guevara/kafka-lag-l2-lab) | Kafka payments stream: consumer lag, poison messages, rebalance loops, silent data loss from retention | Advanced |
| [db-pool-l2-lab](https://github.com/gustavo-guevara/db-pool-l2-lab) | Java HikariCP pool exhaustion vs PostgreSQL: connection leaks, slow queries, row locks, max_connections | Advanced |
| [slow-queries-l2-lab](https://github.com/gustavo-guevara/slow-queries-l2-lab) | PostgreSQL query optimization + Java: missing index, N+1 queries, unusable indexes, OutOfMemoryError | Advanced |
| [network-l2-lab](https://github.com/gustavo-guevara/network-l2-lab) | "The app can't connect": stale DNS, firewall vs wrong port, latency and packet loss, CLOSE_WAIT socket leak | Moderate |
| [serverless-batch-l2-lab](https://github.com/gustavo-guevara/serverless-batch-l2-lab) | Serverless nightly batch on Lambda, Step Functions and EventBridge: did-not-run, month-end timeout, bad file, IAM AccessDenied | Advanced |

All labs run on an Ubuntu VM (Multipass) on an Apple Silicon Mac. All data is synthetic.

## Contact

[LinkedIn](https://www.linkedin.com/in/gustavo-guevara-ayala-1b6120264)
