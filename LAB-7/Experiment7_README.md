# Experiment 7: Status, Conditions and Finalizers

## Objective

Extend the Kubernetes Website Operator so that it:

1.  Reports the current state of a Website through its status.
2.  Sets an `Available` condition when all requested replicas are ready.
3.  Records the specification version it has processed using
    `observedGeneration`.
4.  Uses a finalizer to remove the Website's entry from the shared
    `website-registry` ConfigMap before deletion.

> **Important:** This README documents the commands and behavior
> described in the Experiment 7 pre-lab notes. It does not replace the
> required Go implementation or RBAC changes.

------------------------------------------------------------------------

## 1. Open the project

Run these commands in your terminal:

``` bash
cd ~/website-operator
```

Check the cluster and project resources:

``` bash
kubectl get nodes
kubectl get websites
kubectl get websites -o wide
```

Inspect the Website:

``` bash
kubectl get website home -o yaml
kubectl describe website home
```

------------------------------------------------------------------------

## 2. Check Website status

The `spec` describes what the user wants. The `status` describes what is
currently true.

-   `spec.replicas`: requested replica count.
-   `status.readyReplicas`: number of ready replicas.
-   `status.conditions`: current condition information.
-   `status.observedGeneration`: latest specification generation
    processed by the operator.

The operator updates status using the status subresource:

``` go
r.Status().Update(ctx, site)
```

A normal resource update uses:

``` go
r.Update(ctx, site)
```

A normal update does not update the status subresource.

Check the Website status:

``` bash
kubectl get website home
kubectl describe website home
kubectl get website home -o yaml
```

Wait until the Website is Available:

``` bash
kubectl wait website/home --for=condition=Available --timeout=120s
```

Print the URL stored in status:

``` bash
kubectl get website home -o jsonpath='{.status.url}'
```

------------------------------------------------------------------------

## 3. Change the replica count

Patch the Website to request four replicas:

``` bash
kubectl patch website home --type=merge -p '{"spec":{"replicas":4}}'
```

Check the status:

``` bash
kubectl get website home
kubectl describe website home
kubectl get website home -o yaml
```

Wait for all replicas to become available:

``` bash
kubectl wait website/home --for=condition=Available --timeout=180s
```

After scaling from two to four replicas, the `Available` condition can
temporarily be `False` because not all four replicas are ready yet. It
should become `True` after all requested replicas are ready.

------------------------------------------------------------------------

## 4. Check RBAC permissions

Check the Website status and finalizer permission rules:

``` bash
grep "websites/" config/rbac/role.yaml
```

The role should include permissions for:

-   `websites/status`
-   `websites/finalizers`

If these permissions are missing, update the RBAC configuration
according to the project's Kubebuilder setup, regenerate manifests if
required, and apply the updated configuration before testing.

------------------------------------------------------------------------

## 5. Check the shared registry ConfigMap

The operator maintains a shared ConfigMap named `website-registry` in
the `default` namespace.

Inspect it:

``` bash
kubectl get configmap website-registry -n default
kubectl describe configmap website-registry -n default
kubectl get configmap website-registry -n default -o yaml
```

A registry entry may look like:

``` text
team-a.home = http://home.team-a.svc.cluster.local
```

The operator must remove only the entry belonging to the Website being
deleted. It must not delete the shared ConfigMap because other Websites
may have entries in it.

------------------------------------------------------------------------

## 6. Understand the finalizer

The finalizer used in this experiment is:

``` text
web.klu.edu/registry-cleanup
```

A finalizer gives the operator time to complete cleanup before
Kubernetes finishes deleting the Website.

Deletion sequence:

1.  During reconciliation, the operator adds its finalizer to the
    Website.
2.  The user requests deletion.
3.  Kubernetes sets `metadata.deletionTimestamp` and keeps the Website
    in `Terminating`.
4.  The operator sees the deletion timestamp.
5.  The operator removes the Website's line from `website-registry`.
6.  The operator removes its finalizer.
7.  Kubernetes completes deletion and garbage collection removes the
    child resources.

Owner references can clean up dependent resources in the Website's
namespace. They cannot clean up the shared registry entry in another
namespace. That is why the finalizer is needed.

------------------------------------------------------------------------

## 7. Test Website deletion

Send a delete request without waiting for completion:

``` bash
kubectl delete website home --wait=false
```

Inspect the Website:

``` bash
kubectl get websites
kubectl get website home -o yaml
```

While deletion is pending, inspect these metadata fields in the YAML:

-   `metadata.deletionTimestamp`
-   `metadata.finalizers`

After the operator completes cleanup and removes the finalizer, the
Website should disappear:

``` bash
kubectl get websites
```

Check the registry:

``` bash
kubectl get configmap website-registry -n default -o yaml
```

------------------------------------------------------------------------

## 8. Test deletion while the operator is stopped

This test demonstrates why the finalizer is important.

### 8.1 Stop the operator

If the operator is running locally with `make run`, press:

``` text
Ctrl + C
```

If it is running as a Deployment in the cluster, use the appropriate
project Deployment name and namespace to scale it down. Do not guess the
Deployment name.

### 8.2 Request deletion

``` bash
kubectl delete website home --wait=false
```

Check the Website:

``` bash
kubectl get websites
kubectl get website home -o yaml
```

The Website should remain in `Terminating` while its finalizer is
present and the operator is not running.

### 8.3 Start the operator again

For a locally running operator:

``` bash
cd ~/website-operator
make run
```

Keep this terminal running. In another terminal, check:

``` bash
kubectl get websites
kubectl get configmap website-registry -n default -o yaml
```

The operator should remove the registry entry, remove its finalizer, and
allow Kubernetes to finish deleting the Website.

------------------------------------------------------------------------

## 9. Useful command reference

  -------------------------------------------------------------------------------------------------
  Command                                                       Purpose
  ------------------------------------------------------------- -----------------------------------
  `kubectl get nodes`                                           List cluster nodes

  `kubectl get websites`                                        List Website custom resources

  `kubectl get website home -o yaml`                            Display the Website YAML

  `kubectl describe website home`                               Display detailed Website
                                                                information

  `kubectl wait website/home --for=condition=Available`         Wait for Available to become True

  `kubectl get website home -o jsonpath='{.status.url}'`        Print the URL field from status

  `kubectl patch website home --type=merge -p '...'`            Change selected fields

  `kubectl delete website home --wait=false`                    Request deletion without waiting

  `kubectl get configmap website-registry -n default -o yaml`   Inspect the shared registry

  `grep "websites/" config/rbac/role.yaml`                      Find Website RBAC permission lines
  -------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Pre-lab questions and answers

### Q1. Why does the operator write status with `r.Status().Update` and not `r.Update`?

Because status has its own subresource. `r.Update` updates the normal
resource fields, while `r.Status().Update` updates status.

### Q2. Right after scaling from two to four replicas, what will Available show, and why?

It can show `False` temporarily because only two of the four requested
replicas may be ready. It becomes `True` when all four replicas are
ready.

### Q3. Why do we need a finalizer when owner references already delete the children?

Owner references clean up children in the same namespace. The registry
ConfigMap is shared and in another namespace, so the operator must
remove the correct registry entry. The finalizer makes Kubernetes wait
for that cleanup.

### Q4. What happens if you delete a Website while the operator is stopped?

The Website remains in `Terminating` with a `deletionTimestamp` while
the finalizer is present. When the operator starts again, it performs
cleanup, removes the finalizer, and allows deletion to finish.

------------------------------------------------------------------------

## 11. Expected result

At the end of Experiment 7:

-   Website status reports readiness.
-   The `Available` condition becomes `True` when all requested replicas
    are ready.
-   `observedGeneration` indicates which specification version the
    operator has processed.
-   The finalizer keeps the Website from being deleted before registry
    cleanup.
-   The operator removes only the matching registry entry.
-   Kubernetes completes deletion after the finalizer is removed.
-   Garbage collection removes the Website's dependent resources.

## Conclusion

Experiment 7 adds status reporting, conditions, observed generation, and
finalizer-based cleanup to the Kubernetes Website Operator. These
features help users understand the current state of a Website and ensure
that shared resources are cleaned up safely before deletion.
