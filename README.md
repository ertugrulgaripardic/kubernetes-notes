# kubernetes-notes

Notes and example manifests from working with Kubernetes in day-to-day operations. These are learning and reference notes, not a production setup.

## Contents

| File | What's inside |
|---|---|
| [deployment.yaml](deployment.yaml) | Deployment with probes, resource requests/limits and a rolling update strategy |
| [service-ingress.yaml](service-ingress.yaml) | Service, Ingress and a ConfigMap used by the Deployment |

## Core objects in one paragraph each

- **Pod**: one or more containers that share network and storage. Pods are disposable.
- **Deployment**: keeps N identical pods running and does rolling updates through ReplicaSets.
- **Service**: a stable name and virtual IP in front of a changing set of pods (selected by labels).
- **Ingress**: HTTP routing from outside the cluster to Services. Needs an ingress controller.
- **ConfigMap / Secret**: configuration and sensitive values, injected as env variables or files.
- **Namespace**: a way to split a cluster into separate areas with their own quotas and permissions.

## Things that matter in operations

1. **Requests and limits.** The scheduler uses *requests* to place a pod. *Limits* cap usage: going over the memory limit gets the container OOMKilled (exit code 137). CPU over the limit is throttled, not killed.
2. **Probes.** Readiness decides if traffic is sent to a pod. Liveness decides if the container gets restarted. A liveness probe that is too strict causes restart loops during slow starts. A startup probe protects slow-starting apps.
3. **Rolling updates.** `maxUnavailable` and `maxSurge` control how many pods are replaced at a time. Readiness probes make the rollout wait for healthy pods.
4. **Labels.** Services, Deployments and monitoring all find pods by labels. A typo in a selector is a classic reason for "the Service has no endpoints".
5. **Graceful shutdown.** On a stop, Kubernetes sends SIGTERM and waits `terminationGracePeriodSeconds` before SIGKILL. The app should finish in-flight requests.

## Troubleshooting flow

~~~text
Pod not working?
  |- Pending            -> kubectl describe pod: resources, node selector, PVC
  |- ImagePullBackOff   -> image name/tag, registry credentials
  |- CrashLoopBackOff   -> kubectl logs --previous, exit code, probes
  |- Running, not Ready -> readiness probe path/port, dependencies
  '- Ready, but no traffic -> kubectl get endpoints <svc>, selector labels, ingress rules
~~~

## Handy commands

~~~bash
kubectl get pods -n demo -o wide
kubectl describe pod <pod> -n demo
kubectl logs <pod> -n demo --previous
kubectl get endpoints <service> -n demo
kubectl rollout status deploy/demo-api -n demo
kubectl rollout undo deploy/demo-api -n demo
kubectl top pod -n demo
~~~

## Where I'm going next

- Horizontal Pod Autoscaler and what metrics to scale on
- NetworkPolicies
- Helm chart structure and values files
