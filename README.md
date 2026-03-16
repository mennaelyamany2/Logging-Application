# Lab 4: Deployment Strategies and Storage Troubleshooting

## Lab Summary
In this lab, we deployed a stateful logging application in Kubernetes using **emptyDir storage** and tested the storage behavior during **container restarts** and **pod recreation**.  
We also implemented a **Blue-Green Deployment** to upgrade the application to a new version (v2) and performed **troubleshooting** for an intentional bug in the volume mount path.

---

## Storage Behavior Explanation

### emptyDir Scenario
- **Container crash (PID 1 killed)**: Data inside emptyDir **persists** after restart because the volume is attached to the Pod, not the container.
- **Pod deleted and recreated**: Data inside emptyDir **is lost** because a new Pod gets a fresh emptyDir.

### Key Takeaways
1. emptyDir is suitable for temporary storage tied to a Pod.
2. Data survives container restarts but not Pod recreation.

---

## Blue-Green Deployment Steps

1. **Deploy v1**:
   - Deployment name: `logger`
   - Image: `busybox:latest`
   - Command: `while true; do date >> /log/output.txt; sleep 10; done`
   - Volume: emptyDir mounted at `/log`
   - Labels: `app: logger`, `version: v1`

2. **Create Service**:
   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: logger-service
     namespace: staging
   spec:
     type: ClusterIP
     ports:
       - port: 80
         targetPort: 80
     selector:
       version: v1


Prepare v2 Deployment with intentional bug:

Deployment name: logger-v2

Replicas: 2

Image: busybox:latest

Command: while true; do echo "$(date) - Host: $(hostname)" >> /log/output.txt; sleep 10; done

Volume mount: wrong path /var/log/app (intentional bug)

Labels: app: logger, version: v2

Apply v2 and update Service selector:

kubectl apply -f manifests/v2/logger-deployment.yaml
kubectl edit service logger-service -n staging

Change selector from version: v1 to version: v2.

Observe CrashLoopBackOff on one of the v2 pods due to mismatched volume mount







Troubleshooting Section
Problem

v2 pod enters CrashLoopBackOff after deployment.

Diagnosis
kubectl logs <logger-v2-pod> -n staging

Error:

/log/output.txt: No such file or directory

Cause: The container writes to /log/output.txt but the volume mount path in Deployment was /var/log/app.

Fix

Correct the volumeMount in v2 Deployment:

volumeMounts:
  - name: log-volume
    mountPath: /log

Reapply the Deployment:

kubectl apply -f manifests/v2/logger-deployment.yaml

Verify all v2 pods are Running 2/2.

Confirm the service routes traffic to the new v2 pods.

Commands Used
# Create namespace
kubectl create namespace staging

# Deploy v1
kubectl apply -f manifests/v1/logger-deployment.yaml

# Check pods
kubectl get pods -n staging

# Exec into pod
kubectl exec -it <logger-pod> -n staging -- sh

# View logs
cat /log/output.txt

# Delete pod to test emptyDir
kubectl delete pod <logger-pod> -n staging

# Deploy service
kubectl apply -f manifests/service/logger-service.yaml

# Apply v2 (intentional bug)
kubectl apply -f manifests/v2/logger-deployment.yaml

# Edit service selector to switch to v2
kubectl edit service logger-service -n staging

# Check endpoints
kubectl get endpoints logger-service -n staging

# Troubleshoot v2 pod
kubectl logs <logger-v2-pod> -n staging
kubectl exec -it <logger-v2-pod> -n staging -- sh
Manifests Directory Structure
k8s-lab4/
│
├── manifests/
│   ├── v1/
│   │     └── logger-deployment.yaml
│   ├── v2/
│   │     └── logger-deployment.yaml
│   └── service/
│         └── logger-service.yaml
└── README.md
Verification Steps

Exec into a v2 pod:

kubectl exec -it <logger-v2-pod> -n staging -- sh
cat /log/output.txt

You should see timestamps and hostname for each pod.

Check service traffic:

kubectl get endpoints logger-service -n staging

Confirm endpoints point to v2 pods.

Key Learnings

emptyDir storage behavior during container restart vs pod recreation.

Implementing Blue-Green Deployment with labels and selectors.

Troubleshooting CrashLoopBackOff.

Difference between pod restart and pod recreation on storage.

Organizing manifests (v1/, v2/, service/) for clear GitHub structure.


---
