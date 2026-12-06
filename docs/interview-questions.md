# DevOps / SRE Interview Questions (by tool)

For each tool: **concept questions** first, then **real-world scenarios** with short answer hints.
Tools marked "done" or "partly done" have been worked on in this project.

---

## 1. Git and GitHub (done)

**Concept questions**
1. Difference between `merge`, `rebase` and `squash merge`? When do you use each?
2. What is GitHub Flow vs GitFlow vs trunk-based development?
3. What do `git fetch`, `pull`, `reset`, `revert` and `cherry-pick` do?
4. What are branch protection rules or rulesets? Which ones do you enable?
5. What is CODEOWNERS and how does it work?
6. What are Conventional Commits and why use them?
7. What is a fork vs a clone vs a branch?
8. What do Dependabot, secret scanning and push protection do?

**Scenarios**
1. *A developer pushed a database password to `main`. What do you do?*
   Rotate the password immediately (deleting the commit is not enough), remove it from history if required (`git filter-repo`), check access logs, then enable push protection and move to a secrets manager.
2. *A bad release is live and customers are affected. How do you roll back via Git?*
   `git revert` the merge commit through a PR, or redeploy the previous tag. Do not rewrite history on `main`.
3. *Two developers changed the same lines and the PR has conflicts.*
   Rebase or merge `main` into the branch, resolve locally, re-run CI, and push. Prevent it with small PRs.
4. *You need to hotfix production while `main` has unreleased work.*
   Branch from the release tag, fix, PR, tag a patch version, then merge the fix back to `main`.
5. *How do you stop someone bypassing review on a critical path like `/terraform`?*
   CODEOWNERS plus required code owner review plus a ruleset with no bypass.

---

## 2. GitHub Actions and CI/CD (done)

**Concept questions**
1. Explain workflow, job, step, runner, event and action.
2. Difference between CI, continuous delivery and continuous deployment?
3. How do you share data between jobs? (`needs`, artifacts, job outputs)
4. How do caching and matrix builds work?
5. Where do you store secrets? Difference between repository, environment and organisation secrets?
6. What are GitHub Environments, and how do approval gates work?
7. What is OIDC for cloud authentication, and why is it better than storing keys?
8. Hosted vs self-hosted runners: trade-offs?
9. What is `concurrency` for? What does `permissions:` do?
10. Why pin actions to a SHA?

**Scenarios**
1. *The pipeline takes 25 minutes and developers skip it.*
   Cache dependencies, parallelise jobs, run only affected checks, cancel stale runs, use larger runners.
2. *A workflow works on your branch but fails on `main`.*
   Compare the event, secrets and environment availability, cache state and branch-specific conditions.
3. *A third-party action got compromised.*
   Pin by SHA, limit `permissions`, restrict allowed actions at org level, keep secrets out of jobs that do not need them.
4. *Deploy to production only after staging passes and a manager approves.*
   Environments with required reviewers, job `needs`, and the same image artifact promoted, not rebuilt.
5. *A secret appears in the logs.*
   Rotate it, find the leaking step (secrets are masked, but transformed values are not), delete the logs, avoid passing secrets on the command line.
6. *Flaky tests block merges.*
   Quarantine, add retries only as a stopgap, track flake rate, fix the root cause.

---

## 3. Trivy and security scanning (partly done)

**Concept questions**
1. What can Trivy scan? (images, filesystem, IaC config, secrets, SBOM)
2. Trivy vs CodeQL vs dependency review?
3. What is a CVE, and what is CVSS severity?
4. What does `--ignore-unfixed` do, and what is the risk?
5. What is an SBOM and why do auditors ask for one?
6. What is "shift left"?

**Scenarios**
1. *Trivy fails the build on a CRITICAL CVE in the base image, and there is no fix.*
   Check exploitability, use a different or distroless base image, add a time-boxed ignore entry with an expiry and owner (`.trivyignore`), and document the risk.
2. *Hundreds of findings on day one.*
   Gate only on HIGH/CRITICAL with a fix, burn the backlog down over time, do not block everything.
3. *A new CVE is published for an image already in production.*
   Scheduled re-scans, registry scanning, an alert, and a rebuild and redeploy.

---

## 4. Docker (next stage)

**Concept questions**
1. Image vs container? Container vs VM?
2. What are layers, and how does layer caching work? How do you order a Dockerfile?
3. `CMD` vs `ENTRYPOINT`, `COPY` vs `ADD`?
4. What is a multi-stage build and why use it?
5. How do namespaces and cgroups provide isolation?
6. Volumes vs bind mounts? How does container networking work?
7. Why run as non-root? What is a distroless image?
8. How do you handle configuration and secrets? (env vars, mounted secrets, never baked into the image)
9. What tagging strategy do you use, and why is `latest` bad?

**Scenarios**
1. *The image is 1.2 GB and slow to pull.*
   Multi-stage, slim or distroless base, `.dockerignore`, fewer layers.
2. *The container exits immediately.*
   `docker logs`, check the exit code, entrypoint and the foreground process, run with a shell to debug.
3. *"Works on my machine" but fails in the container.*
   Check environment variables, file paths, architecture mismatch (ARM vs amd64) and DB host (`localhost` inside a container is not the host).
4. *The container is OOM-killed.*
   Check memory limits, JVM flags (`-XX:MaxRAMPercentage`), and leaks.
5. *How do you make builds reproducible and traceable?*
   Pin base image digests, tag with the Git SHA, add labels.

---

## 5. Kubernetes (K8s)

**Concept questions**
1. Explain pod, ReplicaSet, Deployment, Service, Ingress, ConfigMap, Secret, namespace.
2. Control plane components and what each does (API server, etcd, scheduler, controller manager, kubelet).
3. Liveness vs readiness vs startup probes?
4. Requests vs limits? What are QoS classes?
5. Service types: ClusterIP, NodePort, LoadBalancer?
6. StatefulSet vs Deployment? When do you use a DaemonSet or Job?
7. How does HPA work? Difference from VPA and Cluster Autoscaler?
8. Rolling update strategy, `maxSurge` and `maxUnavailable`?
9. RBAC, ServiceAccounts, NetworkPolicies, PodSecurity?
10. Helm vs Kustomize?

**Scenarios**
1. *Pod stuck in `CrashLoopBackOff`.*
   `kubectl describe` and `logs --previous`, then check config, probes, resources and dependencies.
2. *Pod stuck in `Pending`.*
   Insufficient resources, taints, unbound PVC or node selectors, as shown by `describe` events.
3. *`ImagePullBackOff`.*
   Wrong tag, missing registry credentials (`imagePullSecrets`), or rate limits.
4. *A deployment rollout breaks the app.*
   `kubectl rollout undo`; readiness probes should have stopped the rollout; use canary or blue-green.
5. *Traffic spike and latency rises.*
   HPA on CPU or custom metrics, check resource requests, check capacity of the DB.
6. *Zero-downtime deployments?*
   Readiness probes, `preStop` hook, graceful shutdown, PodDisruptionBudget, multiple replicas.
7. *A node is down. What happens?*
   Node marked NotReady, pods rescheduled after the eviction timeout; PDBs and anti-affinity help.
8. *The app cannot reach MySQL.*
   Check the Service and DNS, endpoints, NetworkPolicy, credentials in the Secret.

---

## 6. AWS

**Concept questions**
1. IAM users, roles, policies; what is least privilege?
2. VPC, subnets (public/private), route tables, NAT gateway, security groups vs NACLs?
3. EC2 vs ECS vs EKS vs Lambda: when to use which?
4. RDS vs self-managed MySQL; Multi-AZ vs read replicas?
5. S3 storage classes, versioning, bucket policies?
6. ALB vs NLB? Route 53 routing policies?
7. ECR, Secrets Manager vs SSM Parameter Store?
8. CloudWatch metrics, logs, alarms; CloudTrail's purpose?
9. Shared responsibility model?

**Scenarios**
1. *Design a highly available deployment of this app.*
   Multi-AZ, ALB, EKS or ECS in private subnets, RDS Multi-AZ, Secrets Manager.
2. *An S3 bucket was found publicly open.*
   Block Public Access, check CloudTrail access logs, audit data exposure, add Config rules or SCPs.
3. *The AWS bill doubled this month.*
   Cost Explorer, tags, NAT data transfer, idle resources, rightsizing, budgets and alerts.
4. *The app on EKS needs to read a secret without access keys.*
   IAM Roles for Service Accounts (IRSA) or Pod Identity.
5. *A region outage.*
   Multi-region design, RTO/RPO, Route 53 failover, cross-region replicas and backups.

---

## 7. Terraform

**Concept questions**
1. What are providers, resources, data sources, variables, outputs, modules?
2. What is state? Why use a remote backend with locking (S3 plus DynamoDB or native locking)?
3. `plan` vs `apply` vs `destroy`? What does `terraform import` do?
4. `count` vs `for_each`; `depends_on`; lifecycle (`prevent_destroy`, `create_before_destroy`)?
5. What is drift, and how do you detect it?
6. How do you manage multiple environments? (workspaces vs separate state per directory)
7. Terraform vs CloudFormation vs Pulumi? Terraform vs Ansible?

**Scenarios**
1. *Two engineers ran `apply` at the same time.*
   State locking prevents it; CI should be the only thing that applies.
2. *The state file contains a DB password.*
   Encrypt the backend, restrict access, use secrets managers, mark outputs `sensitive`.
3. *Someone changed a security group in the console.*
   Detect via `plan`, then either import the change or revert it; restrict console access.
4. *`plan` shows it will destroy the production database.*
   Stop, check for a renamed resource (use `moved` blocks), use `prevent_destroy`.
5. *State is corrupted or lost.*
   Restore from S3 versioning, or rebuild with `import`.
6. *CI/CD for Terraform?*
   PR runs `fmt`, `validate`, `plan` with the plan posted as a comment; `apply` after merge and approval.

---

## 8. Ansible

**Concept questions**
1. What is agentless architecture? How does it connect? (SSH/WinRM)
2. Inventory, playbook, role, task, handler, module, facts?
3. What does idempotency mean? Which modules are not idempotent (`shell`, `command`)?
4. Variable precedence, templates (Jinja2), `ansible-vault`?
5. Ansible vs Terraform: provisioning vs configuration management?
6. Dynamic inventory for cloud?

**Scenarios**
1. *Patch 200 servers without downtime.*
   Rolling updates with `serial`, drain from the load balancer, health checks between batches.
2. *A playbook changes things on every run.*
   Non-idempotent tasks; use proper modules or `creates`/`changed_when`.
3. *Secrets in playbooks.*
   `ansible-vault` or an external secrets lookup.
4. *One host fails mid-run.*
   `max_fail_percentage`, `any_errors_fatal`, and `--limit` to retry.

---

## 9. Prometheus

**Concept questions**
1. Pull vs push model; what is the Pushgateway for?
2. Metric types: counter, gauge, histogram, summary?
3. What is PromQL? Explain `rate()`, `increase()`, `histogram_quantile()`.
4. What are labels, and what is cardinality? Why is high cardinality dangerous?
5. Service discovery, exporters, and the Spring Boot Actuator or Micrometer endpoint?
6. Alertmanager: grouping, inhibition, silencing, routing?
7. Retention and local storage limits?

**Scenarios**
1. *Prometheus memory keeps growing.*
   Find high-cardinality series (`topk` by label), drop labels with relabeling, never use user IDs as labels.
2. *Alert for high error rate.*
   `rate(http_server_requests_seconds_count{status=~"5.."}[5m]) / rate(http_server_requests_seconds_count[5m]) > 0.05`, with a `for:` duration to avoid flapping.
3. *Alerts are noisy and the team ignores them.*
   Alert on symptoms (SLOs), not causes; add severity and runbooks; tune thresholds.
4. *A target shows DOWN.*
   Check the network and port, the path, auth, and the scrape timeout.
5. *You need long-term storage across clusters.*
   Remote write to Mimir or Thanos.

---

## 10. Grafana

**Concept questions**
1. Data sources, dashboards, panels, variables, annotations?
2. Grafana alerting vs Alertmanager?
3. Dashboards as code (JSON, provisioning, Terraform)?
4. RBAC, teams, folders and SSO?
5. The four golden signals, and the RED and USE methods?

**Scenarios**
1. *Build a dashboard for this app.*
   RED: request rate, error rate, duration (p95/p99), plus JVM heap, GC and DB pool.
2. *Dashboards are manually edited and drift.*
   Provision from Git so changes come via PR.
3. *A dashboard is slow.*
   Reduce time range and cardinality, use recording rules, fewer panels.
4. *Different teams need different access.*
   Folders with permissions and teams.

---

## 11. Mimir

**Concept questions**
1. What problem does Mimir solve versus a single Prometheus? (long-term storage, horizontal scale, multi-tenancy)
2. Main components: distributor, ingester, querier, query-frontend, store-gateway, compactor?
3. How does data get in? (Prometheus `remote_write`)
4. Object storage as the backend (S3)?
5. Multi-tenancy via the `X-Scope-OrgID` header?
6. Mimir vs Thanos vs Cortex?

**Scenarios**
1. *Queries over 90 days are slow.*
   Query-frontend splitting and caching, compactor behaviour, store-gateway caches.
2. *A tenant sends too many series.*
   Per-tenant limits, and check the ingester's error rates.
3. *An ingester pod dies.*
   Replication factor (3), the WAL, zone-aware replication.

---

## 12. Loki

**Concept questions**
1. How does Loki differ from Elasticsearch? (indexes only labels, not log content; cheap)
2. What is LogQL? Log queries vs metric queries?
3. Promtail vs Grafana Alloy vs Fluent Bit as agents?
4. Labels and cardinality: why avoid `user_id` or `request_id` as a label?
5. Components: distributor, ingester, querier, compactor; chunks and index?
6. Structured JSON logging and correlation IDs?

**Scenarios**
1. *Find all errors for one request across services.*
   A trace ID in the log line, then `{app="task-manager"} |= "traceId"`.
2. *Loki is slow or rejecting streams.*
   Too many labels or streams; fix the labelling and limits.
3. *Logs cost too much.*
   Shorter retention, drop noisy logs at the agent, use object storage.
4. *Alert when errors spike.*
   A LogQL `rate()` on `|= "ERROR"` via the ruler.

---

## 13. Distributed tracing (OpenTelemetry, Tempo or Jaeger)

**Concept questions**
1. Trace, span, context propagation (W3C `traceparent`)?
2. The three pillars: metrics, logs, traces. What question does each answer?
3. OpenTelemetry: SDK, Collector, exporters, auto vs manual instrumentation?
4. Head-based vs tail-based sampling?
5. Tempo vs Jaeger? What are exemplars?

**Scenarios**
1. *A request is slow, but CPU is fine.*
   The trace waterfall shows a slow DB span (for example a missing index or an N+1 query).
2. *Tracing costs too much at high volume.*
   Sample; use tail-based sampling to keep errors and slow traces.
3. *Traces break between services.*
   Missing context propagation on an HTTP client, a message queue or async code.
4. *Jump from an alert to the cause.*
   Metric alert, then exemplar to a trace, then trace ID to logs in Loki.

---

## 14. SRE and incident management

**Concept questions**
1. SLI, SLO, SLA, and the error budget?
2. What is toil, and how do you reduce it?
3. DevOps vs SRE?
4. Blue-green, canary and rolling deployments?
5. What is a blameless postmortem?
6. MTTR, MTTD, RTO, RPO?
7. Observability vs monitoring?

**Scenarios**
1. *The site is down at 3 a.m.*
   Acknowledge, assess the impact, mitigate first (roll back, scale, failover), communicate, investigate later.
2. *The error budget is exhausted.*
   Freeze feature releases and focus on reliability work.
3. *Write an SLO for this API.*
   "99.9% of requests succeed (non-5xx) and 95% finish in under 300 ms over 30 days."
4. *A deploy caused an outage. What do you change so it cannot recur?*
   Canary releases, automated rollback, better tests, and a postmortem action list.
5. *Design the whole pipeline for this app, end to end.*
   PR with checks, build, Trivy scan, push the image, Terraform infra, deploy to K8s via a CD tool, metrics, logs and traces, SLO alerts.

---

## How to use this
- Answer the concept questions out loud in 60 seconds each.
- For scenarios, use a fixed structure: **detect, mitigate, find root cause, fix, prevent**.
- Interviewers value answers that reference something you built, such as "in my sandbox project I set up branch protection and a Trivy gate".
