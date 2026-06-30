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
