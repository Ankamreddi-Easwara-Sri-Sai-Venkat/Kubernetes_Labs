Experiment 5 — Website Custom Resource Definition (CRD) and Basic Controller
Objective
Create a Kubernetes API extension named Website and a basic controller using Kubebuilder. This experiment introduces Custom Resource Definitions (CRDs), custom resources, generated manifests, and the controller reconciliation loop.
Environment
- Ubuntu on WSL2
- Docker Desktop
- Kubernetes cluster created with kind: klu
- kubectl context: kind-klu
- Project directory: ~/website-operator
- Go and Kubebuilder
API details
- API group: web.klu.edu
- API version: v1alpha1
- Kind: Website
- CRD: websites.web.klu.edu
- Sample resource: home
Main implementation files
- api/v1alpha1/website_types.go — defines the Website API/spec fields and validation/default markers used in the lab.
- internal/controller/website_controller.go — contains the basic reconciliation logic.
- config/crd/bases/ — generated CRD manifests.
- config/samples/web_v1alpha1_website.yaml — sample Website custom resource.
Procedure summary
1. Open the existing Kubebuilder project.
2. Generate the Website API and controller scaffold.
3. Update the API type and controller code according to the Experiment 5 lab record.
4. Generate manifests and DeepCopy code.
5. Install the Website CRD into the kind cluster.
6. Apply and inspect the sample home Website resource.
7. Run the controller locally and inspect its reconciliation logs.
Key commands
See [EXP5_Commands.txt](EXP5_Commands.txt) for the command-by-command record.

The main Kubebuilder generation command is:
kubebuilder create api --group web --version v1alpha1 --kind Website --resource --controller
Generate and install the API with:
make manifests
make generate
make install
Apply and inspect the sample:
kubectl apply -f config/samples/web_v1alpha1_website.yaml
kubectl get crd websites.web.klu.edu
kubectl get website home
kubectl describe website home
Run the basic controller locally:
make run
Result
- The websites.web.klu.edu CRD was registered in the cluster.
- The home Website custom resource was created and inspected.
- The basic controller ran and logged reconciliation events.
- At this stage, the controller did not create a ConfigMap, Deployment, or Service. That resource-management behavior was implemented in Experiment 6.
Experiment 5 final state
The Website CRD and home resource were retained for the next experiment. The project directory ~/website-operator was preserved.
Notes
- Run the commands in Ubuntu/WSL, not Windows Command Prompt.
- The command list is a record of the workflow. File edits to the API type and controller must follow the supplied lab manual.
- Keep the project directory for subsequent experiments.