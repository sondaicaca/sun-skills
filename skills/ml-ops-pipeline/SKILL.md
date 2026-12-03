---
name: ml-ops-pipeline
description: "Turns a trained model into a production MLOps pipeline with Dockerfile, CI/CD, MLflow, and monitoring configs."
---

# ml-ops-pipeline

Turn a trained model or experiment into a **complete, production-ready MLOps pipeline package**: a pinned Dockerfile, orchestration (Compose for lightweight or Kubernetes manifests for production), a GitHub Actions CI/CD workflow with rollback, MLflow tracking/registry integration, and a monitoring stack. Standalone — runs without `ldr-research-engine` or `autoresearch`, though it consumes their output when present.

> **Tier B — claude-sonnet-4-6.** Fallback: gemini-2.5-pro → claude-haiku-4-5 (pipeline config only). Infrastructure reasoning needs Sonnet quality.

**The job this skill exists to do well:** most MLOps output is thin because the configs are templated boilerplate that ignore the actual model — generic Dockerfiles with no version pinning, K8s manifests with no health probes, GitHub Actions with no rollback. This skill is opinionated about *depth*: every file is grounded in the specific framework, every container runs as non-root, every deployment has liveness/readiness probes, every pipeline has an explicit rollback step, and MLflow logging is wired into the actual training entrypoint. If the configs could have been written without knowing the model's framework or entry point, the skill failed.

---

## When to use / when not to

**Use it** whenever the user wants to take a model out of a notebook and put it somewhere it runs reliably — "deploy this model", "wrap this in Docker", "set up CI/CD for ML", "give me K8s manifests for my serving endpoint", "track my experiments", or when the output of `autoresearch`/`ldr-research-engine` is sitting in context waiting to be productionized.

**Don't use it** for: model architecture or training strategy itself (→ `ldr-research-engine`), pre-deploy security audit of model behavior (→ `algorithm-auditor` in Sentinel-Defense), pure data pipeline orchestration with no model (→ `data-pipeline-orchestrator`), or LLM inference routing (→ `free-llm-router`).

---

## Workflow

**Step 1 — Lock the brief.** Collect: model or experiment source, framework, stack tier (lightweight vs. full-production), registry, monitoring. Anything missing that can't be safely inferred → ask one batched question, then proceed. Never stall on a missing `framework` — inspect imports/`requirements.txt` and infer; if still unknown, default to `pytorch` and note the assumption. Never stall on a missing `stack` — default to `lightweight` unless the user said "production", "scale", "HPA", or "kubernetes".

**Step 2 — Lay out the file map.** Before writing any code, list every file the pipeline will produce, with its path. The shape is fixed per stack (see *Output format*). This is the structural pass.

**Step 3 — Generate the Dockerfile.** Multi-stage build, pinned base image, pinned deps, non-root user, healthcheck. See *Container craft*.

**Step 4 — Generate orchestration.** Lightweight → `docker-compose.yml`. Full-production → `k8s/deployment.yaml`, `k8s/service.yaml`, `k8s/hpa.yaml` with resource limits and probes. See *Orchestration craft*.

**Step 5 — Wire MLflow.** Patch the training entrypoint with `start_run` / `log_param` / `log_metric` / `log_artifact` / `register_model`. Show the diff or full patched file. See *MLflow craft*.

**Step 6 — Generate CI/CD.** GitHub Actions workflow with lint → test → build → push → deploy → smoke-test → conditional rollback. See *CI/CD craft*.

**Step 7 — Generate monitoring.** Log-based for lightweight; Prometheus + Grafana scrape config + a starter dashboard JSON for full-production.

**Step 8 — Quality check.** Run the checklist below. If any line fails, fix it before delivery — never ship a package that fails its own checklist.

---

## Container craft

### Pin everything, run nothing as root

Generic Dockerfiles get rejected at the first security review. The rule is: every line that pulls in software pins a version, and the final stage drops to a non-root user. Latest tags drift; `pip install -r requirements.txt` with `>=` drifts. A reproducible image is the entire point of containerizing a model.

Good vs. generic:
- Generic: `FROM python:3` → drifts every rebuild. Use `FROM python:3.11.9-slim-bookworm`.
- Generic: `RUN pip install torch` → version drift. Use `RUN pip install --no-cache-dir torch==2.3.0 torchvision==0.18.0`.
- Generic: no `USER` line → runs as root. Add `RUN useradd -m -u 1001 mluser && USER mluser`.

### Multi-stage to keep the runtime image small

Training-time deps (jupyter, matplotlib, pytest) do not belong in the serving image. Split into a `builder` stage (installs everything) and a `runtime` stage that `COPY --from=builder` only the wheels and the model artifact.

### Healthcheck at the container level

Even before Kubernetes probes, the container itself should declare `HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1`. Compose users get health for free; K8s users get a redundant safety net.

---

## Orchestration craft

### Lightweight — docker-compose

One service for the model, one for MLflow tracking (with a mounted volume for the SQLite backing store and artifact dir). Expose the model on a high port (8080), MLflow on 5000. Restart policy `unless-stopped`. No K8s, no Helm — the goal is "runs on my dev box and on a single VPS".

### Full-production — Kubernetes

The non-negotiables, with the *why*:
- **Resource requests AND limits** on every container — without `requests`, the scheduler can't pack the node; without `limits`, one runaway pod evicts the rest. Set CPU/mem to ~1.5x the observed peak from training-side profiling.
- **livenessProbe + readinessProbe**, separate. Liveness restarts a stuck pod; readiness removes a slow-warming pod from the Service. Both must hit the same `/health` endpoint the container declares.
- **HorizontalPodAutoscaler** (production only) — min 2, max scaled to expected QPS, target CPU 70%. Min 2 because a single pod can't roll without downtime.
- **PodDisruptionBudget** — `minAvailable: 1` so node drains don't take the model fully offline.
- **No `latest` tag on the image** — always the immutable digest or a semver tag. `latest` defeats rollback.

### Service + Ingress

`Service: ClusterIP` for in-cluster, `Service: LoadBalancer` only if there is no Ingress controller. If the user runs an Ingress (nginx, traefik), generate an `Ingress` resource with a sensible host placeholder and TLS via cert-manager annotations.

---

## MLflow craft

### Wire logging into the actual entrypoint, not a wrapper

A common failure: generate `mlflow_config.py` as a standalone file the user is expected to import. They don't. Instead, **patch the training entrypoint** the model already has — show the exact lines added with `# MLOPS-PATCH` comments so it's obvious. Wrap the existing training loop in `with mlflow.start_run() as run:` so existing code keeps working.

### Log the right four things, not everything

- `log_param` — every hyperparameter (lr, batch_size, epochs, model arch). One line per param.
- `log_metric` — every epoch and final (loss, val_loss, primary metric — accuracy, f1, AUC).
- `log_artifact` — the model file, the requirements.txt, the training config YAML.
- `register_model` — only the final best run, gated on metric threshold. Don't register every run; the registry becomes a junkyard.

### Tracking URI as env var, never hardcoded

`mlflow.set_tracking_uri(os.environ["MLFLOW_TRACKING_URI"])` so local dev and prod use the same code. Default to `http://mlflow:5000` in compose; service DNS `http://mlflow.mlops.svc:5000` in K8s.

---

## CI/CD craft

### The pipeline has six jobs, in this order

1. **lint** — ruff/black on Python, hadolint on Dockerfile.
2. **test** — unit + a smoke "loads the model and predicts on a single example" test.
3. **build** — `docker buildx build --platform linux/amd64 --tag $REGISTRY/$IMAGE:$GITHUB_SHA`.
4. **push** — to the registry; tag with both `$GITHUB_SHA` and `latest-${BRANCH}`.
5. **deploy** — `kubectl set image deployment/...` (K8s) or `docker compose up -d --pull always` (compose).
6. **rollback-on-failure** — `if: failure()` job that reverts the image to the previous digest stored in an artifact.

### Rollback is not optional

Every pipeline has a rollback step keyed on `if: failure()` after deploy. The previous successful image digest is stored in a GitHub Actions cache and read on rollback. Without this, a bad deploy is a 2 AM page; with it, the pipeline self-heals.

---

## Output format

Always deliver all 7 sections, in this order. Never deliver an outline in place of the full package. Every code block is complete and copy-paste runnable — no `# ...` ellipses inside generated files.

```
## MLOps Pipeline: [Model Name]

### 1. PIPELINE BRIEF
Stack: [lightweight | full-production]
Framework: [pytorch | tensorflow | sklearn | xgboost]
Registry: [mlflow-local | mlflow-s3]
Monitoring: [log-based | prometheus-grafana]
Files produced: [list of paths]

### 2. DOCKERFILE
[complete Dockerfile, pinned, multi-stage, non-root, healthcheck]

### 3. ORCHESTRATION
[lightweight → full docker-compose.yml]
[full-production → k8s/deployment.yaml + k8s/service.yaml + k8s/hpa.yaml + k8s/pdb.yaml + optional ingress.yaml]

### 4. CI/CD WORKFLOW
[complete .github/workflows/ml-pipeline.yml with all 6 jobs]

### 5. MLFLOW INTEGRATION
[patched training entrypoint with MLOPS-PATCH markers, plus mlflow_config.py if any standalone config is needed]

### 6. MONITORING
[lightweight → structured logging block]
[full-production → prometheus scrape config + starter grafana dashboard JSON]

### 7. QUALITY CHECK
[checklist with each line ticked or fixed]

→ Next: algorithm-auditor (Sentinel) for pre-deploy validation
```

---

## Worked example

**Input:** *"deploy my PyTorch image classifier as a production REST endpoint with autoscaling"* — parsed brief: framework=pytorch, stack=full-production (autoscaling implies prod), registry=mlflow-s3, monitoring=prometheus-grafana, model=`./classifier.py` with `train()` entrypoint.

## MLOps Pipeline: pytorch-image-classifier

### 1. PIPELINE BRIEF
- Stack: full-production
- Framework: pytorch
- Registry: mlflow-s3
- Monitoring: prometheus-grafana
- Files produced: `Dockerfile`, `k8s/deployment.yaml`, `k8s/service.yaml`, `k8s/hpa.yaml`, `k8s/pdb.yaml`, `.github/workflows/ml-pipeline.yml`, `classifier.py` (patched), `prometheus/scrape.yml`, `grafana/dashboard.json`

### 2. DOCKERFILE
```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.11.9-slim-bookworm AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install \
    torch==2.3.0 torchvision==0.18.0 \
    mlflow==2.13.0 boto3==1.34.0 \
    fastapi==0.111.0 uvicorn==0.30.0 \
    prometheus-client==0.20.0

FROM python:3.11.9-slim-bookworm AS runtime
RUN apt-get update && apt-get install -y --no-install-recommends curl=7.88.* \
    && rm -rf /var/lib/apt/lists/* \
    && useradd -m -u 1001 mluser
COPY --from=builder /install /usr/local
WORKDIR /app
COPY --chown=mluser:mluser classifier.py serve.py ./
USER mluser
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD curl -fsS http://localhost:8080/health || exit 1
CMD ["uvicorn", "serve:app", "--host", "0.0.0.0", "--port", "8080"]
```

### 3. ORCHESTRATION
```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: image-classifier
  namespace: mlops
spec:
  replicas: 2
  selector: { matchLabels: { app: image-classifier } }
  template:
    metadata:
      labels: { app: image-classifier }
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/metrics"
    spec:
      containers:
      - name: classifier
        image: ghcr.io/acme/image-classifier@sha256:REPLACE_ON_DEPLOY
        ports: [{ containerPort: 8080 }]
        env:
        - name: MLFLOW_TRACKING_URI
          value: "http://mlflow.mlops.svc:5000"
        - name: AWS_REGION
          value: "us-east-1"
        resources:
          requests: { cpu: "500m", memory: "1Gi" }
          limits:   { cpu: "2",    memory: "3Gi" }
        livenessProbe:
          httpGet: { path: /health, port: 8080 }
          initialDelaySeconds: 20
          periodSeconds: 15
        readinessProbe:
          httpGet: { path: /ready, port: 8080 }
          initialDelaySeconds: 5
          periodSeconds: 5
---
# k8s/service.yaml
apiVersion: v1
kind: Service
metadata: { name: image-classifier, namespace: mlops }
spec:
  selector: { app: image-classifier }
  ports: [{ port: 80, targetPort: 8080 }]
  type: ClusterIP
---
# k8s/hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: image-classifier, namespace: mlops }
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: image-classifier
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
---
# k8s/pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: { name: image-classifier, namespace: mlops }
spec:
  minAvailable: 1
  selector: { matchLabels: { app: image-classifier } }
```

### 4. CI/CD WORKFLOW
```yaml
# .github/workflows/ml-pipeline.yml
name: ml-pipeline
on: { push: { branches: [main] } }
env:
  REGISTRY: ghcr.io
  IMAGE: ${{ github.repository }}
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11.9" }
      - run: pip install ruff==0.4.8 black==24.4.2
      - run: ruff check . && black --check .
      - uses: hadolint/hadolint-action@v3.1.0
        with: { dockerfile: Dockerfile }
  test:
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: pytest tests/ -q
      - run: python -c "from classifier import load_model; m = load_model(); print(m.predict_sample())"
  build-push:
    needs: test
    runs-on: ubuntu-latest
    outputs:
      digest: ${{ steps.build.outputs.digest }}
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with: { registry: ghcr.io, username: ${{ github.actor }}, password: ${{ secrets.GITHUB_TOKEN }} }
      - id: build
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ${{ env.REGISTRY }}/${{ env.IMAGE }}:${{ github.sha }}
          platforms: linux/amd64
  deploy:
    needs: build-push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Cache previous digest
        uses: actions/cache@v4
        with: { path: .previous-digest, key: deploy-digest-${{ github.ref }} }
      - run: |
          kubectl config use-context prod
          # save current image for rollback
          kubectl get deploy image-classifier -n mlops \
            -o jsonpath='{.spec.template.spec.containers[0].image}' > .previous-digest
          kubectl set image deploy/image-classifier \
            classifier=${{ env.REGISTRY }}/${{ env.IMAGE }}@${{ needs.build-push.outputs.digest }} \
            -n mlops
          kubectl rollout status deploy/image-classifier -n mlops --timeout=180s
      - name: Smoke test
        run: curl -fsS https://classifier.acme.io/health
  rollback:
    needs: deploy
    if: failure()
    runs-on: ubuntu-latest
    steps:
      - uses: actions/cache@v4
        with: { path: .previous-digest, key: deploy-digest-${{ github.ref }} }
      - run: |
          PREV=$(cat .previous-digest)
          kubectl set image deploy/image-classifier classifier=$PREV -n mlops
          kubectl rollout status deploy/image-classifier -n mlops --timeout=180s
```

### 5. MLFLOW INTEGRATION
```python
# classifier.py — patched. MLOPS-PATCH markers show added lines.
import os
import mlflow                                                # MLOPS-PATCH
import mlflow.pytorch                                        # MLOPS-PATCH
import torch
from torch import nn, optim
from torch.utils.data import DataLoader

mlflow.set_tracking_uri(os.environ["MLFLOW_TRACKING_URI"])   # MLOPS-PATCH
mlflow.set_experiment("image-classifier")                    # MLOPS-PATCH

def train(model, train_loader, val_loader, lr=1e-3, epochs=10, batch_size=64):
    with mlflow.start_run() as run:                          # MLOPS-PATCH
        mlflow.log_params({                                  # MLOPS-PATCH
            "lr": lr, "epochs": epochs, "batch_size": batch_size,
            "arch": model.__class__.__name__,
        })
        opt = optim.Adam(model.parameters(), lr=lr)
        loss_fn = nn.CrossEntropyLoss()
        best_val = 0.0
        for epoch in range(epochs):
            model.train()
            for x, y in train_loader:
                opt.zero_grad()
                loss = loss_fn(model(x), y)
                loss.backward()
                opt.step()
            val_acc = evaluate(model, val_loader)
            mlflow.log_metric("val_acc", val_acc, step=epoch)  # MLOPS-PATCH
            mlflow.log_metric("train_loss", loss.item(), step=epoch)  # MLOPS-PATCH
            if val_acc > best_val:
                best_val = val_acc
                mlflow.pytorch.log_model(model, "model")     # MLOPS-PATCH
        if best_val > 0.85:                                  # gate registration
            mlflow.register_model(                            # MLOPS-PATCH
                f"runs:/{run.info.run_id}/model", "image-classifier"
            )
        mlflow.log_artifact("requirements.txt")              # MLOPS-PATCH
        return best_val
```

### 6. MONITORING
```yaml
- job_name: image-classifier
  kubernetes_sd_configs: [{ role: pod }]
  relabel_configs:
  - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: "true"
  - source_labels: [__meta_kubernetes_pod_label_app]
    action: keep
    regex: image-classifier
```

```json
// grafana/dashboard.json — starter dashboard, 4 panels
{
  "title": "image-classifier",
  "panels": [
    { "title": "Request rate (rps)",        "type": "graph", "targets": [{ "expr": "rate(http_requests_total{app=\"image-classifier\"}[1m])" }] },
    { "title": "P95 latency (s)",           "type": "graph", "targets": [{ "expr": "histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{app=\"image-classifier\"}[5m]))" }] },
    { "title": "Error rate (5xx %)",        "type": "graph", "targets": [{ "expr": "100 * rate(http_requests_total{app=\"image-classifier\",code=~\"5..\"}[5m]) / rate(http_requests_total{app=\"image-classifier\"}[5m])" }] },
    { "title": "Pod count",                  "type": "graph", "targets": [{ "expr": "count(up{app=\"image-classifier\"})" }] }
  ]
}
```

### 7. QUALITY CHECK
- [x] Dockerfile pins base image AND every Python dep to an exact version
- [x] Dockerfile drops to non-root user (`mluser`, uid 1001)
- [x] Dockerfile declares HEALTHCHECK
- [x] K8s deployment has both livenessProbe and readinessProbe
- [x] K8s deployment has both resource.requests and resource.limits
- [x] HPA min >= 2 so rolling updates have no downtime
- [x] PDB exists so node drains don't take the model fully offline
- [x] Image referenced by digest, not `:latest`
- [x] CI/CD has explicit `rollback` job gated on `if: failure()`
- [x] MLflow tracking URI read from env var, not hardcoded
- [x] `register_model` is gated on a metric threshold, not every run
- [x] Prometheus scrape annotations present on the Deployment pod spec
- [x] No hardcoded secrets in any file (uses GitHub Secrets + K8s env)

→ Next: algorithm-auditor (Sentinel) for pre-deploy validation

---

## Anti-patterns (garbage ledger)

| Failure | Cause | Fix |
|---|---|---|
| Output is an outline, not a full package | Skill stopped at the structural pass | The quality step forbids shipping an outline — every code block is fully written, every file complete |
| Output could have been written without the specific model | Generic Dockerfile/manifests; no reference to framework or entry point | Inspect the user's `requirements.txt` and entry point; pin actual deps; patch the actual training file |
| Root user in Docker | Default base image runs as root | Always add `useradd` + `USER nonroot` to Dockerfile; never run as root in production |
| No version pinning | Dependency drift between rebuilds | Pin ALL packages to exact versions; never `>=` in prod; pin base image with a sha or full semver+distro tag |
| Missing health probes | Silent container failure; bad pods stay in rotation | Every K8s deployment has separate livenessProbe and readinessProbe; both hit the container's declared `/health` |
| No rollback in CI/CD | Bad deploy is irreversible without a 2 AM page | Every pipeline has a `rollback` job keyed on `if: failure()` that re-applies the previous image digest from cache |
| MLflow not logging metrics | Wrapper file generated but not wired into the entrypoint | Patch the training file directly with `# MLOPS-PATCH` markers; don't generate a standalone `mlflow_config.py` and hope the user wires it up |
| `:latest` tag in production | Defeats rollback (the "previous" tag is also `latest`) | Always use immutable digest (`@sha256:...`) or a unique semver tag per build |
| HPA min=1 | Rolling updates take the service to zero | HPA `minReplicas: 2`; pair with PDB `minAvailable: 1` |
| MLflow registry junkyard | `register_model` called on every run | Gate registration on a metric threshold; only the best run gets registered |

---

## Quality check

- All 7 output sections present and fully written (no "[code goes here]" placeholders)
- Every code block is complete and runnable — no `# ...` ellipses inside generated files
- Dockerfile pins base image AND every dep to exact versions, and drops to non-root
- K8s manifests (if production) have requests+limits, liveness+readiness probes, HPA min>=2, PDB
- CI/CD workflow has all 6 jobs in order: lint → test → build → push → deploy → rollback-on-failure
- MLflow logging is patched directly into the user's training entrypoint with `# MLOPS-PATCH` markers
- Output references the actual framework / entry point from the input — not a generic placeholder
- No hardcoded credentials anywhere; tracking URI and registry creds via env or secrets manager

---

## Integration

**Standalone** — produces a complete deployable MLOps package alone. Optionally:
- Fed by: `ldr-research-engine` / `autoresearch` (consumes the winning experiment as the base model), `generative-ai-orchestrator` (scaffold → deploy handoff).
- Feeds into: `algorithm-auditor` (Sentinel-Defense) for pre-deploy validation.
