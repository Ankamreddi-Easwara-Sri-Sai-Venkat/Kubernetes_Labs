# Experiment 9 – Schema, CEL Rules and Subresources

## Aim
To update and test the Website Custom Resource Definition (CRD) by using schema markers, CEL validation rules, the scale subresource, a short name, and a resource category.

## Requirements
- Ubuntu / WSL terminal
- Kubernetes cluster created with kind
- Project folder: `~/website-operator`
- The Week 5 `website_types.go` file
- `kubectl`, `kind`, Go, and the project Makefile

## Main concepts

### 1. How markers become Kubernetes rules
1. Add markers (special comments) above fields in `api/v1alpha1/website_types.go`.
2. Run `make manifests` to generate the CRD YAML.
3. Run `make install` to install the CRD in the cluster.
4. The Kubernetes API server validates Website objects before saving them.

### 2. Website validation rules
- `message` must contain 1–200 characters.
- `replicas` must be between 1 and 5.
- `environment` must be `dev` or `prod`.
- If `environment` is not supplied, it defaults to `dev`.
- A `prod` Website must have at least 2 replicas.
- The `environment` field cannot be changed after the Website is created.
- The additional CEL rule in this lab rejects messages containing `<script` (case-insensitive).

Basic schema marker checks run before CEL checks. If a basic marker check fails, CEL validation is not reached for that request.

### 3. Why production with no replicas is rejected
The production CEL rule requires replicas to be present and at least 2. The schema does not set a default for replicas. In Experiment 10, a mutating webhook will set replicas to 2 for production Websites before CEL validation.

### 4. New features
- **Scale subresource:** `kubectl scale ws row1 --replicas=3` updates `spec.replicas`; validation rules still apply.
- **Short name:** `ws` can be used instead of `websites`.
- **Category:** `kubectl get klu` lists resources in the `klu` category.
- **Explain:** `kubectl explain website.spec.environment` displays the field description and allowed values.

## Test results
The expected outcomes from the lab are:
- A Website with no environment gets `dev`.
- Replicas greater than 5 are rejected.
- A production Website with fewer than 2 replicas is rejected.
- A production Website with 2 replicas is accepted.
- Changing an existing Website's environment is rejected.
- Scaling a Website to 9 replicas is rejected.
- Scaling a production Website to 1 replica is rejected.
- A message containing `<SCRIPT>` is rejected by the additional CEL rule.
- A normal message such as `Results on Friday` is accepted.

## Completion
After testing, delete the Website resources and stop the locally running operator with `Ctrl+C` in the terminal where `make run` is running.

## Important commands
See the separate `Experiment9_Commands.txt` file for the commands in execution order.
