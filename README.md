# Hi, I'm Gustavo 👋

**L2 Production Support Engineer** based in Guadalajara, Mexico · bilingual (English / Spanish).

I support business-critical applications in production: incident triage, root-cause analysis, batch monitoring
and release/pipeline coordination with teams in the US and India.

To go deeper than day-to-day tickets, I build **hands-on labs that reproduce real production incidents**,
break them on purpose, and document how I diagnosed and fixed each one: the evidence, the root cause,
the fix and how to prevent it.

**Tools:** Linux · Bash · Java 21 · Python · SQL / PostgreSQL · Kafka · Spring Boot · AWS (Lambda, Step Functions, EventBridge, S3, SQS, SNS, DynamoDB, CloudWatch, IAM) · systemd · nginx · OpenSSL · Git · LangChain · Ollama · FastAPI

## How I approach an incident

- **Evidence before action:** logs, exit codes, thread dumps, query plans, record counts.
- **Restore service safely:** back up first, change inside a transaction, verify counts before committing.
- **Know what already happened:** check what a failed job wrote before any rerun, so nothing is duplicated.
- **Fix the cause, not only the symptom:** every lab ends with a root cause and a prevention step.

## Production support labs

Each lab has a `RUNBOOK.md` with the commands, the real evidence and the fix for every incident.

| Lab | What it practices | Stack | Level |
|---|---|---|---|
| [linux-java-log-analyzer](https://github.com/gustavo-guevara/linux-java-log-analyzer) | Log analysis with grep, awk and sort, plus a small Java log analyzer | Linux · Bash · Java | Easy |
| [linux-sysreport](https://github.com/gustavo-guevara/linux-sysreport) | Bash system health report: CPU, memory, disk, services | Linux · Bash | Easy |
| [disk-full-l2-lab](https://github.com/gustavo-guevara/disk-full-l2-lab) | Deleted-but-open files (`df` vs `du`, `lsof`) and inode exhaustion | Linux · Bash | Easy |
| [linux-troubleshooting-l2-lab](https://github.com/gustavo-guevara/linux-troubleshooting-l2-lab) | Two servers: SSH, permissions, name resolution, failed services | Linux · SSH · systemd | Moderate |
| [member-api-l2-lab](https://github.com/gustavo-guevara/member-api-l2-lab) | Java REST API on systemd with PostgreSQL: outages, config and DB issues | Java · PostgreSQL · HikariCP · systemd · AWS S3 | Moderate |
| [java-batch-l2-lab](https://github.com/gustavo-guevara/java-batch-l2-lab) | Nightly Java batch job (Maven): failures, bad input, reruns | Java · Maven · PostgreSQL · Bash · AWS S3 | Moderate |
| [cloudwatch-monitoring-l2-lab](https://github.com/gustavo-guevara/cloudwatch-monitoring-l2-lab) | Metrics, alarms and a monitoring agent on an AWS emulator | AWS CloudWatch · SNS · SQS · Bash · Python · systemd | Moderate |
| [sql-support-l2-lab](https://github.com/gustavo-guevara/sql-support-l2-lab) | Reports that don't reconcile, safe bulk data fixes, EXPLAIN ANALYZE, duplicates, deadlocks, audit trail | SQL · PostgreSQL | Moderate |
| [batch-jobs-l2-lab](https://github.com/gustavo-guevara/batch-jobs-l2-lab) | Job chain on systemd timers: late input files, idempotent reruns, silent success, stale locks | Bash · systemd timers | Moderate |
| [tls-certificates-l2-lab](https://github.com/gustavo-guevara/tls-certificates-l2-lab) | Expired certificates, SAN mismatch, incomplete chains, Java truststores | OpenSSL · nginx · Java (keytool) | Moderate |
| [aws-emulator-l2-lab](https://github.com/gustavo-guevara/aws-emulator-l2-lab) | Event pipeline S3 → SQS → DLQ → DynamoDB: stuck, failed and lost messages | Python · AWS S3 · SQS · DynamoDB | Advanced |
| [sqs-consumer-l2-lab](https://github.com/gustavo-guevara/sqs-consumer-l2-lab) | Java SQS consumer: visibility timeout, poison messages, duplicates and message loss | Java · AWS SQS · systemd | Advanced |
| [jvm-troubleshooting-l2-lab](https://github.com/gustavo-guevara/jvm-troubleshooting-l2-lab) | Inside the JVM: high CPU, Java deadlocks, memory leaks / OOM, thread pool exhaustion | Java · jstack · jstat · jcmd · systemd | Advanced |
| [kafka-lag-l2-lab](https://github.com/gustavo-guevara/kafka-lag-l2-lab) | Kafka payments stream: consumer lag, poison messages, rebalance loops, silent data loss from retention | Kafka · Java · systemd | Advanced |
| [db-pool-l2-lab](https://github.com/gustavo-guevara/db-pool-l2-lab) | Java HikariCP pool exhaustion vs PostgreSQL: connection leaks, slow queries, row locks, max_connections | Java · HikariCP · PostgreSQL | Advanced |
| [slow-queries-l2-lab](https://github.com/gustavo-guevara/slow-queries-l2-lab) | PostgreSQL query optimization + Java: missing index, N+1 queries, unusable indexes, OutOfMemoryError | Java · PostgreSQL | Advanced |
| [network-l2-lab](https://github.com/gustavo-guevara/network-l2-lab) | "The app can't connect": stale DNS, firewall vs wrong port, latency and packet loss, CLOSE_WAIT socket leak | Linux networking · iptables · Python | Moderate |
| [serverless-batch-l2-lab](https://github.com/gustavo-guevara/serverless-batch-l2-lab) | Serverless nightly batch on Lambda, Step Functions and EventBridge: did-not-run, month-end timeout, bad file, IAM AccessDenied | AWS Lambda · Step Functions · EventBridge · IAM · DynamoDB · Python | Advanced |
| [secrets-l2-lab](https://github.com/gustavo-guevara/secrets-l2-lab) | AWS Secrets Manager: password rotation with a cached secret, scheduled deletion and restore, AccessDenied from the ARN suffix | AWS Secrets Manager · IAM · PostgreSQL · Bash | Easy |
| [java-deploy-l2-lab](https://github.com/gustavo-guevara/java-deploy-l2-lab) | Java service under systemd with releases and rollback: wrong Java version, missing jar, port held by a manual copy, config permissions | Java 17/21 · Linux · systemd · Bash | Moderate |

All labs run on an Ubuntu VM (Multipass) on an Apple Silicon Mac. All data is synthetic.

## Projects

| Project | What it does | Stack |
|---|---|---|
| [healthcare-claims-langchain](https://github.com/gustavo-guevara/healthcare-claims-langchain) | Medical claim authorization workflow: two LLM agents with tool calling, deterministic rules in between, machine-readable decisions | Python · LangChain · Groq (Llama 3.3 70B) |
| [PDF-Chat](https://github.com/gustavo-guevara/PDF-Chat) | Chat with your PDFs, fully local: retrieval-augmented generation, no data leaves the machine | Python · FastAPI · LangChain · Chroma · Ollama |
| [llm-parameters-demo](https://github.com/gustavo-guevara/llm-parameters-demo) | The same prompt under different sampling settings: temperature, top_k, top_p, max tokens, penalties | Python · Ollama |
| [kafka-demo-springboot](https://github.com/gustavo-guevara/kafka-demo-springboot) | REST producer and `@KafkaListener` consumers, with two consumer groups reading the same topic | Java 17 · Spring Boot 3 · Kafka · Docker Compose |
| [solar-heritage-kiosk](https://github.com/gustavo-guevara/solar-heritage-kiosk) | Patented solar-powered kiosk showing 3D historical reconstructions of the spot where it stands (MX 321931 B) | Embedded Debian Linux · Solar power · Hardware |

## Contact

[LinkedIn](https://www.linkedin.com/in/gustavo-guevara-ayala-1b6120264)
