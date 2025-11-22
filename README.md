# Satellite Service - DevOps Take-Home Assessment

This repository contains the complete solution for deploying the Satellite Service using Docker and Kubernetes with Helm.

## Prerequisites

- Docker installed and running
- Minikube installed and running (2 nodes)
- kubectl configured
- Helm 3.x installed

## Task 1: Docker Container

### Problem Identification

The initial Docker container failed to start due to:

1. Missing required environment variables: `SATELLITE_NAME` and `SATELLITE_DESTINATION`
2. Missing port mapping to access the service from localhost

### Solution

Run the container with proper configuration:

```bash
docker run -p 8080:8080 \
  -e SATELLITE_NAME="my-satellite" \
  -e SATELLITE_DESTINATION="new-york" \
  satellite-server:arm64
```

### Verification

Access the service:

```bash
# Check main endpoint
curl http://localhost:8080/

# Check status endpoint
curl http://localhost:8080/satellite/status
```

## Task 2: Helm Deployment

### Chart Structure

```
helm/satellite-service/
├── Chart.yaml                 # Chart metadata
├── values.yaml               # Default configuration values
├── dev-values.yaml           # Development environment overrides
├── staging-values.yaml       # Staging environment overrides
├── prod-values.yaml          # Production environment overrides
└── templates/
    ├── _helpers.tpl          # Template helper functions
    ├── configmap.yaml        # Environment variables configuration
    ├── deployment.yaml       # Main application deployment
    ├── service.yaml          # Kubernetes service
    └── cronjob.yaml          # Status monitoring cronjob
```

### Deployment Instructions

#### 1. Start Minikube

```bash
minikube start --nodes 2 -p multinode-demo
```

#### 2. Load Docker Image into Minikube

```bash
minikube -p multinode-demo image load satellite-server:amd64
```

#### 3. Deploy with Helm

**Development Environment:**

```bash
helm install satellite-dev ./satellite-service \
  -f ./satellite-service/dev-values.yaml \
  --namespace dev --create-namespace
```

**Staging Environment:**

```bash
helm install satellite-service ./satellite-service \
  -f ./satellite-service/staging-values.yaml \
  --namespace staging --create-namespace
```

**Production Environment:**

```bash
helm install satellite-service ./satellite-service \
  -f ./satellite-service/prod-values.yaml \
  --namespace production --create-namespace
```

#### 4. Testing/validation steps

```bash
# Check pods
kubectl get pods

# Check services
kubectl get svc

# Check deployment
kubectl get deployment

# View logs
kubectl logs -l app.kubernetes.io/name=satellite-service

# Create test pod and exec into it
kubectl run test-curl -n dev --image=curlimages/curl:8.5.0 --rm -it -- sh

# Access the endpoint directly
curl http://satellite-dev-satellite-service/
```

### Key Features Implemented

#### Resource Management

- CPU and memory limits and requests configured
- Different resource allocations per environment

#### Health Checks

- Liveness probes to restart unhealthy pods
- Readiness probes to control traffic routing

#### Configuration Management

- ConfigMap for environment variables
- Separate values files for each environment (dev, staging, prod)

## Screenshots

#### Screenshot of the Satellite service deployment in local k8s and healthy pods

![alt text](image.png)

#### Screenshot of http response (on either endpoint) from the service running in k8s
![alt text](image-1.png)

### Screenshot of logs from your cronjob
![alt text](image-2.png)

## Task 3: CronJob Monitoring

### Features

The CronJob implementation includes:

- Runs every 2 minutes (configurable per environment)
- Queries `/satellite/status` endpoint
- Detailed logging of responses

### View CronJob Logs

```bash
# List cronjob
kubectl get cronjob -n dev

# List jobs created by cronjob
kubectl get jobs

# View pod logs from a specific job
kubectl logs satellite-dev-satellite-service-status-monitor-29396078-5cjdm -n dev
```

## Testing and Validation

### 1. Test Service Accessibility

**From outside the cluster (using port-forward):**

```bash
# Forward port to local machine
kubectl port-forward svc/satellite-dev-satellite-service 8080:80

# In another terminal, test the endpoints
curl http://localhost:8080/
curl http://localhost:8080/satellite/status
```

**From inside the cluster:**

```bash
# Create a test pod
kubectl run test-pod --image=curlimages/curl:8.5.0 --rm -it -- sh

# Inside the pod, test the service
curl http://satellite-service/
curl http://satellite-service/satellite/status
```

### 2. Test CronJob

```bash
# Manually trigger a job
kubectl create job --from=cronjob/satellite-service-status-monitor manual-test-1

# View the job logs
kubectl logs job/manual-test-1

# Clean up the manual job
kubectl delete job manual-test-1
```

### 3. Test Configuration Changes

```bash
# Update satellite configuration
helm upgrade satellite-service ./satellite-service \
  --set satellite.name="updated-satellite" \
  --set satellite.destination="new-location"

# Verify the change
kubectl get configmap satellite-service-config -o yaml
```

## Multi-Environment Strategy

### Approach 1: Separate Values Files

Different values files for each environment (dev-values.yaml, staging-values.yaml, prod-values.yaml) with environment-specific configurations:

- Resource limits
- Replica counts
- Probe timings
- CronJob schedules
- Satellite configurations

### Approach 2: Namespace Isolation

Deploy the same application with different configurations to different namespaces:

```bash
helm install satellite-service ./satellite-service -n dev --create-namespace
helm install satellite-service ./satellite-service -n staging --create-namespace
helm install satellite-service ./satellite-service -n prod --create-namespace
```

### Approach 3: Combination (Production Best Practice)

Use both strategies together:

```bash
helm install satellite-service ./satellite-service \
  -f prod-values.yaml \
  -n production \
  --create-namespace
```

## Cleanup

```bash
# Uninstall the Helm release
helm uninstall satellite-service

# Delete namespace (if using namespace isolation)
kubectl delete namespace dev
kubectl delete namespace staging
kubectl delete namespace production

# Stop Minikube
minikube stop

# Delete Minikube cluster
minikube delete
```

### 2. Resource Optimization

Different resource allocations per environment:

- **Dev**: Lower resources for cost savings (300m CPU, 256Mi RAM)
- **Staging**: Moderate resources for realistic testing (600m CPU, 768Mi RAM)
- **Prod**: Higher resources for performance (1000m CPU, 1Gi RAM)

## Troubleshooting

### Pods not starting

```bash
# Check pod status
kubectl get pods

# View detailed pod information
kubectl describe pod [POD_NAME]

# Check logs
kubectl logs [POD_NAME]
```

### CronJob not running

```bash
# Check cronjob status
kubectl get cronjob

# Check if jobs are being created
kubectl get jobs

# View cronjob details
kubectl describe cronjob satellite-service-status-monitor
```

### Service not accessible

```bash
# Check service endpoints
kubectl get endpoints

# Verify service is pointing to correct pods
kubectl describe service satellite-service

# Test DNS resolution
kubectl run test-dns --image=busybox --rm -it -- nslookup satellite-service
```

## Architecture Decisions

1. **ConfigMap for Environment Variables**: Separates configuration from application code, allows easy updates without rebuilding images.

2. **Multiple Values Files**: Enables clear separation of environment-specific configurations while maintaining a single chart.

3. **Health Probes**: Ensures Kubernetes can automatically detect and recover from application failures.

4. **Resource Limits**: Prevents resource exhaustion and ensures fair resource allocation in multi-tenant clusters.

5. **CronJob with curl**: Simple, lightweight approach for HTTP health checks without requiring complex monitoring infrastructure.

6. **Simplified Design**: Focuses on core requirements and clarity over enterprise complexity, making it easier to understand and maintain.
