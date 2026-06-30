# sample-test — DevOps Exercise Submission

## Contents
```
sample-test-app-java/   # Spring Boot app + multi-stage Dockerfile
sample-test-chart/      # Helm chart
terraform/              # EKS cluster IaC (bonus)
```

## 1. Build & push the image

### Build locally (optional, to test before containerizing)
```bash
cd sample-test-app-java
mvn clean package -DskipTests
java -jar target/sample-test.jar
# in another terminal: curl localhost:8080/healthz
```

### Build image (multi-stage: Maven build stage + slim JRE runtime stage)
```bash
cd sample-test-app-java
docker build -t sample-test:latest .
```

### Push to ECR
```bash
# Login
aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

# Create repo if it doesn't exist
aws ecr create-repository --repository-name sample-test --region us-east-1

# Tag and push
docker tag sample-test:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/sample-test:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/sample-test:latest
```

### Push to GCR (alternative)
```bash
gcloud auth configure-docker
docker tag sample-test:latest gcr.io/YOUR_PROJECT_ID/sample-test:latest
docker push gcr.io/YOUR_PROJECT_ID/sample-test:latest
```

### Push to ACR (alternative)
```bash
az acr login --name myregistry
docker tag sample-test:latest myregistry.azurecr.io/sample-test:latest
docker push myregistry.azurecr.io/sample-test:latest
```

## 2. Let the cluster pull from the private registry

**EKS / ECR (recommended: IRSA, no static secrets):**
Attach an IAM role with `AmazonEC2ContainerRegistryReadOnly` to the node group or use IRSA on a service account — no `imagePullSecrets` needed in-cluster.

**If using a pull secret instead:**
```bash
kubectl create secret docker-registry ecr-registry-secret \
  --docker-server=123456789012.dkr.ecr.us-east-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region us-east-1)
```
Then set `imagePullSecrets: [{name: ecr-registry-secret}]` in `values.yaml`.

**GKE / GCR:** GKE nodes with the right scopes pull automatically; otherwise use Workload Identity.
**AKS / ACR:** `az aks update -n CLUSTER -g RG --attach-acr myregistry` attaches it cluster-wide, no secret needed.

## 3. Deploy with Helm

```bash
cd sample-test-chart
helm lint .
helm install sample-test . \
  --set image.repository=123456789012.dkr.ecr.us-east-1.amazonaws.com/sample-test \
  --set image.tag=latest
```

Verify:
```bash
kubectl get deploy,svc,hpa,pdb,priorityclass -l app=sample-test
kubectl get svc sample-test-sample-test -w   # wait for EXTERNAL-IP from the cloud LB
```

## 4. How each requirement is satisfied

| Requirement | Implementation |
|---|---|
| 8 replicas | `values.yaml: replicaCount: 8` (baseline before HPA takes over) |
| Autoscale 50% CPU / 60% mem | `templates/hpa.yaml`, `autoscaling/v2`, two Resource metrics |
| Custom image from GCR/ECR/ACR | `values.yaml: image.repository` (ECR example shown, GCR/ACR are drop-in swaps) |
| Expose on port 8080 via LB | `templates/service.yaml`, `type: LoadBalancer`, port 8080 |
| Always ≥5 replicas | `hpa.minReplicas: 5` (autoscaling floor) **+** `pdb.minAvailable: 5` (disruption floor) — together these cover both scale-down and voluntary-eviction scenarios |
| Higher priority than DaemonSet pods | Dedicated `PriorityClass` (`value: 1000000`), since default DaemonSet pods run at priority 0 unless a cluster explicitly assigns them `system-node-critical` |
| Registry login (bonus) | See section 2 above |
| Multi-stage Dockerfile (bonus) | `sample-test-app-java/Dockerfile` — Maven build stage (compiles the fat jar) discarded after build, slim `eclipse-temurin:17-jre-alpine` runtime stage with only the jar + JRE, non-root user |
| IaC for cluster (bonus) | `terraform/` — EKS cluster module |

## 5. Design notes worth mentioning to interviewers
- `maxUnavailable: 0` in the rolling update strategy means deployments never dip below the running replica count during a rollout, which reinforces the "always ≥5" requirement during deploys specifically (not just steady-state).
- The PDB protects against voluntary disruptions (node drains, cluster upgrades); the HPA `minReplicas` protects against scale-down. Neither alone covers both cases.
- Resource `requests` are set deliberately (not just limits) because HPA utilization percentages are calculated against requests, not limits.
