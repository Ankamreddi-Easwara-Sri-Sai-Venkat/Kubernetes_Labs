# Experiment 8: Test, Measure and Package the Website Operator

## Aim

To test the Kubernetes Website Operator using `envtest`, add and read a
custom Prometheus metric, and package the operator as:

-   `dist/install.yaml`
-   A Helm chart in `dist/chart`

## Software and Requirements

-   Ubuntu on WSL2
-   Docker Desktop
-   Go
-   Make
-   kubectl
-   kind
-   Kubebuilder
-   Helm
-   VS Code or nano
-   Existing `~/website-operator` project from Experiment 7

## Important Files

-   `internal/controller/website_controller_test.go`
-   `internal/controller/metrics.go`
-   `internal/controller/suite_test.go`
-   `internal/controller/website_controller.go`

## Key Terms

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  envtest                             A local test environment that
                                      starts the Kubernetes API server
                                      and etcd. It does not run a
                                      kubelet, so Pods do not start.

  make test                           Runs the project's tests, including
                                      envtest tests.

  suite_test.go                       Starts envtest before the test
                                      suite and stops it afterward.

  website_controller_test.go          Contains test steps that create a
                                      Website, call Reconcile, and check
                                      results.

  Ginkgo / Gomega                     Test libraries. `It` defines a
                                      test, `By` describes a step, and
                                      `Expect` checks a result.

  Metric                              A numeric value exposed by the
                                      operator on its `/metrics`
                                      endpoint.

  Counter                             A metric that only increases, such
                                      as a reconcile count.

  install.yaml                        One file containing the CRD,
                                      permissions, and operator
                                      Deployment.

  Helm chart                          A package of Kubernetes resources
                                      with configurable values.
  -----------------------------------------------------------------------

## Before Starting

Use two Ubuntu terminal windows:

-   **Window 1:** project commands and the operator process.
-   **Window 2:** `kubectl`, Helm, and checks against the cluster.

Start Docker Desktop before beginning.

------------------------------------------------------------------------

## Step 0: Check the Starting Project

### 0.1 Go to the project --- Window 1

``` bash
cd ~/website-operator
```

### 0.2 Select the kind cluster --- Window 1

``` bash
kubectl config use-context kind-klu
```

### 0.3 Check the controller version --- Window 1

``` bash
head -2 internal/controller/website_controller.go
```

The file should show the Week 4 controller version from Experiment 7. If
it shows Week 3, restore the Week 4 controller from Experiment 7 before
continuing.

### 0.4 List controller files --- Window 1

``` bash
ls internal/controller
```

Kubebuilder should already have created `suite_test.go` and a sample
test file.

------------------------------------------------------------------------

## Step 1: Add the Test and Metric Files

Copy the supplied files into the project. Replace `yourname` with your
actual Windows username.

### 1.1 Copy the test file --- Window 1

``` bash
cp /mnt/c/Users/yourname/Downloads/website_controller_test.go internal/controller/website_controller_test.go
```

If the file is on another drive, use its mounted WSL path, such as
`/mnt/d/...`. Put paths containing spaces in double quotes.

### 1.2 Copy the metric file --- Window 1

``` bash
cp /mnt/c/Users/yourname/Downloads/metrics.go internal/controller/metrics.go
```

### 1.3 Check the files --- Window 1

``` bash
ls internal/controller
```

### 1.4 Check where envtest loads the CRD --- Window 1

``` bash
grep -n "CRDDirectoryPaths" internal/controller/suite_test.go
```

The test suite should load the Website CRD from `config/crd/bases`.

### 1.5 Read the test steps --- Window 1

``` bash
grep -n "By(" internal/controller/website_controller_test.go
```

Open and read the complete test file if needed:

``` bash
code internal/controller/website_controller_test.go
```

The test creates a Website, calls Reconcile, and checks child resources,
owner references, finalizer, status, registry, and cleanup during
deletion.

------------------------------------------------------------------------

## Step 2: Run Tests with envtest

### 2.1 Run the tests --- Window 1

``` bash
make test
```

The first run may download the Kubernetes API server and etcd binaries.
It can take a few minutes. Look for a successful `ok` result for the
controller package.

### 2.2 Check the downloaded envtest programs --- Window 1

``` bash
ls bin/k8s/*/
```

The downloaded programs include the API server and etcd (and kubectl,
depending on the envtest bundle).

### 2.3 Break the test on purpose --- Window 1

Change the expected message so the test should fail:

``` bash
sed -i 's/ContainSubstring("Hello KLU")/ContainSubstring("Hello KL University")/' internal/controller/website_controller_test.go
make test
```

The test should fail because the expected text no longer matches.

### 2.4 Restore the correct expected message --- Window 1

``` bash
sed -i 's/ContainSubstring("Hello KL University")/ContainSubstring("Hello KLU")/' internal/controller/website_controller_test.go
make test
```

The test should pass again.

**What this demonstrates:** `make test` does not require a kind cluster
or `make run`. A failing test identifies the check that failed. The test
intentionally expects `Available` to be `False`, because envtest has no
kubelet and Pods do not become ready.

------------------------------------------------------------------------

## Step 3: Add a Custom Metric and Read Metrics

### 3.1 Add the metric increment to Reconcile --- Window 1

The pre-lab command inserts a metric increment immediately after the
condition is set:

``` bash
sed -i '/meta.SetStatusCondition(&site.Status.Conditions, cond)/a\
websiteAvailability.WithLabelValues(string(cond.Status)).Inc()' internal/controller/website_controller.go
```

This counts reconciliations by the condition status, such as `True` or
`False`.

### 3.2 Check the metric definition and use --- Window 1

``` bash
grep -n "websiteAvailability" internal/controller/*.go
```

The metric should be defined in `metrics.go` and incremented in
`website_controller.go`.

### 3.3 Run tests again --- Window 1

``` bash
make test
```

Always run tests after changing the code.

### 3.4 Install the CRD and run the operator with metrics enabled --- Window 1

``` bash
make install
go run ./cmd/main.go --metrics-bind-address=:8080 --metrics-secure=false
```

Leave this terminal running. The metrics endpoint is exposed on port
`8080` without HTTPS for this lab.

### 3.5 Create a Website and wait --- Window 2

Open a second Ubuntu terminal:

``` bash
cd ~/website-operator
kubectl apply -f config/samples/web_v1alpha1_website.yaml
kubectl wait website/home --for=condition=Available --timeout=120s
```

### 3.6 Read the custom metric --- Window 2

``` bash
curl -s localhost:8080/metrics | grep website_reconcile
```

The custom metric counts reconciliations by availability status. `False`
counts reconciliations while Pods are starting; `True` counts
reconciliations after they are ready.

### 3.7 Read the built-in reconcile counter --- Window 2

``` bash
curl -s localhost:8080/metrics | grep 'controller_runtime_reconcile_total{controller="website"'
```

Controller-runtime exposes this built-in metric to count reconciliations
by result.

### 3.8 Read the work queue depth --- Window 2

``` bash
curl -s localhost:8080/metrics | grep 'workqueue_depth{controller="website"'
```

This shows how many requests are waiting in the work queue. A value of
`0` means no requests are waiting at that moment.

### 3.9 Delete the Website and stop the operator --- Window 2, then Window 1

Delete the Website while the operator is still running so that its
finalizer can complete:

``` bash
kubectl delete website home
```

After deletion completes, stop the operator in Window 1 with `Ctrl + C`.

**What this demonstrates:** The operator exposes metrics on `/metrics`.
Prometheus can collect these values and Grafana can display graphs.
Increasing failure or error counts can indicate a problem.

------------------------------------------------------------------------

## Step 4: Package the Operator as install.yaml

### 4.1 Build the operator image --- Window 1

``` bash
make docker-build IMG=website-operator:v0.2
```

### 4.2 Load the image into kind --- Window 1

``` bash
kind load docker-image website-operator:v0.2 --name klu
```

### 4.3 Generate the installer file --- Window 1

``` bash
make build-installer IMG=website-operator:v0.2
```

This creates:

``` text
dist/install.yaml
```

The file contains the CRD, permissions, and operator Deployment.

### 4.4 Inspect the Kubernetes object kinds --- Window 1

``` bash
grep "^kind:" dist/install.yaml | sort | uniq -c
```

### 4.5 Install the operator --- Window 2

``` bash
kubectl apply -f dist/install.yaml
```

### 4.6 Check the operator Pod --- Window 2

``` bash
kubectl -n website-operator-system get pods
```

Wait until the operator Pod is `Running`.

### 4.7 Test the installed operator --- Window 2

``` bash
kubectl apply -f config/samples/web_v1alpha1_website.yaml
kubectl wait website/home --for=condition=Available --timeout=120s
```

### 4.8 Remove the Website and installer resources --- Window 2

Delete the Website first, while the operator is still running:

``` bash
kubectl delete website home
```

Then remove the installer resources:

``` bash
kubectl delete -f dist/install.yaml
```

**What this demonstrates:** `install.yaml` is a simple way to share an
operator. Another user can install the resources with one
`kubectl apply` command.

------------------------------------------------------------------------

## Step 5: Package the Operator as a Helm Chart

### 5.1 Install Helm --- Window 1

Run this only if Helm is not already installed:

``` bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

The installation may ask for the Ubuntu password.

### 5.2 Generate the Helm chart --- Window 1

``` bash
kubebuilder edit --plugins=helm/v2-alpha
```

This generates a chart under:

``` text
dist/chart
```

### 5.3 List the chart files --- Window 1

``` bash
ls dist/chart
```

Important chart contents include:

-   `Chart.yaml`: chart name and version.
-   `values.yaml`: configurable values.
-   `templates/`: Kubernetes YAML templates.

### 5.4 Check the operator image in values.yaml --- Window 1

``` bash
grep -n -A3 "image:" dist/chart/values.yaml
```

The chart should use:

``` text
website-operator:v0.2
```

If the image name or tag is different, edit the file:

``` bash
nano dist/chart/values.yaml
```

Save with `Ctrl + O`, press `Enter`, and exit with `Ctrl + X`.

### 5.5 Install the chart --- Window 2

``` bash
helm install website ./dist/chart --namespace website-operator-system --create-namespace
```

This creates a Helm release named `website`.

### 5.6 Check the Helm release and operator Pod --- Window 2

``` bash
helm list -n website-operator-system
kubectl -n website-operator-system get pods
```

The operator Pod should be `Running`.

### 5.7 Test the operator installed through Helm --- Window 2

``` bash
kubectl apply -f config/samples/web_v1alpha1_website.yaml
kubectl wait website/home --for=condition=Available --timeout=120s
```

**What this demonstrates:** The same operator can be installed through a
Helm chart. Helm records each release and supports upgrades and
uninstall operations.

------------------------------------------------------------------------

## Step 6: Clean Up

### 6.1 Delete the Website --- Window 2

``` bash
kubectl delete website home
```

Delete the Website while the operator is still running so the finalizer
can complete.

### 6.2 Uninstall the Helm release --- Window 2

``` bash
helm uninstall website -n website-operator-system
```

Keep the `website-operator` project folder. To install the CRD again
when needed, run:

``` bash
cd ~/website-operator
make install
```

------------------------------------------------------------------------

## Evidence Checklist

Fill in the actual results from your terminal. Do not use assumed
output.

  Evidence                                                        Your result
  --------------------------------------------------------------- -------------
  `make test` result and coverage                                 
  Programs downloaded by envtest                                  
  Failure message when the test was intentionally broken          
  `website_reconcile_available_total` values for True and False   
  `controller_runtime_reconcile_total` success and error values   
  Kubernetes object kinds in `dist/install.yaml`                  
  Operator Pod status after applying `dist/install.yaml`          
  Files generated in `dist/chart`                                 
  `helm list` output                                              

------------------------------------------------------------------------

## Troubleshooting

  -----------------------------------------------------------------------------------------------
  Problem                             Suggested action
  ----------------------------------- -----------------------------------------------------------
  `make test`: unable to start        Check the internet connection and run `make test` again.
  control plane or download error     The first run downloads the API server and etcd.

  `make test`: no matches for kind    Run `make manifests`, then run `make test` again. envtest
  `Website`                           reads the CRD from `config/crd/bases`.

  Undefined `finalizerName` or        The controller may be the Week 3 version. Restore the Week
  `registryName`                      4 `website_controller.go` from Experiment 7.

  Undefined `websiteAvailability`     Check that `metrics.go` was copied into
                                      `internal/controller`.

  `curl localhost:8080/metrics`       Use the `go run` command from Step 3.4, not `make run`.
  prints nothing                      Check Window 1 for the metrics server startup message.

  Operator Pod shows                  Load the image using
  `ImagePullBackOff`                  `kind load docker-image website-operator:v0.2 --name klu`
                                      and use the same image tag in the installer and chart.

  Kubebuilder reports unknown plugin  The installed Kubebuilder may be older. The lab suggests
  `helm/v2-alpha`                     trying `kubebuilder edit --plugins=helm/v1-alpha` for the
                                      older layout, or updating Kubebuilder.

  `helm: command not found`           Repeat Step 5.1 and open a new Ubuntu terminal.

  `kubectl delete website` does not   The operator may not be running, so the finalizer cannot
  finish                              complete. Start the operator again.
  -----------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## Viva Questions and Answers

### 1. What is envtest? What does it start, and what does it not have?

**Answer:** envtest is a local Kubernetes testing environment. It starts
the API server and etcd, but it does not have a kubelet, so Pods do not
start.

### 2. Why does our test expect Available to be False?

**Answer:** Because envtest has no kubelet. Pods never become ready, so
the Website's Available condition is expected to be False in this test.

### 3. When should you run make test?

**Answer:** Run `make test` after making code changes to check that the
tests still pass.

### 4. What is a metric? Name one built-in metric and our custom metric.

**Answer:** A metric is a numeric value exposed by the operator. One
built-in metric is `controller_runtime_reconcile_total`. The custom
metric is `website_reconcile_available_total`.

### 5. Why do we delete the Website before stopping or removing the operator?

**Answer:** The operator must still be running to process the finalizer,
clean the registry entry, and allow Website deletion to finish.

### 6. Compare install.yaml and a Helm chart.

**Answer:** `install.yaml` is one YAML file containing the resources
needed to install the operator. A Helm chart packages the resources with
configurable values and keeps a release record, making upgrades and
uninstalling easier.

------------------------------------------------------------------------

## Post-Lab Exercises

### 1. Write a unit test for websiteURL

Create a new file named `url_test.go` and write a plain unit test for
`websiteURL`. Run:

``` bash
go test ./internal/controller/ -run TestWebsiteURL
```

### 2. Test a Website message change

Add a test step that changes the Website message, calls Reconcile, and
checks that the ConfigMap contains the new message.

### 3. Add a registry cleanup counter

Add a counter named:

``` text
website_registry_cleanups_total
```

Increment it each time the finalizer removes a registry line. Expose and
verify it on `/metrics`.

### 4. Test a Helm upgrade

Change one value in:

``` text
dist/chart/values.yaml
```

Run `helm upgrade` for the release and check the new revision:

``` bash
helm upgrade website ./dist/chart --namespace website-operator-system
helm list -n website-operator-system
```

------------------------------------------------------------------------

## Conclusion

Experiment 8 tests the Website Operator using envtest, exposes a custom
Prometheus metric, reads built-in controller metrics, and packages the
operator for distribution. The operator can be installed using either a
single `install.yaml` file or a Helm chart. These steps help verify the
operator, observe its behavior, and make it easier for other teams to
install and manage.
