---
name: cloud-security-auditor
description: "Prioritized cloud misconfig findings with remediation diffs, validation commands, and compliance scorecard."
---

# cloud-security-auditor

Turn a cloud account or project into a **complete, remediation-ready security audit report**: prioritized findings with severity, exact reproduction commands, working remediation diffs, validation steps, and a compliance scorecard. The report is what the SRE or security engineer copies out and works through.

> **Tier A — claude-opus-4-6.** Cloud security is Tier A — IAM misconfigurations and public exposures are financially and legally critical. A misclassified severity or a wrong remediation diff costs real money or real data.

**The job this skill exists to do well:** most cloud audits are thin because they ship a tool dump (3,000 Prowler findings, no prioritization) or a generic checklist that could have been written without seeing the account. This skill is opinionated about *actionability* — every finding carries a specific resource ID, a one-line root cause, an exact remediation command or IaC diff, and a validation step the engineer runs to confirm the fix. If the report could have been written without running the tools against this specific account, it failed.

---

## When to use / when not to

**Use it** whenever a user asks for any flavor of cloud security review — formal posture assessment, "check our AWS", "find public buckets", IAM audit, container/K8s scan, pre-deploy compliance check, or post-incident sweep. Triggers on casual phrasings too ("is our cloud locked down?", "who has admin?").

**Don't use it** for:
- Application-layer web vulnerabilities → `web-vuln-scanner` (S.12)
- Reconnaissance of cloud assets before audit → `recon-osint` (S.11)
- Source-code secret scanning only → `secret-scanner` / TruffleHog directly
- Production deployment of remediation IaC → this skill *writes* the diff, a deploy skill applies it
- Live offensive exploitation against production → never; Pacu is lab-only and this skill enforces that

---

## Workflow

**Step 1 — Lock the brief.** Collect: provider, account/project ID, scope, compliance framework, environment, credentials mode. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `compliance_framework` — default to `cis_level2` and note it. **Hard gate:** if `environment: production` and the user asks for Pacu, refuse and explain why (Pacu is destructive simulation, lab-only).

**Step 2 — Validate credentials.** Run the identity-probe for the named provider (`aws sts get-caller-identity` / `gcloud auth list` / `az account show`). Confirm read-only role. If the principal has write permissions and `credentials_mode: read-only` was requested, warn and proceed with read-only commands only.

**Step 3 — Route to tools by scope.** Use the router table below. Every domain in scope gets at least one tool. Run scans in parallel where possible; capture JSON output for each.

**Step 4 — Critical spot-checks.** Run the targeted commands in *Critical spot-checks* — public S3 buckets, wildcard IAM policies, 0.0.0.0/0 ingress, disabled logging. These are the highest-signal manual checks; never trust the framework scan alone for these five.

**Step 5 — Synthesize and prioritize.** Merge all tool outputs into one ranked finding list. Priority order is fixed: **public storage > IAM wildcard/admin > unencrypted data at rest > network exposure to internet > disabled logging > container CVEs > everything else.** Within a tier, sort by data sensitivity and blast radius. Drop duplicates across tools (ScoutSuite + Prowler will both flag a public bucket — list once, cite both).

**Step 6 — Write the report.** For every finding produce: severity, resource ID (exact ARN/URI), root cause in one line, exact reproduction command, remediation as a command or IaC diff, validation step. Generic findings are forbidden — if the finding doesn't name a specific resource, drop it or label it CONFIG-WIDE explicitly.

**Step 7 — Quality check.** Run the checklist. If any line fails, fix it before delivery — never ship a report that fails its own checklist.

---

## Audit craft

### The prioritization principle (why most cloud reports are useless)

A typical Prowler scan returns 200–600 findings. An SRE who gets that as a list will fix nothing. The skill's job is to compress that into 5–15 things that **actually matter**, in the order they must be fixed.

The priority rule, in order, with reasons:

1. **Public storage** — data leaving the perimeter is unrecoverable; fix in minutes, not days.
2. **IAM wildcard / admin** — one compromised credential = full account compromise. Every `*:*` or `AdministratorAccess` attachment is a lateral-movement vector.
3. **Unencrypted data at rest** — regulatory and breach-disclosure exposure even if no attacker is present.
4. **Network exposure to internet** — `0.0.0.0/0` on any non-80/443 port is a finding. SSH/RDP/DB ports exposed are CRITICAL.
5. **Disabled logging** — CloudTrail/Config off means you cannot detect or investigate; treat as HIGH because it amplifies every other finding.
6. **Container CVEs** — exploitable but require an attack path; HIGH for internet-facing, MEDIUM for internal.
7. **Everything else** — compliance drift, tagging gaps, minor misconfigs.

A finding cannot be CRITICAL without naming the specific resource and the specific data or capability it exposes. "S3 logging not enabled" is not CRITICAL. "S3 bucket `company-data-prod` is public and contains 2.3GB of customer PII" is.

### Tool router

| Cloud Provider | Primary Tool | Secondary | Notes |
|---|---|---|---|
| AWS | Prowler | ScoutSuite | Prowler has more CIS depth; ScoutSuite has better cross-service visualization |
| GCP | ScoutSuite | Prowler | ScoutSuite has stronger GCP coverage; Prowler GCP is newer |
| Azure | ScoutSuite | Prowler | Same — ScoutSuite leads Azure |
| Containers/K8s | Trivy | nuclei k8s templates | Trivy for images + manifests; nuclei for runtime misconfig |
| Multi-cloud | ScoutSuite | Prowler | Single unified report; run both if compliance framework requires |

### Cloud audit coverage matrix

| Domain | Tool | Critical Checks |
|---|---|---|
| AWS Posture | Prowler | 300+ CIS checks, S3 public buckets, IAM over-permissioning |
| Multi-cloud | ScoutSuite | AWS + GCP + Azure unified misconfig detection |
| Container Images | Trivy | CVEs in Docker images, misconfigs in K8s manifests |
| AWS Exploitation Sim | Pacu (authorized lab only) | Privilege escalation paths, lateral movement |
| Secrets in Cloud | TruffleHog (from S.11) | Exposed credentials in cloud storage |

### Critical spot-checks (run every audit, regardless of framework score)

```bash
# 1. Public S3 buckets (most common critical finding)
aws s3api list-buckets --query 'Buckets[].Name' --output text | \
  tr '\t' '\n' | while read b; do
    acl=$(aws s3api get-bucket-acl --bucket "$b" 2>/dev/null | \
      jq -r '.Grants[] | select(.Grantee.URI != null) | .Grantee.URI')
    [ -n "$acl" ] && echo "PUBLIC: $b -> $acl"
  done

# 2. Bucket policies that grant Principal: "*"
aws s3api list-buckets --query 'Buckets[].Name' --output text | \
  tr '\t' '\n' | while read b; do
    aws s3api get-bucket-policy --bucket "$b" 2>/dev/null | \
      jq -r '.Policy' | jq 'select(.Statement[] | .Principal == "*")' | \
      grep -q . && echo "WILDCARD-POLICY: $b"
  done

# 3. Overly permissive IAM policies (attached, wildcard action or resource)
aws iam list-policies --scope Local --only-attached --output json | \
  jq -r '.Policies[].Arn' | while read arn; do
    ver=$(aws iam get-policy --policy-arn "$arn" --query 'Policy.DefaultVersionId' --output text)
    aws iam get-policy-version --policy-arn "$arn" --version-id "$ver" --output json | \
      jq -e '.PolicyVersion.Document.Statement[] | select(.Action == "*" or .Resource == "*")' \
      > /dev/null && echo "WILDCARD: $arn"
  done

# 4. Security groups open to the world on non-web ports
aws ec2 describe-security-groups --output json | \
  jq -r '.SecurityGroups[] | .GroupId as $gid |
    .IpPermissions[] | select(.IpRanges[]?.CidrIp == "0.0.0.0/0") |
    select(.FromPort != 80 and .FromPort != 443) |
    "\($gid) port \(.FromPort)/\(.IpProtocol) OPEN TO WORLD"'

# 5. CloudTrail disabled in any region
aws ec2 describe-regions --query 'Regions[].RegionName' --output text | \
  tr '\t' '\n' | while read r; do
    trails=$(aws cloudtrail describe-trails --region "$r" --output json | \
      jq '.trailList | length')
    [ "$trails" = "0" ] && echo "NO-CLOUDTRAIL: $r"
  done
```

### Framework scans

```bash
# Full AWS posture scan
prowler aws --compliance cis_level2_aws \
  -M json -o prowler_results/ \
  --severity critical,high

# Multi-cloud unified
scout aws --report-dir scoutsuite_report/
scout gcp --report-dir scoutsuite_report/
scout azure --report-dir scoutsuite_report/

# Container / image / K8s
trivy image myapp:latest --severity CRITICAL,HIGH --format json > trivy_image.json
trivy config k8s/ --severity CRITICAL,HIGH --format json > trivy_k8s.json
trivy fs . --severity CRITICAL,HIGH
```

### Remediation diff principle

Every finding must ship with a **working remediation** the engineer can apply. Three acceptable forms:

1. **One-line CLI command** — for runtime fixes (e.g. block-public-access on a bucket).
2. **IaC diff** — Terraform / CloudFormation / Bicep / Pulumi. Show the existing block and the corrected block, unified-diff style, so review is mechanical.
3. **Policy JSON** — for IAM, paste the corrected least-privilege policy in full. Never write "use least privilege" and stop — that is the failure mode of every bad audit.

A remediation that says "review and fix" is not a remediation. Send it back.

### Validation principle

Every CRITICAL and HIGH finding ships with a validation command — the exact one-liner the engineer runs after applying the fix to confirm it took. Without this, the engineer must invent the validation themselves and most won't.

---

## Output format

Always deliver all 9 sections, in this order. Never deliver an outline or a raw tool dump in place of the full package.

```
## CLOUD SECURITY AUDIT — [account/project]

### 1. AUDIT BRIEF
Provider · Account/Project · Scope · Framework · Environment · Date · Tools Run · Read-only confirmed

### 2. EXECUTIVE SUMMARY
[3–5 lines, plain English, what the worst exposures are, what one decision-maker needs to know]

### 3. CRITICAL FINDINGS
[every CRITICAL with resource ID, root cause, repro command, remediation diff, validation step]

### 4. HIGH FINDINGS
[same structure as Critical]

### 5. MEDIUM FINDINGS
[same structure; can be summarized as a table if >10]

### 6. COMPLIANCE SCORECARD
Framework · Score · Pass/Fail/Total · Gap delta from last audit (if available)

### 7. REMEDIATION PLAN
Sequenced 24h / 7d / 30d action list with estimated effort per item

### 8. VALIDATION STEPS
Bundle of validation commands grouped by finding ID, runnable in sequence post-fix

### 9. QUALITY CHECK
[the checklist below, each line ticked or fixed]
```

---

## Worked example

**Input:** *"audit our AWS account 123456789012 — production — check for public S3 buckets and over-privileged IAM"* — provider: aws, account: 123456789012, scope: full, framework: cis_level2, environment: production, credentials_mode: read-only.

### 1. AUDIT BRIEF
Provider: AWS · Account: 123456789012 (prod) · Scope: full · Framework: CIS AWS Level 2 · Environment: production · Date: 2026-05-15 · Tools Run: Prowler 3.x, ScoutSuite, Trivy, AWS CLI spot-checks · Read-only role confirmed (`arn:aws:iam::123456789012:role/SecurityAuditor`).

### 2. EXECUTIVE SUMMARY
Three CRITICAL exposures require same-day fixes: one public S3 bucket leaking 2.3 GB of customer data, one IAM principal (`deploy_bot`) holding `AdministratorAccess`, and the production RDS MySQL instance reachable from the public internet on port 3306. Five HIGH findings cluster around missing logging in `us-west-2` and unpatched container images in the EKS cluster. CIS Level 2 compliance is at 67% (201/300) — the gap is concentrated in IAM and storage controls, both of which the CRITICAL findings would close most of.

### 3. CRITICAL FINDINGS

**CRIT-01 — Public S3 bucket exposing customer data**
- Resource: `arn:aws:s3:::company-data-prod`
- Root cause: bucket ACL grants `READ` to `http://acs.amazonaws.com/groups/global/AllUsers`; Block Public Access settings disabled at bucket level.
- Repro:
  ```bash
  aws s3api get-bucket-acl --bucket company-data-prod
  aws s3api get-public-access-block --bucket company-data-prod 2>&1
  ```
- Remediation (one-liner, immediate):
  ```bash
  aws s3api put-public-access-block --bucket company-data-prod \
    --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true"
  aws s3api put-bucket-acl --bucket company-data-prod --acl private
  ```
- Terraform diff (preferred, durable):
  ```diff
   resource "aws_s3_bucket" "company_data_prod" {
     bucket = "company-data-prod"
  -  acl    = "public-read"
   }
  +
  +resource "aws_s3_bucket_public_access_block" "company_data_prod" {
  +  bucket                  = aws_s3_bucket.company_data_prod.id
  +  block_public_acls       = true
  +  ignore_public_acls      = true
  +  block_public_policy     = true
  +  restrict_public_buckets = true
  +}
  ```
- Validation:
  ```bash
  aws s3api get-public-access-block --bucket company-data-prod | \
    jq -e '.PublicAccessBlockConfiguration | all(. == true)' && echo OK
  curl -sI https://company-data-prod.s3.amazonaws.com/ | head -n1
  # expect: HTTP/1.1 403 Forbidden
  ```

**CRIT-02 — IAM user `deploy_bot` has `AdministratorAccess`**
- Resource: `arn:aws:iam::123456789012:user/deploy_bot` (used by GitHub Actions deploys)
- Root cause: policy `arn:aws:iam::aws:policy/AdministratorAccess` directly attached; principal is used non-interactively from CI, so credential rotation is rare.
- Repro:
  ```bash
  aws iam list-attached-user-policies --user-name deploy_bot
  ```
- Remediation (replace with least-privilege deploy policy):
  ```bash
  aws iam detach-user-policy --user-name deploy_bot \
    --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
  aws iam put-user-policy --user-name deploy_bot \
    --policy-name DeployBotMinimal \
    --policy-document file://deploy-bot-minimal.json
  ```
  `deploy-bot-minimal.json`:
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      { "Effect": "Allow",
        "Action": ["ecr:GetAuthorizationToken","ecr:BatchCheckLayerAvailability","ecr:PutImage","ecr:InitiateLayerUpload","ecr:UploadLayerPart","ecr:CompleteLayerUpload"],
        "Resource": "*" },
      { "Effect": "Allow",
        "Action": ["ecs:UpdateService","ecs:DescribeServices"],
        "Resource": "arn:aws:ecs:*:123456789012:service/prod-cluster/*" },
      { "Effect": "Allow",
        "Action": "iam:PassRole",
        "Resource": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole" }
    ]
  }
  ```
- Validation:
  ```bash
  aws iam list-attached-user-policies --user-name deploy_bot | \
    jq -e '.AttachedPolicies | length == 0' && echo OK
  # Then re-run the CI pipeline end-to-end to confirm deploys still work.
  ```

**CRIT-03 — Production RDS MySQL open to 0.0.0.0/0 on 3306**
- Resource: Security Group `sg-0a1b2c3d4e5f` attached to RDS instance `prod-db-1`.
- Root cause: ingress rule `0.0.0.0/0` → port 3306; likely a debug rule left in place.
- Repro:
  ```bash
  aws ec2 describe-security-groups --group-ids sg-0a1b2c3d4e5f \
    --query 'SecurityGroups[0].IpPermissions'
  ```
- Remediation:
  ```bash
  aws ec2 revoke-security-group-ingress --group-id sg-0a1b2c3d4e5f \
    --protocol tcp --port 3306 --cidr 0.0.0.0/0
  aws ec2 authorize-security-group-ingress --group-id sg-0a1b2c3d4e5f \
    --protocol tcp --port 3306 --source-group sg-app-tier
  ```
- Validation:
  ```bash
  aws ec2 describe-security-groups --group-ids sg-0a1b2c3d4e5f \
    --query 'SecurityGroups[0].IpPermissions[?ToPort==`3306`].IpRanges'
  # expect: [] (no public CIDRs)
  nc -zv prod-db-1.xxxxxx.us-east-1.rds.amazonaws.com 3306
  # expect: connection refused from an off-VPC host
  ```

### 4. HIGH FINDINGS

**HIGH-01 — CloudTrail disabled in `us-west-2`**
- Resource: region `us-west-2` (account has resources there per ScoutSuite).
- Root cause: no trail configured in region; multi-region trail not enabled in primary.
- Remediation: enable a multi-region trail in `us-east-1` so all regions including `us-west-2` are captured:
  ```bash
  aws cloudtrail create-trail --name org-multiregion \
    --s3-bucket-name company-cloudtrail-logs \
    --is-multi-region-trail --enable-log-file-validation
  aws cloudtrail start-logging --name org-multiregion
  ```
- Validation: `aws cloudtrail get-trail-status --name org-multiregion` → `IsLogging: true`.

**HIGH-02 — EKS container image `myapp:v1.2` has CVE-2024-XXXX (CVSS 8.8) unpatched**
- Resource: `123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:v1.2`
- Root cause: base image `node:18-alpine` is 11 months old; CVE in `libcrypto`.
- Remediation: rebuild on `node:18-alpine` latest (or `node:20-alpine`); re-scan, re-tag, push.
- Validation: `trivy image .../myapp:v1.3 --severity CRITICAL,HIGH` → 0 critical/high findings.

**HIGH-03 — S3 bucket `backups-prod` not encrypted at rest**
- Remediation:
  ```bash
  aws s3api put-bucket-encryption --bucket backups-prod \
    --server-side-encryption-configuration \
    '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
  ```
- Validation: `aws s3api get-bucket-encryption --bucket backups-prod | jq -e '.ServerSideEncryptionConfiguration'`.

**HIGH-04 — Root account access keys present**
- Remediation: `aws iam delete-access-key --user-name root --access-key-id <id>` (must be done in console as root).
- Validation: `aws iam get-account-summary | jq '.SummaryMap.AccountAccessKeysPresent'` → `0`.

**HIGH-05 — MFA not enforced on 3 IAM users with console access**
- Users: `alice@company.com`, `bob@company.com`, `carol@company.com`.
- Remediation: attach `Force_MFA` policy denying all actions when `aws:MultiFactorAuthPresent` is false; require enrollment on next login.
- Validation: `aws iam get-credential-report` → all human users show `mfa_active: true`.

### 5. MEDIUM FINDINGS

| ID | Finding | Resource | Remediation |
|---|---|---|---|
| MED-01 | S3 access logging disabled | `company-data-prod`, `backups-prod` | `put-bucket-logging` → central log bucket |
| MED-02 | RDS automated backups <7 days | `prod-db-1` | `modify-db-instance --backup-retention-period 30` |
| MED-03 | EBS volumes unencrypted | `vol-aaa…`, `vol-bbb…` | snapshot → copy with encryption → swap |
| MED-04 | KMS keys without rotation | `alias/app-data` | `enable-key-rotation --key-id …` |
| MED-05 | VPC Flow Logs disabled | `vpc-prod-1` | `create-flow-logs --log-destination-type s3 …` |

### 6. COMPLIANCE SCORECARD
- Framework: CIS AWS Foundations Benchmark Level 2
- Score: **67% (201/300 checks passed)**
- CRITICAL gaps: 3 · HIGH gaps: 5 · MEDIUM gaps: 14 · INFO: 77
- Estimated risk score: **HIGH** (driven entirely by the 3 CRITICALs — closing those moves the score to MEDIUM)
- Delta from last audit: not available (first audit on record)

### 7. REMEDIATION PLAN

**Within 24 hours (all CRITICAL):**
1. CRIT-01 — Set `company-data-prod` to private and enable Block Public Access. **Effort: 5 min.** Owner: data platform.
2. CRIT-02 — Replace `deploy_bot` AdministratorAccess with `DeployBotMinimal`. **Effort: 30 min (write policy + test CI).** Owner: DevOps.
3. CRIT-03 — Replace `0.0.0.0/0` ingress on `sg-0a1b2c3d4e5f` with VPC-internal source. **Effort: 10 min.** Owner: DevOps.

**Within 7 days (HIGH):**
4. HIGH-01 — Enable multi-region CloudTrail. 15 min.
5. HIGH-02 — Rebuild and redeploy `myapp` on patched base. 1–2 hours including pipeline run.
6. HIGH-03 — Enable encryption on `backups-prod`. 5 min.
7. HIGH-04 — Delete root access keys (console-only action). 5 min.
8. HIGH-05 — Force MFA for the 3 listed human users. 30 min including comms.

**Within 30 days (MEDIUM):**
9. MED-01 through MED-05 — batch as a single Terraform PR. ~4 hours.

### 8. VALIDATION STEPS

Run after all 24h fixes:
```bash
# CRIT-01
aws s3api get-public-access-block --bucket company-data-prod | \
  jq -e '.PublicAccessBlockConfiguration | all(. == true)' && echo "CRIT-01 OK"

# CRIT-02
aws iam list-attached-user-policies --user-name deploy_bot | \
  jq -e '.AttachedPolicies | length == 0' && echo "CRIT-02 OK"

# CRIT-03
aws ec2 describe-security-groups --group-ids sg-0a1b2c3d4e5f \
  --query 'SecurityGroups[0].IpPermissions[?ToPort==`3306`].IpRanges' \
  | jq -e 'flatten | map(select(.CidrIp == "0.0.0.0/0")) | length == 0' \
  && echo "CRIT-03 OK"

# Then re-run the framework scan to confirm score moved
prowler aws --compliance cis_level2_aws --severity critical,high \
  -M json -o prowler_results_post/
```

After 7d fixes, repeat the above plus:
```bash
aws cloudtrail get-trail-status --name org-multiregion | jq -e '.IsLogging' && echo "HIGH-01 OK"
trivy image 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:v1.3 \
  --severity CRITICAL,HIGH --format json | jq -e '.Results | map(.Vulnerabilities // [] | length) | add == 0' && echo "HIGH-02 OK"
```

### 9. QUALITY CHECK
- Every CRITICAL names a specific resource ID (ARN/URI) ✅
- Every CRITICAL ships a working remediation command or IaC diff ✅
- Every CRITICAL and HIGH ships a validation command ✅
- Priority order is public-storage > IAM-wildcard > unencrypted > network > logging > CVE ✅
- Tool overlap deduplicated (Prowler + ScoutSuite findings on same resource listed once) ✅
- No generic "review and fix" remediations ✅
- Pacu was NOT run (environment: production — lab-only enforced) ✅
- Compliance score derived from actual scan, not estimated ✅
- Remediation plan is sequenced by time horizon, not severity-jumbled ✅

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the brief or tool dump | Step 7 forbids shipping an outline — always produce all 9 sections fully written |
| Report could have been written without running the tools | Generic checklist instead of finding-specific detail | Every finding must name a specific resource ID — drop unnamed findings or label CONFIG-WIDE explicitly |
| Pacu run in production account | Destructive simulation in wrong environment | Pacu is authorized-only and should ONLY run in isolated test/lab accounts — Step 1 hard-gates this |
| S3 audit misses buckets | Region scope too narrow | Always specify `--all-regions` in Prowler; S3 is global but Prowler defaults to current region |
| Container scan on built image only | Source not scanned | Scan BOTH the base image AND the source code filesystem — attackers target either layer |
| IAM findings ignored as "already known" | Alert fatigue | Every IAM CRITICAL is a potential lateral movement path — no exceptions for "known" issues |
| Compliance score used as security guarantee | Checkbox mentality | CIS compliance ≠ secure; always run the critical spot-checks (Step 4) regardless of framework score |
| Remediation says "use least privilege" | Engineer punted to the reader | Remediation must be a runnable command, an IaC diff, or a complete policy JSON — never a slogan |
| Engineer applies fix but never confirms it took | No validation step | Every CRITICAL and HIGH ships a one-liner validation in Section 8 |
| 600-finding Prowler dump pasted in as the report | Tool output not synthesized | Step 5 prioritizes to ≤15 actionable items; the dump goes in an attachment, not the report body |

---

## Integration

**Standalone** — produces a complete remediation-ready package alone. Optionally:
- **Fed by:** `recon-osint` (S.11 — cloud assets identified) · `web-vuln-scanner` (S.12 — cloud endpoints found and confirmed exploitable from outside).
- **Feeds into:** `ml-ops-pipeline` (1.25 — all deployed models must pass this audit before production) · `incident-response` (when an audit finding triggers triage) · `code-review-pr` (when remediation IaC diffs become a real PR).
- **Pairs with:** `secret-vault` (rotate credentials surfaced as findings) · `health-monitor` (continuous re-scan cadence after first audit).
